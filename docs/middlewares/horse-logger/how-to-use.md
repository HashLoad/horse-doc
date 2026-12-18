---
title: Horse Logger
type: iniciante
order: 1
---

# Horse Logger

O **[Horse Logger](https://github.com/HashLoad/horse-logger)** é o middleware oficial para **log de acesso** das suas APIs Horse: a cada requisição ele registra uma linha de log com o método, o caminho, o status da resposta, o tempo de execução e outras informações da requisição e da resposta.

Ele é **apenas o mecanismo de log** — o destino do log (console, arquivo, etc.) é plugado por um **provider**. Sem nenhum provider registrado, o middleware não tem para onde enviar os logs.

> **Versão:** 2.0.11 · **Repositório:** [HashLoad/horse-logger](https://github.com/HashLoad/horse-logger) · **Branch padrão:** `lumberjack`

## Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-logger
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-logger/src
```

## Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ✔️      |

## Como funciona

O Horse Logger tem arquitetura de **manager + providers**:

1. **Registrar um ou mais providers** — cada provider é um destino de log. O registro é feito no manager, antes de subir o servidor:

    ```delphi
    THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());
    ```

2. **Registrar o middleware no Horse** — o callback do manager é o middleware em si:

    ```delphi
    THorse.Use(THorseLoggerManager.HorseCallback);
    ```

3. **(Opcional, mas recomendado) Tratar falhas de logging** — se um provider falhar ao escrever o log, o erro não derruba a requisição: ele é entregue ao handler global `OnError`:

    ```delphi
    THorseLoggerManager.OnError := procedure(const AProvider: IHorseLoggerProvider; const AException: Exception)
      begin
        Writeln('Log Provider ' + AProvider.ClassName + ' failed: ' + AException.Message);
      end;
    ```

O middleware em si não formata nem grava nada: quem decide o formato da linha de log e onde ela vai parar é o provider, através da sua configuração (por exemplo, `SetLogFormat`).

## Exemplo completo

Exemplo com o provider de console — o mesmo padrão vale para qualquer provider, trocando apenas a classe registrada:

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.Logger, // Esta unit é necessária
      Horse.Logger.Manager,
      Horse.Logger.Provider.Contract,
      Horse.Logger.Provider.Console, // Esta unit é necessária
      System.SysUtils;

    begin
      // Handler global de falhas de logging (opcional, mas recomendado)
      THorseLoggerManager.OnError := procedure(const AProvider: IHorseLoggerProvider; const AException: Exception)
        begin
          Writeln('Log Provider ' + AProvider.ClassName + ' failed: ' + AException.Message);
        end;

      // Aqui você definirá o provedor que será usado.
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());

      // Necessário para adicionar o Middleware no Horse:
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
      Horse.Logger, // Esta unit é necessária
      Horse.Logger.Manager,
      Horse.Logger.Provider.Console, // Esta unit é necessária
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      // Aqui você definirá o provedor que será usado.
      THorseLoggerManager.RegisterProvider(THorseLoggerProviderConsole.New());

      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(THorseLoggerManager.HorseCallback);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

O projeto de exemplo completo está no repositório, em [`samples/console/ConsoleSample.dpr`](https://github.com/HashLoad/horse-logger/blob/lumberjack/samples/console/ConsoleSample.dpr).

## Provedores oficiais

| Provedor | Destino | Delphi | Lazarus |
| -------- | ------- | ------ | ------- |
| [Console](providers/console.md) | Imprime os logs no console | ✔️ | ✔️ |
| [Arquivo](providers/file.md) | Salva os logs em arquivo físico | ✔️ | ✔️ |

Cada provider tem a sua própria página, com instalação, formato de log e exemplo completo.

## Provider customizado

Para enviar os logs para outro destino, crie uma classe que implemente a interface `IHorseLoggerProvider` (unit `Horse.Logger.Provider.Contract`) e registre-a no manager:

```delphi
THorseLoggerManager.RegisterProvider(TMyCustomLogProvider.Create);
```

Os métodos da interface não estão documentados no README do middleware — a fonte de verdade é o arquivo [`src/Horse.Logger.Provider.Contract.pas`](https://github.com/HashLoad/horse-logger/blob/lumberjack/src/Horse.Logger.Provider.Contract.pas) do repositório.

## Avisos

- Link para o repositório: [https://github.com/HashLoad/horse-logger](https://github.com/HashLoad/horse-logger).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Horse Logger` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-logger/blob/lumberjack/LICENSE).

--8<-- "includes/abbreviations.md"
