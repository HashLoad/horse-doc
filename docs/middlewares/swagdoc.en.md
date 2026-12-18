---
title: SwagDoc
type: beginner
order: 1
---

# SwagDoc

**[SwagDoc](https://github.com/marcelojaloto/SwagDoc)** is a library that writes the
**[OpenAPI 3](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.2.1.md)** or
**[Swagger 2.0](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/2.0.md)** document of your API. The
repository ships a middleware that publishes that document and the page that presents it, with
**[Swagger UI](https://github.com/swagger-api/swagger-ui)** or **[Scalar](https://github.com/scalar/scalar)**.

SwagDoc is a **community** middleware (marcelojaloto/SwagDoc) — it is not maintained by HashLoad, which does not support it. It is the only community middleware with its own page in this documentation.

## Prerequisites

- None besides Horse. SwagDoc uses only the Delphi RTL.

## Installation

You can install it easily with the [`boss install`](https://github.com/HashLoad/boss) command:

```sh
boss install github.com/marcelojaloto/SwagDoc
```

Or, if you prefer to install it manually, just add the folders to your project, in _Project > Options >
Resource Compiler > Directories and Conditionals > Include file search path_:

```
../SwagDoc/Source
../SwagDoc/Integrations/Horse/Source
```

## Compatibility

| Delphi | Lazarus |
| ------ | ------- |
| ✔️     | ❌      |

## Quick start

The middleware publishes the page at `/docs` and the document at `/docs/openapi.json`. `SwagDocApi` is the
application document:

```delphi
uses Horse, Horse.SwagDoc;

begin
  THorse.Use(HorseSwagDoc);

  SwagDocApi.Info.Title := 'Pet Store';
  SwagDocApi.Info.Version := '1.0.0';

  THorse.Get('/pets/:id',
    procedure(Req: THorseRequest; Res: THorseResponse)
    begin
      Res.Send('{}');
    end);

  THorse.Listen(9000);
end.
```

Routes registered in Horse that have not been documented yet are written to the document with a response,
which shows what is still missing documentation.

## Documenting routes

The `Route` method receives the route with Horse syntax, translates `/pets/:id` to `/pets/{id}` and writes the
path parameter:

```delphi
uses Swag.Common.Types, Swag.Doc.Path.Operation, Swag.Doc.Path.Operation.Response;

var
  vOperation: TSwagPathOperation;
  vResponse: TSwagResponse;
begin
  vOperation := SwagDocApi.Route('/pets/:id').AddOperation(ohvGet);
  vOperation.OperationId := 'getPet';
  vOperation.Summary := 'Returns a pet';
  vOperation.Tags.Add('Pets');

  vResponse := TSwagResponse.Create;
  vResponse.StatusCode := '200';
  vResponse.Description := 'Pet found';
  vResponse.AddMediaType('application/json').Schema.Name := 'pet';
  vOperation.Responses.Add(vResponse.StatusCode, vResponse);
end;
```

The whole specification model is available: request bodies with several media types, examples, links,
callbacks, webhooks, security schemes and the reusable objects in components.

## User interface

The interface is chosen at runtime:

```delphi
SwagDocConfig.UserInterface := uiScalar; // or uiSwaggerUi, which is the default
```

By default the interface files are loaded from a CDN. By declaring a compiler directive in
_Project > Options > Building > Delphi Compiler > Conditional defines_, they are published by the
executable itself:

| Directive                           | Interface  | Added size   |
| ----------------------------------- | ---------- | ------------ |
| `HORSE_SWAGDOC_EMBEDDED_SWAGGER_UI` | Swagger UI | about 510 KB |
| `HORSE_SWAGDOC_EMBEDDED_SCALAR`     | Scalar     | about 1 MB   |

## Configuration

```delphi
SwagDocConfig.UserInterfaceRoute := '/api/help';
SwagDocConfig.DocumentRoute := '/api/help/openapi.json';
SwagDocConfig.UserInterfaceTitle := 'Pet Store';
SwagDocConfig.DiscoverRoutes := False;

THorse.Use(HorseSwagDoc);
```

| Option | Description | Default |
| ------ | ----------- | ------- |
| `UserInterface` | Presentation interface: `uiSwaggerUi` or `uiScalar` | `uiSwaggerUi` |
| `UserInterfaceRoute` | Route of the interface page | `/docs` |
| `DocumentRoute` | Route of the OpenAPI/Swagger document | `/docs/openapi.json` |
| `UserInterfaceTitle` | Title shown on the interface page | — |
| `DiscoverRoutes` | Automatic discovery of registered routes (`False` disables it) | `True` |

Settings are defined before the middleware is added to the application, because that is when the
document and page routes are registered.

## Specification version

The document is written as OpenAPI 3. An API that publishes the Swagger 2.0 document changes one property:

```delphi
SwagDocConfig.DocumentRoute := '/docs/swagger.json';
THorse.Use(HorseSwagDoc);

SwagDocApi.SpecVersion := svSwagger2;
```

The same objects produce both versions, so they can be compared before the old one is abandoned.

## Migrating from GBSwagger

SwagDoc is the recommended successor of **GBSwagger**, the community middleware that documented Horse APIs with Swagger 2.0. The repository ships a step-by-step migration guide: [GBSwagger migration guide](https://github.com/marcelojaloto/SwagDoc/blob/master/Integrations/Horse/Migration-gbswagger-to-SwagDoc.pt-BR.md).

## Learn more

- [Middleware documentation](https://github.com/marcelojaloto/SwagDoc/blob/master/Integrations/Horse/README.md)
- [GBSwagger migration guide](https://github.com/marcelojaloto/SwagDoc/blob/master/Integrations/Horse/Migration-gbswagger-to-SwagDoc.pt-BR.md)
- [Complete example: tasks-manager-horse](https://github.com/marcelojaloto/Delphi/tree/master/samples/tasks-manager-horse)

--8<-- "includes/abbreviations.md"
