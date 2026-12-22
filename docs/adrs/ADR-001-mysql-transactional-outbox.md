# ADR-001: Outbox transacional no MySQL

- **Status:** Aceita na reunião; registrada para revisão do pacote
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Decisores:** participantes da reunião

## Contexto

A mudança de status do pedido precisa produzir uma notificação sem tornar a disponibilidade do endpoint de destino parte da transação do OMS. Se a aplicação confirmar o novo status e falhar antes de registrar o evento, a notificação pode se perder. Se fizer HTTP síncrono, uma indisponibilidade externa pode afetar a operação do pedido.

O serviço atual já executa a alteração do status e a criação do histórico em uma transação Prisma (`src/modules/orders/order.service.ts:126-179`). A reunião escolheu registrar o evento na mesma transação MySQL.

## Decisão

Gravar um evento na outbox MySQL na mesma transação que persiste a mudança de status. A transação deve confirmar ambos os registros ou reverter ambos. O evento guarda um snapshot do payload no momento da inserção (detalhado em [ADR-006](ADR-006-order-status-event-payload.md)). Um processo separado fará a entrega assíncrona (ver [ADR-002](ADR-002-single-polling-worker.md)).

## Alternativas consideradas

1. **Enviar o webhook de forma síncrona durante a alteração do pedido.** Daria uma resposta imediata sobre a chamada externa, mas acoplaria a latência e a disponibilidade do destino ao fluxo do OMS; a reunião rejeitou essa opção em favor da entrega assíncrona.
2. **Adicionar Redis Streams ou outra infraestrutura de fila.** Ofereceria um broker dedicado, mas acrescentaria infraestrutura e operação. A reunião preferiu reutilizar MySQL e a stack existente, sem uma fila adicional.

A reunião também discutiu triggers, mas no contexto de tornar o worker mais reativo, não como alternativa à persistência transacional da outbox. A limitação registrada foi que o trigger executa SQL, mas não notifica diretamente um processo externo; arquivo ou chamada de endpoint foram citados como improvisos. O polling a cada 2 segundos foi aceito para o primeiro corte. ([T-44](../TRACKER.md#t-44), [T-14](../TRACKER.md#t-14))

## Consequências

### Positivas

- O status e o registro do evento não divergem em caso de commit ou rollback.
- A indisponibilidade do endpoint externo não precisa interromper a transação de pedido.
- O snapshot evita que uma consulta posterior altere o conteúdo histórico do evento.

### Negativas

- O MySQL passa a armazenar eventos e informações de entrega; crescimento, limpeza e retenção precisam de definição operacional.
- A escrita da outbox aumenta o trabalho dentro da transação de mudança de status.
- O modelo de fan-out — evento único por transição versus registros por endpoint — ainda não foi fechado.

## Questões em aberto

- Qual granularidade de fan-out será persistida na outbox e nas entregas?
- Qual política de retenção/arquivamento será aplicada à outbox e ao histórico?

## Rastreabilidade

- Reunião: [T-03](../TRACKER.md#t-03), [T-16](../TRACKER.md#t-16), [T-26](../TRACKER.md#t-26), [T-27](../TRACKER.md#t-27), [T-44](../TRACKER.md#t-44)
- Código existente usado como referência: `src/modules/orders/order.service.ts:126-179`.
