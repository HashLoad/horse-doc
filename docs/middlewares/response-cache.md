---
title: Response Cache
type: iniciante
order: 11
---

# Response Cache

O **[Response Cache](https://github.com/HashLoad/response-cache)** é um middleware oficial que guarda em memória as respostas das requisições `GET` e as serve de novo sem executar a rota — útil para respostas custosas de gerar e que mudam pouco, como consultas pesadas ou dados de referência. Ele **não** é um cache HTTP completo: não emite headers de cache (`Cache-Control`, `ETag`, `X-Cache`), não tem invalidação explícita e não persiste nada fora do processo.

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-response-cache
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../response-cache/src
```

- **Pacote:** `horse-response-cache` · **Versão:** 1.0.0 · **Branch:** `main`
- **Release:** 1.0.0, de 01/08/2026 · **Licença:** [MIT](https://github.com/HashLoad/response-cache/blob/main/LICENSE)
- **Dependência:** Horse `^3.1.0` (o Boss a resolve automaticamente). Nenhuma outra dependência.

## ✔️ Compatibilidade

| Delphi         | Lazarus              |
| -------------- | -------------------- |
| &nbsp;&nbsp;✔️ | &nbsp;&nbsp;&nbsp;❌ |

- **Delphi:** ✔️ — o repositório traz um exemplo Delphi completo e funcional (`samples/delphi/Console.dpr`, projeto Delphi 12 Athens).
- **Lazarus:** ❌ — suporte **não** afirmado. O sample Lazarus do repositório está quebrado (é um copy-paste do sample do horse-cors: registra `THorse.Use(CORS)` e não usa o middleware), e a validação com FPC 3.2.2 contra o Horse 3.3.16 mostrou que o fonte, como está, não compila em FPC: usa `mtGet` sem incluir `Horse.Commons` no `uses` e lê `Res.RawWebResponse.StatusCode`, que não existe no `TResponse` do FPC (o equivalente é `Code`). Além disso, mesmo com esses dois ajustes, nada seria cacheado no provedor fphttpserver, porque o `Res.Send(string)` do Horse guarda o corpo em `ContentStream`, enquanto o middleware lê `RawWebResponse.Content` (vazio nesse momento) para decidir se grava a entrada. Ou seja, hoje o middleware só é utilizável em Delphi; o suporte a Lazarus depende de correção no repositório.

## 🤙 Exemplos de Uso

=== "Delphi"

    Exemplo mínimo real do repositório (`samples/delphi/Console.dpr`):

    ```delphi
    program Console;

    {$APPTYPE CONSOLE}

    uses
      Horse,
      Horse.ResponseCache,
      SysUtils;

    begin
      THorse.Use(ResponseCache(30)); // cache por 30 segundos

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse)
        begin
          Sleep(3000); // simula processamento pesado
          Res.Send('pong gerado em ' + FormatDateTime('hh:nn:ss.zzz', Now));
          Writeln('pong gerado em ' + FormatDateTime('hh:nn:ss.zzz', Now));
        end);

      THorse.Listen(9001);
    end.
    ```

    A 1ª chamada a `/ping` demora 3 s (a rota executa); as seguintes, dentro de 30 s, respondem instantaneamente do cache — sem o `Writeln` no console, porque a rota não roda.

=== "Lazarus"

    Não há exemplo Lazarus válido no repositório — o sample existente (`samples/lazarus/Console.lpr`) é o sample do horse-cors e não usa o middleware. Veja a seção de compatibilidade acima.

### Com configuração

O exemplo abaixo foi montado a partir do fonte (`src/Horse.ResponseCache.pas`) — **não** está no repositório:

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
  LOptions.Free; // seguro: o middleware clonou as opções

  THorse.Listen(9001);
end.
```

## ⚙️ Configuração

### Sobrecargas de `ResponseCache`

| Sobrecarga | Uso |
|---|---|
| `ResponseCache()` | Tudo com defaults (TTL 30 s, 5.000 entradas, varia por `Authorization`, cacheia todas as rotas exceto as ignoradas) |
| `ResponseCache(AOptions)` | Recebe um `THorseResponseCacheOptions` configurado (o middleware **clona** as opções — o objeto original pode ser liberado) |
| `ResponseCache(ATtlSeconds, AMaxEntries = 5000, AVaryAuthorization = True)` | Atalho numérico: só TTL, tamanho máximo e variação por autorização |
| `ResponseCache(ACacheRoutes, ATtlSeconds = 30, AMaxEntries = 5000, AVaryAuthorization = True)` | Atalho com **lista de rotas** a cachear (por prefixo — ver abaixo) |

### `THorseResponseCacheOptions` — builder fluente

Cada método devolve `Self`:

| Método | Efeito |
|---|---|
| `TtlSeconds(ASeconds)` | Tempo de vida de cada entrada, em segundos. Ignora valores ≤ 0 (mantém o anterior). |
| `MaxEntries(AMaxEntries)` | Nº máximo de entradas no cache. Ignora valores ≤ 0. |
| `VaryAuthorization(AEnabled)` | Se `True`, o header `Authorization` entra na chave do cache (cada token tem sua entrada). |
| `CacheAll(AEnabled = True)` | Liga/desliga o cache para todas as rotas. |
| `CacheRoutes(ARoutes)` | Restringe o cache aos **prefixos** informados; se a lista for vazia, volta a cachear tudo (`CacheAll := True`). |
| `SkipRoutes(ARoutes)` | Rotas a **nunca** cachear (também por prefixo). **Substitui** a lista padrão — não acrescenta a ela. |
| `Clone` | Cópia profunda das opções (usada internamente pelo middleware). |

### Defaults (de `THorseResponseCacheOptions.Create`)

| Opção | Default | Observação |
|---|---|---|
| TTL | **30 segundos** | |
| Máx. de entradas | **5.000** | |
| VaryAuthorization | **True** | |
| CacheAll | **True** | Cacheia todas as rotas por padrão |
| CachePrefixes | `[]` (vazio) | |
| SkipRoutes | **`['/swagger', '/favicon.ico']`** | `/swagger` cobre a UI do SwagDoc e tudo abaixo dela |

## 🔍 Como funciona

1. **Só `GET` é cacheado.** Qualquer outro verbo passa direto (`Next`) sem tocar no cache.
2. **Ordem de decisão por requisição:** se a rota está em `SkipRoutes` → passa direto; se não está habilitada por `CacheAll`/`CacheRoutes` → passa direto.
3. **Chave do cache:** `método:path?query|auth=<hash>` — método em minúsculas, path normalizado (minúsculas, sem `/` final, sempre com `/` inicial), query string **integral** (qualquer parâmetro diferente gera outra entrada) e, quando `VaryAuthorization = True`, o hash **FNV-1a 32 bits** (hex, 8 dígitos) do header `Authorization` — o token em si não é armazenado.
4. **Cache hit:** devolve o `StatusCode`, o `ContentType` e o corpo armazenados e **interrompe a cadeia** com `raise EHorseCallbackInterrupted.Create` — a rota **não** é executada (e os middlewares registrados depois dele também não rodam nesse request).
5. **Cache miss:** executa `Next` (a rota roda normalmente) e, ao voltar, **só grava** se a resposta for **2xx** e o corpo **não vazio**.
6. **Armazenamento:** em memória, no processo (`TDictionary<string, TEntry>` protegido por `TCriticalSection` — thread-safe). Cada entrada guarda `StatusCode`, `ContentType`, `Body` (string), `CreatedAt` e `ExpiresAt`.
7. **Expiração:** por TTL (`ExpiresAt = CreatedAt + TTL`). Entradas expiradas são removidas **sob demanda** (na leitura e na escrita — não há thread de limpeza em segundo plano).
8. **Evicção:** ao atingir `MaxEntries`, a entrada **mais antiga** (`CreatedAt` menor, FIFO) é removida para abrir espaço para a nova.
9. **Contexto global único:** o middleware guarda opções + store numa variável global. Registrar o middleware **duas vezes substitui** o contexto anterior (o antigo é liberado pelo contador de referência da interface).

## 🔀 Ordem na cadeia

Registre com `THorse.Use` antes das rotas, como qualquer middleware global. O uso por rota (`THorse.AddCallback(ResponseCache(...))`) não é documentado no fonte — nada no código o impede, mas não foi testado nem exemplificado. Não há dependência de outros middlewares.

## ⚠️ Limitações e armadilhas

- **Só GET.** POST/PUT/DELETE/etc. nunca são cacheados nem servidos do cache.
- **Só corpo como string.** A entrada guarda `Res.RawWebResponse.Content` (string) — respostas de stream/arquivo (ex.: via horse-octet-stream) não são cacheáveis de forma adequada.
- **Só 2xx com corpo não vazio.** Erros (4xx/5xx), redirects e respostas vazias nunca entram no cache — um erro transitório não fica "grudado", mas também não há como cachear um 404 intencional.
- **Sem invalidação explícita.** Não há API pública para limpar ou invalidar uma entrada/rota — a única saída é esperar o TTL expirar (ou reiniciar o processo). Não há como invalidar o cache após um POST que altera os dados.
- **Sem headers de cache.** Não emite `Cache-Control`, `ETag`, `Age` nem `X-Cache` — nem na resposta servida do cache nem na resposta original. O cliente (e proxies intermediários) não consegue distinguir hit de miss pelos headers.
- **Memória do processo, sem persistência.** Reiniciou o servidor, perdeu o cache. Não há backend externo (Redis etc.) nem opção de plugar um.
- **Query string integral na chave.** `/ping?a=1&b=2` e `/ping?b=2&a=1` são entradas diferentes; parâmetros irrelevantes (ex.: `utm_*`) multiplicam entradas.
- **`SkipRoutes` substitui, não soma.** Chamar `.SkipRoutes([...])` descarta os defaults `/swagger` e `/favicon.ico` — quem customizar precisa incluí-los de novo se quiser mantê-los.
- **`CacheRoutes` é por prefixo, não por rota exata.** `/api/products` casa também com `/api/products/123` (o match é `LPath = LPrefix` ou o path começar com `LPrefix + '/'`), mas **não** com `/api/products-admin`. O mesmo vale para `SkipRoutes`.
- **Path normalizado em minúsculas.** Rotas que diferem só por maiúsculas/minúsculas colidem na mesma entrada.
- **Relógio local, não UTC.** O `TStore.NowUtc` usa `Now` (hora local) apesar do nome — em servidores com mudança de horário (DST) o TTL pode desviar.
- **Registrar duas vezes substitui o contexto.** Não há erro nem aviso — o segundo `ResponseCache(...)` descarta silenciosamente o cache do primeiro.

## ⚠️ Avisos

- Link para o repositório: [https://github.com/HashLoad/response-cache](https://github.com/HashLoad/response-cache).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Response Cache` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/response-cache/blob/main/LICENSE).

--8<-- "includes/abbreviations.md"
