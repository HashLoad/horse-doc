---
title: Roteamento
type: guia
order: 1
---

# Roteamento

Uma *rota* liga um caminho de URL + um método HTTP a um callback. Se você ainda não declarou nenhuma rota, comece por [Roteamento básico](basic-routing.md) — esta página aprofunda o assunto: grupos, middlewares por rota, parâmetros opcionais e regex, precedência e o roteador Radix.

Para o que fazer dentro do callback, veja [Requisição e resposta](guide/request-response.md). A referência normativa dos tipos de roteamento (`THorseCoreGroup`, `THorseCoreRoute`, `IHorseRouter`) fica em [Roteador, grupos e rotas](api/routing.md).

## Verbos

O `THorse` expõe um método por verbo HTTP. Cada um recebe um caminho e um callback:

```delphi
THorse.Get   ('/ping',      procedure(Req: THorseRequest; Res: THorseResponse) begin Res.Send('pong');    end);
THorse.Post  ('/items',     procedure(Req: THorseRequest; Res: THorseResponse) begin Res.Send('created'); end);
THorse.Put   ('/items/:id', ...);
THorse.Patch ('/items/:id', ...);
THorse.Delete('/items/:id', ...);
THorse.Head  ('/items/:id', ...);
THorse.Query ('/search',    ...);
THorse.All   ('/items',     ...);
```

- `THorse.All` registra a rota para **qualquer** método.
- `THorse.Query` registra o verbo `QUERY`, um método customizado suportado pelo Horse.
- O roteamento por método é exato: um `THorse.Get` só casa com requisições `GET` naquele caminho. Um método errado num caminho conhecido devolve **405 Method Not Allowed**; um caminho desconhecido devolve **404 Not Found**.

Internamente as rotas são guardadas por método, no enum `TMethodType` (unit `Horse.Commons`):

```pascal
type
  TMethodType = (mtAny, mtGet, mtPut, mtPost, mtHead, mtDelete, mtPatch, mtQuery);
```

O `mtAny` é o curinga usado por middlewares (`THorse.Use`) — casa com qualquer método. Os verbos `OPTIONS`, `TRACE` e `CONNECT` **não** estão no enum: eles roteiam como `mtAny` (casam apenas com middlewares curinga). É assim que o middleware `Horse.CORS` intercepta o `OPTIONS` do preflight. Se precisar discriminar pelo verbo cru dentro de um middleware, use `Req.Method: string`.

## Parâmetros de caminho

Use um segmento prefixado por `:` para capturar parte da URL:

```delphi
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);
```

- `GET /users/42` → `User: 42` (e `Req.Params['id'] = '42'`)
- `GET /users/` → `404`
- `GET /users` → `404`

Vários parâmetros no mesmo caminho funcionam da mesma forma:

```delphi
THorse.Get('/teams/:teamId/members/:memberId',
  procedure(Req: THorseRequest; Res: THorseResponse)
  var
    T, M: string;
  begin
    T := Req.Params['teamId'];
    M := Req.Params['memberId'];
    Res.Send(Format('Team %s, member %s', [T, M]));
  end);
```

Parâmetros de caminho são sempre strings — converta você mesmo com `StrToInt`, `TryStrToInt` etc. Um segmento de parâmetro não pode ter dois `:` (`/users/:id:name` é inválido; use dois segmentos: `/users/:id/:name`).

## Query strings

Query strings são acessadas via `Req.Query`:

```delphi
// GET /search?name=Horse&category=framework
THorse.Get('/search',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Looking for ' + Req.Query['name'] + ' in ' + Req.Query['category']);
  end);
```

Chaves ausentes devolvem string vazia. Se precisar saber se a chave estava presente, use `Req.Query.TryGetValue` (devolve `False` quando ausente).

## Grupos de rotas

Agrupe rotas relacionadas sob um prefixo comum:

```delphi
THorse.Group.Prefix('/api/v1')
  .Get   ('/users',     ListUsers)
  .Post  ('/users',     CreateUser)
  .Get   ('/users/:id', GetUser)
  .Put   ('/users/:id', UpdateUser)
  .Delete('/users/:id', DeleteUser);
```

O código acima é idêntico a escrever `THorse.Get('/api/v1/users', ...)`, e assim por diante. Grupos podem ter middlewares próprios:

```delphi
THorse.Group
  .Use(JWT(SECRET))           // o middleware vale para tudo dentro do grupo
  .Prefix('/api/v1/admin')
  .Get ('/stats', GetStats)
  .Post('/audit', WriteAudit);
```

Para voltar ao `THorse` e continuar registrando rotas fora do grupo, use `.&End`:

```delphi
THorse.Group.Prefix('/api/v1')
  .Get('/users', ListUsers)
  .&End
  .Get('/ping', DoPing);   // rota fora do grupo
```

Grupos também servem para montar sub-recursos sem duplicação — útil para versionar a API:

```delphi
procedure RegisterUsersRoutes(const AGroup: IHorseCoreGroup<THorseCore>);
begin
  AGroup
    .Get   ('',     ListUsers)
    .Post  ('',     CreateUser)
    .Get   ('/:id', GetUser);
end;

// No programa principal:
RegisterUsersRoutes(THorse.Group.Prefix('/api/v1/users'));
RegisterUsersRoutes(THorse.Group.Prefix('/api/v2/users'));
```

## Rota fluente (`THorse.Route`)

Quando vários verbos compartilham o mesmo caminho, use a sintaxe fluente:

```delphi
THorse.Route('/reports')
  .Get([AuthMiddleware, LoggerMiddleware], GetReportsHandler)
  .Post([AuthMiddleware], PostReportHandler);
```

## Middlewares por rota

Passe um array de middlewares (`array of THorseCallback`) para aplicar verificações só a um endpoint:

```delphi
THorse.Get('/admin/dashboard', [AuthMiddleware, LoggerMiddleware],
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Admin Dashboard');
  end);
```

Middlewares de rota executam depois dos middlewares globais e dos middlewares de grupo, imediatamente antes do handler final da rota. Middlewares globais e com escopo de caminho são registrados com `THorse.Use`:

```delphi
THorse.Use(MyLogger);            // toda requisição passa pelo logger
THorse.Use('/api', RequireAuth); // só /api/* exige autenticação
```

Veja [Usando middlewares](middlewares/using-middlewares.md) para o modelo completo.

## Parâmetros opcionais e regex

### Parâmetro opcional

Adicionando `?` ao final de um parâmetro (`:id?`), o Horse aceita a URL com ou sem aquele segmento:

```delphi
THorse.Get('/users/:id?',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    if Req.Params.Items['id'].IsEmpty then
      Res.Send('Listing all users')
    else
      Res.Send('Retrieving user ' + Req.Params.Items['id']);
  end);
```

- `GET /users/123` → casa; devolve `Retrieving user 123`
- `GET /users` → casa; devolve `Listing all users` (`Req.Params.Items['id'] = ''`)

### Restrição por expressão regular

Passe um padrão regex entre parênteses logo após o nome do parâmetro para restringir o que ele aceita:

```delphi
// Esta rota só casa se o parâmetro 'id' contiver apenas dígitos decimais
THorse.Get('/users/:id(\d+)',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('Numeric user: ' + Req.Params.Items['id']);
  end);
```

- `GET /users/456` → casa; devolve `Numeric user: 456`
- `GET /users/john` → não casa com a restrição (segue para outras rotas ou devolve `404 Not Found`)

### Precedência

Quando várias rotas poderiam casar com a mesma URL, o motor resolve por especificidade, da mais específica para a mais genérica:

1. **Rota estática exata:** `GET /users/new`
2. **Rota paramétrica com regex:** `GET /users/:id(\d+)`
3. **Rota paramétrica ou opcional:** `GET /users/:id?`

> **Nota:** em testes de runtime com o Horse 3.3.16, a precedência estática × paramétrica se confirma (a rota estática vence nos dois roteadores), e rotas regex funcionam isoladamente nos dois roteadores. Mas quando um parâmetro opcional (`:id?`) e um regex (`:id(\d+)`) coexistem para o mesmo prefixo, o opcional vence para valores numéricos nos dois roteadores, independentemente da ordem de registro. Na prática, não confie na precedência regex × opcional: prefira prefixos distintos ou um único estilo de parâmetro para o mesmo prefixo.

## Regras de casamento

- **Case-insensitive por padrão** — `THorse.CaseSensitive` é `False` desde a versão 3.3.0: `/Users` e `/users` casam com a mesma rota. Defina `THorse.CaseSensitive := True` para tratá-las como rotas distintas. Quando `False`, o casamento dobra apenas letras ASCII; texto UTF-8 não-ASCII deve ser registrado e requisitado com a mesma grafia (`/AÇÃO` e `/ação` não são consideradas iguais).
- **Sem normalização de barra final:** `/users` e `/users/` são rotas diferentes. Decida a convenção do projeto e mantenha-a.
- **Rota duplicada é erro** — registrar `/users/:id` duas vezes sob o mesmo método levanta uma exceção (`Duplicate route detected: [GET] /users/:id`). Em modo case-insensitive, `/users/:id` e `/Users/:id` resolvem para a mesma rota e o primeiro registro vence silenciosamente, sem erro.

## Roteador Radix (opcional, alta performance)

O roteador padrão (`THorseRouterTree`) resolve caminhos em tempo linear, varrendo as rotas em sequência. Para aplicações com centenas de rotas, o Horse oferece um motor opcional baseado em árvore de prefixos (Radix Tree), que resolve URLs em tempo proporcional ao tamanho do caminho, independentemente da quantidade de rotas.

Ative-o com `THorse.UseRadixRouter` **antes** de registrar qualquer rota:

```delphi
begin
  THorse.UseRadixRouter;

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

Parâmetros opcionais (`:id?`) e regex (`:id(\d+)`) funcionam nos dois roteadores, com a mesma precedência.

## Veja também

- [Roteamento básico](basic-routing.md) — a sintaxe mínima de rotas.
- [Requisição e resposta](guide/request-response.md) — o que fazer dentro do callback.
- [Usando middlewares](middlewares/using-middlewares.md) — `THorse.Use`, o `Next` e a ordem de registro.
- [Roteador, grupos e rotas](api/routing.md) — a referência normativa dos tipos de roteamento.

--8<-- "includes/abbreviations.md"
