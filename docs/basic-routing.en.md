---
title: Basic Routing
type: starter
order: 1
---

# Basic Routing

Routes determine how the application will respond to a request from a *client* at a specific path called an *endpoint*, which is a [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) that specifies a method of the HTTP protocol (POST, PUT, GET, DELETE and more).

Each route can have more than one handler, which will respond according to the corresponding request.

## Structure

A route has the following structure:

```delphi
THorse.METHOD(PATH, HANDLER);
```

Where:

* `THorse` is the current Horse instance;
* `METHOD` is an HTTP protocol method;
* `PATH` is a path on the server;
* `HANDLER` is the function that will be executed when the route is accessed;

## Examples

The following examples illustrate the definition of simple routes:

Respond to a GET request to the `/users` route:

=== "Delphi"

    ```delphi
    THorse.Get('/users',
      procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
      begin
        Res.Send('GET Users');
      end);
    ```

=== "Lazarus"

    ```delphi
    procedure DoGetUsers(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('GET Users');
    end;

    begin
      THorse.Get('/users', DoGetUsers);
    end.
    ```

Respond to a POST request to the `/users` route:

=== "Delphi"

    ```delphi
    THorse.Post('/users',
      procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
      begin
        Res.Send('POST Users');
      end);
    ```

=== "Lazarus"

    ```delphi
    procedure DoPostUsers(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('POST Users');
    end;

    begin
      THorse.Post('/users', DoPostUsers);
    end.
    ```

Respond to a PUT request to the `/users/:id` route:

=== "Delphi"

    ```delphi
    THorse.Put('/users/:id',
      procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
      begin
        Res.Send('PUT Users');
      end);
    ```

=== "Lazarus"

    ```delphi
    procedure DoPutUser(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('PUT Users');
    end;

    begin
      THorse.Put('/users/:id', DoPutUser);
    end.
    ```

Respond to a DELETE request to the `/users/:id` route:

=== "Delphi"

    ```delphi
    THorse.Delete('/users/:id',
      procedure(Req: THorseRequest; Res: THorseResponse; Next: TProc)
      begin
        Res.Send('DELETE Users');
      end);
    ```

=== "Lazarus"

    ```delphi
    procedure DoDeleteUser(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('DELETE Users');
    end;

    begin
      THorse.Delete('/users/:id', DoDeleteUser);
    end.
    ```

The `:id` in the path is a route parameter: the value that arrives in the URL is available as `Req.Params['id']` inside the handler. To go deeper — route groups, per-route middlewares, optional and regex parameters, and the precedence rules — see [Routing](routing.md).

--8<-- "includes/abbreviations.md"
