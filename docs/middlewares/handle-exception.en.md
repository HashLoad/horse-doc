---
title: Handle Exception
type: iniciante
order: 1
---

# Handle Exception

**[Handle Exception](https://github.com/HashLoad/handle-exception)** is Horse's exception-handling middleware: it catches exceptions raised in the handler (or in the middlewares inside it) and turns them into a standardized JSON response, instead of letting the client receive a generic `500`. It does not replace the `try/except` in your code — it is the chain's last safety net — and it does not handle framework control exceptions such as `EHorseCallbackInterrupted`.

- **Version:** 0.2.1
- **Repository:** [HashLoad/handle-exception](https://github.com/HashLoad/handle-exception)
- **License:** MIT

## ⭕ Prerequisites

[Jhonson](jhonson.md) — Jhonson is Horse's JSON middleware and serializes the error response.

_Note: if you use Boss (the dependency manager for Delphi), Jhonson is installed automatically when you install handle-exception._

## ⚙️ Installation

You can install it easily with [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install handle-exception
```

Or, if you prefer to install it manually, add the folder to your project under _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../handle-exception/src
```

## ✔️ Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Minimal example

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Jhonson, // This unit is necessary
      Horse.HandleException, // This unit is necessary
      System.JSON;

    begin
      // Necessary to add the middlewares to Horse:
      THorse
        .Use(Jhonson) // It must come before Handle Exception
        .Use(HandleException);

      THorse.Post('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          // Manage your exceptions:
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
      Horse.Jhonson, // This unit is necessary
      Horse.HandleException, // This unit is necessary
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      // Manage your exceptions:
      raise EHorseException.New.Error('My Error!');
    end;

    begin
      // Necessary to add the middlewares to Horse:
      THorse
        .Use(Jhonson) // It must come before Handle Exception
        .Use(HandleException);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuration — intercepting the exception

The middleware accepts an optional interception callback, which runs before the error response is sent. With it you can log the exception or decide not to send any response at all:

```delphi
uses
  Horse.HandleException;

begin
  THorse
    .Use(Jhonson)
    .Use(HandleException(
      procedure(const E: Exception; const Req: THorseRequest; const Res: THorseResponse; var ASendException: Boolean)
      begin
        WriteLn('Caught exception: ' + E.Message);
        // ASendException := False; // do not send the error response
      end));

  THorse.Listen(9000);
end.
```

In Lazarus the callback is a plain procedure (not anonymous) with the same signature — `TInterceptExceptionCallback` is a `procedure` in FPC and a `reference to procedure` in Delphi.

| Option | Description | Default |
| ----- | --------- | ------ |
| `HandleException()` | No interception: the error response is always sent | Sends the response |
| `HandleException(ACallback)` | Interception callback `(E, Req, Res, var ASendException)` | — |

## How it works — the error response format

The response format comes from the source (`Horse.HandleException.pas`); the README does not document it:

- **`EHorseException`** → the response is the exception's own JSON (`EHorseException.ToJSON`), with the status set on it. The other fluent methods of `EHorseException` (status, type, title, code, detail) are in the errors reference: [Errors and HTTP status](../api/errors.md).
- **Any other exception** → the response is `{"error": "<exception message>"}`. The status is `500 Internal Server Error`, unless the response already has a status `>= 400` — in that case, the current status is kept.
- **`EHorseCallbackInterrupted`** → not handled: the exception is re-raised, and the chain ends silently, as if the middleware were not there.

## Order in the chain — mandatory

`Jhonson` **must be registered before `HandleException`**:

```delphi
THorse
  .Use(Jhonson) // before
  .Use(HandleException);
```

Without Jhonson before it, the error response is not serialized as JSON. See [Using middlewares](using-middlewares.md) and [Middlewares in Horse](middlewares.md).

## ⚠️ Warnings

- Repository link: [https://github.com/HashLoad/handle-exception](https://github.com/HashLoad/handle-exception).
- If you have any suggestions, send a **Pull Request**.
- `Handle Exception` is free and open source, licensed under the [MIT License](https://github.com/HashLoad/handle-exception/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
