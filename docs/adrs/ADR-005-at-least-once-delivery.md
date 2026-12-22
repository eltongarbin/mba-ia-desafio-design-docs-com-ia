# ADR-005: Reentregas com possíveis duplicatas e identidade de evento

- **Status:** Aceita na reunião; semântica de replay pendente
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Decisores:** participantes da reunião

## Contexto

Falhas de rede podem acontecer após o destino receber um evento e antes de o OMS registrar a resposta. Um retry pode, portanto, repetir uma entrega que o cliente já processou.

## Decisão

A reunião chamou a política de **at-least-once** ([T-05](../TRACKER.md#t-05), [T-25](../TRACKER.md#t-25)). Como a política tem retries finitos e envia falhas esgotadas à DLQ ([ADR-003](ADR-003-retry-schedule-and-dead-letter-queue.md)), esse rótulo não significa garantia incondicional de que todo evento chegará ao endpoint: após o esgotamento, a entrega depende de replay manual e bem-sucedido. O comportamento especificado é reentregar durante a agenda aprovada, admitindo duplicatas, e enviar `X-Event-Id` estável entre tentativas para permitir deduplicação pelo consumidor. Não prometer exactly-once; a identidade no replay permanece pendente.

## Alternativas consideradas

1. **Exactly-once.** Evitaria duplicatas se fosse garantível de ponta a ponta, mas a reunião rejeitou essa garantia e adotou o rótulo at-least-once com deduplicação do cliente. A política finita de retries/DLQ, porém, não garante entrega eventual sem replay bem-sucedido.
2. **Não fornecer um identificador estável.** É uma alternativa plausível de desenho, mas não há evidência de que tenha sido discutida na reunião. Sua desvantagem seria dificultar a correlação/deduplicação; a decisão efetivamente registrada inclui `X-Event-Id`.

## Consequências

### Positivas

- A API não precisa bloquear a mudança do pedido para assegurar confirmação do destino.
- O consumidor dispõe de uma chave explícita para deduplicar reentregas.

### Negativas

- O consumidor precisa implementar deduplicação idempotente.
- A semântica de identidade do replay da DLQ ainda não está decidida.
- A reunião registra expectativa implícita de ordenação por `order_id` no fluxo normal com worker único, sem ordenação global; priorizar pendências por `created_at` é o critério operacional proposto. Isso não define garantia estrita da ordem final sob retries/replay. Como possibilidade técnica não discutida na reunião, evento posterior pode ser entregue enquanto o anterior aguarda retry; a ordenação do replay também não foi definida ([T-22](../TRACKER.md#t-22), [T-35](../TRACKER.md#t-35), [T-39](../TRACKER.md#t-39), [A-01](../TRACKER.md#a-01)).

## Questões em aberto

- A operação de replay preserva o `event_id` ou gera um novo?
- Existe alguma garantia de ordem por pedido ou endpoint quando uma entrega anterior está atrasada?

## Rastreabilidade

- Reunião: [T-05](../TRACKER.md#t-05), [T-18](../TRACKER.md#t-18), [T-25](../TRACKER.md#t-25), [T-35](../TRACKER.md#t-35), [T-39](../TRACKER.md#t-39)
- Análise técnica: [A-01](../TRACKER.md#a-01) distingue a possibilidade de ultrapassagem por retry e a ordenação de replay indefinida, sem atribuí-las à reunião.
