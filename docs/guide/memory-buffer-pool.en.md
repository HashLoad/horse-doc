# Memory buffer pool

This is an **advanced** topic. You do not need to understand anything on this page to use Horse: the buffer pool works under the hood, and normal framework use already benefits from it with no configuration at all.

> **Version:** Horse 3.3.16. Unit: `Horse.Core.MemoryBufferPool`.

## The problem

Normally, a web framework allocates new memory structures for every request and every response payload (using `TMemoryStream` or `TBytesStream`). In highly concurrent Delphi/FPC web applications, continuous allocation and deallocation (`GetMem`/`FreeMem`) lead to:

1. **Heap fragmentation:** physical memory splits into ever smaller blocks.
2. **Lock contention:** the server threads contend for the memory manager's global heap mutex while allocating, stalling threads and reducing CPU efficiency.

## The solution

Horse implements a thread-safe, stack-based buffer pool (`THorseMemoryBufferPool`) and a recyclable stream implementation (`THorsePooledStream`, inheriting from `TStream`).

Instead of allocating new memory:

1. **Request body:** high-performance providers (such as HttpSys and epoll) acquire a pre-allocated stream buffer from the pool to read and process incoming socket data.
2. **Response body:** handlers sending bytes — or an empty body — acquire streams from the pool.
3. **Automatic recycling:** when the handler finishes and the pooled stream is freed with `.Free`, the underlying `TBytes` buffer is automatically returned to the global pool for the next request.

The result is a **zero-allocation mapping of request and response payloads** for the vast majority of HTTP operations.

## Transparent usage: you do not need to do anything

For the general framework consumer, this optimization is **100% transparent**. No route or middleware needs to be rewritten to benefit from it. Typical code stays exactly the same:

```pascal
THorse.Get('/ping',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('pong'); // automatically uses the memory buffer pool under the hood
  end);
```

That includes the empty-body case: `Res.Send('')` on Indy uses an empty stream from the pool, instead of letting Indy generate an HTML error page — see [THorseResponse](../api/response.md).

## Advanced usage (for middlewares and custom I/O)

If you develop middlewares or handlers with heavy streaming or file manipulation, you can voluntarily use the pool to avoid heap allocations:

```pascal
uses
  Horse,
  Horse.Core.MemoryBufferPool,
  System.Classes;

begin
  THorse.Get('/report',
    procedure(Req: THorseRequest; Res: THorseResponse)
    var
      LStream: TStream;
    begin
      // Acquire a pre-allocated stream from the global pool (thread-safe)
      LStream := THorseMemoryBufferPool.DefaultPool.AcquireStream;
      try
        // Write content into the pooled stream
        LStream.WriteBuffer(PChar('Report Data...')^, 14);

        // Return the stream. Horse transmits the data and calls
        // LStream.Free automatically, returning the buffer to the pool.
        Res.SendFile(LStream, 'report.txt');
      except
        LStream.Free; // ensures the stream is returned to the pool on exception
        raise;
      end;
    end);

  THorse.Listen(9000);
end;
```

Rules for this advanced usage:

- **Who acquires, returns.** If `Res.SendFile` (or `Send`, `Download`, `Render`) takes the stream, it belongs to the response — do not `Free` it afterwards. Only free it on the exception path, before handing the stream to the response.
- **Do not keep the stream beyond the request.** The buffer is recycled: after `Free`, the same `TBytes` may be handed to another thread. Keeping a reference to the stream (or to `InternalBuffer`) after freeing it is use-after-free.
- **Do not assume the buffer size.** The stream grows geometrically as you write (`SetSize` doubles capacity when needed). Write what you need; the pool decides what to recycle.

## Internal pool settings

By default, the global pool initializes with:

| Parameter | Default value |
|---|---|
| Standard buffer size | `65,536 bytes` (64 KB) |
| Max pool stack size | `1,024` inactive buffers kept in RAM |
| Max recyclable buffer size | `2,097,152 bytes` (2 MB) |

> **A buffer above 2 MB is discarded.** If a stream dynamically grows beyond 2 MB (for example, when handling a very large upload), it is discarded on destruction and a fresh 64 KB buffer is created and returned to the pool. This prevents inflating the fixed RAM consumption and keeps memory usage stable.

These values are the constructor parameters:

```pascal
constructor Create(
  const ABufferSize: Integer = 65536;
  const AMaxPoolSize: Integer = 1024;
  const AMaxBufferSizeToPool: Integer = 2097152);
```

The global pool is reached through `THorseMemoryBufferPool.DefaultPool` (a lazy instance, created on first use) and can be finalized explicitly with `THorseMemoryBufferPool.UnInitialize` — which also happens automatically in the unit finalization.

## Quick API reference

| Member | Effect |
|---|---|
| `THorseMemoryBufferPool.Create(ABufferSize = 65536; AMaxPoolSize = 1024; AMaxBufferSizeToPool = 2097152)` | Creates a pool with the given limits |
| `THorseMemoryBufferPool.DefaultPool` | Global pool (class property, read-only) |
| `THorseMemoryBufferPool.UnInitialize` | Frees the global pool |
| `AcquireBuffer: TBytes` | Takes a buffer from the pool (or allocates a new 64 KB one if the pool is empty) |
| `ReleaseBuffer(var ABuffer: TBytes)` | Returns a buffer to the pool (discards it if above the ceiling or if the pool is full; nils the variable) |
| `AcquireStream: THorsePooledStream` | Takes a recyclable stream over a pooled buffer |
| `THorsePooledStream.Read / Write / Seek` | `TStream` operations over the internal buffer |
| `THorsePooledStream.ToBytes: TBytes` | Copies the written content into a new `TBytes` |
| `THorsePooledStream.AsString: string` | Written content as a UTF-8 string |
| `THorsePooledStream.InternalBuffer: TBytes` | The internal buffer (do not copy it or keep it after `Free`) |

The full normative reference is in [Internals and advanced topics](../api/internals.md).

## Next steps

- [Internals and advanced topics](../api/internals.md) — the pool API summary alongside the other internal infrastructure.
- [Streaming (NDJSON and SSE)](streaming.md) — another feature that uses streams under the hood.
- [THorseResponse](../api/response.md) — `Send`, `SendFile`, `Download`, and `Render`, which take ownership of the streams they receive.

--8<-- "includes/abbreviations.md"
