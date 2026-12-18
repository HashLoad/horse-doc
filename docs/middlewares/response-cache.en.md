---
title: Response Cache
type: beginner
order: 11
---

# Response Cache

The **[Response Cache](https://github.com/HashLoad/response-cache)** is an official middleware that stores `GET` responses in memory and serves them again without running the route — useful for expensive-to-generate responses that change rarely, such as heavy queries or reference data. It is **not** a full HTTP cache: it emits no cache headers (`Cache-Control`, `ETag`, `X-Cache`), has no explicit invalidation, and persists nothing outside the process.

## ⚙️ Installation

You can easily install it using the [`boss install`](https://github.com/HashLoad/boss) command:

```sh
boss install horse-response-cache
```

Or, if you prefer to install it manually, just add the folder to your project, in _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../response-cache/src
```

- **Package:** `horse-response-cache` · **Version:** 1.0.0 · **Branch:** `main`
- **Release:** 1.0.0, dated August 1, 2026 · **License:** [MIT](https://github.com/HashLoad/response-cache/blob/main/LICENSE)
- **Dependency:** Horse `^3.1.0` (resolved automatically by Boss). No other dependencies.

## ✔️ Compatibility

| Delphi         | Lazarus              |
| -------------- | -------------------- |
| &nbsp;&nbsp;✔️ | &nbsp;&nbsp;&nbsp;❌ |

- **Delphi:** ✔️ — the repository ships a complete, working Delphi sample (`samples/delphi/Console.dpr`, a Delphi 12 Athens project).
- **Lazarus:** ❌ — support is **not** claimed. The Lazarus sample in the repository is broken (it is a copy-paste of the horse-cors sample: it registers `THorse.Use(CORS)` and never uses the middleware), and validation with FPC 3.2.2 against Horse 3.3.16 showed that the source, as shipped, does not compile under FPC: it uses `mtGet` without including `Horse.Commons` in the `uses` clause, and reads `Res.RawWebResponse.StatusCode`, which does not exist on FPC's `TResponse` (the equivalent is `Code`). Moreover, even with those two fixes, nothing would be cached on the fphttpserver provider, because Horse's `Res.Send(string)` stores the body in `ContentStream`, while the middleware reads `RawWebResponse.Content` (empty at that point) to decide whether to store the entry. So today the middleware is only usable in Delphi; Lazarus support depends on a fix in the repository.

## 🤙 Usage Examples

=== "Delphi"

    Minimal real example from the repository (`samples/delphi/Console.dpr`):

    ```delphi
    program Console;

    {$APPTYPE CONSOLE}

    uses
      Horse,
      Horse.ResponseCache,
      SysUtils;

    begin
      THorse.Use(ResponseCache(30)); // cache for 30 seconds

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse)
        begin
          Sleep(3000); // simulates heavy processing
          Res.Send('pong gerado em ' + FormatDateTime('hh:nn:ss.zzz', Now));
          Writeln('pong gerado em ' + FormatDateTime('hh:nn:ss.zzz', Now));
        end);

      THorse.Listen(9001);
    end.
    ```

    The first call to `/ping` takes 3 s (the route runs); subsequent calls, within 30 s, answer instantly from the cache — with no `Writeln` on the console, because the route does not run.

=== "Lazarus"

    There is no valid Lazarus sample in the repository — the existing sample (`samples/lazarus/Console.lpr`) is the horse-cors sample and does not use the middleware. See the compatibility section above.

### With configuration

The example below was assembled from the source (`src/Horse.ResponseCache.pas`) — it is **not** in the repository:

```delphi
uses
  Horse,
  Horse.ResponseCache;

var
  LOptions: THorseResponseCacheOptions;
begin
  LOptions := THorseResponseCacheOptions.Create
    .TtlSeconds(60)
    .MaxEntries(1000)
    .VaryAuthorization(False)
    .CacheRoutes(['/api/products', '/api/categories'])
    .SkipRoutes(['/api/products/admin']);

  THorse.Use(ResponseCache(LOptions));
  LOptions.Free; // safe: the middleware cloned the options

  THorse.Listen(9001);
end.
```

## ⚙️ Configuration

### `ResponseCache` overloads

| Overload | Use |
|---|---|
| `ResponseCache()` | Everything with defaults (TTL 30 s, 5,000 entries, varies by `Authorization`, caches all routes except the skipped ones) |
| `ResponseCache(AOptions)` | Takes a configured `THorseResponseCacheOptions` (the middleware **clones** the options — the original object can be freed) |
| `ResponseCache(ATtlSeconds, AMaxEntries = 5000, AVaryAuthorization = True)` | Numeric shortcut: only TTL, maximum size, and authorization varying |
| `ResponseCache(ACacheRoutes, ATtlSeconds = 30, AMaxEntries = 5000, AVaryAuthorization = True)` | Shortcut with a **list of routes** to cache (by prefix — see below) |

### `THorseResponseCacheOptions` — fluent builder

Each method returns `Self`:

| Method | Effect |
|---|---|
| `TtlSeconds(ASeconds)` | Lifetime of each entry, in seconds. Ignores values ≤ 0 (keeps the previous one). |
| `MaxEntries(AMaxEntries)` | Maximum number of entries in the cache. Ignores values ≤ 0. |
| `VaryAuthorization(AEnabled)` | If `True`, the `Authorization` header becomes part of the cache key (each token gets its own entry). |
| `CacheAll(AEnabled = True)` | Enables/disables caching for all routes. |
| `CacheRoutes(ARoutes)` | Restricts caching to the given **prefixes**; if the list is empty, it goes back to caching everything (`CacheAll := True`). |
| `SkipRoutes(ARoutes)` | Routes to **never** cache (also by prefix). **Replaces** the default list — it does not add to it. |
| `Clone` | Deep copy of the options (used internally by the middleware). |

### Defaults (from `THorseResponseCacheOptions.Create`)

| Option | Default | Note |
|---|---|---|
| TTL | **30 seconds** | |
| Max entries | **5,000** | |
| VaryAuthorization | **True** | |
| CacheAll | **True** | Caches all routes by default |
| CachePrefixes | `[]` (empty) | |
| SkipRoutes | **`['/swagger', '/favicon.ico']`** | `/swagger` covers the SwagDoc UI and everything below it |

## 🔍 How it works

1. **Only `GET` is cached.** Any other verb passes straight through (`Next`) without touching the cache.
2. **Per-request decision order:** if the route is in `SkipRoutes` → passes through; if it is not enabled by `CacheAll`/`CacheRoutes` → passes through.
3. **Cache key:** `method:path?query|auth=<hash>` — lowercase method, normalized path (lowercase, no trailing `/`, always with a leading `/`), the **full** query string (any different parameter produces another entry) and, when `VaryAuthorization = True`, the **FNV-1a 32-bit hash** (hex, 8 digits) of the `Authorization` header — the token itself is never stored.
4. **Cache hit:** returns the stored `StatusCode`, `ContentType`, and body, and **interrupts the chain** with `raise EHorseCallbackInterrupted.Create` — the route is **not** executed (and middlewares registered after it do not run for that request either).
5. **Cache miss:** runs `Next` (the route runs normally) and, on the way back, **only stores** the response if it is **2xx** and the body is **not empty**.
6. **Storage:** in memory, in the process (`TDictionary<string, TEntry>` protected by a `TCriticalSection` — thread-safe). Each entry stores `StatusCode`, `ContentType`, `Body` (string), `CreatedAt`, and `ExpiresAt`.
7. **Expiration:** by TTL (`ExpiresAt = CreatedAt + TTL`). Expired entries are removed **on demand** (on read and on write — there is no background cleanup thread).
8. **Eviction:** when `MaxEntries` is reached, the **oldest** entry (smallest `CreatedAt`, FIFO) is removed to make room for the new one.
9. **Single global context:** the middleware keeps options + store in a global variable. Registering the middleware **twice replaces** the previous context (the old one is freed by the interface reference count).

## 🔀 Position in the chain

Register it with `THorse.Use` before the routes, like any global middleware. Per-route usage (`THorse.AddCallback(ResponseCache(...))`) is not documented in the source — nothing in the code prevents it, but it has not been tested or exemplified. It has no dependency on other middlewares.

## ⚠️ Limitations and pitfalls

- **GET only.** POST/PUT/DELETE/etc. are never cached nor served from the cache.
- **Body as string only.** The entry stores `Res.RawWebResponse.Content` (string) — stream/file responses (e.g. via horse-octet-stream) are not adequately cacheable.
- **Only 2xx with a non-empty body.** Errors (4xx/5xx), redirects, and empty responses never enter the cache — a transient error does not get "stuck", but there is also no way to cache an intentional 404.
- **No explicit invalidation.** There is no public API to clear or invalidate an entry/route — the only way out is to wait for the TTL to expire (or restart the process). There is no way to invalidate the cache after a POST that changes the data.
- **No cache headers.** It emits no `Cache-Control`, `ETag`, `Age`, or `X-Cache` — neither on the response served from the cache nor on the original response. The client (and intermediate proxies) cannot tell a hit from a miss by the headers.
- **Process memory, no persistence.** Restart the server and the cache is gone. There is no external backend (Redis etc.) and no way to plug one in.
- **Full query string in the key.** `/ping?a=1&b=2` and `/ping?b=2&a=1` are different entries; irrelevant parameters (e.g. `utm_*`) multiply entries.
- **`SkipRoutes` replaces, it does not add.** Calling `.SkipRoutes([...])` discards the defaults `/swagger` and `/favicon.ico` — anyone customizing the list must include them again if they want to keep them.
- **`CacheRoutes` matches by prefix, not by exact route.** `/api/products` also matches `/api/products/123` (the match is `LPath = LPrefix` or the path starting with `LPrefix + '/'`), but **not** `/api/products-admin`. The same applies to `SkipRoutes`.
- **Path normalized to lowercase.** Routes that differ only in letter case collide on the same entry.
- **Local clock, not UTC.** `TStore.NowUtc` uses `Now` (local time) despite its name — on servers with daylight saving changes, the TTL may drift.
- **Registering twice replaces the context.** There is no error or warning — the second `ResponseCache(...)` silently discards the first one's cache.

## ⚠️ Notices

- Link to the repository: [https://github.com/HashLoad/response-cache](https://github.com/HashLoad/response-cache).
- If you have any suggestions, send a **Pull Request**.
- `Response Cache` is free and Open Source, licensed under the [MIT License](https://github.com/HashLoad/response-cache/blob/main/LICENSE).

--8<-- "includes/abbreviations.md"
