---
title: Horse JWT
type: iniciante
order: 1
---

# Horse JWT

**[Horse JWT](https://github.com/HashLoad/horse-jwt)** is Horse's **[JWT](https://jwt.io/)** authentication middleware: it validates the token sent in the `Authorization` header and, if the token is valid, makes the payload available to the handler. It does not create tokens — token creation is done by your application, with the JOSE library (Delphi) — and it is not a login system: username/password validation remains your route's responsibility.

- **Version:** 2.0.23
- **Repository:** [HashLoad/horse-jwt](https://github.com/HashLoad/horse-jwt)
- **License:** MIT

## ⭕ Prerequisites

The middleware depends on a JWT library per compiler — Boss resolves the prerequisite when installing:

=== "Delphi"

    - [**delphi-jose-jwt**](https://github.com/paolo-rossi/delphi-jose-jwt) — JOSE is the standard for signing and encrypting content.

=== "Lazarus"

    - [**hashlib4pascal**](https://github.com/andre-djsystem/hashlib4pascal) — an Object Pascal hashing library, MIT licensed.

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-jwt
```

Or, if you prefer to install it manually, add the folders to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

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

## ✔️ Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Quick start — all routes require a token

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

With global registration, **every** request without a valid token is rejected with `401 Unauthorized` and the handler does not run.

## 🤙 Per-route use — only some routes require a token

Use `AddCallback` to apply the middleware only to the next route registered:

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

## ⚙️ Configuration — `THorseJWTConfig`

Configuration is fluent, via `THorseJWTConfig.New`:

| Option | Description | Default |
| ----- | --------- | ------ |
| `SkipRoutes(['public'])` | Routes that do not require a token (the middleware normalizes the path with a leading `/`) | No route skipped |
| `SessionClass(TMyClaims)` | Custom payload class (inherits from `TJWTClaims`); the payload is then read via `Req.Session<TMyClaims>` | Payload as `TJSONObject` |
| `Header('X-Token')` | Header where the token is read | `Authorization` |
| `IsRequiredSubject(True)` | Requires the `sub` claim in the token | `False` |
| `IsRequiredIssuedAt(True)` | Requires the `iat` claim in the token | `False` |
| `IsRequiredNotBefore(True)` | Requires the `nbf` claim in the token | `False` |
| `IsRequiredExpirationTime(True)` | Requires the `exp` claim in the token | `False` |
| `IsRequireAudience(True)` | Requires the `aud` claim in the token | `False` |
| `ExpectedAudience(['api'])` | Accepted values for the `aud` claim | None |

Example with public routes:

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

## Creating a token (Delphi)

Token creation is done with `delphi-jose-jwt`, outside the middleware. The example below uses the SHA256 algorithm — the only one documented in the README:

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
        // Payload data
        LJWT.Claims.Expiration := IncHour(Now, 1);

        // Generating the token
        LToken := TJOSE.SHA256CompactToken('MY-PASSWORD', LJWT);
      finally
        FreeAndNil(LJWT);
      end;

      // Sending the token
      Res.Send(LToken);
    end);

  THorse.Listen(9000);
end.
```

## Custom payload — `TMyClaims`

To read your own token fields (id, name, email...), create a claims class inheriting from `TJWTClaims`. This class is used in all the examples below:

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

### Creating a token with the custom payload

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
      // Inform the claims class
      LJWT := TJWT.Create(TMyClaims);
      try
        LClaims := TMyClaims(LJWT.Claims);

        // Payload data
        LClaims.Expiration := IncHour(Now, 1);
        LClaims.Id := '1';
        LClaims.Name := 'Horse';
        LClaims.Email := 'horse@jwt.com';

        // Generating the token
        LToken := TJOSE.SHA256CompactToken('MY-PASSWORD', LJWT);
      finally
        FreeAndNil(LJWT);
      end;

      // Sending the token
      Res.Send(LToken);
    end);

  THorse.Listen(9000);
end.
```

### Reading the payload — via `Req.Session<TMyClaims>`

Inform the class with `SessionClass` when registering the middleware and read the payload in the route:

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
        // Getting the payload information from the session
        LClaims := Req.Session<TMyClaims>;

        LId := LClaims.Id;
        LName := LClaims.Name;
        LEmail := LClaims.Email;

        Res.Send(Format('I am %s and this is my email %s', [LName, LEmail]));
      end);

  THorse.Listen(9000);
end.
```

### Reading the payload — via `Req.Services.Resolve` (no `Session` conflict)

If your application already uses `Req.Session` for other purposes (database sessions, its own profiles, etc.), read the payload from the dependency-injection container instead of the session:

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
        // Reading the claims from the services container, not from the session
        LClaims := Req.Services.Resolve(TMyClaims) as TMyClaims;

        Res.Send(Format('Hello %s, your email is %s', [LClaims.Name, LClaims.Email]));
      end);

  THorse.Listen(9000);
end.
```

Without `SessionClass`, the payload is registered as a `TJSONObject` and is read the same way:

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

## Order in the chain

JWT is an authentication middleware: register it **after** `Jhonson` (so the body is already parsed when the handler runs) and close to the handler, as in the typical composition — `HandleException → Logger → CORS → Jhonson → JWT`. Routes registered before an `AddCallback` do not go through the middleware; see [Using middlewares](using-middlewares.md).

## ⚠️ Warnings

- Keep the secret (`'MY-PASSWORD'` in the examples) out of the source code — in an environment variable or a secrets vault. Whoever has the secret can sign any token.
- The middleware's README documents only the SHA256 algorithm for token creation; other algorithms are not documented here.
- Repository link: [https://github.com/HashLoad/horse-jwt](https://github.com/HashLoad/horse-jwt).
- If you have any suggestions, send a **Pull Request**.
- `horse-jwt` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/horse-jwt/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
