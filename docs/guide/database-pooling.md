# Pool de conexões de banco de dados

Este guia mostra como configurar e gerenciar conexões de banco de dados com segurança em aplicações Horse multithread — e por que compartilhar uma conexão entre requests é o erro mais grave que se pode cometer nesse tema.

> **Versão:** Horse 3.3.16.

## A regra de ouro

O Horse atende cada requisição HTTP em uma thread separada. Por isso:

> **NUNCA compartilhe um componente de conexão de banco de dados (como um `TFDConnection` ou `TUniConnection` global/estático) entre requisições.**
>
> Compartilhar a mesma instância de conexão causa condições de corrida (*race conditions*), corrupção de memória e as temidas violações de acesso (*Access Violations*).

A regra de arquitetura é simples: **cada thread de requisição obtém a sua própria instância de conexão** (ou requisita uma conexão ativa de um pool thread-safe) e a libera imediatamente após a conclusão da resposta.

## Pool de conexões com FireDAC

O FireDAC tem um gerenciador de pools robusto. O fluxo tem duas fases: definir o pool uma vez, no bootstrap, e obter uma conexão por request no handler.

### Fase A: definição global do pool (bootstrap)

Configure a definição de conexão no `.dpr` ou na classe de inicialização da aplicação, usando o `TFDManager`:

```pascal
uses
  FireDAC.Stan.Intf, FireDAC.Phys.PG, FireDAC.Comp.Client, System.Classes;

procedure SetupConnectionPool;
var
  LParams: TStrings;
begin
  LParams := TStringList.Create;
  try
    LParams.Values['DriverID'] := 'PG'; // Exemplo com PostgreSQL
    LParams.Values['Server'] := 'localhost';
    LParams.Values['Database'] := 'minha_api_db';
    LParams.Values['User_Name'] := 'postgres';
    LParams.Values['Password'] := 'segredo';

    // CRÍTICO: ativa o pooling de conexões
    LParams.Values['Pooled'] := 'True';

    // Limites do pool
    LParams.Values['POOL_MaximumItems'] := '50';
    LParams.Values['POOL_CleanupTimeout'] := '30000'; // 30s

    // Registra a definição no gerenciador global
    FDManager.AddConnectionDef('MyPooledPGDef', 'PG', LParams);
  finally
    LParams.Free;
  end;
end;
```

`Pooled=True` é o que transforma a definição em pool: sem ele, cada `TFDConnection` abre uma conexão física nova. `POOL_MaximumItems` limita quantas conexões físicas o pool mantém; acima desse limite, novos requests aguardam uma conexão ser devolvida.

### Fase B: uso no handler de rota

No handler, crie a conexão localmente e aponte para a definição do pool. O FireDAC gerencia a aquisição e a devolução quando a conexão é destruída:

```pascal
procedure GetUsuariosHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LConnection: TFDConnection;
  LQuery: TFDQuery;
begin
  LConnection := TFDConnection.Create(nil);
  LQuery := TFDQuery.Create(nil);
  try
    // Referencia a conexão poolada: obtém uma conexão do pool instantaneamente
    LConnection.ConnectionDefName := 'MyPooledPGDef';
    LConnection.Connected := True;

    LQuery.Connection := LConnection;
    LQuery.SQL.Text := 'SELECT id, nome FROM usuarios';
    LQuery.Open;

    Res.Send(LQuery.ToJSONArray); // o Jhonson cuida do envio do JSON
  finally
    LQuery.Free;
    LConnection.Free; // libera e devolve a conexão ao pool automaticamente
  end;
end;
```

O `Free` da conexão **não fecha a conexão física** — ele a devolve ao pool. É esse o mecanismo que torna o pool barato: abrir uma conexão física custa caro; reutilizá-la, não.

## Pool de conexões com UniDAC (Devart)

No Devart UniDAC, o pool é configurado diretamente nas opções da classe de conexão:

```pascal
procedure GetClientesUniDACHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LConnection: TUniConnection;
  LQuery: TUniQuery;
begin
  LConnection := TUniConnection.Create(nil);
  LQuery := TUniQuery.Create(nil);
  try
    LConnection.ProviderName := 'PostgreSQL';
    LConnection.Server := 'localhost';
    LConnection.Database := 'minha_api_db';
    LConnection.Username := 'postgres';
    LConnection.Password := 'segredo';

    // Configura e habilita o pooling de conexões
    LConnection.Pooling := True;
    LConnection.PoolingOptions.MaxPoolSize := 50;
    LConnection.PoolingOptions.ConnectionLifetime := 60; // segundos

    LConnection.Connect; // obtém uma conexão ativa ou cria uma nova, se abaixo do limite

    LQuery.Connection := LConnection;
    LQuery.SQL.Text := 'SELECT id, razao_social FROM clientes';
    LQuery.Open;

    Res.Send(LQuery.ToJSONArray);
  finally
    LQuery.Free;
    LConnection.Disconnect; // libera a conexão, mantendo-a disponível no pool do UniDAC
    LConnection.Free;
  end;
end;
```

Note a diferença em relação ao FireDAC: no UniDAC o `Disconnect` explícito devolve a conexão ao pool antes do `Free`. Sem ele, a conexão também é liberada no `Free`, mas o `Disconnect` deixa a intenção explícita no código.

## Integração com `Req.Services`

Para arquiteturas baseadas em injeção de dependência, o Horse disponibiliza um contêiner no escopo de cada requisição. A conexão é criada sob demanda (lazy) e liberada automaticamente no fim do request — sem `try/finally` no handler.

### Passo 1: registrar a conexão no escopo do request

Use um middleware (ou o hook `onRequest`) para injetar a conexão no contêiner de serviços:

```pascal
THorse.Use(
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LConnection: TFDConnection;
  begin
    LConnection := TFDConnection.Create(nil);
    LConnection.ConnectionDefName := 'MyPooledPGDef';

    // Injeta a conexão no contêiner de serviços.
    // Ela será destruída automaticamente pelo Horse no final da requisição!
    Req.Services.Add(TFDConnection, LConnection);
    Next;
  end
);
```

### Passo 2: resolver a conexão nos Controllers

Nos Controllers ou nas regras de negócio, resolva a dependência sem criá-la manualmente:

```pascal
procedure GetRelatorioHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LConnection: TFDConnection;
  LQuery: TFDQuery;
begin
  // Obtém a conexão injetada no início da requisição
  LConnection := Req.Services.Resolve(TFDConnection) as TFDConnection;

  LQuery := TFDQuery.Create(nil);
  try
    LQuery.Connection := LConnection;
    LQuery.SQL.Text := 'SELECT * FROM vendas';
    LQuery.Open;
    Res.Send(LQuery.ToJSONArray);
  finally
    LQuery.Free;
    // NÃO libere o LConnection aqui! O Horse gerencia e o liberará no fim da requisição.
  end;
end;
```

Detalhes desse desenho:

- **A chave do contêiner é a classe** (`TFDConnection`). `Resolve` devolve `nil` se nada foi registrado — valide antes de usar se o middleware de registro for condicional.
- **A posse é do contêiner** (`Add` com `AOwns = True`, o padrão). Quem libera a conexão é o Horse, no fim do request. Liberá-la no handler causaria *double free*.
- **A conexão injetada continua sendo uma instância por request.** O pool está por baixo (a definição `MyPooledPGDef`); o `Req.Services` só organiza quem cria e quem destrói. A regra de ouro continua valendo: nada de conexão global.

## Erros comuns

| Erro | Sintoma | Correção |
|---|---|---|
| `TFDConnection` global compartilhado | Access Violation intermitente sob carga | Uma conexão por request, via pool |
| `Pooled` ausente na definição | Cada request abre conexão física nova; lentidão e esgotamento de conexões no banco | `LParams.Values['Pooled'] := 'True'` |
| `Free` da conexão injetada no handler | *Double free* / Access Violation ao fim do request | Não liberar o que `Req.Services` possui |
| Pool pequeno demais (`POOL_MaximumItems`) | Requests aguardando conexão; latência alta sob carga | Dimensionar o pool para a concorrência real |

## Próximos passos

- [Injeção de dependência](dependency-injection.md) — referência de `Req.Services` (`Add`, `AddFactory`, `Resolve`).
- [Padrões de arquitetura](architecture-patterns.md) — onde o Repository e o Service entram na estrutura do projeto.
- [Desligamento gracioso](graceful-shutdown.md) — o que acontece com os requests em andamento quando o servidor para.

--8<-- "includes/abbreviations.md"
