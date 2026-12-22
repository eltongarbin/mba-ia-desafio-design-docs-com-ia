# RFC: Webhooks de notificação de mudança de status de pedidos

| Campo | Valor |
|---|---|
| **Autor** | Elton Nascimento |
| **Status** | Proposed — revisão pendente |
| **Data do registro** | 2026-12-22 (revisão documental; a data da reunião não consta na transcrição) |
| **Revisores** | Marcos, Bruno, Diego, Larissa e Sofia |
| **Escopo** | Notificar sistemas consumidores quando o status de um pedido mudar |

> Este RFC consolida decisões registradas na reunião, mas mantém em aberto os detalhes que não foram fechados. A reunião decidiu os métodos e caminhos relativos `GET /webhooks/:id/deliveries` e `POST /admin/webhooks/dead-letter/:id/replay`; o prefixo `/api/v1` e os contratos HTTP detalhados ainda não foram acordados e aparecem como propostas no [FDD](FDD.md). As referências a código neste documento são localizadores já registrados e não foram revalidadas nesta rodada.

## Resumo executivo (TL;DR)

Adicionar notificações webhook para transições de status de pedidos no OMS. Quando houver configuração inscrita no status de destino, a aplicação gravará um snapshot do evento na outbox MySQL dentro da transação que altera o pedido; sem correspondência, não inserirá evento de webhook. Um único worker separado consultará a outbox a cada 2 segundos e tentará entregar os eventos por HTTPS com retries finitos; reentregas podem gerar duplicatas, identificadas por `X-Event-Id` para deduplicação pelo consumidor. A reunião chamou o modelo de at-least-once, mas retries finitos e DLQ não garantem que todo evento chegue ao endpoint sem replay manual bem-sucedido. O desenho usa HMAC-SHA256 por endpoint e uma dead-letter queue (DLQ) separada com replay administrativo auditável.

A meta registrada para entrega é **menos de 10 segundos**. A reunião também limitou o corpo a 64 KB, determinou timeout outbound de 10 segundos e excluiu os itens do pedido do payload. Ela registra cinco tentativas totais e cinco intervalos (`1m / 5m / 30m / 2h / 12h`), mas a correspondência entre eles e a tentativa inicial não está clara. A proposta para aprovação é tratar os intervalos como cinco retries após um envio inicial, totalizando seis tentativas; isso diverge do registro de cinco tentativas totais e não deve ser implementado sem aprovação explícita. O formato exato de campos, o sucesso HTTP e vários detalhes operacionais também precisam de aprovação.

## Contexto e problema

Sistemas consumidores precisam reagir às mudanças de status sem depender de polling próprio do OMS. Uma chamada HTTP síncrona ligada à alteração do pedido faria a disponibilidade de um endpoint de terceiro interferir no fluxo de escrita. A solução precisa conservar o evento mesmo se o destino estiver indisponível, permitir retries e expor histórico de entregas.

O código atual persiste a mudança de status e o histórico do pedido dentro de uma transação Prisma (`src/modules/orders/order.service.ts:126-179`). O desenho proposto estende esse limite transacional com o registro da outbox, sem executar HTTP dentro da transação.

## Objetivos

- Notificar destinos HTTPS de transições relevantes de status em menos de 10 segundos.
- Gravar mudança do pedido e evento a notificar atomicamente.
- Assinar entregas por endpoint e permitir rotação de secret com 24 horas de sobreposição.
- Tentar entregas segundo os intervalos registrados, preservando falhas persistentes numa DLQ separada.
- Oferecer configuração de webhooks, histórico limitado às últimas 100 entregas e replay administrativo auditável.
- Especificar CRUD para usuários autenticados, respeitando o papel registrado na reunião ([T-12](TRACKER.md#t-12)); isso não autoriza acesso entre clientes. Como a associação usuário–`customer_id` continua pendente ([T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34)), não expor configurações nem histórico até definir e implementar essa regra e validar acesso permitido e isolamento entre clientes.
- Reutilizar os padrões atuais de módulos, schemas Zod, `AppError`, Pino e middleware centralizado de erros; a convenção `WEBHOOK_*` foi acordada, mas os códigos individuais e seus status continuam propostos. ([T-43](TRACKER.md#t-43), [C-04](TRACKER.md#c-04), [C-05](TRACKER.md#c-05), [C-06](TRACKER.md#c-06), [C-07](TRACKER.md#c-07), [C-08](TRACKER.md#c-08))

## Fora de escopo

Dashboard operacional, e-mail de falha, arquivamento de eventos entregues após aproximadamente 30 dias, garantia de ordenação global e suporte inicial a múltiplos workers ficam fora do primeiro corte. Ver a lista consolidada no [PRD](PRD.md#8-escopo-e-fora-de-escopo).

## Proposta técnica

Estender a transação existente de mudança de status para persistir um snapshot na outbox MySQL e delegar o envio a um worker Node separado, que faz polling e entrega assíncrona por HTTPS. O desenho desacopla a escrita do pedido da disponibilidade dos consumidores, com assinatura HMAC por endpoint, retries finitos, DLQ e replay administrativo auditável. No FDD, os métodos e caminhos relativos de histórico e replay refletem decisões da reunião; o prefixo `/api/v1` e os contratos detalhados de API e de fio permanecem como propostas até aprovação.

### Decisões relacionadas (ADRs)

1. [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-mysql-transactional-outbox.md): gravar o evento junto à alteração do status.
2. [ADR-002 — Um worker separado com polling](adrs/ADR-002-single-polling-worker.md): um processo na mesma stack/banco, polling a cada 2 segundos.
3. [ADR-003 — Agenda de retry e DLQ separada](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md): intervalos `1m / 5m / 30m / 2h / 12h`; DLQ própria e replay manual ADMIN auditável.
4. [ADR-004 — HMAC-SHA256 com secret por endpoint](adrs/ADR-004-endpoint-hmac-secrets.md): secret gerado pela plataforma e aceitação do secret anterior por 24 horas durante rotação.
5. [ADR-005 — Reentregas com possíveis duplicatas](adrs/ADR-005-at-least-once-delivery.md): `X-Event-Id` permite deduplicação; a política finita não assegura entrega ao endpoint após esgotamento sem replay bem-sucedido.
6. [ADR-006 — Snapshot do evento sem itens](adrs/ADR-006-order-status-event-payload.md): snapshot no momento da inserção, campos básicos e sem `items`; detalhes completos continuam consultáveis em `GET /api/v1/orders/:id` (prefixo existente; a transcrição registra `/orders/:id` sem o prefixo).

### Fluxo proposto

1. A API valida e autoriza a mudança de status do pedido.
2. Dentro da mesma transação que altera o status e grava o histórico, a aplicação filtra as configurações pelas inscritas no status de destino e cria o snapshot na outbox somente para as correspondências. Se nenhuma configuração do cliente estiver inscrita nesse status, não insere evento de webhook. A cardinalidade exata do fan-out continua aberta.
3. No fluxo normal, um único worker consulta a outbox a cada 2 segundos e prioriza eventos pendentes mais antigos por `created_at`; envia cada evento ao endpoint HTTPS, com timeout de 10 segundos, `X-Event-Id` e assinatura HMAC-SHA256. A reunião registra expectativa implícita de ordenação por `order_id`, mas não ordenação global; `created_at` é critério operacional proposto, não garantia estrita da ordem final. Retries podem permitir que evento posterior seja entregue enquanto o anterior aguarda nova tentativa — possibilidade técnica não discutida na reunião — e a ordenação do replay não foi definida. A necessidade de garantia estrita por pedido/endpoint segue em aberto ([T-22](TRACKER.md#t-22), [T-33](TRACKER.md#t-33), [T-35](TRACKER.md#t-35), [T-39](TRACKER.md#t-39), [A-01](TRACKER.md#a-01)).
4. Falhas seguem os intervalos `1m / 5m / 30m / 2h / 12h`. A reunião registra cinco tentativas totais, mas não esclarece se a tentativa inicial está incluída nesses cinco intervalos. Proposta para aprovação, não decisão: tratar os intervalos como cinco retries após o envio inicial (seis envios no total), encaminhando à DLQ após falha do sexto. Como diverge do registro de cinco tentativas totais, reconciliar e aprovar a política, os critérios de retry e o início dos intervalos antes da implementação.
5. A reunião decidiu permitir replay manual por `POST /admin/webhooks/dead-letter/:id/replay`, exigir papel `ADMIN`, auditar quem executou e recolocar o item na outbox como pendente. O prefixo `/api/v1`, o status code, a semântica de `:id`, a identidade do evento no replay e o tratamento do registro original da DLQ ainda precisam ser definidos. ([T-08](TRACKER.md#t-08), [T-39](TRACKER.md#t-39))
6. A reunião decidiu o método e caminho relativo para consultar as 100 entregas mais recentes: `GET /webhooks/:id/deliveries`, com sucesso/falha, payload, resposta e tempo de resposta. O escopo exato (por configuração ou cliente), a semântica de `:id`, o prefixo `/api/v1`, a retenção e os dados exatos armazenados permanecem pendentes. “Por configuração”, usado no rascunho deste RFC, é uma proposta e não uma decisão da reunião. ([T-10](TRACKER.md#t-10), [T-38](TRACKER.md#t-38))

A sequência é intencionalmente simples; o [FDD](FDD.md) distingue os métodos/caminhos relativos decididos do prefixo `/api/v1`, das respostas e dos demais detalhes de contrato ainda propostos. Nada disso indica que a API já esteja implementada.

## Alternativas avaliadas

| Alternativa | Trade-off | Resultado |
|---|---|---|
| Envio síncrono durante a alteração do pedido | Menos componentes, porém o tempo de resposta e a disponibilidade do sistema terceiro afetam o fluxo do OMS; o evento também fica sujeito ao limite da requisição. | Não escolhida em favor de outbox e entrega assíncrona. |
| Broker externo, como Redis Streams | Recursos de fila e desacoplamento, com custo de nova infraestrutura, operação e consistência entre banco e broker. | Não escolhido; a solução inicial reutiliza MySQL e a stack existente. |
| Polling por vários workers desde o início | Mais throughput potencial, mas exige estratégia de reserva, locking, concorrência e ordenação ainda não definida. | Adiado no primeiro corte; começar com um worker. Isso não é tratado como rejeição definitiva da alternativa. |
| Trigger de banco como mecanismo de reatividade do worker | Foi discutido que o trigger executa SQL, mas não notifica diretamente um processo externo; gravar arquivo ou chamar endpoint foi considerado improviso. Não é alternativa à outbox transacional. | A equipe aceitou polling a cada 2 segundos para atender à meta registrada; a conversa não registra rejeição geral de triggers. ([T-44](TRACKER.md#t-44), [T-14](TRACKER.md#t-14)) |

As alternativas e seus trade-offs refletem a comparação para decisão; a linha de trigger registra a discussão de reatividade, não uma comparação de mecanismos de persistência. Apenas os resultados identificados como decisão acima são tratados como acordados. A rastreabilidade e as âncoras específicas estão em [TRACKER](TRACKER.md).

<a id="questoes-em-aberto-para-revisao"></a>

## Questões em aberto para revisão

1. Como reconciliar as cinco tentativas totais mencionadas com os cinco intervalos (`1m / 5m / 30m / 2h / 12h`)? Proposta para aprovação, não decisão da reunião: tratar os cinco intervalos como cinco retries após a tentativa inicial, totalizando seis envios e encaminhando à DLQ após falha do sexto; isso preserva os intervalos, mas diverge explicitamente do registro de cinco tentativas totais. Aprovar ou rejeitar essa interpretação antes da implementação, incluindo quando cada intervalo começa. Qual resposta HTTP conta como entrega bem-sucedida e quais erros são retryable?
2. A outbox é criada uma vez por transição ou uma vez por endpoint inscrito? Como representar endpoints que compartilham o mesmo evento?
3. Como autorizar que uma pessoa administre um `customer_id` específico? O JWT atual expõe `id`, `email` e `role`, mas não `customer_id` (`src/middlewares/auth.middleware.ts:6-25`; referência não revalidada nesta rodada). A permissão registrada para qualquer papel autenticado não resolve o escopo entre clientes. Recomendação de segurança para aprovação: derivar o escopo do cliente no servidor a partir da identidade autenticada e verificar autorização em cada operação, sem confiar no `customer_id` enviado pelo chamador como prova de acesso. Até definir e implementar a associação e testar casos permitidos e negativos de isolamento, não expor CRUD de configurações nem histórico. ([T-12](TRACKER.md#t-12), [T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34))
4. A reunião registra uma expectativa implícita de ordenação por `order_id` no fluxo normal com worker único; é necessária uma garantia estrita de ordem final por pedido ou endpoint? A seleção por `created_at` não assegura essa garantia diante de retries, que podem permitir a entrega de evento posterior enquanto o anterior aguarda nova tentativa (possibilidade técnica não discutida na reunião); a ordenação do replay também não foi definida ([T-22](TRACKER.md#t-22), [T-35](TRACKER.md#t-35), [T-39](TRACKER.md#t-39), [A-01](TRACKER.md#a-01)).
5. Qual codificação/nome de header será usado para HMAC e quais bytes exatos serão assinados? A reunião cita como sugestões `X-Signature`, `X-Timestamp` e `X-Webhook-Id`, mas não fecha o formato.
6. Como a rotação apresenta o novo secret e remove o antigo ao fim das 24 horas?
7. Qual é a retenção de histórico e DLQ, e o replay mantém o mesmo `event_id`?
8. Quais tamanho de lote e mecanismo de locking/reserva o worker usará, e como será operado após falha do processo?
9. Qual métrica/população define o alvo de entrega <10s (por exemplo, percentil e janela de medição)? A reunião registrou o limite, não a estatística de agregação.

## Impacto e riscos

A mudança adiciona uma escrita transacional na outbox MySQL e um processo worker separado para entrega, histórico e tratamento de falhas. A API de pedidos não aguardará os endpoints; consumidores precisarão tolerar reentregas e deduplicar por `X-Event-Id`. A exposição do CRUD e do histórico depende ainda da definição e validação da autorização por `customer_id`.

- **Evento não entregue ou duplicado:** a transação e outbox evitam a lacuna entre estado e evento; retries finitos podem duplicar chamadas e, ao esgotar a política, deixam o evento na DLQ. A entrega ao endpoint após esse ponto depende de replay manual bem-sucedido; o consumidor deve deduplicar por `X-Event-Id`.
- **Backlog ou indisponibilidade do worker:** um único processo limita throughput; alertas de idade da outbox e runbook são propostas do FDD.
- **Exposição de credenciais/dados:** assinatura com secret por endpoint reduz compartilhamento, mas armazenamento, mascaramento e retenção devem ser aprovados.
- **Destino malicioso ou URL insegura:** exigir HTTPS é decisão registrada; validar IPs privados/redirecionamentos como proteção contra SSRF é uma recomendação de segurança ainda sujeita à revisão.
- **Incerteza sobre retries:** sem contagem fechada, não há prazo máximo confiável até a DLQ.

## Plano de rollout

Proposta: implementar e validar em ambiente não produtivo; habilitar para um conjunto pequeno de configurações; observar latência, backlog, retries e DLQ antes de ampliar. Não expor configurações nem histórico até definir e implementar a autorização por `customer_id` e testar tanto acesso permitido quanto isolamento entre clientes. Antes do deploy, cumprir a reserva solicitada na reunião de pelo menos dois dias úteis para revisão de segurança, especialmente de HMAC e geração de secrets ([T-45](TRACKER.md#t-45)); esse registro é um compromisso de planejamento, não evidência de revisão já concluída. A reunião não definiu mecanismo de feature flag, rollout ou rollback; estes itens precisam de decisão operacional antes do lançamento.

## Referências

- [PRD](PRD.md)
- [FDD](FDD.md)
- [Tracker de evidências](TRACKER.md)
- [ADRs](adrs/README.md) e as seis decisões listadas acima
