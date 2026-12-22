# ADR-006: Snapshot do evento de status sem itens do pedido

- **Status:** Aceita na reunião; nomes exatos dos campos pendentes
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Decisores:** participantes da reunião

## Contexto

Uma entrega pode ocorrer depois da alteração de status que a originou. Consultar o pedido apenas no momento da entrega poderia retornar um estado mais recente, diferente do estado que disparou a notificação. Também é necessário manter os webhooks compactos e permitir que consumidores busquem o pedido completo quando precisarem.

## Decisão

No momento da inserção na outbox, materializar um snapshot do evento com identificador, tipo, timestamp e campos básicos do pedido. Não incluir `items`; o consumidor que precisar de detalhes deve buscar `GET /api/v1/orders/:id` (prefixo existente; a transcrição registra `/orders/:id` sem o prefixo). A reunião identifica como UUID o identificador do evento (`event_id`/`X-Event-Id`), não o ID da configuração de webhook; o formato deste último permanece a definir.

## Alternativas consideradas

1. **Armazenar somente `order_id` e reconstruir/consultar o pedido na hora de entregar.** Essa alternativa foi comparada explicitamente na reunião. Bruno perguntou sobre guardar apenas o ID e renderizar o evento no envio; Larissa preferiu materializar o snapshot na inserção, Diego concordou e Bruno confirmou. A decisão preserva o estado da transição, em vez de depender do estado do pedido no momento posterior da entrega. ([T-09](../TRACKER.md#t-09))
2. **Incluir os itens do pedido em cada evento.** Tornaria a notificação mais completa, mas aumentaria o payload; a decisão explícita foi não enviar `items` e usar `GET /api/v1/orders/:id` para detalhes (a transcrição registra o path relativo `/orders/:id`).

## Consequências

### Positivas

- O evento representa o contexto que existia no instante em que foi gravado.
- O payload evita copiar os itens e deixa o cliente buscar detalhes sob demanda.
- O UUID estável do evento permite identificar a entrega; o formato do ID da configuração ainda precisa ser escolhido.

### Negativas

- Campos básicos precisam ser mantidos no snapshot e não podem ser reconstruídos sem consulta.
- A lista exata de campos do payload e seus nomes ainda precisa de revisão.
- O limite de 64 KB pode rejeitar a geração de um evento; o efeito dessa rejeição na transação precisa ser tratado como parte da especificação.

## Questões em aberto

- Quais campos básicos do pedido e quais nomes de propriedades compõem o contrato estável?
- Qual é o nome exato do campo temporal e do identificador no corpo, além do header `X-Event-Id`?
- Qual operação/camada deve rejeitar um payload maior que 64 KB e qual erro deve ser retornado?

## Rastreabilidade

- Reunião: [T-09](../TRACKER.md#t-09), [T-11](../TRACKER.md#t-11), [T-18](../TRACKER.md#t-18), [T-19](../TRACKER.md#t-19), [T-42](../TRACKER.md#t-42). O UUID citado pela reunião é o do evento, não o da configuração.
- A definição exata dos campos e do formato do ID de configuração permanece pendente.
