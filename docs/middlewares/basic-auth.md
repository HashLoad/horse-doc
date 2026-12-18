---
title: Basic Auth
type: iniciante
order: 1
---

# Horse Basic Auth

O **[Horse Basic Auth](https://github.com/HashLoad/horse-basic-auth)** é o middleware de autenticação **Basic** do Horse: ele lê o usuário e a senha do header `Authorization` e chama o seu callback de validação. Ele não guarda usuários nem compara senhas por conta própria — a validação (banco de dados, arquivo, serviço externo) é o callback que você escreve. Para tokens em vez de usuário/senha, veja [Horse JWT](horse-jwt.md).

- **Versão:** 1.2.6
- **Repositório:** [HashLoad/horse-basic-auth](https://github.com/HashLoad/horse-basic-auth)
- **Licença:** MIT

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-basic-auth
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-basic-auth/src
```

## ✔️ Compatibilidade

| Delphi | Lazarus |
| ------ | ------- |
| ✔️ | ✔️ |

## 🤙 Exemplo mínimo

=== "Delphi"

    ```delphi
    uses
      Horse,
      Horse.BasicAuthentication, // Esta unit é necessária
      System.SysUtils;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(HorseBasicAuthentication(
        function(const AUsername, APassword: string): Boolean
        begin
          // Aqui dentro você pode acessar seu banco de dados e validar se usuário e senha são válidos
          Result := AUsername.Equals('user') and APassword.Equals('password');
        end));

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
      Horse.BasicAuthentication, // Esta unit é necessária
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    function DoLogin(const AUsername, APassword: string): Boolean;
    begin
      // Aqui dentro você pode acessar seu banco de dados e validar se usuário e senha são válidos
      Result := AUsername.Equals('user') and APassword.Equals('password');
    end;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(HorseBasicAuthentication(DoLogin));

      THorse.Get('/ping', GetPing);
      THorse.Listen(9000);
    end.
    ```

O exemplo acima usa usuário e senha fixos (`user`/`password`) só para demonstrar o callback — em produção, valide contra o seu banco de dados ou provedor de identidade, e nunca deixe credenciais fixas no código.

## ⚙️ Configuração — `THorseBasicAuthenticationConfig`

A configuração é fluente, via `THorseBasicAuthenticationConfig.New`, passada como segundo argumento de `HorseBasicAuthentication`:

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `.Header('X-My-Header-Authorization')` | Header onde as credenciais são lidas | `Authorization` |
| `.SkipRoutes(['/ping'])` | Rotas ignoradas pela autenticação | Nenhuma rota pulada |

```delphi
// O cabeçalho padrão para receber credenciais é "Authorization".
// Você pode alterar, se necessário:
THorse.Use(HorseBasicAuthentication(MyCallbackValidation, THorseBasicAuthenticationConfig.New.Header('X-My-Header-Authorization')));

// Você também pode ignorar rotas:
THorse.Use(HorseBasicAuthentication(MyCallbackValidation, THorseBasicAuthenticationConfig.New.SkipRoutes(['/ping'])));
```

## 📌 Status codes

Este middleware pode retornar os seguintes status codes:

- [401](https://httpstatuses.com/401) — Não autorizado (`Unauthorized`): credencial ausente, tipo de autenticação inválido ou usuário/senha inválidos;
- [500](https://httpstatuses.com/500) — Erro interno no servidor (`InternalServerError`): erro ao decodificar o Base64 das credenciais.

## Ordem na cadeia

O Basic Auth é um middleware de autenticação: registre-o **depois** do `Jhonson` e próximo do handler, como na composição típica — `HandleException → Logger → CORS → Jhonson → JWT/Basic Auth`. Para proteger só algumas rotas, registre-o com `AddCallback` em vez de `Use` global; veja [Usando middlewares](using-middlewares.md).

## ⚠️ Avisos

- Basic Auth envia as credenciais em Base64 — que **não** é criptografia. Use sempre com HTTPS; veja [HTTPS e TLS](../guide/ssl-tls.md).
- Link para o repositório: [https://github.com/HashLoad/horse-basic-auth](https://github.com/HashLoad/horse-basic-auth).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Horse Basic Auth` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-basic-auth/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
