# Internos e avançados

Página de fronteira: o que existe abaixo da API pública do Horse, o que pode ser usado com cuidado e o que **não** é API pública. Versão do Horse: **3.3.16**.

> **Esta página é avançada.** O uso normal do Horse — rotas, middlewares, `Req`/`Res`, providers — não exige nada do que está aqui. Os tipos abaixo são infraestrutura interna que vaza para a superfície pública em alguns pontos; eles podem mudar entre versões sem aviso de migração. Prefira sempre a API documentada nas demais páginas da [Referência da API](thorse.md).

---

## THorseMemoryBufferPool

Pool thread-safe de buffers reutilizáveis, em `Horse.Core.MemoryBufferPool.pas`. O uso é **transparente**: o Horse usa o pool internamente para respostas, uploads e streams — o desenvolvedor não precisa fazer nada para se beneficiar dele.

```pascal
THorseMemoryBufferPool = class
  constructor Create(const ABufferSize: Integer = 65536; const AMaxPoolSize: Integer = 1024;
    const AMaxBufferSizeToPool: Integer = 2097152);
  function AcquireBuffer: TBytes;
  procedure ReleaseBuffer(var ABuffer: TBytes);
  function AcquireStream: THorsePooledStream;
  class property DefaultPool: THorseMemoryBufferPool;
  class procedure UnInitialize; static;
end;

THorsePooledStream = class(TStream)
  function Read(var Buffer; Count: Longint): Longint; override;
  function Write(const Buffer; Count: Longint): Longint; override;
  function Seek(const Offset: Int64; Origin: TSeekOrigin): Int64; override;
  function ToBytes: TBytes;
  function AsString: string;
  property InternalBuffer: TBytes read FBuffer;
end;
```

Defaults do construtor: buffer de **64 KB**, no máximo **1024** buffers no pool, teto de **2 MB** por buffer. Regras:

- `AcquireBuffer` devolve um buffer do pool (ou um novo de 64 KB quando o pool está vazio); `ReleaseBuffer` o devolve (e zera a variável).
- `AcquireStream` devolve um `THorsePooledStream` sobre um buffer do pool. O `Destroy` do stream devolve o buffer ao pool automaticamente.
- Um buffer que cresce **acima de 2 MB é descartado** ao ser liberado (o pool volta a ter um buffer novo de 64 KB no lugar).
- `DefaultPool` é a instância compartilhada usada pelo framework. `UnInitialize` libera o pool no fim do processo.

Uso avançado (não necessário no uso normal):

```pascal
var
  LStream: THorsePooledStream;
begin
  LStream := THorseMemoryBufferPool.DefaultPool.AcquireStream;
  try
    // ... escrever o relatório no stream ...
    Res.SendFile(LStream, 'report.txt');
  finally
    LStream.Free; // devolve o buffer ao pool
  end;
end;
```

O guia narrativo, com o comportamento do pool e quando ele importa, está em [Pool de buffers de memória](../guide/memory-buffer-pool.md).

---

## Arena e slices (zero-allocation)

A arena é o alocador interno que o roteador e o request usam para evitar alocações no caminho quente. Ela aparece na API pública em dois pontos:

```pascal
// Horse.Commons.pas
THorseArenaAllocator = class
  constructor Create(ASize: Integer);
  destructor Destroy; override;
  function Allocate(ALen: Integer): THorseBufferSlice;
  procedure RegisterObject(AObject: TObject);
  procedure Reset;
end;

THorseBufferSlice = record
  class function Create(const ABuffer: TBytes; const AStart, ALen: Integer): THorseBufferSlice; static;
  class function Empty: THorseBufferSlice; static;
  function ToString: string;
  function Compare(const AText: string; ACaseInsensitive: Boolean = True): Boolean; overload;
  function Compare(const AOther: THorseBufferSlice; ACaseInsensitive: Boolean = True): Boolean; overload;
  function CompareBytes(const ABytes: TBytes; const AStart, ALen: Integer; ACaseInsensitive: Boolean = True): Boolean;
  function SubSlice(const AStartOffset, ALen: Integer): THorseBufferSlice;
  function IndexOf(const AByte: Byte; const AOffset: Integer = 0): Integer;
  property Buffer: TBytes read FBuffer;
  property Start: Integer read FStart;
  property Len: Integer read FLen;
  function IsEmpty: Boolean;   // método no FPC; property no Delphi
end;

// Horse.Request.pas
property Arena: THorseArenaAllocator read GetArena write FArena;
function GetPathSegments: TArray<THorseBufferSlice>;
```

- `Req.Arena`: a arena do request, criada sob demanda com **64 KB** (`THorseArenaAllocator.Create(65536)`). `Allocate` reserva um `THorseBufferSlice` dentro dela (o buffer cresce dobrando quando acaba o espaço); `Reset` libera tudo de uma vez; `RegisterObject` registra objetos para serem liberados no `Destroy` da arena.
- `THorseBufferSlice`: uma visão (offset + tamanho) sobre um `TBytes`, sem cópia. `Len` é o tamanho — não existe propriedade `Length`. `GetPathSegments` retorna os segmentos do path como slices, sem alocar strings.
- **Uso normal não exige a arena.** Ela existe para middlewares e providers que precisam parsear sem alocar; handlers devem usar `Req.PathInfo`, `Req.Params` e `Req.Query`.

Não há página própria de zero-allocation/arena nesta documentação: o assunto é infra interna, e o resumo desta seção é a cobertura prevista.

---

## THorseModule / THorseCore.ToModule

Captura do estado do núcleo para uso hospedado (WebBroker), em `Horse.Core.pas`:

```pascal
THorseModule = record
  constructor Create(const ASelfInstance, ADefaultHorseCoreInstance: PHorseCore; const AHorseRouter: PHorseRouter);
  function ToHorse: THorseCore;
  function GetDefaultHorseCoreInstance: PHorseCore;
end;

class function THorseCore.ToModule: THorseModule;
class function THorseCore.MakeHorseModule: THorseModule;
```

`ToModule` empacota a instância atual do core (roteador e instância default) em um `THorseModule`, para cenários em que o Horse roda hospedado dentro de outro host WebBroker — o módulo pode ser recriado depois via `ToHorse`. **Não há documentação de uso no core** e nenhum sample usa `ToModule` diretamente; é um ponto de integração para hospedagem avançada, não uma API de aplicação. Não construa sua aplicação sobre ele sem validar o cenário com os mantenedores.

---

## O que NÃO é API pública

As units abaixo são **infraestrutura interna** do core. Elas existem no repositório, mas não são documentadas como API, não têm garantia de estabilidade e não devem ser usadas por aplicações:

| Unit | Papel interno |
|---|---|
| `Horse.Provider.Pool.pas` | pool de contexts/providers |
| `Horse.Provider.RawAdapters.pas` / `Horse.Provider.RawInterfaces.pas` | adaptadores entre o request cru do provider e `THorseRequest`/`THorseResponse` |
| `Horse.Core.Channel.pas` | canais internos (usados pelo gRPC/HTTP-2) |
| `Horse.Core.Regex.pas` | regex interna do roteador |
| `Horse.Core.Factory.pas` | factories internas do core |
| `Horse.EnvironmentVariables.pas` | leitura de variáveis de ambiente pelo core |
| `Horse.Rtti.pas` / `Horse.Rtti.Helper.pas` | RTTI interno (serialização Protobuf, DI) |
| `Horse.Core.Http2.*` | framing HPACK/streams de HTTP/2, usado pelo provider gRPC |
| `Horse.Core.BufferPool.pas` | pool de buffers do HTTP/2/gRPC (distinto de `Horse.Core.MemoryBufferPool`) |
| `Horse.Core.ByteSpan.pas` (`TByteSpan`) | spans de bytes do parser epoll |

Se um símbolo só existe em uma dessas units, trate-o como detalhe de implementação. O que é API pública está nas páginas da [Referência da API](thorse.md), do [hub de provedores](../providers.md) e dos [middlewares](../middlewares/middlewares.md).

---

--8<-- "includes/abbreviations.md"
