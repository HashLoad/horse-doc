# gRPC

Referência normativa do provider gRPC nativo do Horse (gRPC sobre HTTP/2 h2c). Versão do Horse: **3.3.16**.

O provider vive em `Horse.Provider.Grpc.pas`; os atributos, em `Horse.Grpc.Attributes.pas`. A infra de HTTP/2 (`Horse.Core.Http2.*`), Protobuf (`Horse.Core.Protobuf.*`) e framing (`Horse.Grpc.Codec.pas`) é interna e não faz parte da API pública — veja [Internos e avançados](internals.md). O sample do core é `samples/grpc/` (`ConsoleServer.dpr`, `users.pas`, `users.proto`).

> **Divergência doc × código (resolvida a favor do código).** A `doc/grpc.md` do core usa `THorseGrpcProvider.Listen(9090)` e `THorseGrpcProvider.ExportProto('users.proto')`. No código **não existe `Listen`** no provider gRPC — o método é `Start(APort: Integer = 9090)` — e **`ExportProto` não recebe parâmetro**: retorna `string` com o conteúdo do `.proto`. Esta página usa as assinaturas do código. O sample `samples/grpc/ConsoleServer.dpr` usa `Start` e `ExportProto` sem argumento.

---

## Visão geral

O provider gRPC do Horse é **code-first**: o serviço é declarado como uma interface Delphi decorada com atributos; o Horse gera o `.proto` correspondente, faz o parse dos frames HTTP/2 (h2c, cleartext — sem TLS) e serializa/deserializa Protobuf por RTTI, sem nenhuma biblioteca externa.

- Transporte: HTTP/2 h2c nativo (prior knowledge, sem upgrade a partir de HTTP/1.1), socket TCP próprio.
- Framing gRPC: LPM (*Length-Prefixed Message*) de 5 bytes — 1 byte de flag de compressão + 4 bytes de tamanho do payload.
- O provider gRPC **não** é um provider HTTP do Horse: ele não passa por `THorse.Listen` e não executa middlewares nem rotas. É um servidor à parte, na mesma aplicação, em outra porta.
- **Delphi apenas, na prática**: `Horse.Provider.Grpc.pas` usa units com namespace Delphi (`System.SysUtils`, `System.Classes`, `System.Generics.Collections`, `System.SyncObjs`) e **não compila com FPC 3.2.2** (`Can't find unit System.SysUtils`). Validado por compilação com FPC 3.2.2 nesta reescrita.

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

Registra um serviço gRPC, identificado pelo GUID da interface:

- com a **classe** implementadora (`AServiceImplClass`): o provider instancia o serviço por request.
- com uma **instância** (`AServiceInstance`): o provider usa essa instância para todos os requests. A instância pertence a quem a criou; o provider não a libera.

O registro deve acontecer **antes** de `Start`. Registrar o mesmo GUID duas vezes substitui o registro anterior.

### Start / Stop

```pascal
class procedure Start(APort: Integer = 9090); static;
class procedure Stop; static;
```

- `Start` abre o socket TCP na porta informada (default `9090`), inicia a thread de accept e o pool de threads de conexão, e passa a servir HTTP/2 h2c. **Não existe `Listen` neste provider.**
- `Stop` fecha o listener e as conexões. Após `Stop`, é possível registrar novos serviços e chamar `Start` novamente.

### ExportProto

```pascal
class function ExportProto: string; static;
```

Retorna o conteúdo do arquivo `.proto` gerado a partir de todos os serviços registrados, como `string`. **Não recebe parâmetro e não escreve arquivo** — quem grava é a aplicação:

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

O sample do core imprime o resultado com `WriteLn(THorseGrpcProvider.ExportProto)`.

### Active / Port / Services

```pascal
class property Active: Boolean read FActive;
class property Port: Integer read FPort;
class property Services: TDictionary<string, TGrpcServiceMeta> read FServices;
```

- `Active`: `True` enquanto o servidor gRPC estiver rodando.
- `Port`: a porta efetiva do último `Start` (`0` antes do primeiro `Start`).
- `Services`: o dicionário interno de serviços registrados (chave: nome do serviço; valor: `TGrpcServiceMeta`). É leitura para diagnóstico; não o altere diretamente — use `RegisterService`.

---

## Atributos (code-first)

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

Uso:

| Atributo | Onde | Efeito |
|---|---|---|
| `[GrpcMessage]` | classe da mensagem | marca a classe como mensagem Protobuf |
| `[ProtoMember(N)]` | propriedade publicada | mapeia a propriedade para o campo `N` do Protobuf |
| `[GrpcService('pacote.Servico')]` | interface do serviço | nome completo do serviço no `.proto` |
| `[GrpcMethod('NomeRpc')]` | método da interface | nome do RPC no `.proto` |

Regras da mensagem:

- A unit da mensagem precisa de **`{$M+}`** habilitado, e as propriedades precisam estar na seção **`published`** (no Delphi, o código gerado pelo `horse-pb-compiler` usa `public` com `{$M+}`; no FPC, `published`) para que o RTTI gere os offsets corretamente. Sem isso, há risco de *access violation*.
- Tipos suportados nas propriedades: `Integer`, `Int64`, `string`, `Boolean`, `Double` e mensagens aninhadas (outras classes `[GrpcMessage]`).
- A interface do serviço deve descender de `IInvokable` e ter um GUID.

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

### Implementação do serviço

A classe implementadora deve desabilitar o ARC (contagem de referências) para que o framework de RTTI não libere o objeto prematuramente durante a reflexão:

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

## Inicialização (exemplo corrigido)

```pascal
program GrpcServer;

uses
  Horse,
  Horse.Provider.Grpc,
  users;

var
  ServiceImpl: TUserServiceImpl;
begin
  // Registro por instância
  ServiceImpl := TUserServiceImpl.Create;
  THorseGrpcProvider.RegisterService(IUserService, ServiceImpl);

  // Exportação do .proto (retorna string; não recebe parâmetro)
  WriteLn(THorseGrpcProvider.ExportProto);

  WriteLn('Starting gRPC server on port 9090...');
  THorseGrpcProvider.Start(9090);

  Readln;
  THorseGrpcProvider.Stop;
end.
```

Registro por classe (o provider instancia por request):

```pascal
THorseGrpcProvider.RegisterService(IUserService, TUserServiceImpl);
THorseGrpcProvider.Start(9090);
```

---

## Coexistência REST + gRPC

REST (HTTP/1.1, `THorse`) e gRPC (HTTP/2 h2c, `THorseGrpcProvider`) são servidores independentes no mesmo processo, **em portas diferentes**. O `THorse.Listen` roda em uma thread em background e o gRPC na thread principal (ou vice-versa):

```pascal
uses
  System.Classes,
  System.SysUtils,
  Horse,
  Horse.Provider.Grpc,
  users;

begin
  // 1. REST tradicional (HTTP/1.1 via Indy) na porta 8080, em background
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

  // 2. gRPC (HTTP/2 h2c) na porta 9090, na thread principal
  THorseGrpcProvider.RegisterService(IUserService, TUserServiceImpl.Create);

  WriteLn('HTTP REST Server running on port 8080...');
  WriteLn('gRPC Server running on port 9090...');
  THorseGrpcProvider.Start(9090);
end.
```

Não há compartilhamento de middlewares, rotas ou sessões entre os dois servidores: o gRPC não executa a cadeia de middlewares do Horse.

---

## horse-pb-compiler (.proto → .pas)

Ferramenta do repo (`tools/compiler/horse-pb-compiler.dpr`, CLI; `tools/gui/HorsePbCompilerGui.dpr`, GUI VCL) que gera a unit Delphi anotada a partir de um `.proto` padrão.

### CLI

Compilar a ferramenta (Delphi):

```bash
dcc32.exe tools/compiler/horse-pb-compiler.dpr
```

Uso:

```bash
horse-pb-compiler.exe <input.proto> <output.pas>
```

Exemplo — dado este `users.proto`:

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

`horse-pb-compiler.exe users.proto users.pas` gera a unit `users.pas` com as classes `[GrpcMessage]`, as propriedades `[ProtoMember(N)]` e a interface `[GrpcService('users.UserService')]` com `[GrpcMethod('GetUser')]`.

### GUI

`HorsePbCompilerGui.exe` (VCL, Windows) compila em lote: informe o diretório dos `.proto`, o diretório de destino dos `.pas`, marque *Incluir subpastas de forma recursiva* se quiser preservar a estrutura de diretórios, e clique em *Compilar em Lote*. O log mostra o resultado por arquivo.

Compilar a GUI (Delphi):

```bash
dcc32.exe -Utools/compiler tools/gui/HorsePbCompilerGui.dpr
```

---

--8<-- "includes/abbreviations.md"
