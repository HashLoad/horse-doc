---
title: Horse CORS
type: iniciante
order: 1
---

# Horse CORS

O **[Horse CORS](https://github.com/HashLoad/horse-cors)** é o middleware de **CORS** do Horse: ele adiciona os cabeçalhos `Access-Control-*` às respostas, para que o navegador permita que um front-end em outra origem consuma a sua API. Ele não é um mecanismo de segurança — CORS não protege a API contra requisições diretas (curl, Postman, outro servidor): ele só diz ao navegador quais origens cruzadas são permitidas.

- **Versão:** 1.0.9
- **Repositório:** [HashLoad/horse-cors](https://github.com/HashLoad/horse-cors)
- **Licença:** MIT

## ❓ O que é CORS?

Cross-Origin Resource Sharing (CORS) é um mecanismo baseado em cabeçalho HTTP que permite que um servidor indique quaisquer origens (domínio, esquema ou porta) diferentes da sua, a partir da qual um navegador deve permitir o carregamento de recursos. O CORS também conta com um mecanismo pelo qual os navegadores fazem uma solicitação de "comprovação" ao servidor que hospeda o recurso de origem cruzada, a fim de verificar se o servidor permitirá a solicitação real. Nesse preflight, o navegador envia cabeçalhos que indicam o método HTTP e os cabeçalhos que serão usados na solicitação real.

Um exemplo de solicitação cross-origin: o código JavaScript de front-end servido de `https://domain-a.com` usa XMLHttpRequest para fazer uma solicitação para `https://domain-b.com/data.json`.

Por motivos de segurança, os navegadores restringem solicitações HTTP de origem cruzada iniciadas a partir de scripts. Por exemplo, XMLHttpRequest e a API Fetch seguem a política de mesma origem. Isso significa que um aplicativo da Web que usa essas APIs só pode solicitar recursos da mesma origem da qual o aplicativo foi carregado, a menos que a resposta de outras origens inclua os cabeçalhos CORS corretos.

O mecanismo CORS suporta solicitações seguras de origem cruzada e transferências de dados entre navegadores e servidores. Os navegadores modernos usam CORS em APIs como XMLHttpRequest ou Fetch para mitigar os riscos de solicitações HTTP de origem cruzada.

Saiba mais sobre o CORS em: [https://developer.mozilla.org/pt-BR/docs/Web/HTTP/CORS](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/CORS).

## ⚙️ Instalação

Você pode instalar facilmente utilizando o comando [`boss install`](https://github.com/HashLoad/boss):

```sh
boss install horse-cors
```

Ou, se você preferir instalar manualmente, basta adicionar a pasta em seu projeto, em _Project > Options > Resource Compiler > Directories and Conditionals > Include file search path_:

```
../horse-cors/src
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
      Horse.CORS, // Esta unit é necessária
      System.SysUtils;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(CORS);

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
      Horse.CORS, // Esta unit é necessária
      SysUtils;

    procedure GetPing(Req: THorseRequest; Res: THorseResponse; Next: TNextProc);
    begin
      Res.Send('Pong');
    end;

    begin
      // Necessário para adicionar o Middleware no Horse:
      THorse.Use(CORS);

      THorse.Get('/ping', GetPing);

      THorse.Listen(9000);
    end.
    ```

## ⚙️ Configuração — o singleton `HorseCORS`

A configuração é fluente e feita no objeto global `HorseCORS`, **antes** do `THorse.Use(CORS)`:

```delphi
HorseCORS
  .AllowedOrigin('*')
  .AllowedCredentials(True)
  .AllowedHeaders('*')
  .AllowedMethods('*')
  .ExposedHeaders('*');

THorse.Use(CORS);
```

| Opção | Descrição | Padrão |
| ----- | --------- | ------ |
| `AllowedOrigin('*')` | Origem permitida (`'*'` aceita qualquer origem; uma lista separada por vírgula, ponto e vírgula ou espaço restringe as origens — origem fora da lista recebe `'null'`) | `'*'` |
| `AllowedCredentials(True)` | Permite o envio de credenciais (cookies, header `Authorization`) | `True` (`'true'`) |
| `AllowedHeaders('*')` | Cabeçalhos que o cliente pode enviar | `'*'` |
| `AllowedMethods('*')` | Métodos HTTP permitidos | `'*'` |
| `ExposedHeaders('*')` | Cabeçalhos da resposta que o JavaScript do cliente pode ler | `'*'` |

Os padrões acima são os valores iniciais definidos no fonte (`Horse.CORS.pas`, seção `initialization`) — o README não traz tabela de defaults. Sem nenhuma configuração, o middleware já responde com CORS liberado para qualquer origem.

> **Atenção:** a configuração vive em variáveis globais da unit (`Horse.CORS.pas`). Não é possível rodar dois servidores Horse com políticas de CORS diferentes no mesmo processo — a última configuração aplicada vale para todos. Veja [Escrevendo middlewares](writing-middlewares.md).

> **Nota:** o exemplo do README do middleware mostra `.AllowedCredentials('true')` com string; no fonte atual o parâmetro é `Boolean` (`.AllowedCredentials(True)`). Os exemplos desta página seguem o fonte.

## Como funciona

Para cada requisição, o middleware adiciona os cinco cabeçalhos `Access-Control-*` à resposta. Se a origem da requisição não estiver na lista de `AllowedOrigin`, a origem respondida é `'null'` — o navegador então bloqueia a leitura da resposta. Requisições `OPTIONS` (o preflight do navegador) são respondidas diretamente com `204 No Content`, sem chegar ao handler.

## Ordem na cadeia

O CORS é um middleware de borda: registre-o cedo, logo depois do `HandleException`/`Logger` e antes do `Jhonson`/`JWT`, como na composição típica — `HandleException → Logger → CORS → Jhonson → JWT`. Assim, até as respostas de erro e de autenticação já saem com os cabeçalhos CORS, e o preflight `OPTIONS` é respondido antes de qualquer validação.

## ⚠️ Avisos

- Link para o repositório: [https://github.com/HashLoad/horse-cors](https://github.com/HashLoad/horse-cors).
- Caso tenha alguma sugestão, envie um **Pull Request**.
- O `Horse CORS` é gratuito e Open Source, está licenciado pela [MIT License](https://github.com/HashLoad/horse-cors/blob/master/LICENSE).

--8<-- "includes/abbreviations.md"
