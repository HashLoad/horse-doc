# gRPC

Normative reference for the Horse native gRPC provider (gRPC over HTTP/2 h2c). Horse version: **3.3.16**.

The provider lives in `Horse.Provider.Grpc.pas`; the attributes, in `Horse.Grpc.Attributes.pas`. The HTTP/2 infrastructure (`Horse.Core.Http2.*`), Protobuf (`Horse.Core.Protobuf.*`), and framing (`Horse.Grpc.Codec.pas`) are internal and not part of the public API — see [Internals and advanced topics](internals.md). The core sample is `samples/grpc/` (`ConsoleServer.dpr`, `users.pas`, `users.proto`).

> **Doc vs. code divergence (resolved in favor of the code).** The core's `doc/grpc.md` uses `THorseGrpcProvider.Listen(9090)` and `THorseGrpcProvider.ExportProto('users.proto')`. In the code there is **no `Listen`** on the gRPC provider — the method is `Start(APort: Integer = 9090)` — and **`ExportProto` takes no parameter**: it returns a `string` with the `.proto` contents. This page uses the code's signatures. The `samples/grpc/ConsoleServer.dpr` sample uses `Start` and argument-less `ExportProto`.

---

## Overview

The Horse gRPC provider is **code-first**: the service is declared as a Delphi interface decorated with attributes; Horse generates the corresponding `.proto`, parses the HTTP/2 frames (h2c, cleartext — no TLS), and serializes/deserializes Protobuf via RTTI, with no external library.

- Transport: native HTTP/2 h2c (prior knowledge, no upgrade from HTTP/1.1), on its own TCP socket.
- gRPC framing: 5-byte LPM (*Length-Prefixed Message*) — 1 compression-flag byte + 4 payload-length bytes.
- The gRPC provider is **not** a Horse HTTP provider: it does not go through `THorse.Listen` and does not run middlewares or routes. It is a separate server, in the same application, on another port.
- **Delphi only, in practice**: `Horse.Provider.Grpc.pas` uses Delphi-namespaced units (`System.SysUtils`, `System.Classes`, `System.Generics.Collections`, `System.SyncObjs`) and **does not compile with FPC 3.2.2** (`Can't find unit System.SysUtils`). Validated by compiling with FPC 3.2.2 during this rewrite.

---

## THorseGrpcProvider

```pascal
THorseGrpcProvider = class
  class procedure RegisterService(const AInterface: TGUID; const AServiceImplClass: TClass); overload; static;
  class procedure RegisterService(const AInterface: TGUID; const AServiceInstance: TObject); overload; static;
  class procedure Start(APort: Integer = 9090); static;
  class procedure Stop; static;
  class function ExportProto: string; static;
  class property Active: Boolean read FActive;
  class property Port: Integer read FPort;
  class property Services: TDictionary<string, TGrpcServiceMeta> read FServices;
end;
```

### RegisterService

```pascal
class procedure RegisterService(const AInterface: TGUID; const AServiceImplClass: TClass); overload; static;
class procedure RegisterService(const AInterface: TGUID; const AServiceInstance: TObject); overload; static;
```

Registers a gRPC service, identified by the interface GUID:

- with the implementing **class** (`AServiceImplClass`): the provider instantiates the service per request.
- with an **instance** (`AServiceInstance`): the provider uses that instance for all requests. The instance belongs to whoever created it; the provider does not free it.

Registration must happen **before** `Start`. Registering the same GUID twice replaces the previous registration.

### Start / Stop

```pascal
class procedure Start(APort: Integer = 9090); static;
class procedure Stop; static;
```

- `Start` opens the TCP socket on the given port (default `9090`), starts the accept thread and the connection thread pool, and begins serving HTTP/2 h2c. **There is no `Listen` on this provider.**
- `Stop` closes the listener and the connections. After `Stop`, new services can be registered and `Start` called again.

### ExportProto

```pascal
class function ExportProto: string; static;
```

Returns the contents of the `.proto` file generated from all registered services, as a `string`. **It takes no parameter and writes no file** — the application does the writing:

```pascal
var
  LProto: string;
  LFile: TStringList;
begin
  LProto := THorseGrpcProvider.ExportProto;
  LFile := TStringList.Create;
  try
    LFile.Text := LProto;
    LFile.SaveToFile('users.proto');
  finally
    LFile.Free;
  end;
end;
```

The core sample prints the result with `WriteLn(THorseGrpcProvider.ExportProto)`.

### Active / Port / Services

```pascal
class property Active: Boolean read FActive;
class property Port: Integer read FPort;
class property Services: TDictionary<string, TGrpcServiceMeta> read FServices;
```

- `Active`: `True` while the gRPC server is running.
- `Port`: the effective port of the last `Start` (`0` before the first `Start`).
- `Services`: the internal dictionary of registered services (key: service name; value: `TGrpcServiceMeta`). It is for diagnostics; do not modify it directly — use `RegisterService`.

---

## Attributes (code-first)

Unit `Horse.Grpc.Attributes.pas`.

```pascal
GrpcMessageAttribute = class(TCustomAttribute)
ProtoMemberAttribute = class(TCustomAttribute)
  constructor Create(ATag: Integer);
GrpcServiceAttribute = class(TCustomAttribute)
  constructor Create(const AServiceName: string);
GrpcMethodAttribute = class(TCustomAttribute)
  constructor Create(const AGrpcMethodName: string);
```

Usage:

| Attribute | Where | Effect |
|---|---|---|
| `[GrpcMessage]` | message class | marks the class as a Protobuf message |
| `[ProtoMember(N)]` | published property | maps the property to Protobuf field `N` |
| `[GrpcService('package.Service')]` | service interface | full service name in the `.proto` |
| `[GrpcMethod('RpcName')]` | interface method | RPC name in the `.proto` |

Message rules:

- The message unit needs **`{$M+}`** enabled, and properties must be in the **`published`** section (on Delphi, the code generated by `horse-pb-compiler` uses `public` with `{$M+}`; on FPC, `published`) so RTTI generates the offsets correctly. Without this, access violations may occur.
- Supported property types: `Integer`, `Int64`, `string`, `Boolean`, `Double`, and nested messages (other `[GrpcMessage]` classes).
- The service interface must descend from `IInvokable` and have a GUID.

```pascal
unit users;

{$M+}

interface

uses
  Horse.Grpc.Attributes;

type
  [GrpcMessage]
  TUserRequest = class
  private
    Fid: Integer;
  published
    [ProtoMember(1)]
    property id: Integer read Fid write Fid;
  end;

  [GrpcMessage]
  TUserResponse = class
  private
    Fid: Integer;
    Fname: string;
    Femail: string;
  published
    [ProtoMember(1)]
    property id: Integer read Fid write Fid;
    [ProtoMember(2)]
    property name: string read Fname write Fname;
    [ProtoMember(3)]
    property email: string read Femail write Femail;
  end;

  [GrpcService('users.UserService')]
  IUserService = interface(IInvokable)
    ['{1E4CA3E9-B5E3-4EF1-8B8C-29F869994C47}']
    [GrpcMethod('GetUser')]
    function GetUser(const ARequest: TUserRequest): TUserResponse;
  end;

implementation

end.
```

### Service implementation

The implementing class must disable ARC (reference counting) so the RTTI framework does not release the object prematurely during reflection:

```pascal
type
  TUserServiceImpl = class(TInterfacedObject, IUserService)
  protected
    function _AddRef: Integer; stdcall;
    function _Release: Integer; stdcall;
  public
    function GetUser(const ARequest: TUserRequest): TUserResponse;
  end;

function TUserServiceImpl._AddRef: Integer;
begin
  Result := -1;
end;

function TUserServiceImpl._Release: Integer;
begin
  Result := -1;
end;

function TUserServiceImpl.GetUser(const ARequest: TUserRequest): TUserResponse;
begin
  Result := TUserResponse.Create;
  Result.id := ARequest.id;
  Result.name := 'John Doe';
  Result.email := 'john.doe@example.com';
end;
```

---

## Startup (corrected example)

```pascal
program GrpcServer;

uses
  Horse,
  Horse.Provider.Grpc,
  users;

var
  ServiceImpl: TUserServiceImpl;
begin
  // Registration by instance
  ServiceImpl := TUserServiceImpl.Create;
  THorseGrpcProvider.RegisterService(IUserService, ServiceImpl);

  // .proto export (returns a string; takes no parameter)
  WriteLn(THorseGrpcProvider.ExportProto);

  WriteLn('Starting gRPC server on port 9090...');
  THorseGrpcProvider.Start(9090);

  Readln;
  THorseGrpcProvider.Stop;
end.
```

Registration by class (the provider instantiates per request):

```pascal
THorseGrpcProvider.RegisterService(IUserService, TUserServiceImpl);
THorseGrpcProvider.Start(9090);
```

---

## REST + gRPC coexistence

REST (HTTP/1.1, `THorse`) and gRPC (HTTP/2 h2c, `THorseGrpcProvider`) are independent servers in the same process, **on different ports**. `THorse.Listen` runs on a background thread and gRPC on the main thread (or vice versa):

```pascal
uses
  System.Classes,
  System.SysUtils,
  Horse,
  Horse.Provider.Grpc,
  users;

begin
  // 1. Traditional REST (HTTP/1.1 via Indy) on port 8080, in the background
  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);
  TThread.CreateAnonymousThread(
    procedure
    begin
      THorse.Listen(8080);
    end).Start;

  // 2. gRPC (HTTP/2 h2c) on port 9090, on the main thread
  THorseGrpcProvider.RegisterService(IUserService, TUserServiceImpl.Create);

  WriteLn('HTTP REST Server running on port 8080...');
  WriteLn('gRPC Server running on port 9090...');
  THorseGrpcProvider.Start(9090);
end.
```

There is no sharing of middlewares, routes, or sessions between the two servers: gRPC does not run the Horse middleware chain.

---

## horse-pb-compiler (.proto → .pas)

A tool from the repo (`tools/compiler/horse-pb-compiler.dpr`, CLI; `tools/gui/HorsePbCompilerGui.dpr`, VCL GUI) that generates the annotated Delphi unit from a standard `.proto`.

### CLI

Build the tool (Delphi):

```bash
dcc32.exe tools/compiler/horse-pb-compiler.dpr
```

Usage:

```bash
horse-pb-compiler.exe <input.proto> <output.pas>
```

Example — given this `users.proto`:

```protobuf
syntax = "proto3";
package users;

message UserRequest {
  int32 id = 1;
}

message UserResponse {
  int32 id = 1;
  string name = 2;
  string email = 3;
}

service UserService {
  rpc GetUser (UserRequest) returns (UserResponse);
}
```

`horse-pb-compiler.exe users.proto users.pas` generates the `users.pas` unit with the `[GrpcMessage]` classes, the `[ProtoMember(N)]` properties, and the `[GrpcService('users.UserService')]` interface with `[GrpcMethod('GetUser')]`.

### GUI

`HorsePbCompilerGui.exe` (VCL, Windows) compiles in batch: enter the `.proto` directory, the destination directory for the `.pas` files, check *Incluir subpastas de forma recursiva* to preserve the directory structure, and click *Compilar em Lote*. The log shows the result per file.

Build the GUI (Delphi):

```bash
dcc32.exe -Utools/compiler tools/gui/HorsePbCompilerGui.dpr
```

---

--8<-- "includes/abbreviations.md"
