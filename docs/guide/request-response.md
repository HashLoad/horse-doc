---
title: Requisição e resposta
type: guia
order: 1
---

# Requisição e resposta

Todo callback de rota recebe dois objetos: `Req: THorseRequest` (o que o cliente enviou) e `Res: THorseResponse` (o que você devolve). Esta página é um guia de uso — a referência completa, método por método, está em [THorseRequest](../api/request.md) e [THorseResponse](../api/response.md).

```delphi
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);
```

## Lendo o corpo da requisição

### Corpo cru

`Req.Body` devolve o corpo como string, decodificado em UTF-8. A leitura é idempotente: várias leituras devolvem a mesma string em cache.

```delphi
THorse.Post('/echo',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('You sent: ' + Req.Body);
  end);
```

### Corpo tipado (JSON com o Jhonson)

Sem middleware de JSON, `Req.Body` é só uma string. Registre o [Jhonson](../middlewares/jhonson.md) uma vez na inicialização e passe a ler o corpo já parseado com `Req.Body<T>`:

```delphi
uses Horse, Horse.Jhonson, System.JSON;

begin
  THorse.Use(Jhonson);

  THorse.Post('/items',
    procedure(Req: THorseRequest; Res: THorseResponse)
    var
      Json: TJSONObject;
    begin
      Json := Req.Body<TJSONObject>;
      Res.Send('Got: ' + Json.GetValue('name').Value);
    end);

  THorse.Listen(9000);
end.
```

O Jhonson também é o dono da serialização na saída: `Res.Send<TJSONObject>(Json)` envia o objeto como JSON e o libera depois.

> No Lazarus, o `TJSONObject` é o do `fpjson`, não o do `System.JSON`: use `Json.Find('name').AsString` em vez de `Json.GetValue('name').Value`.

## Parâmetros, query, headers e cookies

`Params`, `Query`, `Headers` e `Cookie` devolvem o mesmo tipo, `THorseCoreParam` — um acesso estilo dicionário:

```delphi
THorse.Get('/search/:type',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    Limit: Integer;
  begin
    if not TryStrToInt(Req.Query['limit'], Limit) then
      Limit := 10;

    Res.Send(Format('Searching %s, limit %d, by %s',
      [Req.Params['type'], Limit, Req.Headers['X-User']]));
  end);
```

| Acesso | O que devolve |
| --- | --- |
| `Req.Params['id']` | Parâmetro de rota (`/users/:id`) |
| `Req.Query['name']` | Query string (`/search?name=Horse`) |
| `Req.Headers['X-User']` | Cabeçalho da requisição (busca case-insensitive) |
| `Req.Cookie['session']` | Cookie enviado no cabeçalho `Cookie:` |

Regras que valem para todos eles:

- O indexador `Items['chave']` devolve `''` quando a chave não existe.
- `TryGetValue('chave', Valor)` devolve `False` quando a chave está ausente — use-o para distinguir "ausente" de "vazio".
- Valores de query e de formulário chegam já decodificados (URL-decoding). Não decodifique de novo no handler: `?v=100%25` devolve `100%` na primeira e nas próximas leituras.
- Valores de cookie que contêm `=` (base64, JWT) são preservados por inteiro — o parser divide só no primeiro `=`.

Outros acessos úteis: `Req.Method` (o verbo cru, como `'GET'` ou `'OPTIONS'`), `Req.MethodType` (a forma enum), `Req.PathInfo` (o caminho decodificado), `Req.Host`, `Req.ContentType` e `Req.RemoteAddr`.

## Upload de arquivos (`ContentFields`)

Requisições `multipart/form-data` e `application/x-www-form-urlencoded` populam `Req.ContentFields`. Campos de texto são lidos com `Field('nome').AsString`; arquivos, com `Field('file').AsStream`:

```delphi
THorse.Post('/upload',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    Stream: TStream;
  begin
    Stream := Req.ContentFields.Field('file').AsStream;
    Stream.SaveToFile('uploaded.bin');
    Res.Send('Saved ' + IntToStr(Stream.Size) + ' bytes');
    // Não dê Free no stream: o THorseRequest gerencia a posse dele.
  end);
```

**Não libere o stream.** No caminho Indy, o `THorseRequest` é o dono; no caminho CrossSocket, o stream é uma referência não-proprietária para o buffer do socket. Se precisar do conteúdo depois que a requisição terminar, copie-o para um `TMemoryStream` seu.

> No Lazarus, `TStream.SaveToFile` não existe no FPC: copie o conteúdo manualmente com um `TFileStream` e `CopyFrom(Stream, Stream.Size)`.

## Sessão e serviços por requisição

`Req.Session<T>` guarda um objeto associado à requisição — é assim que middlewares como o [horse-jwt](../middlewares/horse-jwt.md) entregam o payload do token ao handler:

```delphi
LClaims := Req.Session<TJWTClaims>;
```

`Req.Services` é o contêiner de injeção de dependência do request: registre serviços com `Add` (instância direta) ou `AddFactory` (criação preguiçosa) e resolva com `Resolve`. O ciclo de vida é atrelado ao request e o descarte é automático. Veja [Injeção de dependência](dependency-injection.md).

## Enviando a resposta

`Res` é fluente: quase todos os métodos devolvem o próprio `THorseResponse`, então dá para encadear.

### Texto e status

```delphi
Res.ContentType('text/plain').Send('hello');
```

O status padrão é `200`. Mude com `Res.Status`, por número ou pelo enum `THTTPStatus` (unit `Horse.Commons`):

```delphi
Res.Status(THTTPStatus.BadRequest)
   .ContentType('application/json')
   .Send('{"error":"missing field"}');
```

`Res.Status` sem argumento lê o status atual (`Res.Status: Integer`).

### JSON

Com o Jhonson registrado, envie objetos diretamente:

```delphi
uses System.JSON;

var Json := TJSONObject.Create;
Json.AddPair('ok', TJSONBool.Create(True));
Res.Send<TJSONObject>(Json);   // o Jhonson serializa e libera
```

### Redirecionamento

```delphi
Res.RedirectTo('/login');
```

Por padrão o `RedirectTo` responde **303 See Other** com o cabeçalho `Location`. Para escolher outro status, passe-o como segundo argumento: `Res.RedirectTo('/novo', THTTPStatus.MovedPermanently)` (301).

### Arquivos

```delphi
// Exibe no navegador (Content-Disposition: inline)
Res.SendFile('public/manual.pdf');

// Força o download (Content-Disposition: attachment)
Res.Download('reports/2026-05.pdf');

// Serve HTML pronto (SendFile com Content-Type text/html)
Res.Render('public/index.html');
```

`SendFile` e `Download` também aceitam um stream (`Res.Download(LStream, 'export.csv', 'text/csv')`) e um `Content-Type` explícito como segundo parâmetro. O Horse assume a posse do stream e o libera depois de copiar o conteúdo. O guia completo está em [Arquivos estáticos](../static-files.md).

### Cabeçalhos

```delphi
Res.AddHeader('X-Rate-Limit-Remaining', '47').Send('ok');
Res.RemoveHeader('X-Obsolete');
```

## Cookies tipados

`Res.Cookie(nome, valor)` adiciona um cookie RFC 6265 e devolve um `THorseCookie` para configurar os atributos de forma fluente. Cada cookie vira o seu próprio cabeçalho `Set-Cookie` — dá para definir vários na mesma resposta:

```delphi
uses Horse.Core.Cookie;   // para TSameSite (ssStrict / ssLax / ssNone)

Res.Cookie('sid', SessionId)
   .Path('/')
   .HttpOnly(True)
   .Secure(True)
   .SameSite(ssLax)
   .MaxAge(3600);

Res.Cookie('theme', 'dark');   // segundo cookie → segunda linha Set-Cookie
```

| Atributo | Método |
| --- | --- |
| `Path` / `Domain` | `.Path('/')`, `.Domain('example.com')` |
| `Expires` (UTC) | `.Expires(EncodeDate(2030, 1, 1))` |
| `Max-Age` (segundos) | `.MaxAge(3600)` |
| `Secure` / `HttpOnly` | `.Secure(True)`, `.HttpOnly(True)` |
| `SameSite` | `.SameSite(ssStrict \| ssLax \| ssNone)` |

**Validação:** o nome precisa ser um token e nem nome nem valor podem conter caracteres de controle, CR/LF ou `;` — entrada inválida levanta `EHorseException`. A validação vale só para a API tipada; o caminho legado `Res.AddHeader('Set-Cookie', ...)` segue inalterado (mas só comporta **um** cookie, pois passa pelo mapa de cabeçalhos).

**Notas por provedor:** no **Indy** (Delphi), o `Max-Age` não é representável (`TWebResponse.Cookies` não o tem) — use `.Expires()`; `HttpOnly` exige Delphi 10.2+ e `SameSite`, Delphi 11+. CrossSocket e mORMot emitem todos os atributos.

## Erros com `EHorseException`

Levantar `EHorseException` dentro de um callback interrompe a resposta e o framework a converte numa resposta JSON de erro:

```delphi
uses Horse.Exception;

THorse.Get('/secret',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    if Req.Headers['X-Auth'] <> 'secret' then
      raise EHorseException.New.Status(THTTPStatus.Unauthorized).Error('Bad token');
    Res.Send('welcome');
  end);
```

A API é fluente: `EHorseException.New.Error('...').Status(...).Title(...).Code(...).Hint(...).Unit(...).Detail(...).Custom(...)`. Qualquer outra exceção não tratada vira **500** com corpo genérico (a mensagem original não vaza para o cliente quando não há `OnError` registrado). Para interceptar exceções globalmente, registre o middleware [Handle Exception](../middlewares/handle-exception.md) ou o `THorse.OnError` — veja [Erros e status HTTP](../api/errors.md).

## Notas por provedor

A maior parte do código de aplicação nunca precisa pensar no transporte. As exceções:

- **Posse do corpo no CrossSocket:** `Req.Body<TStream>` devolve uma referência não-proprietária para o buffer de recepção. Nunca dê `Free` nela. Se precisar do stream depois que o request retornar, copie para um `TMemoryStream` seu. No Indy isso não se aplica — o Indy entrega um stream próprio.
- **Posse do corpo no mORMot2:** o provider não produz um corpo `TStream` — o corpo chega bufferizado como string, de posse do mORMot. `Req.Body: string` é decodificado uma vez na entrada e cacheado, então leituras repetidas são baratas. Use `Req.Body: string` (texto) ou `Req.RawWebRequest.Content` (bytes crus) em vez de `Req.Body<TStream>`.
- **Concorrência:** o Indy roda uma thread por conexão; o CrossSocket despacha para um pool de threads de IO; o mORMot2 despacha para o seu próprio pool fixo. Em todos os casos o handler roda até o fim numa única thread, então o estado por requisição é seguro. Estado compartilhado precisa de trava explícita (`TCriticalSection`, `TMonitor`).
- **`Req.RawWebRequest` e `Res.RawWebResponse`:** dão acesso ao objeto subjacente do provedor (no Indy, `TIdHTTPRequestInfo`; nos demais, um adaptador). Middlewares que precisam deles continuam funcionando em todos os provedores — mas prefira a API do `Req`/`Res` sempre que ela cobrir o seu caso.

## Veja também

- [THorseRequest](../api/request.md) e [THorseResponse](../api/response.md) — a referência completa.
- [Roteamento](../routing.md) — como declarar as rotas que produzem esses callbacks.
- [Arquivos estáticos](../static-files.md) — `SendFile`, `Download` e `Render` em detalhe.
- [Injeção de dependência](dependency-injection.md) — `Req.Services` em detalhe.
- [Erros e status HTTP](../api/errors.md) — `EHorseException` e `OnError`.

--8<-- "includes/abbreviations.md"
