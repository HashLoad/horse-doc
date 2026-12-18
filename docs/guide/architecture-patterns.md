# Padrões de arquitetura

Este guia mostra como estruturar aplicações Horse de grande escala: dividir o código em camadas, organizar as rotas em Controllers e desacoplar as regras de negócio com injeção de dependência por request.

> **Versão:** Horse 3.3.16.

## Estrutura de projeto sugerida

Quando todas as rotas e regras vivem no `.dpr`, o arquivo principal vira um emaranhado ilegível. Divida a aplicação em camadas lógicas:

```
MeuProjetoHorse/
├── bin/                       # Executáveis compilados
├── src/                       # Código-fonte
│   ├── Controllers/           # Recebem o HTTP Request e retornam o HTTP Response
│   ├── Services/              # Regras de negócio e lógica do sistema
│   ├── Repositories/          # Persistência (queries SQL, FireDAC etc.)
│   ├── Models/                # Entidades e mapeamento de dados (classes ou registros)
│   └── Providers/             # Infraestrutura (banco, loggers etc.)
├── tests/                     # Testes unitários e de integração
└── MeuProjeto.dpr             # Bootstrap e inicialização do servidor
```

Cada camada tem uma única responsabilidade: o Controller só traduz HTTP para chamadas de serviço; o Service só conhece regras de negócio; o Repository só conhece o banco. Nenhuma camada conhece detalhes de HTTP além do Controller.

## O padrão Controller

Evite o uso massivo de métodos anônimos (`procedure begin end`) nas declarações de rota. Prefira classes de Controller dedicadas por domínio, expondo métodos normais e registrando as rotas de forma limpa.

### Exemplo: `src/Controllers/Controller.Usuarios.pas`

```pascal
unit Controller.Usuarios;

interface

uses
  Horse;

type
  TUsuarioController = class
  private
    class procedure GetUsuarios(Req: THorseRequest; Res: THorseResponse; Next: TProc);
    class procedure GetUsuarioPorId(Req: THorseRequest; Res: THorseResponse; Next: TProc);
  public
    class procedure Registry;
  end;

implementation

uses
  System.SysUtils, System.JSON;

{ TUsuarioController }

class procedure TUsuarioController.Registry;
begin
  // Registra as rotas associadas a este domínio
  THorse.Get('/usuarios', GetUsuarios);
  THorse.Get('/usuarios/:id', GetUsuarioPorId);
end;

class procedure TUsuarioController.GetUsuarios(Req: THorseRequest; Res: THorseResponse; Next: TProc);
begin
  // Lógica para obter múltiplos usuários (repassando para a camada de Service)
  Res.Send('{"usuarios": []}').ContentType('application/json');
end;

class procedure TUsuarioController.GetUsuarioPorId(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LId: string;
begin
  LId := Req.Params.Items['id'];
  Res.Send(Format('{"id": %s, "nome": "Usuario de Exemplo"}', [LId])).ContentType('application/json');
end;

end.
```

### O `.dpr` principal

No arquivo principal, basta carregar as configurações globais e invocar o registro de cada Controller:

```pascal
program MeuProjeto;

{$APPTYPE CONSOLE}

uses
  Horse,
  Controller.Usuarios in 'src/Controllers/Controller.Usuarios.pas';

begin
  // 1. Middlewares globais
  THorse.Use(CORS);

  // 2. Registro das rotas/Controllers
  TUsuarioController.Registry;

  // 3. Inicialização
  THorse.Listen(9000);
end;
```

O método `Registry` é uma convenção — um método de classe que registra as rotas do domínio. Ele mantém o `.dpr` com poucas linhas mesmo quando a API tem dezenas de domínios: cada Controller novo é um `uses` e uma chamada a `Registry`.

## Injeção de dependência com escopo de requisição

O Horse oferece um contêiner de DI no escopo de cada requisição (`Req.Services`). Ele desacopla o Controller da implementação concreta dos Services e Repositories. A referência completa está em [Injeção de dependência](dependency-injection.md); aqui vai o desenho aplicado ao padrão Controller.

### Passo A: definir o contrato e a implementação

```pascal
type
  IEmailService = interface
    ['{E8F3C538-4A00-47F1-BEA3-0FE345B50A0E}']
    procedure Enviar(const ADestinatario, AAssunto, ACorpo: string);
  end;

  TEmailService = class(TInterfacedObject, IEmailService)
  public
    procedure Enviar(const ADestinatario, AAssunto, ACorpo: string);
  end;
```

### Passo B: registrar via middleware

Registre a dependência no pipeline, de forma direta ou com fábrica sob demanda (*lazy loading*):

```pascal
begin
  THorse.Use(
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      // Lazy loading: a instância só é criada no momento do Resolve
      Req.Services.AddFactory(TEmailService,
        function: TObject
        begin
          Result := TEmailService.Create;
        end
      );
      Next;
    end
  );
end;
```

### Passo C: resolver no Controller

O Controller não precisa saber qual classe implementa o serviço — ele resolve a dependência a partir da requisição e trabalha com a interface:

```pascal
class procedure TUsuarioController.GetUsuarios(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LEmailService: IEmailService;
begin
  LEmailService := Req.Services.Resolve(TEmailService) as IEmailService;

  LEmailService.Enviar('cliente@email.com', 'Sua Conta', 'Olá!');

  Res.Send('{"status": "E-mail enviado"}');
end;
```

> **A chave do contêiner é a classe concreta.** `Req.Services.Add`, `AddFactory` e `Resolve` recebem um `TClass` — a chave interna é o `ClassName`. Por isso o registro e a resolução usam `TEmailService` (a classe), e o cast para `IEmailService` acontece no ponto de uso. A documentação original do core mostra o exemplo registrando a interface diretamente; essa forma não corresponde à assinatura atual da API (`Horse.Core.Context.pas`) e não deve ser usada.
>
> **Autogestão de memória.** O contêiner assume a posse dos objetos registrados com `Add` ou criados via `AddFactory`. Eles são destruídos automaticamente, de forma segura, assim que a resposta é enviada — não libere a instância no handler.

## Regras que valem para qualquer tamanho de projeto

1. **Controller não acessa o banco.** Se um handler tem SQL, essa lógica pertence a um Repository chamado por um Service.
2. **Service não conhece HTTP.** Um Service recebe parâmetros e devolve dados — nunca `THorseRequest` ou `THorseResponse`. Assim ele pode ser testado sem subir o servidor.
3. **Uma rota, um handler nomeado.** Métodos anônimos inline são aceitáveis para `/ping` e protótipos; em código de produção, prefira métodos de Controller com nome que diga o que fazem.
4. **Conexão de banco nunca é global.** Cada request obtém a sua própria conexão (ou uma do pool) — veja [Pool de conexões de banco de dados](database-pooling.md).
5. **Middleware registra dependências; Controller resolve.** O middleware de registro roda antes dos handlers e garante que `Req.Services` já esteja populado quando o Controller precisar.

## Próximos passos

- [Injeção de dependência](dependency-injection.md) — referência de `Req.Services` (`Add`, `AddFactory`, `Resolve`).
- [Pool de conexões de banco de dados](database-pooling.md) — como o Repository obtém conexões com segurança.
- [Requisição e resposta](request-response.md) — o que o Controller pode ler de `Req` e devolver com `Res`.

--8<-- "includes/abbreviations.md"
