# ADR-003: Agenda de retry e dead-letter queue separada

- **Status:** Aceita na reunião; contagem de tentativas pendente
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Decisores:** participantes da reunião

## Contexto

Destinos externos podem estar indisponíveis ou responder com falha. O sistema precisa tentar a entrega novamente e permitir tratamento manual de eventos que esgotarem a política. A reunião definiu uma sequência de intervalos, mas não esclareceu se ela conta tentativas totais ou retries além da tentativa inicial.

## Decisão

Usar a sequência informada de intervalos `1m / 5m / 30m / 2h / 12h`. Depois de esgotada a política aprovada, encaminhar a falha a uma tabela `webhook_dead_letter` separada e disponibilizar replay manual a um administrador, com auditoria de quem o executou. A reunião não define se o registro é copiado, movido ou representado de outra forma; a semântica de contagem também permanece explicitamente em aberto.

**Proposta de fechamento para aprovação (não é decisão da reunião):** interpretar os cinco intervalos como cinco retries, cada um agendado após a falha da tentativa anterior. Isso significa uma tentativa inicial mais cinco retries (seis envios no total) e encaminhamento à DLQ após falha do sexto envio. Essa leitura preserva todos os intervalos registrados, mas diverge da afirmação da reunião de “cinco tentativas totais”; a divergência precisa de aprovação explícita antes da implementação. O prazo até a DLQ também depende da definição de quando cada intervalo começa e de quais falhas são retryable.

## Alternativas consideradas

1. **Retry indefinido.** Evitaria abandonar automaticamente um evento, mas poderia manter entregas problemáticas indefinidamente e consumir recursos; rejeitado.
2. **Parar após três tentativas.** Reduziria o tempo gasto em cada entrega, mas daria menos oportunidade de recuperação; rejeitado em favor dos intervalos discutidos.
3. **Representar DLQ como apenas mais um status na outbox.** Simplificaria o número de tabelas, mas a equipe escolheu uma tabela separada para dead letters.

## Consequências

### Positivas

- A agenda é finita e previsível quanto aos intervalos registrados.
- Falhas persistentes ficam separadas e podem ser tratadas por replay administrativo.
- A ação de replay é auditável.

### Negativas

- Até a definição da contagem, não se pode calcular o número total de tentativas nem o tempo máximo até a DLQ.
- O procedimento de replay, incluindo identidade do evento e proteção contra duplicatas, requer especificação.
- A retenção da DLQ e dos registros de entrega não foi definida.

## Questões em aberto

- Os cinco intervalos representam cinco retries após a tentativa inicial ou cinco tentativas totais? Quando cada contador é incrementado?
- Replay preserva o mesmo `event_id` ou cria outra identidade? Como impedir replay concorrente?
- Qual é a retenção da DLQ e do histórico?

## Rastreabilidade

- Reunião: [T-07](../TRACKER.md#t-07), [T-08](../TRACKER.md#t-08), [T-17](../TRACKER.md#t-17), [T-23](../TRACKER.md#t-23), [T-30](../TRACKER.md#t-30), [T-31](../TRACKER.md#t-31), [T-38](../TRACKER.md#t-38), [T-39](../TRACKER.md#t-39)
- Autorização ADMIN e identidade disponíveis como padrão no código: `src/middlewares/auth.middleware.ts:6-16,27-61`.
