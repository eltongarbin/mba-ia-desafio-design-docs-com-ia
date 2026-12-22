# FDD: Especificação funcional e técnica — webhooks de status de pedidos

- **Status:** Proposta para revisão
- **Data do registro:** 2026-12-22 (revisão documental; a data da reunião não consta na transcrição)
- **Base:** decisões da reunião e referências registradas sobre padrões do código; estas referências não foram revalidadas nesta rodada

> **Convenção de leitura:** “Decisão” significa que o item foi acordado na reunião. Os métodos e caminhos relativos decididos para histórico e replay são `GET /webhooks/:id/deliveries` e `POST /admin/webhooks/dead-letter/:id/replay`. O prefixo `/api/v1` não foi citado para essas rotas; prefixo e detalhes do contrato HTTP permanecem pendentes. Outros caminhos, nomes de campos, exemplos de payload, códigos de resposta e assinatura descritos como “proposta” não foram fechados e precisam de aprovação. Evidências e localizadores estão no [TRACKER](TRACKER.md). Os caminhos e linhas de código abaixo são referências preexistentes, não uma verificação do código realizada nesta revisão.

## 1. Contexto, motivação técnica e escopo

### Contexto e motivação

Consumidores do OMS precisam reagir a mudanças de status sem fazer polling contínuo. Uma chamada síncrona ao sistema do cliente acoplaria o fluxo de atualização do pedido à latência e à disponibilidade de uma rede externa. A solução técnica deve preservar a mudança e o evento juntos no MySQL e delegar a entrega a um processo assíncrono, sem HTTP ao destino dentro da transação do pedido.

### Objetivos técnicos

- Persistir de forma atômica a transição do pedido e o snapshot imutável do evento na outbox MySQL.
- Entregar notificações a destinos HTTPS usando um worker Node separado, inicialmente único, com polling a cada 2 segundos.
- Usar HMAC-SHA256 por endpoint, retries finitos, DLQ separada e replay manual ADMIN auditável.
- Disponibilizar configuração por status e histórico das 100 entregas mais recentes. A reunião decidiu o método e caminho relativo `GET /webhooks/:id/deliveries`; se aplicado o prefixo existente `/api/v1`, a rota resultante fica sob `/api/v1/webhooks/:id/deliveries`. O escopo exato do histórico (por configuração ou cliente), a semântica de `:id` e o contrato detalhado precisam de aprovação. Não expor configuração nem histórico antes do gate de autorização por cliente.
- Trabalhar em direção à meta registrada de entrega em **menos de 10 segundos**, sem tratar essa meta como SLO operacional fechado: o cenário de medição ainda depende de aprovação e cada chamada outbound pode aguardar até 10 segundos.

### Incluído no primeiro corte

Configuração de endpoints e filtros por API; snapshot de transições de status; entrega assíncrona; assinatura e rotação de secrets; histórico, retry, DLQ e replay ADMIN auditável. A plataforma limita o payload a 64 KB, sem truncamento e sem `items`; consumidores que precisarem dos itens consultam `GET /api/v1/orders/:id`.

**Gate de exposição:** não disponibilizar CRUD de configurações nem histórico até que a associação/autorização usuário–`customerId` esteja definida e implementada, com teste de acesso permitido e teste negativo de isolamento entre clientes. O `customerId` enviado no path/body não comprova autorização.

### Fora de escopo ou adiado

- Dashboard operacional; nesta fase, a interface é API.
- E-mail de notificação de falha; falhas esgotadas ficam na DLQ para operação ADMIN.
- Arquivamento de eventos entregues após aproximadamente 30 dias. Retenção efetiva de outbox, histórico e DLQ segue pendente.
- Múltiplos workers, ordenação global e garantia estrita da ordem final sob retry/replay; o registro da reunião é apenas uma expectativa implícita de ordenação por `order_id` no fluxo normal.
- Rate limiting outbound no primeiro corte; reavaliar após medir volume e impacto.

Essas exclusões refletem o escopo registrado no [PRD](PRD.md#8-escopo-e-fora-de-escopo) e no [RFC](RFC.md#fora-de-escopo), não uma rejeição permanente.

## 2. Premissas e decisões registradas

- Persistir evento na outbox MySQL atomicamente com a transição de status. ([ADR-001](adrs/ADR-001-mysql-transactional-outbox.md))
- Usar um worker separado, inicialmente único, na stack existente, com polling a cada 2 segundos. ([ADR-002](adrs/ADR-002-single-polling-worker.md))
- Usar intervalos `1m / 5m / 30m / 2h / 12h`; a reunião também registra cinco tentativas totais. Proposta para aprovação, não decisão da reunião: interpretar os cinco intervalos como cinco retries após a chamada inicial, totalizando seis envios e encaminhando à DLQ após falha do sexto; isso diverge explicitamente do registro de cinco tentativas totais. A semântica e o prazo até a DLQ precisam de aprovação antes da implementação. Após esgotar a política aprovada, usar tabela DLQ separada e permitir replay manual ADMIN com auditoria. ([ADR-003](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md))
- Configurações selecionam status de pedido que devem gerar notificações (exemplos citados: `SHIPPED` e `DELIVERED`). Aplicar o filtro no momento da inserção na outbox; se nenhuma configuração do cliente estiver inscrita no status de destino, não inserir evento de webhook. A cardinalidade do fan-out e o efeito de alterações posteriores da configuração sobre itens já enfileirados permanecem em aberto. ([T-02](TRACKER.md#t-02), [T-33](TRACKER.md#t-33))
- O histórico deve mostrar as 100 entregas mais recentes, com resultado de sucesso/falha, payload, resposta e tempo de resposta. A reunião decidiu o método e caminho relativo `GET /webhooks/:id/deliveries`. O escopo (por configuração ou cliente), a semântica de `:id`, o prefixo `/api/v1`, a retenção e os demais detalhes do contrato permanecem em aberto. ([T-10](TRACKER.md#t-10), [T-38](TRACKER.md#t-38))
- A reunião decidiu replay manual por `POST /admin/webhooks/dead-letter/:id/replay`, com papel `ADMIN`, auditoria de quem executou e reinserção do item na outbox como `PENDING`. O prefixo `/api/v1` não foi citado; a semântica de `event_id`, a cópia/movimentação do registro original da DLQ e a retenção continuam em aberto. ([T-08](TRACKER.md#t-08), [T-39](TRACKER.md#t-39))
- Assinar com HMAC-SHA256 e secret exclusivo do endpoint; durante rotação, o secret anterior vale por 24 horas. O secret é gerado pela plataforma e exibido na criação. Cliente solicita rotação pela API; contrato exato pendente. ([ADR-004](adrs/ADR-004-endpoint-hmac-secrets.md))
- Reentregas com retries finitos podem gerar duplicatas; `X-Event-Id` permanece estável entre tentativas para deduplicação. A reunião chamou o modelo de at-least-once, mas o esgotamento dos retries move o evento à DLQ e não garante sua chegada ao endpoint sem replay manual bem-sucedido. ([ADR-005](adrs/ADR-005-at-least-once-delivery.md), [ADR-003](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md))
- Snapshot é criado na inserção na outbox; contém identificador/tipo/timestamp e os campos básicos do pedido discutidos, sem `items`. Para detalhes, consumidor consulta `GET /api/v1/orders/:id` (rota sob o prefixo existente `/api/v1`; a transcrição registra `/orders/:id` sem o prefixo). UUID é evidenciado para o identificador do evento, não para ID da configuração. ([ADR-006](adrs/ADR-006-order-status-event-payload.md))
- Reutilizar os padrões existentes de módulos, schemas Zod, `AppError`, Pino e middleware centralizado; a convenção de prefixo `WEBHOOK_*` foi acordada, mas códigos individuais, mensagens e status HTTP abaixo são propostas. ([T-43](TRACKER.md#t-43), [C-04](TRACKER.md#c-04), [C-05](TRACKER.md#c-05), [C-06](TRACKER.md#c-06), [C-07](TRACKER.md#c-07), [C-08](TRACKER.md#c-08))

## 3. Modelo lógico proposto

Este é um modelo funcional, não uma migração de schema aprovada. Nomes e normalização precisam de revisão, especialmente a granularidade de fan-out.

| Entidade lógica | Dados necessários | Estado/origem |
|---|---|---|
| Configuração de endpoint | ID (formato a definir; UUID é apenas sugestão), cliente dono, URL HTTPS, lista de status inscritos (ex.: `SHIPPED`, `DELIVERED`), secret atual e dados de rotação | CRUD na API; associação/autorização por cliente pendente |
| Evento de outbox | ID de evento, tipo/timestamp, snapshot imutável do pedido, instante de criação e informação suficiente para entrega/retry | Inserido na transação da mudança de status |
| Entrega/tentativa | Relação com evento e endpoint, resultado, status HTTP/resposta, duração, tentativa e próximo instante de retry | Esquema e granularidade ainda não decididos |
| Dead letter | Referência ou cópia do evento falho, causa/último resultado e dados de auditoria de replay | Tabela separada escolhida; política de cópia/movimentação e retenção pendentes |

### Estados lógicos propostos para a entrega

A reunião não definiu estados persistidos. Para tornar o worker implementável, recomenda-se aprovar o seguinte modelo lógico; ele pode ser representado por colunas ou tabelas, sem alterar o significado dos estados:

| Estado lógico | Entrada | Saída/ação | Persistência mínima proposta |
|---|---|---|---|
| `PENDING` | Evento confirmado na outbox; ou retry/replay agendado | Reserva pelo worker | `created_at`, `next_attempt_at`, contador de tentativas |
| `PROCESSING` | Worker reserva atomicamente um item elegível | `DELIVERED`, novo `PENDING` ou `DEAD_LETTER` | Identificador do worker e prazo de lease/reserva |
| `DELIVERED` | Resposta classificada como sucesso | Estado terminal para entrega normal | Resultado/status HTTP, duração e `delivered_at` |
| `DEAD_LETTER` | Falha permanente ou política finita de tentativas esgotada | Replay ADMIN auditável, ou permanência até retenção aprovada | Último erro/resultado, data de entrada e referência ao evento |

**Proposta operacional pendente:** reservar itens em transação curta no banco, limitar cada lote e usar lease com expiração; evitar manter lock durante a chamada HTTP. Se o processo cair, itens com lease vencido voltam a ser elegíveis. Se o endpoint aceitar a requisição e o worker cair antes de persistir o sucesso, uma reentrega pode ocorrer; isso é compatível com o modelo de duplicatas e exige deduplicação do consumidor por `X-Event-Id`. A sintaxe de locking, o tamanho do lote, a duração do lease e o mecanismo de retomada precisam ser validados contra as versões implantadas de MySQL/Prisma e aprovados antes da implementação. Recomenda-se índice de consulta começando por estado e tempo elegível (`next_attempt_at`/`created_at`); composição final do índice depende do schema e plano de consulta.

Não se presume um novo campo obrigatório em `OrderStatusHistory` para registrar evento de webhook. O código atual exige `changedById` ligado a `User` no histórico de mudança de status (`prisma/schema.prisma:116-130`); alterações automáticas de pedido não fazem parte desta especificação.

## 4. Fluxos

### 4.1 Mudança de status e publicação

1. Validar a requisição de mudança de status e autenticar o usuário segundo os middlewares existentes.
2. Dentro da transação que já persiste status e `OrderStatusHistory`, obter dados necessários e materializar o snapshot.
3. Ao decidir a inserção na outbox, aplicar o filtro `to_status` às configurações do cliente. Se nenhuma estiver inscrita nesse status, não inserir evento de webhook; a cardinalidade dos registros quando houver uma ou mais correspondências segue em aberto.
4. Quando houver correspondência, gravar o(s) registro(s) de outbox junto da transição; qualquer falha de gravação precisa reverter a transação.
5. Não realizar HTTP ao destino dentro da transação.

**Limite e caso de payload excedente:** recomenda-se medir o corpo JSON final em bytes UTF-8, adotando `64 KiB = 65.536 bytes` como teto, sem truncamento. Se exceder, a recomendação técnica é falhar e reverter a transação inteira, para não confirmar uma transição sem evento correspondente; o retorno ao chamador e o impacto de negócio precisam ser aprovados. O valor binário de 64 KiB e o comportamento de rollback são propostas explícitas, não decisões registradas. O sistema não deve persistir um evento parcialmente serializado.

A ordem exata entre escrita do histórico, snapshot e seleção de endpoints deve permanecer na mesma transação. A estratégia atual está em `src/modules/orders/order.service.ts:126-179`.

### 4.2 Entrega pelo worker

1. A cada 2 segundos, no fluxo normal, um único worker prioriza as pendências mais antigas; usar `created_at` como critério de consulta é a proposta operacional. A reunião registra expectativa implícita de ordenação por `order_id`, mas não ordenação global. O lote e a reserva/processamento ainda precisam de definição. A expectativa normal não é garantia estrita da ordem final: retries podem permitir a entrega de evento posterior enquanto o anterior aguarda nova tentativa (possibilidade técnica não discutida na reunião), e a ordenação do replay não foi definida. A necessidade de garantia estrita por pedido/endpoint segue em aberto ([T-22](TRACKER.md#t-22), [T-32](TRACKER.md#t-32), [T-35](TRACKER.md#t-35), [T-39](TRACKER.md#t-39), [A-01](TRACKER.md#a-01)).
2. Para cada destino correspondente, enviar o snapshot por HTTPS com timeout de 10 segundos, header `X-Event-Id` e assinatura HMAC.
3. Persistir código HTTP, resposta limitada/normalizada, duração e resultado da entrega. O que conta como sucesso ainda precisa de decisão; a sugestão deste documento é aceitar respostas 2xx, mas isso é proposta.
4. Em falha transitória, usar os intervalos `1m / 5m / 30m / 2h / 12h`. A reunião registra cinco tentativas totais, mas não esclarece se a chamada inicial está incluída. Proposta para aprovação, não decisão: aplicar os cinco intervalos como cinco retries após a chamada inicial, totalizando seis envios e encaminhando à DLQ após falha do sexto. Como isso diverge do registro de cinco tentativas totais, reconciliar e aprovar a contagem, o início de cada intervalo e as falhas retryable antes de implementar.
5. Usuário com papel `ADMIN` pode pedir replay manual de item na DLQ. Recolocar o item na outbox como `PENDING` e auditar quem executou a ação; replay não altera o estado do pedido. A forma exata de tratar o registro original e o `event_id` permanece em aberto. ([T-08](TRACKER.md#t-08), [T-39](TRACKER.md#t-39))

### 4.2.1 Classificação de resultados e recuperação (proposta)

A reunião não definiu quais códigos/respostas do destino são sucesso nem quais falhas são retryable. Para revisão, a proposta inicial é:

| Resultado outbound | Classificação proposta | Próxima ação proposta |
|---|---|---|
| HTTP `2xx` | Sucesso | Registrar entrega e encerrar a entrega normal |
| Timeout, falha de conexão ou erro transitório de transporte | Retryable | Agendar próximo intervalo aprovado |
| HTTP `408`, `429` ou `5xx` | Retryable | Agendar retry; política de `Retry-After` ainda precisa de decisão |
| HTTP `3xx` ou demais `4xx` | Não retryable, sujeito a aprovação | Encaminhar a DLQ e expor motivo sanitizado no histórico |

Redirecionamentos outbound não devem ser seguidos por padrão como mitigação de SSRF (proposta sujeita à revisão de segurança). Falhas de configuração ou validação detectadas antes da tentativa não devem consumir chamada outbound. A contagem de tentativas e o instante inicial dos intervalos continuam bloqueados pela divergência registrada na seção 2; não codificar a política da tabela sem aprovação.

**Replay:** a reunião decidiu o método e caminho relativo `POST /admin/webhooks/dead-letter/:id/replay`, exigir `ADMIN`, auditar quem executou e recolocar o item na outbox como `PENDING`. A proposta de implementação é validar o estado da dead letter, persistir ator, instante, item, motivo opcional e resultado, enfileirar de forma assíncrona e retornar `202` após aceitar a solicitação. O prefixo `/api/v1`, o bloqueio ou serialização de replay concorrente do mesmo item e o status code permanecem pendentes. Não foi decidido se replay reutiliza o `event_id` original ou cria nova identidade, nem se o item original da DLQ é copiado, movido ou retido; também falta definir como representar o histórico do replay. O replay não altera o estado do pedido. ([T-08](TRACKER.md#t-08), [T-39](TRACKER.md#t-39))

### 4.3 Rotação de secret

A plataforma gera o secret no cadastro e o retorna uma vez na criação. O secret anterior continua aceito por 24 horas durante rotação. A reunião indica que o cliente solicita a rotação pela API. O método de entrega do novo secret, armazenamento, confirmação pelo cliente e expiração automática ainda precisam ser definidos. Não escrever secrets em logs, histórico de resposta, métricas ou mensagens de erro (recomendação de segurança).

## 5. Contratos HTTP propostos para revisão

O método e o caminho relativos do histórico (`GET /webhooks/:id/deliveries`) e do replay (`POST /admin/webhooks/dead-letter/:id/replay`) foram decididos na reunião. O prefixo de API existente `/api/v1` (`src/app.ts:26-75`) não foi citado para essas rotas; sua aplicação, os formatos de resposta, status codes e demais detalhes de contrato continuam como propostas. Os demais caminhos abaixo também são propostas. Todas as rotas de configuração usam autenticação Bearer como padrão. A reunião registrou CRUD por qualquer papel autenticado por ora, mas a regra de autorização entre usuário e `customerId` não está resolvida. Essa permissão não elimina o risco entre clientes: não expor rotas de configuração nem histórico até definir e implementar a associação e testar tanto acesso autorizado quanto isolamento negativo entre clientes. ([T-12](TRACKER.md#t-12), [T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34))

### 5.1 Criar configuração

**Requisição ilustrativa (proposta):**

```http
POST /api/v1/customers/{customerId}/webhooks HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "url": "https://partner.example.test/orders/events",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

**Resposta ilustrativa (proposta):**

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
  "data": {
    "id": "<webhook-config-id>",
    "url": "https://partner.example.test/orders/events",
    "statuses": ["SHIPPED", "DELIVERED"],
    "secret": "<generated-secret>"
  }
}
```

O segredo aparece somente na resposta de criação; comportamento de leitura posterior ainda requer confirmação. Os valores `SHIPPED` e `DELIVERED` são exemplos mencionados na reunião; o nome `statuses`, o formato da lista e o envelope de resposta são exemplos de contrato, não nomes/formato decididos.

### 5.2 Listar configurações

**Requisição ilustrativa (proposta):**

```http
GET /api/v1/customers/{customerId}/webhooks HTTP/1.1
Authorization: Bearer <token>
Accept: application/json
```

**Resposta ilustrativa (proposta):**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "data": [
    {
      "id": "<webhook-config-id>",
      "url": "https://partner.example.test/orders/events",
      "statuses": ["SHIPPED", "DELIVERED"],
      "enabled": true
    }
  ]
}
```

`enabled`, o envelope e a omissão de secret em leituras são propostas de desenho e segurança.

### 5.3 Atualizar configuração

**Requisição ilustrativa (proposta):**

```http
PATCH /api/v1/customers/{customerId}/webhooks/{webhookId} HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "url": "https://partner.example.test/v2/orders/events",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

**Resposta ilustrativa (proposta):**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "data": {
    "id": "<webhook-config-id>",
    "url": "https://partner.example.test/v2/orders/events",
    "statuses": ["SHIPPED", "DELIVERED"],
    "enabled": true
  }
}
```

O corpo de resposta e a atualização do endpoint sem rotação de secret são propostas; confirmar se essas operações devem ser distintas.

### 5.4 Remover configuração

**Proposta:** `DELETE /api/v1/customers/{customerId}/webhooks/{webhookId}`

**Proposta de resposta:** `204 No Content`. O efeito sobre eventos já enfileirados e registros de histórico não foi decidido.

### 5.5 Consultar histórico de entregas

**Requisição ilustrativa — método/caminho relativos decididos; prefixo e contrato propostos:**

```http
GET /webhooks/:id/deliveries
Authorization: Bearer <token>
Accept: application/json
```

O prefixo existente `/api/v1` pode ser aplicado na montagem da rota, mas não foi citado na reunião.

**Resposta ilustrativa (proposta):**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "data": [
    {
      "event_id": "<event-id>",
      "outcome": "success",
      "payload": { "event_type": "order.status_changed", "to_status": "SHIPPED" },
      "http_status": 200,
      "response": "<bounded-response>",
      "response_time_ms": 84,
      "attempted_at": "2026-12-21T12:00:00Z"
    }
  ]
}
```

A reunião decidiu a rota relativa `GET /webhooks/:id/deliveries` e pediu as 100 entregas mais recentes. Se aplicado o prefixo existente `/api/v1`, o caminho montado fica `/api/v1/webhooks/:id/deliveries`; esse prefixo não foi citado na reunião. O escopo das 100 entregas (por configuração ou cliente), a semântica de `:id`, paginação/ordenação e nomes dos campos precisam de definição. O resultado deve distinguir sucesso e falha, conforme a reunião; os rótulos `success`/`failure` são ilustrativos. O payload e a resposta armazenados exigem limite, minimização e política de privacidade/retenção em revisão. ([T-10](TRACKER.md#t-10), [T-38](TRACKER.md#t-38))

### 5.6 Reexecutar item da DLQ

**Rota — método/caminho relativos decididos; prefixo e contrato propostos:** `POST /admin/webhooks/dead-letter/:id/replay`. Se aplicado o prefixo existente `/api/v1`, o caminho montado fica `/api/v1/admin/webhooks/dead-letter/:id/replay`; esse prefixo não foi citado na reunião.

**Proposta de resposta:** `202 Accepted`, pois o replay será processado pelo worker. A reunião decidiu que o replay é manual, ADMIN-only, auditável com identificação de quem o executou e recoloca o item na outbox como `PENDING`. O status code, a semântica do parâmetro `:id`, a preservação ou geração de `event_id`, e a cópia/movimentação do registro original da DLQ permanecem como proposta ou questões em aberto.

```json
{
  "data": {
    "dead_letter_id": "<dead-letter-id>",
    "replay_status": "queued"
  }
}
```

### 5.7 Solicitar rotação do secret

**Proposta:** `POST /api/v1/customers/{customerId}/webhooks/{webhookId}/rotate-secret`

O cliente autenticado solicita a operação sem enviar o secret atual no corpo:

```http
POST /api/v1/customers/{customerId}/webhooks/{webhookId}/rotate-secret HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{}
```

**Proposta de resposta:** `200 OK`, retornando o novo secret uma única vez e o prazo até o qual o anterior segue válido. Forma de entrega, confirmação do cliente, e expiração após 24 horas são decisões de contrato/implementação pendentes.

```json
{
  "data": {
    "secret": "<new-generated-secret>",
    "previous_secret_valid_until": "2026-12-22T12:00:00Z"
  }
}
```

### 5.8 Requisição outbound ao endpoint do consumidor

**Decidido:** usar HTTPS, timeout 10 segundos, `X-Event-Id`, assinatura HMAC-SHA256 e payload até 64 KB sem truncamento.

**Proposta de wire format:**

```http
POST /orders/events HTTP/1.1
Content-Type: application/json
X-Event-Id: <event-id>
X-Signature: <signature-format-pending>
X-Timestamp: <timestamp-format-pending>
X-Webhook-Id: <endpoint-id>
```

A discussão sugere `X-Timestamp` para proteção contra replay e `X-Webhook-Id` para identificar a configuração do webhook. A grafia final, a relação desses headers com `X-Event-Id` e o wire contract ainda precisam de aprovação; essas finalidades discutidas não fecham a implementação do protocolo. **Contrato candidato para aprovação, não decisão:** `X-Signature: v1=<hexadecimal minúsculo>`; `X-Timestamp` em Unix epoch seconds; calcular HMAC-SHA256 com o secret do endpoint sobre os bytes UTF-8 de `${timestamp}.${rawBody}`, onde `rawBody` são exatamente os bytes JSON enviados; recalcular timestamp e assinatura a cada tentativa, mantendo `X-Event-Id` estável. O consumidor compara o digest em tempo constante. Ainda precisam de aprovação os nomes/encoding definitivos, tratamento de whitespace/serialização, janela de tolerância temporal anti-replay, encoding do secret e processo para entregar o novo secret ao cliente. Nenhum desses detalhes deve ser tratado como contrato fechado. Falta decidir quais status/respostas do destino contam como sucesso.

**Exemplo de envelope ilustrativo:**

```json
{
  "event_id": "<event-uuid>",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-21T12:00:00Z",
  "order_id": "<order-uuid>",
  "order_number": "<order-number>",
  "customer_id": "<customer-id>",
  "from_status": "<previous-status>",
  "to_status": "<new-status>",
  "total_cents": 12500
}
```

Os campos refletem os nomes discutidos, mas o wire format e o nome exato do campo de timestamp ainda são proposta e precisam de aprovação. Nenhuma coleção `items` pode aparecer no evento. `event_id` corresponde ao UUID estável gerado ao inserir o evento na outbox e o header `X-Event-Id` deve manter essa identidade nas tentativas de entrega. Limite: rejeitar payload maior que 64 KB; jamais truncar.

### Status codes de API

Os status abaixo são propostas coerentes com os padrões HTTP existentes, não decisões da reunião:

| Operação | Sucesso proposto | Erros comuns propostos |
|---|---:|---|
| Criar | 201 | 400, 401, 403, 409, 422 |
| Listar/consultar | 200 | 401, 403, 404 |
| Atualizar | 200 | 400, 401, 403, 404, 409, 422 |
| Remover | 204 | 401, 403, 404 |
| Histórico | 200 | 401, 403, 404 |
| Replay | 202 | 401, 403, 404, 409 |
| Rotação de secret | 200 | 401, 403, 404, 409 |

## 6. Convenção `WEBHOOK_*` e matriz de erros proposta

A convenção de prefixar os códigos do módulo com `WEBHOOK_` foi registrada na reunião ([T-43](TRACKER.md#t-43)); ela não define os códigos individuais nem seus status HTTP, que permanecem propostas nesta matriz. A resposta deve manter o envelope do middleware central. O middleware atual converte Zod para erro de validação genérico; para obter prefixo consistente, será necessária tradução webhook-específica antes do middleware de resposta. `AppError` aceita status, código e detalhes customizados (`src/shared/errors/app-error.ts:1-16`). O erro de payload acima de 64 KB ocorre na produção do evento; a reunião não definiu se isso deve rejeitar também a mudança de status. A tabela inclui `413` como contrato de erro proposto, mas o ponto de exposição/API ainda precisa ser escolhido.

| Código proposto | HTTP proposto | Condição |
|---|---:|---|
| `WEBHOOK_VALIDATION_ERROR` | 400 | Body, parâmetro ou query inválidos |
| `WEBHOOK_AUTH_REQUIRED` | 401 | Token ausente/inválido |
| `WEBHOOK_FORBIDDEN` | 403 | Usuário sem acesso ao cliente/configuração ou replay sem ADMIN |
| `WEBHOOK_CONFIG_NOT_FOUND` | 404 | Configuração não encontrada ou fora do escopo visível |
| `WEBHOOK_DELIVERY_NOT_FOUND` | 404 | Histórico/DLQ inexistente ou inacessível |
| `WEBHOOK_URL_HTTPS_REQUIRED` | 422 | Destino não usa HTTPS |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 413 (proposto) | Snapshot excede 64 KB; ponto de retorno/API e efeito sobre a transação do pedido pendentes; não truncar |
| `WEBHOOK_CONFIG_CONFLICT` | 409 | Conflito de configuração, se regra de unicidade for aprovada |
| `WEBHOOK_REPLAY_CONFLICT` | 409 | Replay incompatível com estado atual ou já em execução |

Os códigos individuais, mensagens e status HTTP são propostas para revisão; o prefixo `WEBHOOK_` é a convenção registrada. `WEBHOOK_CONFIG_CONFLICT` e `WEBHOOK_REPLAY_CONFLICT` dependem de regras de conflito que ainda não foram decididas.

## 7. Segurança e privacidade

### Decisões registradas

- Aceitar destinos HTTPS somente.
- Gerar um secret por endpoint, assinar com HMAC-SHA256 e aceitar o anterior por 24 horas na rotação.
- Limitar o evento a 64 KB e não incluir itens do pedido.
- Exigir autenticação nas operações de configuração; replay da DLQ é manual e ADMIN-only, deve ser auditado identificando quem executou e recoloca o item na outbox como `PENDING`.

### Recomendações sujeitas à revisão

- Validar destino contra SSRF, inclusive IP privado/reservado, DNS rebinding e redirecionamentos; HTTPS por si só não impede acesso à rede interna.
- Comparar HMAC em tempo constante; assinar bytes canônicos definidos em um contrato publicado.
- Armazenar secrets protegidos, não retorná-los novamente em GET, ocultá-los de logs e restringir sua leitura ao componente de entrega.
- Limitar tamanho de resposta do consumidor armazenada no histórico e aplicar retenção definida.
- Definir a associação entre identidade e `customerId`; o JWT atual não carrega `customer_id`. Recomendação de segurança para aprovação: derivar o escopo do cliente no servidor a partir da identidade autenticada e verificar autorização em cada rota; não confiar em `customerId` fornecido pelo chamador sem checagem de acesso. Até a regra ser definida, implementada e testada com casos permitidos e negativos de isolamento, não expor CRUD de configurações nem histórico. Esse é um gate proposto para lançamento, não uma política de associação já decidida. ([T-24](TRACKER.md#t-24), [T-34](TRACKER.md#t-34))

## 8. Resiliência e observabilidade

### Resiliência

- Mudança do pedido e outbox: atomicidade por transação.
- Worker: um único processo inicial e polling a cada 2 segundos.
- Rede externa: timeout de 10 segundos; falhas seguem `1m / 5m / 30m / 2h / 12h`; falha persistente vai para a DLQ separada e replay exige ADMIN.
- Payload: máximo 64 KB, rejeição em vez de truncamento.
- A reunião menciona cinco tentativas totais e os cinco intervalos de retry; a relação entre os dois, a política de erro HTTP e locking precisam de decisão antes da implementação. Também registra expectativa implícita de ordenação por `order_id` no fluxo normal com worker único, sem ordenação global. A prioridade por `created_at` não é garantia estrita da ordem final: retries podem permitir ultrapassagem (possibilidade técnica não discutida na reunião), e a ordenação do replay não foi definida. ([T-22](TRACKER.md#t-22), [T-32](TRACKER.md#t-32), [T-35](TRACKER.md#t-35), [T-39](TRACKER.md#t-39), [A-01](TRACKER.md#a-01)).

### Métricas, SLI e alertas propostos

- Contagem de tentativas por resultado (`delivered`, `retry`, `dead_letter`) e classe de resposta.
- Latência outbound e latência total; profundidade da outbox e idade da pendência elegível mais antiga.
- Número de retries, tamanho da DLQ e último heartbeat/execução do worker.
- Erros na validação/serialização do payload, incluindo payload excedente, sem incluir conteúdo em métricas.

**Definição candidata para revisão da meta `<10s`:** medir do commit da transação que cria a outbox até a primeira resposta 2xx do destino, incluindo espera de polling e retries. No teste de aceite de caminho saudável, executar carga representativa com destino controlado respondendo 2xx em até 1 segundo e verificar p95 abaixo de 10 segundos numa janela de 15 minutos. Reportar separadamente eventos ainda pendentes, falhas, retries e DLQ; ausência de resposta 2xx não pode desaparecer do painel de saúde por exclusão silenciosa. Essa proposta torna a meta mensurável, mas percentil, janela, carga representativa, limites do destino e tratamento operacional de endpoints indisponíveis continuam sujeitos à aprovação. Não implica garantia individual de entrega em 10 segundos nem altera a política de retry.

**Alertas iniciais sujeitos a calibração:** warning quando a idade da pendência elegível exceder 10 segundos; crítico acima de 60 segundos; alertar sobre qualquer novo item em DLQ; declarar worker sem saúde se não houver heartbeat por mais de 10 segundos (cinco ciclos de polling). Ajustar limites após teste de carga e confirmar quem recebe/atende cada alerta; não há dashboard de produto no primeiro corte, mas métricas e alertas operacionais continuam necessários.

Usar etiquetas de baixa cardinalidade; não usar URL completa, payload, secret, customer ID ou event ID como label.

### Logs e rastreamento sugeridos

Registrar `request_id`, `event_id`, ID interno do endpoint, número da tentativa, resultado, status HTTP e duração; nunca registrar secret ou corpo completo. Criar spans para persistência do evento e tentativa de entrega, correlacionados pelo event ID. Nome, backend e campos exatos de observabilidade não foram definidos na reunião.

## 9. Integração com o sistema existente

| Arquivo e linhas | Evidência existente | Ponto de integração proposto |
|---|---|---|
| `src/modules/orders/order.service.ts:126-179` | `changeStatus` atualiza status e grava `OrderStatusHistory` no mesmo `$transaction`. | Acrescentar gravação do snapshot/outbox ao `tx`; não fazer chamada HTTP aqui. |
| `src/modules/orders/order.routes.ts:12-27` | As rotas de pedido usam `authenticate`; não aplicam `requireRole` no router atual. | Usar o middleware de autenticação nas rotas novas; não presumir que a rota atual já aplica role guard. |
| `src/middlewares/auth.middleware.ts:6-25,27-61` | `AuthUser` tem `id`, `email`, `role`; roles `ADMIN`/`OPERATOR`; `requireRole` está disponível. Não há `customer_id` no JWT atual. | Exigir ADMIN para replay e resolver autorização por cliente antes de habilitar CRUD. |
| `src/modules/orders/order.schemas.ts:1-35` | Schemas Zod usam UUID/status e padrão de validação. | Criar schemas Zod para body/params/query da configuração. |
| `src/middlewares/validate.middleware.ts:1-37` | `validate()` valida body/query/params e encaminha erro. | Usar nos endpoints; mapear os erros para códigos `WEBHOOK_*` em camada específica. |
| `src/shared/errors/app-error.ts:1-16` e `src/shared/errors/http-errors.ts:3-63` | `AppError` permite status/code/details; classes HTTP cobrem padrões comuns. | Modelar erros da API sem alterar o formato global inadvertidamente. |
| `src/middlewares/error.middleware.ts:14-65` | Tratamento central de AppError, Zod e Prisma; logging com request id, método e path. | Manter tratamento central; não logar secrets/corpos sensíveis. |
| `src/app.ts:26-75`; `src/routes/index.ts:21-30` | Composição de controllers, prefixo `/api/v1` e routers existentes. | Registrar router/controller do módulo de webhook e preservar middleware de erro central. |
| `prisma/schema.prisma:116-130` | `OrderStatusHistory.changedById` é obrigatório e referencia `User`. | Não usar histórico de status para auditar replay; projetar auditoria própria sem inventar ator de mudança de pedido. |

### Implantação, compatibilidade e dependências (proposta)

- Reutilizar Node, Prisma e MySQL existentes; não introduzir broker no primeiro corte. Dependências operacionais externas são DNS/TLS e conectividade outbound controlada para destinos HTTPS.
- Fazer migração aditiva das tabelas/índices de configuração, outbox, entregas, DLQ e auditoria. Executar e validar a migração antes de subir versão de API/worker que as referencia; preservar schema/dados existentes e não alterar o formato atual de `OrderStatusHistory`.
- Iniciar API e worker apenas depois da migração. Sugere-se rollout em ambiente não produtivo, teste de destino controlado, habilitação gradual e observação de backlog/retries/DLQ. Feature flag, seleção do conjunto piloto e estratégia de rollback não foram definidas; requerem aprovação operacional. Até então, não habilitar tráfego produtivo.
- Proposta de rollback: desabilitar a emissão/worker sem apagar eventos, histórico, DLQ ou secrets; manter a migração aditiva para trás-compatibilidade e remover schema somente por migração posterior aprovada. Validar o comportamento de eventos acumulados e evitar perda/duplicação não auditada durante reativação.
- Compatibilidade de payload: consumidores podem receber reentregas; devem deduplicar pelo `X-Event-Id`. Alterações futuras no envelope exigem política explícita de versionamento e compatibilidade, ainda não definida.

A tabela acima descreve pontos de integração propostos para a feature. Este FDD não afirma a presença nem a ausência atual de modelos ou endpoints de webhook sem uma verificação específica do código.

## 10. Critérios de aceite propostos

1. Uma alteração válida de status e seu evento de outbox persistem juntos; rollback de qualquer escrita não deixa só um dos dois.
2. Ao inserir na outbox, aplicar o filtro de status de destino às configurações do cliente; quando nenhuma estiver inscrita nesse status, não inserir evento de webhook. A cardinalidade do fan-out deve ser definida antes da implementação e testada conforme a decisão aprovada. ([T-02](TRACKER.md#t-02), [T-33](TRACKER.md#t-33))
3. A API não realiza chamada HTTP ao endpoint como parte da transação do pedido.
4. Worker único busca pendências em cadência de 2 segundos e tenta entregar somente a URLs HTTPS com timeout de 10 segundos.
5. A plataforma gera secret próprio para cada endpoint; a resposta de criação entrega o secret e a rotação aceita o anterior por 24 horas.
6. O corpo está limitado a 64 KB, é rejeitado sem truncamento e não contém `items`.
7. Cada tentativa/reentrega inclui o mesmo `X-Event-Id` durante a política de retries finitos, que pode gerar duplicatas; eventos esgotados vão à DLQ e só chegam ao endpoint mediante replay manual bem-sucedido. A reunião chamou o modelo de at-least-once, mas não há garantia incondicional de entrega eventual. A implementação fica bloqueada até reconciliar os cinco intervalos e as cinco tentativas totais.
8. Rotação é solicitada pelo cliente via API, gera secret novo e mantém o anterior válido por 24 horas; o contrato e a apresentação do secret novo são aprovados antes do lançamento.
9. Replay manual está restrito a ADMIN, recoloca o item na outbox como `PENDING`, registra auditoria identificando quem executou e respeita a semântica de identidade que for aprovada. ([T-08](TRACKER.md#t-08), [T-39](TRACKER.md#t-39))
10. Histórico disponibiliza as 100 entregas mais recentes em `GET /webhooks/:id/deliveries`, com resultado distinguindo sucesso/falha, payload, resposta e tempo de resposta, sem expor secrets. A reunião decidiu o método/caminho relativo; escopo (por configuração ou cliente), semântica de `:id`, prefixo `/api/v1`, paginação/ordenação e contrato detalhado devem ser definidos antes do lançamento. ([T-10](TRACKER.md#t-10), [T-38](TRACKER.md#t-38))
11. Aprovar a definição de medição da meta `<10s>`; para o cenário controlado proposto (destino 2xx em até 1s), verificar p95 commit-da-outbox–primeiro-2xx abaixo de 10s em carga/janela aprovadas e reportar backlog/falhas em separado.
12. Antes de expor CRUD de configurações ou histórico, a regra de autorização por `customerId` e o escopo autorizado para consulta do histórico estão definidos, implementados e cobertos por testes de acesso permitido e isolamento entre clientes.
13. Antes do deploy, cumprir a reserva solicitada de pelo menos dois dias úteis para revisão de segurança, incluindo HMAC e geração de secrets; o compromisso registrado não comprova que a revisão ocorreu. ([T-45](TRACKER.md#t-45))
14. Antes do lançamento, aprovar critérios de sucesso, classificação de falhas, locking/lease/retomada, retenção, escopo e contrato detalhado do histórico (o método/caminho relativo `GET /webhooks/:id/deliveries` foi decidido), além da identidade/concorrência do replay (o método/caminho relativo `POST /admin/webhooks/dead-letter/:id/replay` foi decidido). A aplicação do prefixo `/api/v1` também precisa ser confirmada. A expectativa implícita de ordenação por `order_id` no fluxo normal não deve ser confundida com garantia estrita da ordem final sob retries/replay ([T-22](TRACKER.md#t-22), [T-35](TRACKER.md#t-35), [A-01](TRACKER.md#a-01)).
15. Testar transições `PENDING`→`PROCESSING`→`DELIVERED`/retry/`DEAD_LETTER`, reserva concorrente e retomada após queda do worker; provar que o processamento não mantém transação/lock aberto durante HTTP.
16. Com destino controlado, verificar respostas 2xx e erros transitórios/permanentes conforme classificação finalmente aprovada; exercitar timeout e limite de tamanho sem truncamento. A contagem de tentativas não pode ser aceita até resolver a divergência cinco tentativas totais versus cinco intervalos.
17. Demonstrar que replay é assíncrono, restrito a ADMIN, idempotente/serializado conforme a política aprovada, não altera o status do pedido e registra auditoria com ator, tempo e resultado.
18. Verificar validação contra SSRF/redirecionamento conforme política aprovada, não exposição de secret em logs/respostas de leitura e processo seguro de rotação durante as 24 horas de sobreposição.
19. Validar migração aditiva e compatibilidade com a API existente, procedimento de rollout/rollback e comportamento de eventos pendentes durante desativação/reativação.

Estes critérios são alvos de especificação e não indicam que implementação ou testes já ocorreram.

## 11. Riscos e dependências

| Risco/dependência | Impacto | Tratamento proposto |
|---|---|---|
| Mapeamento de autorização para `customerId` não existe no JWT atual | Alto: acesso entre clientes ou bloqueio do CRUD | Resolver fonte de vínculo/escopo antes do contrato definitivo; teste de autorização negativo e positivo. |
| Um único worker acumula backlog | Médio/alto: viola meta de entrega | Medir idade do evento mais antigo e backlog; dimensionar com carga real antes de aumentar concorrência. |
| URL externa explorável por SSRF | Alto: acesso a serviços internos | Controles de egress/DNS/IP/redirecionamento além de HTTPS; revisão de segurança antes de exposição. |
| Retenção de payload/resposta não definida | Médio/alto: custo e risco de exposição de dados | Definir minimização e retenção com responsáveis de produto/segurança. |
| Ambiguidade no número de tentativas | Médio: estimativas e alertas incorretos | Confirmar retries totais versus tentativas, sucesso e limites. |
| Meta `<10s>` conflita potencialmente com polling e timeout outbound | Alto: a latência observada pode exceder a meta mesmo com worker ativo | Aprovar SLI/SLO e validar com destino controlado e carga representativa; separar falha do destino de atraso interno. |
| Snapshot ultrapassa 64 KB | Alto: rollback pode impedir mudança de status, enquanto confirmar sem evento quebra atomicidade | Aprovar semântica/retorno para payload excedente e exercitar com pedido de maior tamanho. |
| Wire format HMAC indefinido | Alto: consumidores podem assinar/verificar bytes diferentes ou rejeitar todas as notificações | Publicar um contrato canônico de bytes, headers, timestamp, digest e rotação antes do desenvolvimento cliente/worker. |
| Worker cai durante/entre entrega e persistência do resultado | Médio/alto: backlog ou duplicatas; resultado externo pode ser ambíguo | Lease/retomada, persistência de tentativas e deduplicação por ID estável; teste de falha controlada. |
| Segredo ou resposta do destino expostos | Alto: comprometimento de endpoint ou dados operacionais | Proteger armazenamento, limitar acesso e retenção, sanitizar respostas/logs e concluir revisão de segurança antes do lançamento. |
| Retenção/outbox cresce sem limite aprovado | Médio/alto: custo, degradação de consulta e risco de exposição | Definir política por tabela (outbox entregue, histórico, DLQ e auditoria), índices e operação de limpeza antes do lançamento. |

## 12. Questões para aprovação

Resolver antes de fechar contratos ou liberar produção:

1. Reconciliar cinco tentativas totais com os cinco intervalos; aprovar número de envios e instante de início de cada intervalo. A proposta de seis envios não é decisão.
2. Aprovar critérios de sucesso HTTP, classificação de falhas/retry, comportamento de `Retry-After` e momento de entrada na DLQ.
3. Definir a granularidade do fan-out (evento por transição ou por endpoint), os destinos elegíveis além do filtro de status já decidido e se alterações/remoções de configuração afetam itens já enfileirados.
4. Definir e implementar vínculo usuário–`customerId` e o escopo de autorização do histórico (por configuração ou cliente); testes positivos e negativos de isolamento são bloqueadores para CRUD e histórico.
5. Confirmar se a expectativa de ordenação por `order_id` deve virar garantia estrita por pedido/endpoint, inclusive quando há retry e replay.
6. Aprovar assinatura: headers, canonicalização/bytes, formato e encoding do digest/secret, janela anti-replay, validação e entrega do novo secret.
7. Definir efeito de snapshot >64 KB na transação de mudança de status, unidade do limite e resposta HTTP/código ao chamador.
8. Aprovar locking/reserva, tamanho do lote, lease e retomada do worker após queda; validar compatibilidade MySQL/Prisma.
9. Definir identidade, concorrência e auditoria de replay (mesmo `event_id` ou novo); confirmar se evento posterior pode ultrapassar um anterior.
10. Definir retenção e minimização de dados para outbox, histórico, DLQ, respostas dos destinos e auditoria.
11. Aprovar SLI/SLO da meta `<10s>`, população, percentil, janela, carga, comportamento de destino e alertas/limites operacionais.
12. Aprovar estratégia de rollout, ativação/feature flag, rollback, operação da DLQ e responsáveis por alertas; concluir a revisão de segurança planejada antes do lançamento.

As referências e o registro da evidência estão no [RFC](RFC.md#questoes-em-aberto-para-revisao) e [TRACKER](TRACKER.md); sem as aprovações acima, este FDD descreve propostas e gates, não contratos implementáveis já decididos. Consulte também [T-22](TRACKER.md#t-22), [T-35](TRACKER.md#t-35) e [A-01](TRACKER.md#a-01).
