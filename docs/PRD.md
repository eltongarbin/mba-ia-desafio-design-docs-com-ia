# PRD: Notificações webhook de mudança de status de pedidos

- **Status:** Proposto para revisão
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Base de requisitos:** reunião transcrita; evidências e localizadores em [TRACKER](TRACKER.md). Referências `C-*` ao código não foram revalidadas nesta rodada.

## 1. Resumo do produto

O OMS deve notificar sistemas consumidores quando o status de um pedido mudar e houver ao menos uma configuração inscrita no status de destino. A mudança do pedido deve continuar independente da disponibilidade do destino: quando houver correspondência, o OMS registra o evento atomicamente no MySQL e um worker separado faz a entrega assíncrona; sem correspondência, não insere evento de webhook. Consumidores recebem um snapshot compacto, validam uma assinatura HMAC e deduplicam reentregas por `X-Event-Id`.

A proposta cobre configuração do endpoint, entrega, retries, histórico e tratamento manual de falhas. Contratos de API, wire format e aspectos operacionais ainda sujeitos a revisão estão detalhados no [RFC](RFC.md) e no [FDD](FDD.md).

## 2. Problema e oportunidade

Consumidores integrados ao OMS precisam reagir às mudanças de estado dos pedidos sem descobrir atualizações por polling. Uma integração síncrona com o endpoint do cliente exporia a mudança de status à latência e às falhas de um sistema externo. O produto precisa persistir eventos de forma confiável e oferecer uma forma autenticada de configurar e acompanhar notificações.

## 3. Usuários e necessidades

| Perfil | Necessidade |
|---|---|
| Cliente/integrador do OMS | Configurar um destino e receber eventos de status com conteúdo verificável e suficiente para iniciar o processamento. |
| Consumidor do evento | Reconhecer duplicatas por `X-Event-Id`; consultar `GET /api/v1/orders/:id` se precisar do pedido completo, incluindo itens (rota sob o prefixo existente `/api/v1`; a transcrição registra `/orders/:id` sem o prefixo). |
| Operador/admin da plataforma | Consultar resultados recentes e reexecutar manualmente eventos na DLQ, com auditoria. |
| Time que mantém o OMS | Evitar que indisponibilidade de destino quebre a atualização de pedido e operar retries/backlog. |

## 4. Objetivos e métricas

### Meta quantitativa registrada

- **Entrega:** notificação deve chegar ao destino em **menos de 10 segundos** após a mudança de status.
- **Polling inicial:** um worker consulta a outbox a cada **2 segundos**.
- **Limite de payload:** no máximo **64 KB**; excedente é rejeitado, não truncado.
- **Histórico:** consulta das **100 entregas mais recentes**, com escopo pendente de definição. “Por configuração” é o escopo proposto neste PRD, não uma decisão da reunião.

A reunião não definiu se `<10s` é um máximo por evento ou uma métrica agregada (p95/p99), nem janela, carga ou condições do destino. Portanto, não registrar percentil como requisito fechado; definir a métrica e cenário de aceite antes do lançamento. A disponibilidade e o timeout do destino também afetam o tempo observado.

### Resultados esperados

- Quando houver configuração inscrita no status de destino, transição de status e criação do evento na outbox não divergem por commit/rollback; sem correspondência, não se cria evento de webhook.
- Falha temporária do destino não remove o evento; a entrega é repetida segundo a política acordada.
- Cliente consegue validar autenticidade do evento e deduplicar retries.

## 5. Requisitos funcionais

Os itens abaixo consolidam necessidades e decisões rastreáveis. Contratos de interface ainda não fechados são detalhados no FDD como propostas.

| ID | Requisito | Prioridade | Evidência |
|---|---|---|---|
| FR-01 | A reunião registrou que qualquer papel autenticado poderia operar configurações por ora; isso não define nem autoriza acesso entre clientes. Proposta de segurança para aprovação: derivar o escopo de cliente no servidor a partir da identidade autenticada e verificar acesso em cada operação; um `customer_id` enviado pelo cliente não é prova de autorização. Não expor configurações enquanto a associação/autorização por `customer_id` não estiver definida, implementada e testada com acesso permitido e isolamento negativo entre clientes. | Must / gate de exposição | [T-02](TRACKER.md#t-02), [T-12](TRACKER.md#t-12), [T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34) |
| FR-02 | CRUD de configurações permite criar, consultar, atualizar e remover destinos e selecionar os status de destino que cada webhook receberá, após satisfazer o gate de autorização do FR-01. O campo/contrato HTTP ainda é proposta do FDD. | Must | [T-02](TRACKER.md#t-02), [T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34) |
| FR-03 | A plataforma gera secret exclusivo por endpoint e o retorna na criação. Cliente pode solicitar uma nova secret pela API; a antiga continua válida por 24 horas. O contrato exato de rotação está pendente. | Must | [T-02](TRACKER.md#t-02), [T-28](TRACKER.md#t-28), [T-29](TRACKER.md#t-29) |
| FR-04 | Quando houver ao menos uma configuração inscrita no status de destino, registrar o snapshot correspondente na outbox MySQL dentro da mesma transação da alteração. Se nenhuma configuração do cliente estiver inscrita, não inserir evento de webhook; a cardinalidade do fan-out quando houver correspondências segue em aberto. | Must | [T-03](TRACKER.md#t-03), [T-09](TRACKER.md#t-09), [T-33](TRACKER.md#t-33) |
| FR-05 | Um único worker separado da API, usando stack e banco existentes, consulta eventos mais antigos em lote pequeno a cada 2 segundos. A reunião registra expectativa implícita de ordenação por `order_id` no fluxo normal, mas não ordenação global; `created_at` é o critério operacional proposto para priorizar pendências antigas. Essa expectativa não define a ordem final após retries: como possibilidade técnica não discutida na reunião, evento posterior pode ser entregue enquanto o anterior aguarda retry. A ordenação do replay também não foi definida. O tamanho exato do lote e o locking/reserva precisam de definição. | Must | [T-04](TRACKER.md#t-04), [T-14](TRACKER.md#t-14), [T-15](TRACKER.md#t-15), [T-22](TRACKER.md#t-22), [T-32](TRACKER.md#t-32), [T-35](TRACKER.md#t-35), [T-40](TRACKER.md#t-40), [A-01](TRACKER.md#a-01) |
| FR-06 | A entrega usa HTTPS e timeout outbound de 10 segundos; payload acima de 64 KB é rejeitado, sem truncamento. | Must | [T-11](TRACKER.md#t-11) |
| FR-07 | Cada evento é assinado com HMAC-SHA256 e secret próprio do endpoint; secret anterior continua aceito por 24 horas na rotação. | Must | [T-06](TRACKER.md#t-06), [T-28](TRACKER.md#t-28), [T-29](TRACKER.md#t-29) |
| FR-08 | A política permite reentregas potencialmente duplicadas e usa `X-Event-Id` estável durante as tentativas para deduplicação no cliente. A reunião chamou o modelo de at-least-once, mas retries finitos e DLQ não garantem que todo evento chegue ao endpoint sem replay manual bem-sucedido. | Must | [T-05](TRACKER.md#t-05), [T-18](TRACKER.md#t-18), [T-25](TRACKER.md#t-25), [T-07](TRACKER.md#t-07), [T-17](TRACKER.md#t-17), [ADR-003](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md) |
| FR-09 | O evento contém identificador, tipo, timestamp ISO 8601 e os campos básicos discutidos para o pedido (`order_id`, `order_number`, `customer_id`, `from_status`, `to_status`, `total_cents`), como snapshot no momento da inserção; não inclui `items`. Os nomes/aninhamento finais ainda precisam de aprovação. | Must | [T-09](TRACKER.md#t-09), [T-19](TRACKER.md#t-19), [T-42](TRACKER.md#t-42) |
| FR-10 | Usar os cinco intervalos informados (`1m / 5m / 30m / 2h / 12h`) e encaminhar falha esgotada a uma tabela DLQ separada. A reunião também registra cinco tentativas totais. Proposta para aprovação, não decisão: considerar os cinco intervalos como cinco retries após a tentativa inicial, totalizando seis envios e encaminhando à DLQ após a falha do sexto; isso diverge do registro de cinco tentativas totais e precisa de aprovação explícita antes da implementação. | Must / pendente de aprovação | [T-07](TRACKER.md#t-07), [T-17](TRACKER.md#t-17), [T-23](TRACKER.md#t-23) |
| FR-11 | Um ADMIN pode solicitar replay manual de item na DLQ; a ação e sua autoria são auditadas. | Must | [T-08](TRACKER.md#t-08), [T-12](TRACKER.md#t-12) |
| FR-12 | A API deve permitir consultar até as 100 entregas mais recentes, incluindo outcome, payload, resposta e tempo de resposta, somente após satisfazer o gate de autorização por `customer_id` do FR-01; não expor histórico antes disso. O escopo do limite (por configuração ou cliente) não foi fechado na reunião; “por configuração” é uma proposta deste PRD sujeita a aprovação. | Must / gate de exposição | [T-10](TRACKER.md#t-10), [T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34) |
| FR-13 | Consumidor que precisar de detalhes completos do pedido busca a API `GET /api/v1/orders/:id` (prefixo existente; a transcrição registra `/orders/:id` sem prefixo), em vez de receber `items` no webhook. | Must | [T-19](TRACKER.md#t-19) |

## 6. Requisitos não funcionais e restrições

- **Latência:** meta registrada abaixo de 10 segundos; métrica estatística e cenário de medição ainda pendentes.
- **Durabilidade:** status e evento persistidos atomicamente em MySQL.
- **Entrega:** retries finitos admitem duplicatas e exigem deduplicação por `X-Event-Id`; itens que esgotarem a agenda vão para DLQ, e sucesso no endpoint depende de eventual replay bem-sucedido. O rótulo at-least-once usado na reunião não é uma garantia incondicional de entrega eventual.
- **Segurança do transporte:** somente HTTPS; timeout por chamada outbound de 10 segundos.
- **Integridade:** HMAC-SHA256 com secret exclusivo por endpoint; sobreposição de rotação por 24 horas.
- **Tamanho:** rejeitar payload acima de 64 KB; não truncar. O efeito dessa rejeição sobre a transação da mudança de status precisa ser fechado.
- **Operação inicial:** um worker separado e polling de 2 segundos; sem múltiplos workers no primeiro corte.
- **Compatibilidade:** reutilizar os padrões existentes de módulos, schemas Zod, `AppError`, Pino e middleware centralizado sem alterar o comportamento de endpoints existentes. A convenção de códigos `WEBHOOK_*` foi acordada; os códigos individuais continuam propostos. ([T-43](TRACKER.md#t-43), [C-04](TRACKER.md#c-04), [C-05](TRACKER.md#c-05), [C-06](TRACKER.md#c-06), [C-07](TRACKER.md#c-07), [C-08](TRACKER.md#c-08))

## 7. Decisões e trade-offs principais

- **Outbox transacional em MySQL:** evita depender de disponibilidade externa para alterar o pedido e dispensa broker adicional no primeiro corte; adiciona armazenamento e responsabilidade de retenção. ([ADR-001](adrs/ADR-001-mysql-transactional-outbox.md), [T-03](TRACKER.md#t-03), [T-16](TRACKER.md#t-16), [T-26](TRACKER.md#t-26), [T-27](TRACKER.md#t-27))
- **Worker separado único com polling:** mantém a entrega assíncrona e uma operação inicial simples. A reunião registra expectativa implícita de ordenação por `order_id` no fluxo normal, sem ordenação global; `created_at` é o critério operacional proposto para priorizar pendências antigas. Essa expectativa não é garantia estrita de ordem final: retries podem permitir ultrapassagem, possibilidade técnica não discutida na reunião, e a ordenação do replay não foi definida. Lote, locking e recuperação seguem pendentes. ([ADR-002](adrs/ADR-002-single-polling-worker.md), [T-04](TRACKER.md#t-04), [T-14](TRACKER.md#t-14), [T-22](TRACKER.md#t-22), [T-32](TRACKER.md#t-32), [T-35](TRACKER.md#t-35), [T-40](TRACKER.md#t-40), [A-01](TRACKER.md#a-01))
- **Reentregas com possíveis duplicatas:** a reunião usou o rótulo at-least-once, mas retries finitos e DLQ não garantem entrega ao endpoint após esgotamento; o sucesso depende de replay manual bem-sucedido. O consumidor deve deduplicar idempotentemente por `X-Event-Id`. ([ADR-003](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [ADR-005](adrs/ADR-005-at-least-once-delivery.md), [T-05](TRACKER.md#t-05), [T-07](TRACKER.md#t-07), [T-17](TRACKER.md#t-17), [T-18](TRACKER.md#t-18), [T-25](TRACKER.md#t-25))
- **Snapshot compacto sem itens:** mantém o contexto do instante do evento e evita copiar itens; quem precisar de detalhes busca o pedido pela API. ([ADR-006](adrs/ADR-006-order-status-event-payload.md), [T-09](TRACKER.md#t-09), [T-19](TRACKER.md#t-19))
- **Retry finito e DLQ:** oferece recuperação para indisponibilidade temporária sem retry indefinido; duração real até DLQ e identidade do replay dependem de decisões ainda abertas. ([ADR-003](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [T-07](TRACKER.md#t-07), [T-08](TRACKER.md#t-08), [T-30](TRACKER.md#t-30), [T-31](TRACKER.md#t-31))

## 8. Escopo e fora de escopo

### Incluído

Configuração via API, persistência transacional, entrega assíncrona, assinatura HMAC-SHA256, retries/DLQ, replay administrativo auditável e histórico limitado às 100 entregas mais recentes.

### Fora de escopo ou adiado

1. **Dashboard operacional:** a interface desta fase é API. ([T-13](TRACKER.md#t-13))
2. **E-mail de notificação de falha:** falhas persistentes ficam na DLQ e podem ser tratadas por ADMIN; e-mail pode ser reconsiderado após medir impacto. ([T-20](TRACKER.md#t-20))
3. **Arquivamento de eventos entregues após aproximadamente 30 dias:** fora do primeiro corte; a retenção efetiva continua pendente. ([T-21](TRACKER.md#t-21), [T-38](TRACKER.md#t-38))
4. **Múltiplos workers e garantia estrita de ordenação:** múltiplos workers e ordenação global ficam fora do primeiro corte; a reunião registra expectativa implícita de ordenação por `order_id` no fluxo normal com worker único. Essa expectativa não define uma garantia estrita da ordem final por pedido/endpoint: retries podem permitir a entrega antecipada de evento posterior (possibilidade técnica não discutida na reunião), e a ordenação do replay não foi definida. ([T-22](TRACKER.md#t-22), [T-32](TRACKER.md#t-32), [T-35](TRACKER.md#t-35), [A-01](TRACKER.md#a-01))
5. **Rate limiting outbound no primeiro corte:** avaliar depois de observar volume e impacto. ([T-41](TRACKER.md#t-41))

## 9. Critérios de aceite

1. Se houver configuração inscrita no status de destino, uma transição confirmada e seu evento de outbox são persistidos atomicamente; rollback remove ambas as escritas. Se não houver configuração inscrita, nenhum evento de webhook é inserido.
2. O fluxo da API de pedido não espera chamada HTTP ao destino.
3. A entrega usa HTTPS, timeout de 10 segundos e começa pela cadência de polling de 2 segundos.
4. Secret é único por endpoint, gerado pela plataforma e retornado na criação; secret anterior é aceito por 24 horas quando houver rotação solicitada pelo cliente.
5. Payload respeita 64 KB ou é rejeitado; não é truncado e `items` não é enviado. O efeito da rejeição na transação deve ser aprovado.
6. Entrega pode ocorrer mais de uma vez e inclui `X-Event-Id` estável para deduplicação.
7. A agenda `1m / 5m / 30m / 2h / 12h` e as cinco tentativas totais são reconciliadas antes da implementação; proposta para aprovação é tratar os intervalos como cinco retries após a tentativa inicial (seis envios, DLQ após falha do sexto), sem registrar essa interpretação como decisão da reunião. Eventos esgotados ficam na tabela DLQ separada.
8. Replay só é possível para ADMIN e sua autoria/resultado ficam auditáveis.
9. Histórico lista até 100 entregas e apresenta outcome, payload, resposta e tempo de resposta, sem expor secrets.
10. A medição de `<10s` tem definição aprovada (limite/percentil, janela, carga e condições do destino) antes de ser usada como SLO.
11. Não expor CRUD de configurações nem histórico até definir e implementar a associação/autorização por `customer_id` e testar acesso permitido e isolamento entre clientes.
12. Antes do deploy, reservar e realizar pelo menos dois dias úteis de revisão de segurança, com atenção a HMAC e geração de secrets. A reunião registra a reserva solicitada, não a conclusão da revisão. ([T-45](TRACKER.md#t-45))

## 10. Riscos

Probabilidade e impacto abaixo são avaliação inicial do documento, não estimativas medidas nem afirmações da reunião.

| Risco | Probabilidade | Impacto | Mitigação proposta |
|---|---|---|---|
| Usuário autenticado acessa configuração ou histórico de outro cliente por lacuna de autorização `customer_id`. | Média | Alto | Bloquear a exposição de CRUD e histórico até definir e implementar o vínculo identidade-cliente e verificar em todas as rotas acesso permitido e negação de acesso cruzado. |
| Worker único fica indisponível ou não acompanha o volume, violando `<10s`. | Média | Alto | Monitorar idade do evento mais antigo e profundidade da fila; dimensionar com carga representativa e definir recuperação do processo. |
| Reentregas podem gerar duplicatas; após esgotar retries finitos, um evento pode permanecer na DLQ sem chegar ao endpoint. | Alta | Médio | Exigir deduplicação por `X-Event-Id`, monitorar DLQ e documentar replay manual; definir se replay mantém a identidade do evento. |
| SSRF ou uso de URL HTTPS para alcançar rede interna. | Baixa/média | Alto | Revisão de segurança, controles de DNS/IP privado/reservado, egress e redirecionamento além da exigência HTTPS. |
| Secrets ou payloads sensíveis aparecem em logs/histórico. | Média | Alto | Minimizar campos, mascarar secrets, restringir acesso e definir retenção; limitar corpo de resposta armazenado. |
| Contagem de tentativas e agenda não reconciliadas levam à DLQ cedo/tarde demais. | Média | Médio/alto | Confirmar a relação entre tentativa inicial, cinco tentativas totais e cinco intervalos; monitorar a DLQ. |
| Retenção de histórico/DLQ não definida aumenta custo e exposição de dados. | Média | Médio/alto | Definir retenção antes do lançamento e documentar exclusão/arquivamento. |

## 11. Dependências e questões pendentes

- Definir sucesso HTTP do destino, relação entre cinco tentativas totais e cinco intervalos, e erros considerados permanentes/retryable.
- Definir fan-out por transição ou por endpoint, como a expectativa normal por `order_id` deve ser tratada diante de retries/replay, se é necessária garantia estrita por pedido/endpoint e qual locking/lote o worker usará. ([T-22](TRACKER.md#t-22), [T-33](TRACKER.md#t-33), [T-35](TRACKER.md#t-35), [A-01](TRACKER.md#a-01))
- Definir e implementar a autorização `customer_id`, testando acesso permitido e isolamento entre clientes antes de expor CRUD ou histórico; definir codificação HMAC, bytes assinados e fluxo/contrato de rotação.
- Reservar e realizar pelo menos dois dias úteis para revisão de segurança antes do deploy, conforme compromisso registrado em [T-45](TRACKER.md#t-45), sem presumir que a revisão já ocorreu.
- Definir retenção do histórico/DLQ, semântica de identidade no replay e contratos exatos do payload.
- Definir a métrica de aceite de entrega `<10s` e efeito de payload >64 KB sobre a transação de status.

Detalhes e alternativas estão no [RFC](RFC.md); contratos e integrações no [FDD](FDD.md).

## 12. Estratégia de testes e validação

Esta é uma estratégia proposta para a implementação, não evidência de testes já executados.

- **Transação:** testar commit e rollback conjuntos entre status, histórico e outbox, incluindo falha ao persistir a outbox e payload excedendo o limite após a decisão do comportamento.
- **API e autorização:** testar CRUD, validação de URL HTTPS, limites e `ADMIN` no replay. Não expor CRUD nem histórico até definir e implementar a regra de associação entre identidade e cliente; validar acesso permitido e tentativas de acesso cruzado negadas em todas as rotas de configuração/histórico.
- **Worker e entrega:** simular resposta de sucesso, timeout, erro HTTP, indisponibilidade e recuperação do processo; verificar cadência, retries, encaminhamento à DLQ e auditoria de replay.
- **Segurança do webhook:** validar HMAC com vetores acordados, rotação de 24 horas, ausência de secrets em logs e defesas contra SSRF/redirects.
- **Contrato e operação:** validar payload e `X-Event-Id` estáveis, ausência de `items`, limite de 64 KB, histórico de até 100 registros e latência sob carga/condições aprovadas.
