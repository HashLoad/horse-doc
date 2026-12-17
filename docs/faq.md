---
title: Perguntas frequentes
type: iniciante
order: 1
---

# Perguntas frequentes

## O que é o Horse?

O **Horse** é um framework web rápido e minimalista para construção de API REST, inspirado no [Express](https://expressjs.com/) do Node.js e compatível com **Delphi** e **Lazarus**. Sua arquitetura é modular: a aplicação contém apenas os recursos essenciais, acoplados por meio de [middlewares](middlewares/middlewares.md).

## Como instalo o Horse?

Pelo [Boss](https://github.com/HashLoad/boss), o gerenciador de dependências para Delphi e Lazarus:

```sh
boss init
boss install horse
```

Veja o passo a passo completo na página de [Instalação](installation.md).

## Quais versões do Delphi e do Lazarus são suportadas?

A versão mínima compatível é o **Delphi XE7** — todas as versões superiores funcionam. Para o Lazarus, recomenda-se sempre usar a última versão disponível, pois a IDE é gratuita e a atualização não tem custo.

## Em qual porta o servidor escuta por padrão?

Na porta **9000**, em todas as interfaces (`0.0.0.0`). Para mudar, informe a porta no `Listen`:

```delphi
THorse.Listen(8080);
```

Você também pode informar o host: `THorse.Listen(8080, '127.0.0.1')`.

## Como sei qual versão do Horse estou usando?

```delphi
WriteLn(THorse.Version); // ex.: 3.3.16
```

## Como trabalho com JSON?

Com o middleware oficial **Jhonson** (`boss install jhonson`). Registre-o antes das rotas e leia o corpo da requisição como objeto JSON:

```delphi
uses
  Horse,
  Horse.Jhonson,
  System.JSON;

begin
  THorse.Use(Jhonson);

  THorse.Post('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    var
      LBody: TJSONObject;
    begin
      LBody := Req.Body<TJSONObject>;
      Res.Send<TJSONObject>(LBody);
    end);

  THorse.Listen(9000);
end.
```

Sem o Jhonson, `Req.Body` devolve o corpo como string.

## Como leio parâmetros da rota e da query string?

Parâmetros de rota usam `:nome` no caminho e são lidos em `Req.Params`:

```delphi
THorse.Get('/users/:id',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Send('User: ' + Req.Params['id']);
  end);
```

`GET /users/42` responde `User: 42`. Parâmetros de caminho são sempre strings — converta com `StrToInt`, `TryStrToInt` etc.

Valores da query string (`?nome=ana`) são lidos em `Req.Query`:

```delphi
Res.Send('Olá, ' + Req.Query['nome']);
```

## Por que recebo 404 ou 405?

- **404 Not Found**: nenhum caminho registrado corresponde à URL pedida.
- **405 Method Not Allowed**: o caminho existe, mas não para o método usado (por exemplo, `POST` em uma rota registrada só com `GET`). A resposta inclui o header `Allow` com os métodos aceitos naquele caminho.

## Como trato erros nas rotas?

Lance um `EHorseException` para devolver um erro em JSON com o status que você escolher:

```delphi
raise EHorseException.New
  .Error('Usuário não encontrado')
  .Status(THTTPStatus.NotFound);
```

O cliente recebe um JSON com o erro e o status 404. Qualquer outra exceção não tratada vira um **500 Internal Server Error** genérico — a mensagem original não é enviada ao cliente. Para centralizar o tratamento, registre um manipulador global com `THorse.OnError` ou use o middleware [Handle Exception](middlewares/handle-exception.md). Veja [Usando middlewares](middlewares/using-middlewares.md#manipulador-global-de-erros-onerror).

## O que é um middleware e como uso?

Um middleware é um procedimento que recebe a requisição, a resposta e um `Next`, e roda antes (ou ao redor) do handler da rota — serve para autenticação, log, CORS, parse de JSON e outras preocupações transversais. Registre com `THorse.Use(...)` para todas as rotas, com `.Use(...)` em um grupo, ou como array na própria rota. Veja [Usando middlewares](middlewares/using-middlewares.md) e [Escrevendo middlewares](middlewares/writing-middlewares.md).

## Como sirvo arquivos estáticos?

O núcleo do Horse envia um arquivo por vez com `Res.SendFile` (exibir) ou `Res.Download` (baixar). Para expor uma pasta inteira — um site estático, por exemplo — use um middleware da comunidade. Veja [Arquivos estáticos](static-files.md).

## Posso rodar o Horse como serviço do Windows, no Apache ou no IIS?

Sim. O mesmo código de rotas pode ser empacotado de várias formas, mudando apenas o tipo de projeto e os defines de compilação:

| Forma              | Define           |
| ------------------ | ---------------- |
| Console (padrão)   | —                |
| VCL                | `HORSE_VCL`      |
| Windows Service    | `HORSE_DAEMON`   |
| Daemon Linux       | `HORSE_DAEMON`   |
| Apache (módulo)    | `HORSE_APACHE`   |
| IIS (ISAPI)        | `HORSE_ISAPI`    |
| CGI                | `HORSE_CGI`      |
| FastCGI            | `HORSE_FCGI`     |

## Qual provedor HTTP o Horse usa?

O transporte HTTP (quem abre o socket e entrega as requisições aos handlers) é o **provedor**. O padrão depende do compilador: **Indy** no Delphi e **fphttpserver** no FPC. Para alta concorrência, dá para trocar o transporte por define de compilação — por exemplo, `HORSE_PROVIDER_EPOLL` (Linux), `HORSE_PROVIDER_IOCP` (Windows), `HORSE_PROVIDER_HTTPSYS` (Windows, via http.sys do sistema), `HORSE_PROVIDER_CROSSSOCKET` ou `HORSE_PROVIDER_MORMOT`. O código dos handlers não muda: o mesmo handler roda em qualquer provedor.

## O Horse é thread-safe?

Cada requisição é processada por uma única thread do início ao fim — dentro de um handler ou middleware você não precisa de locks. Mas o estado **compartilhado entre requisições** (contadores, caches, listas globais) precisa de proteção explícita (`TCriticalSection`, `TMonitor` etc.), porque requisições diferentes rodam em threads diferentes dependendo do provedor.

## Onde peço ajuda ou reporto um bug?

- Dúvidas e suporte da comunidade: canal do Telegram [@hashload](https://t.me/hashload).
- Bugs e sugestões no framework: [issues do repositório Horse](https://github.com/HashLoad/horse/issues).
- Bugs e sugestões nesta documentação: [issues do repositório horse-doc](https://github.com/HashLoad/horse-doc/issues).

--8<-- "includes/abbreviations.md"
