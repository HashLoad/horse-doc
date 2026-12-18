# Pool de buffers de memória

Este é um tópico **avançado**. Você não precisa entender nada desta página para usar o Horse: o pool de buffers trabalha por baixo dos panos e o uso normal do framework já se beneficia dele sem nenhuma configuração.

> **Versão:** Horse 3.3.16. Units: `Horse.Core.MemoryBufferPool`.

## O problema

Normalmente, um framework web aloca novas estruturas de memória para cada requisição e cada resposta (com `TMemoryStream` ou `TBytesStream`). Em aplicações Delphi/FPC altamente concorrentes, a alocação e desalocação contínuas (`GetMem`/`FreeMem`) causam:

1. **Fragmentação de heap:** a memória física se divide em blocos cada vez menores.
2. **Contenção de lock:** as threads do servidor disputam o mutex global do gerenciador de memória ao alocar, travando threads e reduzindo a eficiência da CPU.

## A solução

O Horse implementa um pool de buffers thread-safe baseado em pilha (`THorseMemoryBufferPool`) e um stream reciclável (`THorsePooledStream`, herdeiro de `TStream`).

Em vez de alocar memória nova:

1. **Corpo da requisição:** providers de alta performance (como HttpSys e epoll) obtêm um buffer pré-alocado do pool para ler e processar os dados do socket.
2. **Corpo da resposta:** handlers que enviam bytes — ou um corpo vazio — obtêm streams do pool.
3. **Reciclagem automática:** quando o handler termina e o stream é liberado com `.Free`, o buffer `TBytes` subjacente volta automaticamente ao pool global, para a próxima requisição.

O resultado é um mapeamento de payload de requisição e resposta com **zero alocação** na imensa maioria das operações HTTP.

## Uso transparente: você não precisa fazer nada

Para o consumidor comum do framework, essa otimização é **100% transparente**. Nenhuma rota ou middleware precisa ser reescrita para se beneficiar dela. O código típico continua exatamente o mesmo:

```pascal
THorse.Get('/ping',
  procedure(Req: THorseRequest; Res: THorseResponse)
  begin
    Res.Send('pong'); // usa o pool de buffers de memória por baixo dos panos
  end);
```

Isso inclui o caso do corpo vazio: `Res.Send('')` no Indy usa um stream vazio do pool, em vez de deixar o Indy gerar uma página HTML de erro — veja [THorseResponse](../api/response.md).

## Uso avançado (para middlewares e I/O personalizado)

Se você desenvolve middlewares ou handlers com streaming pesado ou manipulação de arquivos, pode usar o pool voluntariamente para evitar alocações de heap:

```pascal
uses
  Horse,
  Horse.Core.MemoryBufferPool,
  System.Classes;

begin
  THorse.Get('/report',
    procedure(Req: THorseRequest; Res: THorseResponse)
    var
      LStream: TStream;
    begin
      // Obtém um stream pré-alocado do pool global (thread-safe)
      LStream := THorseMemoryBufferPool.DefaultPool.AcquireStream;
      try
        // Escreve o conteúdo no stream do pool
        LStream.WriteBuffer(PChar('Report Data...')^, 14);

        // Devolve o stream. O Horse transmite os dados e chama
        // LStream.Free automaticamente, devolvendo o buffer ao pool.
        Res.SendFile(LStream, 'report.txt');
      except
        LStream.Free; // garante a devolução ao pool em caso de exceção
        raise;
      end;
    end);

  THorse.Listen(9000);
end;
```

Regras desse uso avançado:

- **Quem adquire, devolve.** Se `Res.SendFile` (ou `Send`, `Download`, `Render`) assumir o stream, ele passa a pertencer à resposta — não dê `Free` nele depois. Só libere no caminho de exceção, antes de entregar o stream à resposta.
- **Não guarde o stream além do request.** O buffer é reciclado: depois do `Free`, o mesmo `TBytes` pode ser entregue a outra thread. Guardar referência ao stream (ou ao `InternalBuffer`) após liberá-lo é uso após liberação.
- **Não presuma o tamanho do buffer.** O stream cresce geometricamente conforme você escreve (`SetSize` dobra a capacidade quando necessário). Escreva o que precisar; o pool decide o que reciclar.

## Configuração interna do pool

Por padrão, o pool global é inicializado com:

| Parâmetro | Valor padrão |
|---|---|
| Tamanho padrão do buffer | `65.536 bytes` (64 KB) |
| Tamanho máximo da pilha do pool | `1.024` buffers inativos mantidos em RAM |
| Tamanho máximo reciclável do buffer | `2.097.152 bytes` (2 MB) |

> **Buffer acima de 2 MB é descartado.** Se um stream crescer dinamicamente além de 2 MB (por exemplo, ao lidar com um upload muito grande), ele é descartado ao ser destruído e um buffer novo de 64 KB é criado e devolvido ao pool. Isso evita inflar o consumo fixo de RAM e mantém o uso de memória estável.

Esses valores são os parâmetros do construtor:

```pascal
constructor Create(
  const ABufferSize: Integer = 65536;
  const AMaxPoolSize: Integer = 1024;
  const AMaxBufferSizeToPool: Integer = 2097152);
```

O pool global é acessado por `THorseMemoryBufferPool.DefaultPool` (instância lazy, criada na primeira utilização) e pode ser finalizado explicitamente com `THorseMemoryBufferPool.UnInitialize` — o que também acontece automaticamente na finalização da unit.

## Referência rápida da API

| Membro | Efeito |
|---|---|
| `THorseMemoryBufferPool.Create(ABufferSize = 65536; AMaxPoolSize = 1024; AMaxBufferSizeToPool = 2097152)` | Cria um pool com os limites informados |
| `THorseMemoryBufferPool.DefaultPool` | Pool global (propriedade de classe, somente leitura) |
| `THorseMemoryBufferPool.UnInitialize` | Libera o pool global |
| `AcquireBuffer: TBytes` | Obtém um buffer do pool (ou aloca um novo de 64 KB se o pool estiver vazio) |
| `ReleaseBuffer(var ABuffer: TBytes)` | Devolve um buffer ao pool (descarta se estiver acima do teto ou se o pool estiver cheio; zera a variável) |
| `AcquireStream: THorsePooledStream` | Obtém um stream reciclável sobre um buffer do pool |
| `THorsePooledStream.Read / Write / Seek` | Operações de `TStream` sobre o buffer interno |
| `THorsePooledStream.ToBytes: TBytes` | Copia o conteúdo escrito para um `TBytes` novo |
| `THorsePooledStream.AsString: string` | Conteúdo escrito como string UTF-8 |
| `THorsePooledStream.InternalBuffer: TBytes` | O buffer interno (não o copie nem o guarde após o `Free`) |

A referência normativa completa está em [Internos e avançados](../api/internals.md).

## Próximos passos

- [Internos e avançados](../api/internals.md) — o resumo da API do pool no contexto das demais infraestruturas internas.
- [Streaming (NDJSON e SSE)](streaming.md) — outro recurso que usa streams por baixo dos panos.
- [THorseResponse](../api/response.md) — `Send`, `SendFile`, `Download` e `Render`, que assumem a posse dos streams que recebem.

--8<-- "includes/abbreviations.md"
