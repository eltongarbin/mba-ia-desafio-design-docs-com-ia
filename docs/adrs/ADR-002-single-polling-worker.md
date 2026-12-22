# ADR-002: Um worker separado com polling

- **Status:** Aceita na reunião; registrada para revisão do pacote
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Decisores:** participantes da reunião

## Contexto

O evento precisa ser entregue fora da requisição que altera o status. A equipe também decidiu evitar adicionar infraestrutura de fila ao escopo atual.

## Decisão

Executar um único worker separado da API, usando a mesma stack e o mesmo banco MySQL, que consulta a outbox a cada 2 segundos e processa os eventos pendentes. Não iniciar com vários workers nem com uma fila adicional.

A reunião registra expectativa implícita de ordenação por `order_id` no fluxo normal com worker único, sem ordenação global; `created_at` é o critério operacional proposto para priorizar pendências antigas. Essa expectativa não define garantia estrita da ordem final sob retries/replay. Como possibilidade técnica não discutida na reunião, se evento anterior ficar inelegível até seu próximo retry, evento posterior pode ser entregue primeiro; a ordem do replay também não foi definida ([T-22](../TRACKER.md#t-22), [T-35](../TRACKER.md#t-35), [T-39](../TRACKER.md#t-39), [A-01](../TRACKER.md#a-01)).

## Alternativas consideradas

1. **HTTP síncrono na API de pedidos.** Menos componentes, porém a latência/falha do destino afeta a operação do pedido; rejeitada na reunião em favor da entrega assíncrona.
2. **Vários workers concorrentes desde o primeiro corte.** Poderiam aumentar capacidade, mas exigiriam coordenação, locking e ordenação ainda não definidos. A reunião adiou essa evolução e definiu começar com um worker; não rejeitou múltiplos workers como opção futura.

A reunião também discutiu trigger de banco como possível mecanismo para tornar o worker mais reativo. Diego explicou que o trigger executa SQL, mas não notifica diretamente um processo externo; gravar arquivo ou chamar endpoint foram considerados improvisos. Isso não foi uma alternativa à outbox nem uma rejeição geral de triggers: para este fluxo, a equipe aceitou polling a cada 2 segundos, compatível com a meta de entrega registrada. ([T-44](../TRACKER.md#t-44), [T-14](../TRACKER.md#t-14))

## Consequências

### Positivas

- Mantém a entrega assíncrona sem broker adicional.
- O intervalo de polling de 2 segundos dá uma cadência concreta para buscar pendências.
- O escopo de operação inicial permanece restrito a um processo de worker.

### Negativas

- Um worker é um limite de throughput e pode tornar-se ponto único de atraso/falha.
- Polling frequente consulta o banco mesmo quando não há eventos.
- O desenho não define como evoluir com segurança para múltiplos workers.

## Questões em aberto

Tamanho de lote, mecanismo de reserva/locking, comportamento após falha do processo e eventual estratégia futura para concorrência ainda precisam ser definidos antes de escalar o worker.

## Rastreabilidade

- Reunião: [T-04](../TRACKER.md#t-04), [T-14](../TRACKER.md#t-14), [T-15](../TRACKER.md#t-15), [T-22](../TRACKER.md#t-22), [T-32](../TRACKER.md#t-32), [T-35](../TRACKER.md#t-35), [T-40](../TRACKER.md#t-40), [T-44](../TRACKER.md#t-44)
- Análise técnica: [A-01](../TRACKER.md#a-01) registra a possível ultrapassagem durante retry e a ordem de replay indefinida; não são conclusões da reunião.
- Integração na aplicação: `src/app.ts:26-75` e `src/routes/index.ts:13-30` são referências de composição da API; o worker será um processo novo, não um handler HTTP.
