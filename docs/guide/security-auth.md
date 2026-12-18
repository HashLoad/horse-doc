# Segurança e autenticação

Este guia mostra o **padrão de uso** recomendado para proteger rotas no Horse: separar rotas públicas de rotas protegidas com grupos, validar tokens com o middleware JWT e usar Basic Auth onde ela basta. A configuração detalhada de cada middleware vive na página própria dele — aqui você encontra o desenho da solução, não a referência de opções.

- JWT: [Horse JWT](../middlewares/horse-jwt.md)
- Basic Auth: [Basic Auth](../middlewares/basic-auth.md)
- Transporte criptografado: [HTTPS e TLS](ssl-tls.md)

> **Versão:** Horse 3.3.16.

## Rotas públicas vs. rotas protegidas

A primeira decisão de segurança de uma API é separar o que é público (login, health check, termos de uso) do que exige autorização. No Horse, essa separação é feita com `THorse.Group`: o middleware de autenticação é aplicado ao grupo, e só as rotas dentro dele passam pela validação.

```pascal
begin
  // 1. Middlewares globais de infraestrutura (CORS, Jhonson etc.)
  THorse.Use(CORS).Use(Jhonson);

  // 2. Rotas públicas (sem autenticação)
  THorse.Post('/login', DoLoginHandler);
  THorse.Get('/health', GetHealthHandler);

  // 3. Rotas protegidas (agrupadas sob o middleware JWT)
  THorse.Group.Prefix('/api/v1')
    .Use(HorseJWT('sua_chave_secreta_aqui')) // protege todos os subcaminhos
    .Get('/clientes', GetClientesHandler)
    .Get('/vendas', GetVendasHandler);

  THorse.Listen(9000);
end;
```

Regras práticas desse desenho:

- **Registre as rotas públicas antes do grupo protegido**, ou em grupos próprios sem o middleware — a ordem de registro é a ordem de avaliação.
- **Não aplique o JWT globalmente com `THorse.Use`** se alguma rota precisa ficar pública: o middleware global protege tudo, inclusive `/login` e `/health`.
- **Um grupo, uma política.** Se parte da API usa JWT e outra parte usa Basic Auth, crie um grupo para cada uma, cada um com seu `.Use(...)`. Não misture dois middlewares de autenticação no mesmo grupo.
- **O prefixo do grupo vale para tudo dentro dele.** Rotas registradas depois de `.&End` (ou fora da cadeia do grupo) não herdam o middleware. Veja [Roteamento](../routing.md) para o comportamento de `THorse.Group`.

## Autenticação com JWT

O middleware oficial recomendado para validar tokens JWT é o [horse-jwt](../middlewares/horse-jwt.md). Uma vez registrado no pipeline, ele intercepta a requisição, valida a assinatura e disponibiliza as claims decodificadas na sessão do request.

```pascal
procedure GetMeuPerfilHandler(Req: THorseRequest; Res: THorseResponse; Next: TProc);
var
  LClaims: TJWTClaims; // disponibilizado pelo middleware horse-jwt
  LUsuarioId: string;
begin
  // Recupera o payload decodificado a partir da sessão do request
  LClaims := Req.Session<TJWTClaims>;

  // Extrai o ID do usuário (geralmente sob a claim 'sub' ou uma personalizada)
  LUsuarioId := LClaims.Subject;

  Res.Send(Format('Acesso concedido para o ID: %s', [LUsuarioId]));
end;
```

Pontos de atenção:

- **`Req.Session<TJWTClaims>` é o contrato entre o middleware e o handler.** Se outro middleware também usar `Req.Session`, prefira resolver as claims por `Req.Services` — veja a página do [horse-jwt](../middlewares/horse-jwt.md).
- **O middleware interrompe a cadeia quando a autenticação falha**, retornando `401 Unauthorized` em JSON. O handler protegido nem chega a executar — não é preciso validar o token de novo dentro dele.
- **Quem emite o token é a sua aplicação** (normalmente no handler de `/login`). A criação do token, a escolha do algoritmo e as rotas ignoradas (`SkipRoutes`) são configuração do middleware — veja [Horse JWT](../middlewares/horse-jwt.md).

## Autenticação básica (Basic Auth)

Para endpoints simples ou integrações internas que só precisam de usuário e senha no cabeçalho HTTP, o [horse-basic-auth](../middlewares/basic-auth.md) é suficiente — sem emissão de token nem gerenciamento de sessão.

```pascal
uses Horse.BasicAuth;

begin
  THorse.Group.Prefix('/admin')
    .Use(HorseBasicAuth(
      function(AUsername, APassword: string): Boolean
      begin
        // Valide consultando o hash armazenado, nunca comparando senha em claro
        Result := (AUsername = 'admin') and (APassword = 'senha_secreta');
      end
    ))
    .Get('/configuracoes', GetConfigHandler);
end;
```

Quando escolher cada um:

| Cenário | Recomendado |
|---|---|
| API pública com login de usuário e vários clientes | JWT |
| Endpoint interno, integração ponto a ponto, área administrativa simples | Basic Auth |
| Rota sem nenhuma autenticação (health check, login) | Nenhum — rota pública |

## Boas práticas

1. **Nunca deixe o segredo no código-fonte.** Leia a chave do JWT de uma variável de ambiente ou de um arquivo de configuração seguro, nunca de uma string literal no `.dpr`:
   ```pascal
   THorse.Use(HorseJWT(GetEnvironmentVariable('API_JWT_SECRET')));
   ```
   Se o segredo vazar para o repositório, ele precisa ser trocado — não basta apagá-lo do código.
2. **Token curto, refresh separado.** Emita tokens com expiração curta (claim `exp`, por exemplo de 15 a 60 minutos) e use um fluxo de *refresh token* para reemitir o acesso. Um token longo vazado é uma credencial longa.
3. **Sempre HTTPS em produção.** Nunca transmita tokens JWT ou credenciais Basic por HTTP puro — o cabeçalho `Authorization` viaja legível para qualquer um no caminho. Veja [HTTPS e TLS](ssl-tls.md).
4. **Compare senhas por hash, nunca em claro.** O callback do Basic Auth deve consultar o hash armazenado (por exemplo, bcrypt/Argon2) e comparar com o hash da senha recebida. O exemplo acima compara literais só para ilustrar o formato do callback.
5. **Deixe o middleware responder o 401.** Não tente devolver manualmente o erro de autenticação dentro do handler: quando a autenticação falha, o middleware já interrompe a cadeia com `401 Unauthorized` em JSON padronizado.
6. **Trate o erro de autenticação como erro de cliente, não de servidor.** Um `401` não é motivo para o handler de erro global (`THorse.OnError`) — veja [Erros e status HTTP](../api/errors.md).

## Próximos passos

- [Horse JWT](../middlewares/horse-jwt.md) — configuração completa do middleware JWT.
- [Basic Auth](../middlewares/basic-auth.md) — configuração completa do Basic Auth.
- [HTTPS e TLS](ssl-tls.md) — como servir a API por HTTPS.
- [Usando middlewares](../middlewares/using-middlewares.md) — escopos (global, grupo, rota) e ordem da cadeia.

--8<-- "includes/abbreviations.md"
