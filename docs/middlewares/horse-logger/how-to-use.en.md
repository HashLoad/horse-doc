---
title: Horse Logger
type: beginner
order: 1
---

# Horse Logger

The **[Horse Logger](https://github.com/HashLoad/horse-logger)** is the official middleware for **access logging** in your Horse APIs: for each request it records a log line with the method, the path, the response status, the execution time and other request and response information.

It is **only the logging engine** — the log destination (console, file, etc.) is plugged in through a **provider**. With no provider registered, the middleware has nowhere to send the logs.

> **Version:** 2.0.11 · **Repository:** [HashLoad/horse-logger](https://github.com/HashLoad/horse-logger) · **Default branch:** `lumberjack`

## Installation

You can install it easily with the [`boss install`](https://github.com/HashLoad/boss) command:

```sh
boss install horse-logger
```

Or, if you prefer to install it manually, just add the folder to your project, in _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-logger/src
```

## Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ✔️      |

## How it works

Horse Logger follows a **manager + providers** architecture:

1. **Register one or more providers** — each provider is a log destination. Registration happens on the manager, before starting the server:

    ```delphi
    THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());
    ```

2. **Register the middleware in Horse** — the manager callback is the middleware itself:

    ```delphi
    THorse.Use(THorseLoggerManager.HorseCallback);
    ```

3. **(Optional, but recommended) Handle logging failures** — if a provider fails while writing the log, the error does not bring the request down: it is delivered to the global `OnError` handler:

    ```delphi
    THorseLoggerManager.OnError := procedure(const AProvider: IHorseLoggerProvider; const AException: Exception)
      begin
        Writeln('Log Provider ' + AProvider.ClassName + ' failed: ' + AException.Message);
      end;
    ```

The middleware itself neither formats nor writes anything: the provider decides the log line format and where it goes, through its configuration (for example, `SetLogFormat`).

## Complete example

Example with the console provider — the same pattern applies to any provider, just swapping the registered class:

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Logger, // It's necessary to use the unit
      Horse.Logger.Manager,
      Horse.Logger.Provider.Contract,
      Horse.Logger.Provider.Console, // It's necessary to use the unit
      System.SysUtils;

    begin
      // Global handler for logging failures (optional, but recommended)
      THorseLoggerManager.OnError := procedure(const AProvider: IHorseLoggerProvider; const AException: Exception)
        begin
          Writeln('Log Provider ' + AProvider.ClassName + ' failed: ' + AException.Message);
        end;

      // Here you will define the provider that will be used.
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());

      // It's necessary to add the middleware in Horse:
      THorse.Use(THorseLoggerManager.HorseCallback);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('pong');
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
      Horse.Logger, // It's necessary to use the unit
      Horse.Logger.Manager,
      Horse.Logger.Provider.Console, // It's necessary to use the unit
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      // Here you will define the provider that will be used.
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());

      // It's necessary to add the middleware in Horse:
      THorse.Use(THorseLoggerManager.HorseCallback);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

The complete sample project is in the repository, at [`samples/console/ConsoleSample.dpr`](https://github.com/HashLoad/horse-logger/blob/lumberjack/samples/console/ConsoleSample.dpr).

## Official providers

| Provider | Destination | Delphi | Lazarus |
| -------- | ----------- | ------ | ------- |
| [Console](providers/console.md) | Prints the logs to the console | ✔️ | ✔️ |
| [File](providers/file.md) | Saves the logs to a physical file | ✔️ | ✔️ |

Each provider has its own page, with installation, log format and a complete example.

## Custom provider

To send logs to another destination, create a class that implements the `IHorseLoggerProvider` interface (unit `Horse.Logger.Provider.Contract`) and register it on the manager:

```delphi
THorseLoggerManager.RegisterProvider(TMyCustomLogProvider.Create);
```

The interface methods are not documented in the middleware README — the source of truth is the [`src/Horse.Logger.Provider.Contract.pas`](https://github.com/HashLoad/horse-logger/blob/lumberjack/src/Horse.Logger.Provider.Contract.pas) file in the repository.

## Warnings

- Link to the repository: [https://github.com/HashLoad/horse-logger](https://github.com/HashLoad/horse-logger).
- If you have any suggestions, send a **Pull Request**.
- `Horse Logger` is free and Open Source, licensed under the [MIT License](https://github.com/HashLoad/horse-logger/blob/lumberjack/LICENSE).

--8<-- "includes/abbreviations.md"
