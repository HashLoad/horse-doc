---
title: Octet Stream
type: iniciante
order: 1
---

# Octet Stream

O **[Octet Stream](https://github.com/HashLoad/horse-octet-stream)** é o middleware para trabalhar com **streams** em suas APIs: enviar arquivos como resposta (`Res.Send<TStream>`) e receber corpos binários. Ele não é um servidor de arquivos estáticos — para servir uma pasta inteira, veja [Arquivos estáticos](../static-files.md) — e sim a forma de devolver (ou receber) um stream dentro de uma rota.

- **Versão:** 1.9.13
- **Repositório:** [HashLoad/horse-octet-stream](https://github.com/HashLoad/horse-octet-stream)
- **Licença:** MIT

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-octet-stream
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-octet-stream/src
```

## ✔️ Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Exemplo mínimo — enviando um arquivo

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.OctetStream, // Esta unit é necessária
      System.Classes,
      System.SysUtils;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(OctetStream);

      THorse.Get('/stream',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        var
          LStream: TFileStream;
        begin
          // Agora você pode enviar seu stream:
          LStream := TFileStream.Create(ExtractFilePath(ParamStr(0)) + 'horse.pdf', fmOpenRead);
          Res.Send<TStream>(LStream);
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
      Horse.OctetStream, // Esta unit é necessária
      SysUtils,
      Classes;

    procedure GetStream(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    var
      LStream: TFileStream;
    begin
      // Agora você pode enviar seu stream:
      LStream := TFileStream.Create(ExtractFilePath(ParamStr(0)) + 'horse.pdf', fmOpenRead);
      Res.Send<TStream>(LStream).ContentType('application/pdf');
    end;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(OctetStream);

      THorse.Get('/stream', GetStream);

      THorse.Listen(9000);
    end.
    ```

No Lazarus o exemplo acrescenta `.ContentType('application/pdf')` ao envio.

## ⚙️ Configuração — `THorseOctetStreamConfig`

O arquivo `Horse.OctetStream.Config.pas` existe no fonte, mas o README não o menciona. A única opção confirmada no fonte é a lista de content-types aceitos na **recepção** de corpos binários:

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `THorseOctetStreamConfig.GetInstance.AcceptContentType` | Lista de `Content-Type` aceitos no upload (POST/PUT/PATCH). Adicione tipos com `.Add('...')` | `['application/octet-stream']` (adicionado automaticamente quando a lista está vazia) |

```delphi
uses
  Horse.OctetStream.Config;

begin
  THorseOctetStreamConfig.GetInstance.AcceptContentType.Add('application/pdf');
end;
```

## Como funciona

Depois do `Next()`, se a resposta contiver um `TStream`, o middleware o envia como corpo da resposta, com `Content-Type: application/octet-stream` (ou o tipo definido com `.ContentType(...)`) e o header `Content-Disposition: attachment`. Para controlar o nome do arquivo e a disposição, use `TFileReturn` (fonte: `Horse.OctetStream.pas`):

```delphi
Res.Send(TFileReturn.Create('relatorio.pdf', LStream, True)); // Inline = True → Content-Disposition: inline; filename="relatorio.pdf"
```

Com `Inline = False` (padrão), o header é `attachment; filename="relatorio.pdf"`.

No sentido inverso — **recebendo** um corpo binário —, em requisições `POST`, `PUT` ou `PATCH` cujo `Content-Type` esteja na lista `AcceptContentType`, o middleware lê todo o corpo e o disponibiliza em `Req.Body` como um `TMemoryStream`.

## Ordem na cadeia

O Octet Stream não depende de outros middlewares: registre-o antes das rotas que enviam ou recebem streams. Se a rota também usa Jhonson, lembre-se de que o Jhonson só faz parse de corpos JSON — os dois não conflitam, pois o Octet Stream só age sobre respostas com `TStream` e corpos com content-type da sua lista.

## ⚠️ Avisos

- Link para o repositório: [https://github.com/HashLoad/horse-octet-stream](https://github.com/HashLoad/horse-octet-stream).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `horse-octet-stream` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-octet-stream/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
