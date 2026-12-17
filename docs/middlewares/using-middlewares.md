---
title: Usando middlewares
type: iniciante
order: 1
---

# Usando middlewares

Um middleware é um procedimento que recebe a requisição, a resposta e um `Next`, e roda antes — ou ao redor — do handler da rota. É o lugar certo para a lógica transversal da sua API: autenticação, log, CORS, parse do corpo JSON, tratamento de erros.

## O modelo

Um middleware tem esta forma:

```delphi
procedure MyMiddleware(
  Req: THorseRequest;
  Res: THorseResponse;
  Next: {$IF DEFINED(FPC)}TNextProc{$ELSE}TProc{$ENDIF});
```

Ele pode:

1. **Inspecionar ou mudar** a requisição e a resposta.
2. **Chamar `Next()`** para continuar a cadeia — o controle passa ao próximo middleware ou, no fim, ao handler da rota.
3. **Não chamar `Next()`** para interromper a cadeia — útil em falha de autenticação.
4. **Lançar uma exceção** — `EHorseCallbackInterrupted` encerra a cadeia silenciosamente; qualquer outra vira `500`.

Note o tipo do `Next`: no Delphi é `TProc`; no Lazarus/FPC é `TNextProc`. Use o condicional acima para o mesmo código compilar nos dois.

## Um primeiro middleware

Um logger simples, que mede o tempo da requisição:

=== "Delphi"

    ```delphi
    uses
      Horse,
      System.SysUtils,
      System.DateUtils;

    procedure Logger(Req: THorseRequest; Res: THorseResponse; Next: TProc);
    var
      LStart: TDateTime;
    begin
      LStart := Now;
      try
        Next();
      finally
        WriteLn(Format('[%s] %s %s -> %d (%dms)',
          [FormatDateTime('yyyy-mm-dd hh:nn:ss', LStart),
           Req.Method, Req.PathInfo, Res.Status,
           MilliSecondsBetween(Now, LStart)]));
      end;
    end;

    begin
      // Registre no startup, antes das rotas:
      THorse.Use(Logger);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('pong');
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      Horse,
      SysUtils,
      DateUtils;

    procedure Logger(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      LStart: TDateTime;
    begin
      LStart := Now;
      try
        Next();
      finally
        WriteLn(Format('[%s] %s %s -> %d (%dms)',
          [FormatDateTime('yyyy-mm-dd hh:nn:ss', LStart),
           Req.Method, Req.PathInfo, Res.Status,
           MilliSecondsBetween(Now, LStart)]));
      end;
    end;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('pong');
    end;

    begin
      // Registre no startup, antes das rotas:
      THorse.Use(Logger);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

O `try / finally` é a forma canônica de envolver a requisição inteira: o código do `finally` roda quer o handler tenha terminado bem, falhado ou interrompido a cadeia.

## Onde registrar: global, de grupo ou de rota

Você pode registrar middlewares em três escopos:

1. **Global**: `THorse.Use(...)` — vale para todas as rotas.
2. **De grupo**: `.Use(...)` dentro de um grupo (`THorse.Group`) — vale só para as rotas do grupo.
3. **De rota**: um array (`array of THorseCallback`) passado direto no verbo HTTP da rota — vale só para aquela rota.

=== "Delphi"

    ```delphi
    THorse.Use(MyGlobalMiddleware); // Global

    THorse.Group.Prefix('/admin')
      .Use(MyGroupMiddleware) // De grupo
      .Get('/users', [MyRouteMiddleware], ListUsers); // De rota
    ```

=== "Lazarus"

    ```pascal
    THorse.Use(MyGlobalMiddleware); // Global

    THorse.Group.Prefix('/admin')
      .Use(MyGroupMiddleware) // De grupo
      .Route('/users')
      .Get([MyRouteMiddleware], ListUsers); // De rota
    ```

**A ordem de registro importa.** O middleware roda na ordem em que foi registrado, num modelo de cebola:

```delphi
THorse.Use(A); // Global (mais externo)
THorse.Group.Prefix('/admin')
  .Use(B) // De grupo
  .Get('/x', [C], Handler); // De rota (mais interno)
```

Fluxo da requisição:

```text
A (global) -> B (grupo) -> C (rota) -> Handler -> C -> B -> A
```

O lado direito de cada seta é o código que roda **depois** do `Next()` retornar. Ou seja: `A` roda primeiro e tem a última palavra; `C` envolve o handler mais de perto. Registre os middlewares na ordem *mais-externo-primeiro*: se o log precisa ver o status final, registre o `Logger` primeiro; se o tratamento de exceção precisa pegar erros de tudo, registre o `HandleException` primeiro; se o parse do corpo é necessário para o resto, registre o `Jhonson` cedo.

Um bloco típico de startup:

```delphi
THorse
  .Use(HandleException) // 1. mais externo — exceções viram respostas limpas
  .Use(Logger)          // 2. logar toda requisição concluída
  .Use(CORS)            // 3. adicionar headers CORS
  .Use(Jhonson)         // 4. parsear o corpo JSON
  .Use(JWT(SECRET));    // 5. autenticar (próximo do handler)

THorse.Get('/users', ListUsers);
```

## Interrompendo a cadeia

Pule o `Next()` para parar a cadeia sem chamar o handler. O caso mais comum é a autenticação:

```delphi
procedure RequireApiKey(Req: THorseRequest; Res: THorseResponse; Next: TProc);
begin
  if Req.Headers['X-Api-Key'] <> 'expected-key' then
  begin
    Res.Status(THTTPStatus.Unauthorized).Send('API Key inválida ou ausente');
    Exit; // cadeia para aqui; o handler não roda
  end;
  Next(); // válida — continua
end;
```

Ou lance `EHorseCallbackInterrupted` (definida em `Horse.Exception.Interrupted`) para o mesmo efeito — útil quando você já preparou a resposta e só quer encerrar a cadeia:

```delphi
uses
  Horse.Exception.Interrupted;

procedure HandlePreflight(Req: THorseRequest; Res: THorseResponse; Next: TProc);
begin
  if Req.Method = 'OPTIONS' then
  begin
    Res.Status(THTTPStatus.NoContent);
    raise EHorseCallbackInterrupted.Create; // pula o resto da cadeia
  end;
  Next();
end;
```

Nunca capture `EHorseCallbackInterrupted` em um `on E: Exception` genérico — deixe-o subir. O framework o trata como sinal normal de fim de cadeia; um catch genérico transforma todo curto-circuito em um "erro" no log.

## `AddCallback` ou `Use`?

Os dois registram um callback, mas com escopos diferentes:

- **`THorse.Use(...)`** registra um middleware de verdade: global (vale para todas as rotas) ou, dentro de um grupo, para todas as rotas daquele grupo.
- **`THorse.AddCallback(...)`** acumula o callback numa lista pendente que é consumida pela **próxima rota registrada** — e só por ela. É assim que os verbos com array funcionam por baixo dos panos (`THorse.Get('/x', [C], Handler)` equivale a registrar `C` e em seguida a rota).

```delphi
THorse.AddCallback(MyMiddleware);
THorse.Get('/a', HandlerA); // MyMiddleware roda só aqui
THorse.Get('/b', HandlerB); // aqui NÃO roda
```

Para aplicar um middleware a todas as rotas de um grupo, use `.Use(...)` no grupo — nunca `AddCallback`.

## Manipulador global de erros (`OnError`)

O Horse tem um pipeline global para capturar as exceções não tratadas do ciclo da requisição. Registre um manipulador com `THorse.OnError`:

```delphi
procedure MyGlobalErrorHandler(const ARequest: THorseRequest; const AResponse: THorseResponse; const AException: Exception);
begin
  // Logue a exceção em um arquivo ou serviço externo:
  WriteLn('Erro interno detectado: ' + AException.Message);

  // Devolva uma resposta padronizada ao cliente:
  AResponse
    .Send('{"error": "Internal Application Error"}')
    .Status(THTTPStatus.InternalServerError);
end;

begin
  THorse.OnError(MyGlobalErrorHandler);

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      raise Exception.Create('Um erro inesperado aconteceu!');
    end);

  THorse.Listen(9000);
end.
```

Regras do `OnError`:

- Exceções de controle do framework — `EHorseCallbackInterrupted` e `EHorseException` — são processadas pelo fluxo interno e **não** acionam o `OnError`.
- Se o próprio manipulador lançar uma exceção, o framework responde com `500` genérico, sem vazar detalhes.
- Sem `OnError` registrado, uma exceção não tratada vira um `500 Internal Server Error` genérico (`Internal Application Error`) — a mensagem original **não** é enviada ao cliente.

Para erros de negócio com status e corpo em JSON, prefira lançar `EHorseException` direto no handler ou usar o middleware [Handle Exception](handle-exception.md).

## Quando escrever um middleware — e quando não

- **Preocupação transversal, que vale para muitas rotas** → middleware (auth, log, CORS, parse de corpo).
- **Lógica específica de um recurso** → handler ou método do controller.
- **Lógica de poucas rotas dentro de um grupo** → middleware no escopo do grupo (`THorse.Group.Use(...)`).

Se você repete as mesmas linhas no início de cada handler, isso é um middleware. O guia completo de autoria — neutralidade a provedor, thread safety, empacotamento para o Boss e testes — está em [Escrevendo middlewares](writing-middlewares.md).

## ⚠️ Armadilhas comuns

| Sintoma | Causa provável |
| ------- | -------------- |
| Handler roda duas vezes | `Next()` chamado duas vezes no mesmo middleware. |
| Handler nunca roda | Esqueceu o `Next()` e também não enviou resposta — a requisição fica sem resposta até o timeout. |
| Headers do middleware não aparecem | O middleware chamou `Next()` *antes* de definir o header; a resposta já foi enviada. Defina os headers antes do `Next()` ou use o `try/finally`. |
| Ordem diferente da esperada | Middleware registrado tarde, depois de algumas rotas. Registre todos os middlewares antes das rotas. |
| `EHorseCallbackInterrupted` aparece como erro no log | Um `on E: Exception` genérico em algum lugar está capturando a exceção de controle. Capture `EHorseCallbackInterrupted` *antes* do handler genérico — ou, melhor, não a capture. |

## Veja também

- [Escrevendo middlewares](writing-middlewares.md) — o guia de autoria: esqueleto, configuração, thread safety, testes e publicação no Boss.
- [Middlewares](middlewares.md) — o catálogo de middlewares oficiais e da comunidade (`Jhonson`, `CORS`, `JWT`, `Handle Exception`...).
- [Roteamento](../routing.md) — como `THorse.Use` difere de `THorse.Get/Post/...`.

--8<-- "includes/abbreviations.md"
