# Processo de produção — design docs para webhooks de pedidos

## Sobre o desafio

O trabalho transforma a transcrição de uma reunião técnica e o código existente do OMS em um pacote de documentação para uma feature de webhooks de mudança de status de pedidos. O entregável reúne requisitos de produto, proposta arquitetural, especificação de implementação, decisões arquiteturais e rastreabilidade das afirmações até suas fontes.

A documentação distingue decisões registradas na reunião de propostas para revisão e questões ainda abertas. O escopo desta entrega é documental: o código foi consultado como evidência, mas não foi alterado; `TRANSCRICAO.md` também foi mantido intacto.

## Ferramentas de IA utilizadas

- **Claude Code:** apoio à leitura do repositório, planejamento, síntese da transcrição, redação e revisão crítica dos documentos. O trabalho foi feito com contexto dos arquivos do workspace; prompts foram dirigidos para separar evidência, decisão e hipótese, em vez de pedir documentos genéricos.
- **Ferramentas do workspace:** `Read` para consultar fontes, `Write`/`Edit` para atualizar Markdown e `Bash` para verificações locais de Git. Não foram executados testes da aplicação nem ferramentas de geração de código.

## Workflow adotado

1. Consultar a transcrição e os arquivos do código relevantes para levantar requisitos, decisões, exclusões, trade-offs e dúvidas sem fechar pontos que a reunião deixou em aberto.
2. Registrar as decisões arquiteturais em ADRs individuais e consolidá-las no RFC, mantendo este último como proposta para revisão.
3. Detalhar no FDD os fluxos, contratos HTTP ilustrativos, segurança, resiliência, observabilidade e pontos de integração com o código existente; marcar contratos não acordados como propostas.
4. Consolidar problema, usuários, requisitos, escopo, métricas, riscos e critérios de aceite no PRD.
5. Construir o Tracker para ligar as afirmações documentadas à transcrição ou a caminhos reais do código; revisar referências cruzadas e consistência entre os documentos.
6. Substituir este README ao final, descrevendo o processo realizado sem tratar propostas como decisões implementadas.

## Prompts customizados

Os blocos abaixo são versões adaptadas e consolidadas dos prompts usados no trabalho; foram escritos para explicitar os critérios de análise e revisão.

**1. Extração de evidências e incertezas**

```text
Analise a transcrição e os arquivos de código fornecidos para o projeto de webhooks do OMS. Para cada afirmação candidata, classifique-a como requisito, decisão acordada, restrição, trade-off, exclusão/adiamento ou questão em aberto. Anexe timestamp e falante da transcrição ou caminho/linhas do código. Use somente evidência observável; não transforme sugestões em decisões e não complete lacunas por inferência. Se houver ambiguidades, preserve-as explicitamente para revisão.
```

**2. Revisão de consistência documental**

```text
Revise PRD, RFC, FDD, ADRs e Tracker contra a transcrição e o código existente. Procure contradições, afirmações sem fonte, detalhes propostos apresentados como decisão, links/âncoras incorretos e caminhos de código inexistentes. Confira também requisitos de formato e rastreabilidade. Sugira correções mínimas somente nos documentos Markdown; não altere código, configuração nem a transcrição. Não declare testes ou publicação que não foram executados.
```

## Iterações e ajustes

Foram realizados **sete ciclos principais** de produção e revisão:

1. **Levantamento:** organizar evidências da reunião e do código, separando pontos acordados dos pendentes — por exemplo, manter em aberto a relação entre cinco tentativas totais e cinco intervalos de retry.
2. **Desenho técnico:** escrever ADRs e documentos de proposta/especificação, deixando explícitos como propostas os contratos HTTP e o wire format que a reunião não fechou.
3. **Consolidação e rastreabilidade:** completar PRD e Tracker e conferir os requisitos contra suas fontes.
4. **Revisão crítica:** reorganizar o Tracker em uma tabela única com as seis colunas exigidas; explicitar a expectativa de processamento das pendências mais antigas no fluxo normal, a possibilidade de reordenação por retry e a semântica de ordenação do replay ainda pendente; acrescentar T-43 para rastrear o reuso dos padrões existentes e a convenção `WEBHOOK_*`; completar quatro pares ilustrativos de request/response no FDD; ajustar referências e âncoras cruzadas.
5. **Fidelidade, cobertura e gates de lançamento:** corrigir as descrições da discussão sobre triggers e da comparação de payload; registrar que a proporção 45/54 descreve linhas de evidência, não cobertura de afirmações, e que a estimativa histórica 59/81 não pode ser reproduzida sem inventário; tornar a autorização por `customer_id` e a revisão pré-deploy de segurança condições para exposição/lançamento.
6. **Auditoria dos critérios de aceite:** alinhar o path apresentado no PRD e no FDD ao prefixo de API `/api/v1` já rastreado em C-08; esclarecer no Tracker que a transcrição registra o path relativo; e adicionar um link direto para a transcrição nas orientações do Tracker.
7. **Conciliação com a reunião:** registrar no FDD o filtro de status aplicado na inserção da outbox e as decisões sobre histórico e replay; completar localizadores existentes do Tracker sem aumentar a contagem de cobertura; manter explícitos os pontos sem denominador verificável e as decisões que continuam abertas.

### Saídas iniciais da IA que corrigi

Na revisão dos rascunhos produzidos com auxílio da IA, comparei as afirmações com a transcrição e o código e corrigi, entre outros, estes problemas:

- **Inferência apresentada como detalhe definido:** um rascunho do FDD usava `<webhook-config-uuid>`, embora a reunião não tenha definido o formato do identificador. Troquei por `<webhook-config-id>` e mantive a decisão em aberto.
- **Afirmação de código não verificada:** um rascunho do FDD afirmava a existência atual de modelos/endpoints que não havia sido confirmada no código. Removi essa afirmação como fato estabelecido e mantive apenas o que podia ser sustentado pelas fontes.
- **Resumo impreciso da reunião:** as descrições iniciais sobre a discussão de triggers e a comparação de payload precisavam de correção. Voltei à transcrição e reescrevi esses trechos para refletir o que foi discutido, sem transformar possibilidades ou interpretações em decisões.

A revisão também preservou ambiguidades sobre fan-out, autorização por `customer_id`, sucesso HTTP, assinatura HMAC, rotação, retenção, replay, locking e medição da meta de menos de 10 segundos. O Tracker registra que a equipe pediu reserva de pelo menos dois dias úteis para revisão de segurança antes do deploy, com foco em HMAC e geração de secrets; isso não significa que a revisão já ocorreu. Não foram feitas alterações na aplicação, não foram executados testes e não houve commit, push ou publicação externa.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [PRD](docs/PRD.md) — problema, usuários, requisitos e escopo.
2. [RFC](docs/RFC.md) — abordagem proposta, alternativas e questões para revisão.
3. [ADRs](docs/adrs/README.md) — decisões arquiteturais individuais:
   - [ADR-001 — Outbox transacional no MySQL](docs/adrs/ADR-001-mysql-transactional-outbox.md)
   - [ADR-002 — Worker separado com polling](docs/adrs/ADR-002-single-polling-worker.md)
   - [ADR-003 — Retry e DLQ](docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md)
   - [ADR-004 — HMAC e secrets por endpoint](docs/adrs/ADR-004-endpoint-hmac-secrets.md)
   - [ADR-005 — Reentregas com possíveis duplicatas](docs/adrs/ADR-005-at-least-once-delivery.md)
   - [ADR-006 — Snapshot de evento sem itens](docs/adrs/ADR-006-order-status-event-payload.md)
4. [FDD](docs/FDD.md) — fluxos técnicos, contratos propostos e integração com o sistema atual.
5. [Tracker](docs/TRACKER.md) — origem e localização das evidências usadas no pacote.
6. `TRANSCRICAO.md` — fonte da reunião, preservada sem alterações.
