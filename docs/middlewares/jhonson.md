---
title: Jhonson
type: iniciante
order: 1
---

# Jhonson

O **[Jhonson](https://github.com/HashLoad/jhonson)** é o middleware que faz o parse do corpo JSON da requisição e o expõe tipado. Sem ele, `Req.Body` é só uma string; com ele, `Req.Body<TJSONObject>` devolve o JSON já parseado e `Res.Send<TJSONObject>` envia JSON. Ele não é um parser JSON genérico para usar fora do Horse — é o dono do JSON dentro do ciclo da requisição — e é pré-requisito de quase todo o resto: outros middlewares (como o Handle Exception e o Horse Compression) dependem dele e da ordem em que ele é registrado.

- **Versão:** 1.2.5
- **Repositório:** [HashLoad/jhonson](https://github.com/HashLoad/jhonson) — repositório próprio; **não** vive no núcleo do Horse.
- **Licença:** MIT

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install jhonson
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../jhonson/src
```

## ✔️ Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Exemplo mínimo

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Jhonson, // Esta unit é necessária
      System.JSON;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(Jhonson());

      THorse.Post('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        var
          LBody: TJSONObject;
        begin
          // Req.Body dá acesso ao conteúdo da requisição em formato de string.
          // Com o middleware Jhonson, obtemos o conteúdo da requisição em formato JSON:
          LBody := Req.Body<TJSONObject>;
          Res.Send<TJSONObject>(LBody);
        end);

      THorse.Listen(9000);
    end;
    ```

=== "Lazarus"

    ```pascal
    {$MODE DELPHI}{$H+}

    uses
      {$IFDEF UNIX}{$IFDEF UseCThreads}
      cthreads,
      {$ENDIF}{$ENDIF}
      Horse,
      Horse.Jhonson, // Esta unit é necessária
      fpjson,
      SysUtils;

    procedure PostPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      LBody: TJSONObject;
    begin
      // Req.Body dá acesso ao conteúdo da requisição em formato de string.
      // Com o middleware Jhonson, obtemos o conteúdo da requisição em formato JSON:
      LBody := Req.Body<TJSONObject>;
      Res.Send<TJSONObject>(LBody);
    end;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(Jhonson);

      THorse.Post('/ping', PostPing);

      THorse.Listen(9000);
    end.
    ```

Note a diferença de chamada entre os compiladores: no Delphi é `Jhonson()` (chamada da função); no Lazarus é `THorse.Use(Jhonson)` sem parênteses (referência à função).

## ⚙️ Configuração

A única opção é o charset, opcional:

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `Jhonson(ACharset)` | Charset usado no parse do corpo JSON (ex.: `'UTF-8'`) | Charset padrão do Horse |

```delphi
// Especificar o charset na hora de adicionar o middleware no Horse:
THorse.Use(Jhonson('UTF-8'));
```

## Ordem na cadeia

O Jhonson deve ser registrado **antes** de qualquer middleware ou handler que leia `Req.Body<T>` — em geral, logo no início do startup, depois do `HandleException`/`Logger`/`CORS` e antes do `JWT`. Duas regras de ordem o envolvem diretamente:

- **`Compression` antes do `Jhonson`** — veja [Horse Compression](horse-compression.md).
- **`Jhonson` antes do `HandleException`** — o tratamento de exceções depende do Jhonson para serializar a resposta de erro; veja [Handle Exception](handle-exception.md).

## ⚠️ Avisos

- Link para o repositório: [https://github.com/HashLoad/jhonson](https://github.com/HashLoad/jhonson).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Jhonson` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/jhonson/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
