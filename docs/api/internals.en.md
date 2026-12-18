# Internals and Advanced Topics

A boundary page: what exists below the Horse public API, what can be used with care, and what **is not** public API. Horse version: **3.3.16**.

> **This page is advanced.** Normal Horse use — routes, middlewares, `Req`/`Res`, providers — requires nothing described here. The types below are internal infrastructure that leaks into the public surface at a few points; they can change between versions without a migration notice. Always prefer the API documented on the other [API Reference](thorse.md) pages.

---

## THorseMemoryBufferPool

A thread-safe pool of reusable buffers, in `Horse.Core.MemoryBufferPool.pas`. Use is **transparent**: Horse uses the pool internally for responses, uploads, and streams — developers need to do nothing to benefit from it.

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

Constructor defaults: **64 KB** buffers, at most **1024** buffers in the pool, **2 MB** ceiling per buffer. Rules:

- `AcquireBuffer` returns a buffer from the pool (or a fresh 64 KB one when the pool is empty); `ReleaseBuffer` returns it (and nils the variable).
- `AcquireStream` returns a `THorsePooledStream` over a pooled buffer. Destroying the stream returns the buffer to the pool automatically.
- A buffer that grows **above 2 MB is discarded** when released (the pool gets a fresh 64 KB buffer in its place).
- `DefaultPool` is the shared instance used by the framework. `UnInitialize` releases the pool at process end.

Advanced use (not needed for normal use):

```pascal
var
  LStream: THorsePooledStream;
begin
  LStream := THorseMemoryBufferPool.DefaultPool.AcquireStream;
  try
    // ... write the report into the stream ...
    Res.SendFile(LStream, 'report.txt');
  finally
    LStream.Free; // returns the buffer to the pool
  end;
end;
```

The narrative guide, with the pool's behavior and when it matters, is [Memory buffer pool](../guide/memory-buffer-pool.md).

---

## Arena and slices (zero-allocation)

The arena is the internal allocator the router and the request use to avoid allocations on the hot path. It shows up in the public API at two points:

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
  function IsEmpty: Boolean;   // method on FPC; property on Delphi
end;

// Horse.Request.pas
property Arena: THorseArenaAllocator read GetArena write FArena;
function GetPathSegments: TArray<THorseBufferSlice>;
```

- `Req.Arena`: the request's arena, created on demand with **64 KB** (`THorseArenaAllocator.Create(65536)`). `Allocate` reserves a `THorseBufferSlice` inside it (the buffer doubles when space runs out); `Reset` frees everything at once; `RegisterObject` registers objects to be freed when the arena is destroyed.
- `THorseBufferSlice`: a view (offset + length) over a `TBytes`, with no copy. `Len` is the size — there is no `Length` property. `GetPathSegments` returns the path segments as slices, without allocating strings.
- **Normal use does not require the arena.** It exists for middlewares and providers that need to parse without allocating; handlers should use `Req.PathInfo`, `Req.Params`, and `Req.Query`.

There is no standalone zero-allocation/arena page in this documentation: the subject is internal infrastructure, and this section's summary is the planned coverage.

---

## THorseModule / THorseCore.ToModule

A capture of core state for hosted (WebBroker) use, in `Horse.Core.pas`:

```pascal
THorseModule = record
  constructor Create(const ASelfInstance, ADefaultHorseCoreInstance: PHorseCore; const AHorseRouter: PHorseRouter);
  function ToHorse: THorseCore;
  function GetDefaultHorseCoreInstance: PHorseCore;
end;

class function THorseCore.ToModule: THorseModule;
class function THorseCore.MakeHorseModule: THorseModule;
```

`ToModule` packs the current core instance (router and default instance) into a `THorseModule`, for scenarios where Horse runs hosted inside another WebBroker host — the module can later be restored via `ToHorse`. **There is no usage documentation in the core** and no sample calls `ToModule` directly; it is an integration point for advanced hosting, not an application API. Do not build your application on it without validating the scenario with the maintainers.

---

## What is NOT public API

The units below are **internal infrastructure** of the core. They exist in the repository but are not documented as API, carry no stability guarantee, and must not be used by applications:

| Unit | Internal role |
|---|---|
| `Horse.Provider.Pool.pas` | context/provider pool |
| `Horse.Provider.RawAdapters.pas` / `Horse.Provider.RawInterfaces.pas` | adapters between the provider's raw request and `THorseRequest`/`THorseResponse` |
| `Horse.Core.Channel.pas` | internal channels (used by gRPC/HTTP-2) |
| `Horse.Core.Regex.pas` | the router's internal regex |
| `Horse.Core.Factory.pas` | internal core factories |
| `Horse.EnvironmentVariables.pas` | environment variable reads by the core |
| `Horse.Rtti.pas` / `Horse.Rtti.Helper.pas` | internal RTTI (Protobuf serialization, DI) |
| `Horse.Core.Http2.*` | HTTP/2 HPACK framing/streams, used by the gRPC provider |
| `Horse.Core.BufferPool.pas` | HTTP/2/gRPC buffer pool (distinct from `Horse.Core.MemoryBufferPool`) |
| `Horse.Core.ByteSpan.pas` (`TByteSpan`) | byte spans of the epoll parser |

If a symbol only exists in one of these units, treat it as an implementation detail. What is public API lives on the [API Reference](thorse.md) pages, the [providers hub](../providers.md), and the [middlewares](../middlewares/middlewares.md).

---

--8<-- "includes/abbreviations.md"
