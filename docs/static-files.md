---
title: Arquivos estáticos
type: iniciante
order: 1
---

# Arquivos estáticos

O **Horse** não tem um middleware próprio para servir uma pasta inteira de arquivos estáticos — não existe um equivalente direto ao `express.static` do Express no núcleo do framework. O que o núcleo oferece são métodos de resposta para enviar **um arquivo por vez** a partir de uma rota. Para servir uma pasta inteira (um site estático, por exemplo), use um dos middlewares da comunidade listados ao final desta página.

## Enviando um arquivo com `Res.SendFile`

O método `Res.SendFile(AFileName)` abre o arquivo, detecta o `Content-Type` pela extensão e o envia ao cliente com `Content-Disposition: inline` (o navegador exibe o arquivo quando souber como fazê-lo). Se o arquivo não existir, é levantada uma exceção — trate-a com o [Handle Exception](middlewares/handle-exception.md) ou com o [manipulador global de erros](middlewares/using-middlewares.md#manipulador-global-de-erros-onerror).

## 🤙 Exemplos de Uso

=== "Delphi"

    ```delphi
    uses
      Horse;

    begin
      // GET /manual -> devolve o arquivo manual.pdf
      THorse.Get('/manual',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.SendFile('public/manual.pdf');
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      Horse;

    procedure GetManual(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.SendFile('public/manual.pdf');
    end;

    begin
      // GET /manual -> devolve o arquivo manual.pdf
      THorse.Get('/manual', GetManual);

      THorse.Listen(9000);
    end.
    ```

Se quiser informar o `Content-Type` manualmente em vez de deixar o Horse detectar pela extensão, passe-o como segundo parâmetro:

```delphi
Res.SendFile('public/relatorio.csv', 'text/csv');
```

## Forçando o download com `Res.Download`

O `Res.Download(AFileName)` funciona como o `SendFile`, mas envia o arquivo com `Content-Disposition: attachment` — o navegador baixa o arquivo em vez de tentar exibi-lo:

```delphi
THorse.Get('/relatorio',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Download('public/relatorio.pdf');
  end);
```

## Servindo HTML com `Res.Render`

Para devolver um arquivo `.html` pronto, use o `Res.Render(AFileName)`, que é um `SendFile` com `Content-Type` fixo em `text/html`:

```delphi
THorse.Get('/',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  begin
    Res.Render('public/index.html');
  end);
```

## Servindo um arquivo a partir de um stream

Quando o arquivo não está no disco — foi gerado em memória, veio de um banco de dados ou de outro serviço — envie-o como stream com `Res.Send(AStream)`. O Horse assume a posse do stream (libera-o depois de copiar o conteúdo) e usa `application/octet-stream` como `Content-Type` padrão, a menos que você defina outro com `Res.ContentType`:

```delphi
THorse.Get('/exportar',
  procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
  var
    LStream: TMemoryStream;
  begin
    LStream := TMemoryStream.Create;
    // ... preencha o stream ...
    Res.Send(LStream).ContentType('text/csv');
  end);
```

O middleware oficial [horse-octet-stream](https://github.com/HashLoad/horse-octet-stream) (`boss install horse-octet-stream`) existe justamente para esse caso — veja a página [Middlewares](middlewares/middlewares.md). Com ele registrado (`THorse.Use(OctetStream)`), o mesmo exemplo pode usar `Res.Send<TStream>(LStream)`.

## Servindo uma pasta inteira (site estático)

Para expor todos os arquivos de uma pasta — um site estático com `index.html`, CSS, JavaScript e imagens — use um middleware da comunidade. A **HashLoad** não dá suporte a esses middlewares; consulte o repositório de cada um para detalhes.

### horse-server-static (CachopaWeb)

Serve os arquivos da pasta informada na raiz do servidor. Quando a URL termina com `/` ou aponta para uma pasta, procura um arquivo `index.*` dentro dela. Se o arquivo não existir, levanta uma exceção (`File not found`) em vez de passar a requisição adiante — ou seja, registre-o **depois** das suas rotas de API, ou combine-o com um tratamento de erro.

#### Instalação

```sh
boss install github.com/cachopaweb/horse-server-static
```

#### Exemplo de uso

```delphi
uses
  Horse,
  Horse.ServerStatic;

begin
  THorse.Use(ServerStatic('public'));

  THorse.Get('/ping',
    procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
    begin
      Res.Send('pong');
    end);

  THorse.Listen(9000);
end.
```

Com a pasta `public/` ao lado do executável, `http://localhost:9000/index.html`, `http://localhost:9000/css/style.css` e `http://localhost:9000/imagem.jpg` passam a responder com os arquivos correspondentes. Requisições sem extensão no caminho (como `/ping`) seguem normalmente para as rotas.

### horse-staticfiles (CarlosHe)

Mapeia um prefixo de URL para uma pasta no disco e serve o arquivo correspondente. Quando o caminho é uma pasta (ou está vazio), procura um dos arquivos padrão informados — por exemplo, `index.html`.

#### Instalação

```sh
boss install github.com/CarlosHe/horse-staticfiles
```

#### Exemplo de uso

> Atenção ao prefixo: o middleware usa o caminho completo da URL (sem a barra inicial) para montar o caminho do arquivo — montar num prefixo **não** remove o prefixo. Com `THorse.Use('/static', HorseStaticFile('.\static', ...))`, a URL `/static/app.js` seria procurada em `.\static\static\app.js`. Monte na raiz, como abaixo, ou aponte a pasta raiz para `.` se quiser manter o prefixo `/static`.

```delphi
uses
  Horse,
  Horse.StaticFiles;

begin
  THorse.Use(HorseStaticFile('.\static', ['index.html']));
  THorse.Listen;
end.
```

Com a pasta `static/` ao lado do executável, `http://localhost:9000/index.html` e `http://localhost:9000/app.js` passam a responder com os arquivos correspondentes.

## ✔️ Compatibilidade

| Opção                                             | Delphi               | Lazarus                    |
| ------------------------------------------------- | -------------------- | -------------------------- |
| `Res.SendFile` / `Res.Download` / `Res.Render`    | &nbsp;&nbsp;&nbsp;✔️ | &nbsp;&nbsp;&nbsp;&nbsp;✔️ |
| `Res.Send(TStream)` + horse-octet-stream          | &nbsp;&nbsp;&nbsp;✔️ | &nbsp;&nbsp;&nbsp;&nbsp;✔️ |
| horse-server-static                               | &nbsp;&nbsp;&nbsp;✔️ | &nbsp;&nbsp;&nbsp;&nbsp;❌ |
| horse-staticfiles                                 | &nbsp;&nbsp;&nbsp;✔️ | &nbsp;&nbsp;&nbsp;&nbsp;❌ |

## ⚠️ Avisos

- Nunca monte o caminho do arquivo diretamente a partir de um parâmetro da URL sem validar: um caminho como `../../senhas.txt` pode vazar arquivos fora da pasta pública. Valide o caminho (por exemplo, com `ExpandFileName` e conferindo se o resultado continua dentro da pasta permitida) antes de chamar `SendFile` ou `Download`.
- Arquivos grandes são lidos em memória durante o envio; para downloads pesados, prefira o envio por stream.
- Links para os repositórios: [horse-server-static](https://github.com/CachopaWeb/horse-server-static) e [horse-staticfiles](https://github.com/CarlosHe/horse-staticfiles).
- Caso tenha alguma sugestão, envie um **Pull Request**.

--8<-- "includes/abbreviations.md"
