---
title: Horse Compression
type: iniciante
order: 1
---

# Horse Compression

O **[Horse Compression](https://github.com/HashLoad/horse-compression)** é o middleware que comprime o conteúdo da resposta antes de enviá-lo ao cliente. Ele não escolhe o algoritmo sozinho: a compressão só acontece se o cliente enviar o header `Accept-Encoding` com `deflate` ou `gzip`. A economia é grande em respostas JSON volumosas — e o custo é um pouco mais de CPU por requisição.

- **Versão:** 1.1.15
- **Repositório:** [HashLoad/horse-compression](https://github.com/HashLoad/horse-compression)
- **Licença:** MIT

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-compression
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-compression/src
```

## ✔️ Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## ☑️ Tipos de compressão

Atualmente, o middleware está preparado para compactar os dados usando DEFLATE e GZIP.

| Tipo | Delphi | Lazarus |
| ---- | ------ | ------- |
| DEFLATE | ✔️ | ✔️ |
| GZIP | ✔️ | ❌ |

> **Nota:** a tabela acima é a do README do middleware. No fonte atual (`Horse.Compression.pas`, branch `master`) já existe uma implementação de GZIP para FPC (header GZIP + deflate cru + CRC32, conforme a RFC 1952) — o README pode estar desatualizado. Até a confirmação dos mantenedores, considere GZIP no Lazarus como não suportado.

## 🤙 Exemplo mínimo

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Jhonson,
      Horse.Compression, // Esta unit é necessária
      System.JSON;

    begin
      THorse
        .Use(Compression()) // Tem que ser antes do Jhonson
        .Use(Jhonson);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        var
          I: Integer;
          LPong: TJSONArray;
        begin
          LPong := TJSONArray.Create;
          for I := 0 to 1000 do
            LPong.Add(TJSONObject.Create(TJSONPair.Create('ping', 'pong')));
          Res.Send(LPong);
        end);

      THorse.Listen(9000);
    end.
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      {$IFDEF UNIX}{$IFDEF UseCThreads}
      cthreads,
      {$ENDIF}{$ENDIF}
      Horse,
      Horse.Jhonson,
      Horse.Compression, // Esta unit é necessária
      fpjson,
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      I: Integer;
      LPong: TJSONArray;
      LJson: TJSONObject;
    begin
      LPong := TJSONArray.Create;
      for I := 0 to 1000 do
      begin
        LJson := TJSONObject.Create;
        LJson.Add('ping', 'pong');
        LPong.Add(LJson);
      end;
      Res.Send<TJSONArray>(LPong);
    end;

    begin
      THorse
        .Use(Compression()) // Tem que ser antes do Jhonson
        .Use(Jhonson);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuração — o limite de compressão

A única opção é o *threshold* em bytes:

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `Compression(threshold)` | Tamanho mínimo da resposta (em bytes) para comprimir | `1024` |

```delphi
// Você pode definir o limite de compressão:
THorse.Use(Compression(1024));
```

Por padrão, respostas com **1024 bytes ou menos não são comprimidas** — comprimir respostas pequenas não vale o custo de CPU e pode até deixá-las maiores.

## 🚀 Estatísticas

Usando o middleware, a resposta foi aproximadamente 67 vezes menor. Os dados foram coletados por meio do projeto disponível na pasta [samples (delphi)](https://github.com/HashLoad/horse-compression/tree/master/samples/delphi).

| Propriedade | Sem o middleware | Com o middleware |
| ----------- | ---------------- | ---------------- |
| Tempo (ms) | 108 | 126 |
| Tamanho (bytes) | 15.770 | 236 |

## Ordem na cadeia — obrigatória

O `Compression` **tem que ser registrado antes do `Jhonson`**:

```delphi
THorse
  .Use(Compression()) // antes
  .Use(Jhonson);
```

Se a ordem for invertida, a compressão não acontece — o middleware age sobre a resposta depois do `Next()`, e precisa envolver o Jhonson para comprimir o corpo já serializado. Veja [Usando middlewares](using-middlewares.md) e [Middlewares no Horse](middlewares.md).

## ⚠️ Avisos

- Link para o repositório: [https://github.com/HashLoad/horse-compression](https://github.com/HashLoad/horse-compression).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Horse Compression` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-compression/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
