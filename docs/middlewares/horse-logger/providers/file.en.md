---
title: File
type: beginner
order: 1
---

# Horse Logger: LogFile Provider

The **[Horse Logger: LogFile Provider](https://github.com/HashLoad/horse-logger-provider-logfile)** is an **official provider** for the [horse-logger](https://github.com/HashLoad/horse-logger) middleware to **print the logs** of your APIs to a physical file.

> **Version:** 1.0.15 · **Repository:** [HashLoad/horse-logger-provider-logfile](https://github.com/HashLoad/horse-logger-provider-logfile) · **Default branch:** `main`

## Prerequisites

[horse-logger](https://github.com/HashLoad/horse-logger) — Horse Logger is a middleware for you to **record logs** in your APIs.

[horse-utils-clientip](https://github.com/dliocode/horse-utils-clientip) — Horse Utils Client IP is a middleware for you to **capture the Clients' IP** in your APIs.

_Note: If you use Boss (the dependency manager for Delphi), horse-logger and horse-utils-clientip will be installed automatically when you install horse-logger-provider-logfile._

## Installation

You can install it easily with the [`boss install`](https://github.com/HashLoad/boss) command:

```sh
boss install horse-logger-provider-logfile
```

Or, if you prefer to install it manually, just add the folders to your project, in _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-logger-provider-logfile/src
```

## Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ✔️      |

## Formatting

You can format the log output and the destination directory with `THorseLoggerLogFileConfig`:

| Option | Description | Default |
| ------ | ----------- | ------- |
| `SetLogFormat('...')` | Format of the log line, using the variables below inside `${...}` | `${request_clientip} [${time}] ${request_user_agent} "${request_method} ${request_path_info} ${request_version}" ${response_status} ${response_content_length}` |
| `SetDir('...')` | Directory where the log files will be saved | Not documented in the README |

Possible values (46 variables): `time`, `time_short`, `execution_time`, `request_clientip`, `request_method`, `request_version`, `request_url`, `request_query`, `request_path_info`, `request_path_translated`, `request_cookie`, `request_accept`, `request_from`, `request_host`, `request_referer`, `request_user_agent`, `request_connection`, `request_derived_from`, `request_remote_addr`, `request_remote_host`, `request_script_name`, `request_server_port`, `request_remote_ip`, `request_internal_path_info`, `request_raw_path_info`, `request_cache_control`, `request_authorization`, `request_content_encoding`, `request_content_type`, `request_content_length`, `request_content_version`, `request_content`, `response_version`, `response_reason`, `response_server`, `response_realm`, `response_allow`, `response_location`, `response_log_message`, `response_title`, `response_content_encoding`, `response_content_type`, `response_content_length`, `response_content_version`, `response_content`, `response_status`

## Usage examples

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Logger, // It's necessary to use the unit
      Horse.Logger.Provider.LogFile, // It's necessary to use the unit
      System.SysUtils;

    var
      LLogFileConfig: THorseLoggerLogFileConfig;

    begin
      LLogFileConfig := THorseLoggerLogFileConfig.New
        .SetLogFormat('${request_clientip} [${time}] ${response_status}')
        .SetDir('D:\Servidores\Log');

      // You can also specify the log format and the path where it will be saved:
      // THorseLoggerManager.RegisterProvider(THorseLoggerProviderLogFile.New(LLogFileConfig));

      // Here you will define the provider that will be used.
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderLogFile.New());

      // It's necessary to add the middleware in Horse:
      THorse.Use(THorseLoggerManager.HorseCallback);

      THorse.Get('/ping',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('pong');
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
      Horse.Logger, // It's necessary to use the unit
      Horse.Logger.Provider.LogFile, // It's necessary to use the unit
      SysUtils;

    var
      LLogFileConfig: THorseLoggerLogFileConfig;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      LLogFileConfig := THorseLoggerLogFileConfig.New
        .SetLogFormat('${request_clientip} [${time}] ${response_status}')
        .SetDir('D:\Servidores\Log');

      // You can also specify the log format and the path where it will be saved:
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderLogFile.New(LLogFileConfig));

      // Here you will define the provider that will be used.
      // THorseLoggerManager.RegisterProvider(THorseLoggerProviderLogFile.New());

      // It's necessary to add the middleware in Horse:
      THorse.Use(THorseLoggerManager.HorseCallback);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## Sample output

Using the default log format option, the output will look like this:

```
0:0:0:0:0:0:0:1 [06/outubro/2021 10:34:53.949] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
0:0:0:0:0:0:0:1 [06/outubro/2021 10:34:55.842] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
0:0:0:0:0:0:0:1 [06/outubro/2021 10:34:56.887] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
0:0:0:0:0:0:0:1 [06/outubro/2021 10:35:24.458] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
0:0:0:0:0:0:0:1 [06/outubro/2021 10:35:31.638] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
0:0:0:0:0:0:0:1 [06/outubro/2021 10:35:32.685] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
0:0:0:0:0:0:0:1 [06/outubro/2021 10:35:33.590] PostmanRuntime/7.28.4 "GET /ping HTTP/1.1" 200 4
```

## Warnings

- Link to the repository: [https://github.com/HashLoad/horse-logger-provider-logfile](https://github.com/HashLoad/horse-logger-provider-logfile).
- If you have any suggestions, send a **Pull Request**.
- `horse-logger-provider-logfile` is free and Open Source, licensed under the [MIT License](https://github.com/HashLoad/horse-logger-provider-logfile/blob/main/LICENSE).

--8<-- "includes/abbreviations.md"
