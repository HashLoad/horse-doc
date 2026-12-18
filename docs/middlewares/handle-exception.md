---
title: Handle Exception
type: iniciante
order: 1
---

# Handle Exception

O **[Handle Exception](https://github.com/HashLoad/handle-exception)** é o middleware de tratamento de exceções do Horse: ele captura as exceções lançadas no handler (ou nos middlewares internos a ele) e as transforma numa resposta JSON padronizada, em vez de deixar o cliente receber um `500` genérico. Ele não substitui o `try/except` do seu código — é a última rede de segurança da cadeia — e não trata exceções de controle do framework, como `EHorseCallbackInterrupted`.

- **Versão:** 0.2.1
- **Repositório:** [HashLoad/handle-exception](https://github.com/HashLoad/handle-exception)
- **Licença:** MIT

## ⭕ Pré-requisitos

[Jhonson](jhonson.md) — o Jhonson é o middleware de JSON do Horse e serializa a resposta de erro.

_Obs: se você usa o Boss (gerenciador de dependências para Delphi), o Jhonson será instalado automaticamente ao instalar o handle-exception._

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install handle-exception
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../handle-exception/src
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
      Horse.HandleException, // Esta unit é necessária
      System.JSON;

    begin
      // Necessário para adicionar os Middlewares no Horse:
      THorse
        .Use(Jhonson) // Tem que ser antes do Handle Exception
        .Use(HandleException);

      THorse.Post('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          // Gerencie suas exceções:
          raise EHorseException.New.Error('My Error!');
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
      Horse.Jhonson, // Esta unit é necessária
      Horse.HandleException, // Esta unit é necessária
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      // Gerencie suas exceções:
      raise EHorseException.New.Error('My Error!');
    end;

    begin
      // Necessário para adicionar os Middlewares no Horse:
      THorse
        .Use(Jhonson) // Tem que ser antes do Handle Exception
        .Use(HandleException);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuração — interceptando a exceção

O middleware aceita um callback opcional de interceptação, que roda antes da resposta de erro ser enviada. Com ele você pode logar a exceção ou decidir não enviar resposta nenhuma:

```delphi
uses
  Horse.HandleException;

begin
  THorse
    .Use(Jhonson)
    .Use(HandleException(
      procedure(const E: Exception; const Req: THorseRequest; const Res: THorseResponse; var ASendException: Boolean)
      begin
        WriteLn('Exceção capturada: ' + E.Message);
        // ASendException := False; // não enviar a resposta de erro
      end));

  THorse.Listen(9000);
end.
```

No Lazarus o callback é um procedimento comum (não anônimo), com a mesma assinatura — `TInterceptExceptionCallback` é `procedure` no FPC e `reference to procedure` no Delphi.

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `HandleException()` | Sem interceptação: a resposta de erro é sempre enviada | Envia a resposta |
| `HandleException(ACallback)` | Callback de interceptação `(E, Req, Res, var ASendException)` | — |

## Como funciona — o formato da resposta de erro

O formato da resposta vem do fonte (`Horse.HandleException.pas`); o README não o documenta:

- **`EHorseException`** → a resposta é o JSON da própria exceção (`EHorseException.ToJSON`), com o status definido nela. Os demais métodos fluentes de `EHorseException` (status, tipo, título, código, detalhe) estão na referência de erros: [Erros e status HTTP](../api/errors.md).
- **Qualquer outra exceção** → a resposta é `{"error": "<mensagem da exceção>"}`. O status é `500 Internal Server Error`, exceto se a resposta já tiver um status `>= 400` — nesse caso, o status atual é mantido.
- **`EHorseCallbackInterrupted`** → não é tratada: a exceção é relançada, e a cadeia termina silenciosamente, como sem o middleware.

## Ordem na cadeia — obrigatória

O `Jhonson` **tem que ser registrado antes do `HandleException`**:

```delphi
THorse
  .Use(Jhonson) // antes
  .Use(HandleException);
```

Sem o Jhonson antes, a resposta de erro não é serializada em JSON. Veja [Usando middlewares](using-middlewares.md) e [Middlewares no Horse](middlewares.md).

## ⚠️ Avisos

- Link para o repositório: [https://github.com/HashLoad/handle-exception](https://github.com/HashLoad/handle-exception).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Handle Exception` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/handle-exception/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
