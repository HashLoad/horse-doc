# Security and authentication

This guide shows the **recommended usage pattern** for protecting routes in Horse: separate public routes from protected routes with groups, validate tokens with the JWT middleware, and use Basic Auth where it is enough. The detailed configuration of each middleware lives on its own page — here you find the shape of the solution, not the option reference.

- JWT: [Horse JWT](../middlewares/horse-jwt.md)
- Basic Auth: [Basic Auth](../middlewares/basic-auth.md)
- Encrypted transport: [HTTPS and TLS](ssl-tls.md)

> **Version:** Horse 3.3.16.

## Public vs. protected routes

The first security decision of an API is to separate what is public (login, health check, terms of use) from what requires authorization. In Horse, that separation is done with `THorse.Group`: the authentication middleware is applied to the group, and only the routes inside it go through validation.

```pascal
begin
  // 1. Global infrastructure middlewares (CORS, Jhonson, etc.)
  THorse.Use(CORS).Use(Jhonson);

  // 2. Public routes (no authentication)
  THorse.Post('/login', DoLoginHandler);
  THorse.Get('/health', GetHealthHandler);

  // 3. Protected routes (grouped under the JWT middleware)
  THorse.Group.Prefix('/api/v1')
    .Use(HorseJWT('your_secret_key_here')) // protects every sub-path
    .Get('/clientes', GetClientesHandler)
    .Get('/vendas', GetVendasHandler);

  THorse.Listen(9000);
end;
```

Practical rules for this design:

- **Register public routes before the protected group**, or in their own groups without the middleware — registration order is evaluation order.
- **Do not apply JWT globally with `THorse.Use`** if any route must stay public: a global middleware protects everything, including `/login` and `/health`.
- **One group, one policy.** If part of the API uses JWT and another part uses Basic Auth, create one group for each, each with its own `.Use(...)`. Do not mix two authentication middlewares in the same group.
- **The group prefix applies to everything inside it.** Routes registered after `.&End` (or outside the group chain) do not inherit the middleware. See [Routing](../routing.md) for how `THorse.Group` behaves.

## Authentication with JWT

The official middleware recommended for validating JWT tokens is [horse-jwt](../middlewares/horse-jwt.md). Once registered in the pipeline, it intercepts the request, validates the signature, and makes the decoded claims available in the request session.

```pascal
procedure GetMeuPerfilHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LClaims: TJWTClaims; // provided by the horse-jwt middleware
  LUsuarioId: string;
begin
  // Recovers the decoded payload from the request session
  LClaims := Req.Session<TJWTClaims>;

  // Extracts the user ID (usually under the 'sub' claim or a custom one)
  LUsuarioId := LClaims.Subject;

  Res.Send(Format('Acesso concedido para o ID: %s', [LUsuarioId]));
end;
```

Points of attention:

- **`Req.Session<TJWTClaims>` is the contract between the middleware and the handler.** If another middleware also uses `Req.Session`, prefer resolving the claims through `Req.Services` — see the [horse-jwt](../middlewares/horse-jwt.md) page.
- **The middleware stops the chain when authentication fails**, returning `401 Unauthorized` as JSON. The protected handler never runs — there is no need to validate the token again inside it.
- **Your application issues the token** (usually in the `/login` handler). Token creation, the choice of algorithm, and the skipped routes (`SkipRoutes`) are middleware configuration — see [Horse JWT](../middlewares/horse-jwt.md).

## Basic authentication (Basic Auth)

For simple endpoints or internal integrations that only need a username and password in the HTTP header, [horse-basic-auth](../middlewares/basic-auth.md) is enough — no token issuance and no session management.

```pascal
uses Horse.BasicAuth;

begin
  THorse.Group.Prefix('/admin')
    .Use(HorseBasicAuth(
      function(AUsername, APassword: string): Boolean
      begin
        // Validate against the stored hash, never by comparing a clear-text password
        Result := (AUsername = 'admin') and (APassword = 'senha_secreta');
      end
    ))
    .Get('/configuracoes', GetConfigHandler);
end;
```

When to choose each one:

| Scenario | Recommended |
|---|---|
| Public API with user login and several clients | JWT |
| Internal endpoint, point-to-point integration, simple admin area | Basic Auth |
| Route with no authentication at all (health check, login) | None — public route |

## Best practices

1. **Never leave the secret in source code.** Read the JWT key from an environment variable or a secure configuration file, never from a string literal in the `.dpr`:
   ```pascal
   THorse.Use(HorseJWT(GetEnvironmentVariable('API_JWT_SECRET')));
   ```
   If the secret leaks into the repository, it must be rotated — deleting it from the code is not enough.
2. **Short token, separate refresh.** Issue tokens with a short expiration (the `exp` claim, for example 15 to 60 minutes) and use a *refresh token* flow to reissue access. A leaked long-lived token is a long-lived credential.
3. **Always HTTPS in production.** Never transmit JWT tokens or Basic credentials over plain HTTP — the `Authorization` header travels readable to anyone in the path. See [HTTPS and TLS](ssl-tls.md).
4. **Compare passwords by hash, never in clear text.** The Basic Auth callback should look up the stored hash (for example, bcrypt/Argon2) and compare it with the hash of the received password. The example above compares literals only to illustrate the callback shape.
5. **Let the middleware answer the 401.** Do not try to return the authentication error manually inside the handler: when authentication fails, the middleware already stops the chain with a standardized JSON `401 Unauthorized`.
6. **Treat an authentication error as a client error, not a server error.** A `401` is no reason for the global error handler (`THorse.OnError`) — see [Errors and HTTP status](../api/errors.md).

## Next steps

- [Horse JWT](../middlewares/horse-jwt.md) — full configuration of the JWT middleware.
- [Basic Auth](../middlewares/basic-auth.md) — full configuration of Basic Auth.
- [HTTPS and TLS](ssl-tls.md) — how to serve the API over HTTPS.
- [Using middlewares](../middlewares/using-middlewares.md) — scopes (global, group, route) and chain order.

--8<-- "includes/abbreviations.md"
