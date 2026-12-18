---
title: Horse JWT
type: iniciante
order: 1
---

# Horse JWT

O **[Horse JWT](https://github.com/HashLoad/horse-jwt)** é o middleware de autenticação via **[JWT](https://jwt.io/)** do Horse: ele valida o token enviado no header `Authorization` e, se o token for válido, deixa o payload disponível para o handler. Ele não cria tokens — a criação é feita pela sua aplicação, com a biblioteca JOSE (Delphi) — e não é um sistema de login: a validação de usuário e senha continua sendo responsabilidade da sua rota.

- **Versão:** 2.0.23
- **Repositório:** [HashLoad/horse-jwt](https://github.com/HashLoad/horse-jwt)
- **Licença:** MIT

## ⭕ Pré-requisitos

O middleware depende de uma biblioteca JWT por compilador — o Boss resolve o pré-requisito ao instalar:

=== "Delphi"

    - [**delphi-jose-jwt**](https://github.com/paolo-rossi/delphi-jose-jwt) — JOSE é o padrão para assinatura e criptografia de conteúdo.

=== "Lazarus"

    - [**hashlib4pascal**](https://github.com/andre-djsystem/hashlib4pascal) — biblioteca de hashing Object Pascal, licença MIT.

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-jwt
```

Ou, se você preferir instalar manualmente, basta adicionar as pastas em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

=== "Delphi"

    ```
    ../horse-jwt/src
    ../delphi-jose-jwt/Source/Common
    ../delphi-jose-jwt/Source/JOSE
    ```

=== "Lazarus"

    ```
    ../horse-jwt/src
    ../HashLib/src/Base
    ../HashLib/src/Checksum
    ../HashLib/src/Crypto
    ../HashLib/src/Hash128
    ../HashLib/src/Hash32
    ../HashLib/src/Hash64
    ../HashLib/src/Include
    ../HashLib/src/Interfaces
    ../HashLib/src/KDF
    ../HashLib/src/NullDigest
    ../HashLib/src/Nullable
    ../HashLib/src/Packages
    ../HashLib/src/Utils
    ```

## ✔️ Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Início rápido — todas as rotas exigem token

=== "Delphi"

    ```delphi
    uses Horse, Horse.JWT;

    begin
      THorse.Use(HorseJWT('MY-PASSWORD'));

      THorse.Post('/ping',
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
      {$IFDEF UNIX}{$IFDEF UseCThreads}
      cthreads,
      {$ENDIF}{$ENDIF}
      Horse, Horse.JWT, SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      THorse.Use(HorseJWT('my-private-key'));

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

Com o registro global, **toda** requisição sem token válido é recusada com `401 Unauthorized` e o handler não roda.

## 🤙 Uso por rota — só algumas rotas exigem token

Use `AddCallback` para aplicar o middleware só à próxima rota registrada:

=== "Delphi"

    ```delphi
    uses Horse, Horse.JWT;

    begin
      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('pong');
        end);

      THorse
        .AddCallback(HorseJWT('MY-PASSWORD'))
        .Get('/private',
          procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
          begin
            Res.Send('route private');
          end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      {$IFDEF UNIX}{$IFDEF UseCThreads}
      cthreads,
      {$ENDIF}{$ENDIF}
      Horse, Horse.JWT, SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    procedure GetPrivate(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('route private');
    end;

    begin
      THorse.Get('/ping', GetPing);

      THorse
        .AddCallback(HorseJWT('my-private-key'))
        .Get('/private', GetPrivate);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuração — `THorseJWTConfig`

A configuração é fluente, via `THorseJWTConfig.New`:

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `SkipRoutes(['public'])` | Rotas que não exigem token (o middleware normaliza o caminho com `/` inicial) | Nenhuma rota pulada |
| `SessionClass(TMyClaims)` | Classe de payload personalizada (herda de `TJWTClaims`); o payload passa a ser lido via `Req.Session<TMyClaims>` | Payload como `TJSONObject` |
| `Header('X-Token')` | Header onde o token é lido | `Authorization` |
| `IsRequiredSubject(True)` | Exige a claim `sub` no token | `False` |
| `IsRequiredIssuedAt(True)` | Exige a claim `iat` no token | `False` |
| `IsRequiredNotBefore(True)` | Exige a claim `nbf` no token | `False` |
| `IsRequiredExpirationTime(True)` | Exige a claim `exp` no token | `False` |
| `IsRequireAudience(True)` | Exige a claim `aud` no token | `False` |
| `ExpectedAudience(['api'])` | Valores aceitos para a claim `aud` | Nenhum |

Exemplo com rotas públicas:

```delphi
THorse.Use(HorseJWT('MY-PASSWORD', THorseJWTConfig.New.SkipRoutes(['public'])));

THorse.Get('/public',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Send('public route');
  end);

THorse.Get('/private',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Send('private route');
  end);
```

## Criando um token (Delphi)

A criação do token é feita com o `delphi-jose-jwt`, fora do middleware. O exemplo abaixo usa o algoritmo SHA256 — o único documentado no README:

```delphi
uses
  Horse, Horse.JWT,
  JOSE.Core.JWT, JOSE.Core.Builder,
  System.DateUtils, System.SysUtils;

begin
  THorse.Post('/create-token',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LJWT: TJWT;
      LToken: string;
    begin
      LJWT := TJWT.Create();
      try
        // Dados do payload
        LJWT.Claims.Expiration := IncHour(Now, 1);

        // Gerando o token
        LToken := TJOSE.SHA256CompactToken('MY-PASSWORD', LJWT);
      finally
        FreeAndNil(LJWT);
      end;

      // Enviando o token
      Res.Send(LToken);
    end);

  THorse.Listen(9000);
end.
```

## Payload personalizado — `TMyClaims`

Para ler campos próprios do token (id, nome, e-mail...), crie uma classe de claims herdando de `TJWTClaims`. Esta classe é usada em todos os exemplos abaixo:

```delphi
unit MyClaims;

interface

uses
  JOSE.Core.JWT, JOSE.Types.JSON;

type
  TMyClaims = class(TJWTClaims)
  strict private
    function GetId: string;
    procedure SetId(const Value: string);
    function GetName: string;
    procedure SetName(const Value: string);
    function GetEmail: string;
    procedure SetEmail(const Value: string);
  public
    property Id: string read GetId write SetId;
    property name: string read GetName write SetName;
    property Email: string read GetEmail write SetEmail;
  end;

implementation

{ TMyClaims }

function TMyClaims.GetId: string;
begin
  Result := TJSONUtils.GetJSONValue('id', FJSON).AsString;
end;

procedure TMyClaims.SetId(const Value: string);
begin
  TJSONUtils.SetJSONValueFrom<string>('id', Value, FJSON);
end;

function TMyClaims.GetName: string;
begin
  Result := TJSONUtils.GetJSONValue('name', FJSON).AsString;
end;

procedure TMyClaims.SetName(const Value: string);
begin
  TJSONUtils.SetJSONValueFrom<string>('name', Value, FJSON);
end;

function TMyClaims.GetEmail: string;
begin
  Result := TJSONUtils.GetJSONValue('email', FJSON).AsString;
end;

procedure TMyClaims.SetEmail(const Value: string);
begin
  TJSONUtils.SetJSONValueFrom<string>('email', Value, FJSON);
end;

end.
```

### Criando um token com o payload personalizado

```delphi
uses
  Horse, Horse.JWT,
  MyClaims in 'MyClaims.pas',
  JOSE.Core.JWT, JOSE.Core.Builder,
  System.DateUtils, System.SysUtils;

begin
  THorse.Post('/create-token',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LJWT: TJWT;
      LClaims: TMyClaims;
      LToken: string;
    begin
      // Informar a classe de claims
      LJWT := TJWT.Create(TMyClaims);
      try
        LClaims := TMyClaims(LJWT.Claims);

        // Dados do payload
        LClaims.Expiration := IncHour(Now, 1);
        LClaims.Id := '1';
        LClaims.Name := 'Horse';
        LClaims.Email := 'horse@jwt.com';

        // Gerando o token
        LToken := TJOSE.SHA256CompactToken('MY-PASSWORD', LJWT);
      finally
        FreeAndNil(LJWT);
      end;

      // Enviando o token
      Res.Send(LToken);
    end);

  THorse.Listen(9000);
end.
```

### Lendo o payload — via `Req.Session<TMyClaims>`

Informe a classe com `SessionClass` ao registrar o middleware e leia o payload na rota:

```delphi
uses
  Horse, Horse.JWT,
  MyClaims in 'MyClaims.pas',
  System.SysUtils;

begin
  THorse
    .AddCallback(HorseJWT('MY-PASSWORD', THorseJWTConfig.New.SessionClass(TMyClaims)))
    .Get('/ping',
      procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
      var
        LClaims: TMyClaims;
        LId, LName, LEmail: string;
      begin
        // Pegando as informações do payload pela sessão
        LClaims := Req.Session<TMyClaims>;

        LId := LClaims.Id;
        LName := LClaims.Name;
        LEmail := LClaims.Email;

        Res.Send(Format('Eu sou %s e este é meu email %s', [LName, LEmail]));
      end);

  THorse.Listen(9000);
end.
```

### Lendo o payload — via `Req.Services.Resolve` (sem conflito de `Session`)

Se a sua aplicação já usa `Req.Session` para outros fins (sessão de banco de dados, perfil próprio etc.), leia o payload no contêiner de injeção de dependência em vez de na sessão:

```delphi
uses
  Horse, Horse.JWT,
  MyClaims in 'MyClaims.pas',
  System.SysUtils;

begin
  THorse
    .AddCallback(HorseJWT('MY-PASSWORD', THorseJWTConfig.New.SessionClass(TMyClaims)))
    .Get('/ping',
      procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
      var
        LClaims: TMyClaims;
      begin
        // Lendo as claims do contêiner de serviços, e não da sessão
        LClaims := Req.Services.Resolve(TMyClaims) as TMyClaims;

        Res.Send(Format('Olá %s, seu email é %s', [LClaims.Name, LClaims.Email]));
      end);

  THorse.Listen(9000);
end.
```

Sem `SessionClass`, o payload é registrado como um `TJSONObject` e se lê da mesma forma:

```delphi
uses
  Horse, Horse.JWT,
  System.JSON,
  System.SysUtils;

begin
  THorse.Use(HorseJWT('MY-PASSWORD'));

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LClaims: TJSONObject;
    begin
      LClaims := Req.Services.Resolve(TJSONObject) as TJSONObject;

      Res.Send('Subject: ' + LClaims.GetValue('sub').Value);
    end);

  THorse.Listen(9000);
end.
```

## Ordem na cadeia

O JWT é um middleware de autenticação: registre-o **depois** do `Jhonson` (para que o corpo já esteja parseado quando o handler rodar) e próximo do handler, como na composição típica — `HandleException → Logger → CORS → Jhonson → JWT`. Rotas registradas antes de um `AddCallback` não passam pelo middleware; veja [Usando middlewares](using-middlewares.md).

## ⚠️ Avisos

- Guarde o segredo (`'MY-PASSWORD'` nos exemplos) fora do código-fonte — em variável de ambiente ou cofre de segredos. Quem tem o segredo pode assinar qualquer token.
- O README do middleware documenta apenas o algoritmo SHA256 para a criação do token; outros algoritmos não são documentados aqui.
- Link para o repositório: [https://github.com/HashLoad/horse-jwt](https://github.com/HashLoad/horse-jwt).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `horse-jwt` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-jwt/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
