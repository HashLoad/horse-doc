---
title: Hello world!
type: starter
order: 1
---

# Hello world!

First create a console project in Delphi or Lazarus and save the project with the name you want. Then install Horse as a dependency of your project, according to the [installation guide](installation.md).

After the project is created and Horse is installed, include the following code:

=== "Delphi"

    ```delphi
    uses
      System.SysUtils,
      Horse;

    const
      HORSE_PORT = 9000;

    begin
      THorse.Get('/',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('Hello World!');
        end);

      THorse.Listen(HORSE_PORT,
        procedure
        begin
          Writeln(Format('Server is running on %s:%d', [THorse.Host, THorse.Port]));
        end);
    end.
    ```

=== "Lazarus"

    ```delphi
    {$MODE DELPHI}{$H+}

    uses
      SysUtils,
      Horse;

    const
      HORSE_PORT = 9000;

    procedure GetHelloWorld(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Hello World!');
    end;

    procedure HorseListenCallback;
    begin
      Writeln(Format('Server is running on %s:%d', [THorse.Host, THorse.Port]));
    end;

    begin
      THorse.Get('/', GetHelloWorld);
      THorse.Listen(HORSE_PORT, HorseListenCallback);
    end.
    ```

The application starts a server and listens for connections on port 9000. The application responds with **Hello World!** on the route **(/)** to the *client* that made the *request*. For all other paths, it will respond with a **Not Found** message and *status code* **404**.

Now, compile and run the application. You will see the following message on the console: **Server is running on 0.0.0.0:9000**

Then open a browser, type http://localhost:9000/ in the address bar and browse to view the output.

## Simplifying

If you do not need to print a message on the console, or you do not want to change the default port used by Horse, you can simplify the code even further, like this:

=== "Delphi"

    ```delphi
    uses Horse;

    begin
      THorse.Get('/',
        procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
        begin
          Res.Send('Hello World!');
        end);

      THorse.Listen;
    end.
    ```

=== "Lazarus"

    ```delphi
    {$MODE DELPHI}{$H+}

    uses Horse;

    procedure GetHelloWorld(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Hello World!');
    end;

    begin
      THorse.Get('/', GetHelloWorld);
      THorse.Listen;
    end.
    ```

If you were able to view the result in your browser, this is great — your server worked correctly. Now you're ready to evolve on Horse! The next step is to understand how to declare routes — see [Basic routing](basic-routing.md).

--8<-- "includes/abbreviations.md"
