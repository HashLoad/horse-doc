---
title: Console
type: beginner
order: 1
---

# Horse Logger: Console Provider

The **[Horse Logger: Console Provider](https://github.com/HashLoad/horse-logger-provider-console)** is an **official provider** for the [horse-logger](https://github.com/HashLoad/horse-logger) middleware to **print the logs** of your APIs to the console.

> **Version:** 1.0.11 · **Repository:** [HashLoad/horse-logger-provider-console](https://github.com/HashLoad/horse-logger-provider-console) · **Default branch:** `main`

## Prerequisites

[horse-logger](https://github.com/HashLoad/horse-logger) — Horse Logger is a middleware for you to **record logs** in your APIs.

[horse-utils-clientip](https://github.com/dliocode/horse-utils-clientip) — Horse Utils Client IP is a middleware for you to **capture the Clients' IP** in your APIs.

_Note: If you use Boss (the dependency manager for Delphi), horse-logger and horse-utils-clientip will be installed automatically when you install horse-logger-provider-console._

## Installation

You can install it easily with the [`boss install`](https://github.com/HashLoad/boss) command:

```sh
boss install horse-logger-provider-console
```

Or, if you prefer to install it manually, just add the folders to your project, in _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-logger-provider-console/src
```

## Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ✔️      |

## Formatting

You can format the log output with `THorseLoggerConsoleConfig`:

| Option | Description | Default |
| ------ | ----------- | ------- |
| `SetLogFormat('...')` | Format of the log line, using the variables below inside `${...}` | `${request_clientip} [${time}] ${request_user_agent} "${request_method} ${request_path_info} ${request_version}" ${response_status} ${response_content_length}` |

Possible values (46 variables): `time`, `time_short`, `execution_time`, `request_clientip`, `request_method`, `request_version`, `request_url`, `request_query`, `request_path_info`, `request_path_translated`, `request_cookie`, `request_accept`, `request_from`, `request_host`, `request_referer`, `request_user_agent`, `request_connection`, `request_derived_from`, `request_remote_addr`, `request_remote_host`, `request_script_name`, `request_server_port`, `request_remote_ip`, `request_internal_path_info`, `request_raw_path_info`, `request_cache_control`, `request_authorization`, `request_content_encoding`, `request_content_type`, `request_content_length`, `request_content_version`, `request_content`, `response_version`, `response_reason`, `response_server`, `response_realm`, `response_allow`, `response_location`, `response_log_message`, `response_title`, `response_content_encoding`, `response_content_type`, `response_content_length`, `response_content_version`, `response_content`, `response_status`

## Usage examples

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Logger, // It's necessary to use the unit
      Horse.Logger.Provider.Console, // It's necessary to use the unit
      System.SysUtils;

    var
      LLogFileConfig: THorseLoggerConsoleConfig;

    begin
      LLogFileConfig := THorseLoggerConsoleConfig.New
        .SetLogFormat('${request_clientip} [${time}] ${response_status}');

      // You can also specify the log format:
      // THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New(LLogFileConfig));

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
      Horse.Logger.Provider.Console, // It's necessary to use the unit
      SysUtils;

    var
      LLogFileConfig: THorseLoggerConsoleConfig;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      LLogFileConfig := THorseLoggerConsoleConfig.New
        .SetLogFormat('${request_clientip} [${time}] ${response_status}');

      // You can also specify the log format:
      // THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New(LLogFileConfig));

      // Here you will define the provider that will be used.
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());

      // It's necessary to add the middleware in Horse:
      THorse.Use(THorseLoggerManager.HorseCallback);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## Sample output

Using the default log format option, the output will look like this:
![image](https://user-images.githubusercontent.com/16382981/136378628-30c7fa6f-7d27-4faa-a8f9-7356b547099a.png)

## Warnings

- Link to the repository: [https://github.com/HashLoad/horse-logger-provider-console](https://github.com/HashLoad/horse-logger-provider-console).
- If you have any suggestions, send a **Pull Request**.
- `horse-logger-provider-console` is free and Open Source, licensed under the [MIT License](https://github.com/HashLoad/horse-logger-provider-console/blob/main/LICENSE).

--8<-- "includes/abbreviations.md"
