# Tracker de rastreabilidade

**Versão do registro:** 2026-12-22 (revisão documental; não é a data da reunião). A transcrição informa o dia da semana e os horários da reunião, mas não uma data de calendário; os horários abaixo são os da transcrição. Na tabela, `T-*` identifica evidência da reunião e `C-*`, afirmações sobre o código atual. A tabela usa somente as fontes permitidas `TRANSCRICAO` e `CODIGO`; a análise técnica condicional `A-01` está separada da matriz e não conta como evidência.

## Como ler e cobertura

- A matriz de evidências abaixo registra as fontes primárias e seus localizadores: linhas `TRANSCRICAO` apontam para a [transcrição](../TRANSCRICAO.md), com horário, falante e linha; linhas `CODIGO` apontam para caminho e linhas de código. O inventário reconstruído antes da matriz define a população e referencia seus IDs.
- **Estimativa histórica:** versões anteriores registram 81 unidades — 59 diretas (72,8%), 18 parciais e quatro sem linha correspondente —, mas não preservam o inventário original. A título apenas aritmético, seriam necessárias 65 diretas para superar 80% de 81; o denominador e as classificações não são reproduzíveis, portanto esse resultado não pode ser verificado nem usado como prova de conformidade. **Próximo passo para comprovar a meta original:** recuperar a lista item a item das 81 unidades e suas fontes; sem ela, uma nova baseline só pode ser adotada com aprovação explícita e não deve ser apresentada como equivalente à histórica.
- **Benchmark funcional anterior (FR-only):** 35 unidades atômicas derivadas de `FR-01` a `FR-13` do [PRD §5](PRD.md#5-requisitos-funcionais), identificadas como `R-01`–`R-35`. Resultado: **27 diretas, 8 parciais, 0 sem evidência; 27/35 = 77,1%**. Superar 80% estritamente requer 29 diretas; 28/35 é exatamente 80%. Esta população limitada continua preservada para comparação, não é equivalente à base histórica de 81 nem à baseline ampla abaixo.
- **Regra de classificação:** `Direta` = a unidade inteira tem suporte explícito na transcrição ou em evidência de código registrada; `Parcial` = há suporte para o núcleo, mas a unidade acrescenta proposta, inferência ou detalhe não fechado/não revalidado; `Sem evidência` = não há fonte primária identificada. A nova baseline ampla tem seu próprio inventário, crosswalk e cálculo na seção abaixo; ela não reutiliza IDs `R-*` no denominador.
- Cada unidade do inventário aponta para o requisito do PRD e para IDs `T-*`/`C-*` já localizados na matriz. A análise condicional `A-01` fica fora dela e não conta como evidência direta. A referência `C-08` foi revalidada especificamente para a composição da rota usada em `R-35`; as demais referências `C-*` não foram revalidadas nesta rodada e dependências delas continuam indicadas como parciais. As linhas da matriz, por si só, não constituem o denominador.
- Quatro lacunas previamente registradas — cuja completude não foi confirmada por inventário item a item — são: recomendação de controles contra SSRF; dimensões/etiquetas de métricas; plano de rollout; e estratégia de feature flag. São propostas/recomendações sem origem direta identificada na transcrição ou no código; não devem receber artificialmente `TRANSCRICAO` ou `CODIGO`.
- A matriz contém 45 linhas `TRANSCRICAO` e nove linhas `CODIGO`, totalizando 54 linhas. Assim, a proporção de linhas `TRANSCRICAO` é 45/54 = 83,3% (45/55 = 81,8% só seria obtido incluindo `A-01`, que fica fora da matriz e não conta como evidência). Essas contagens descrevem linhas, não a cobertura por itens; não há no requisito um limiar separado para a proporção de linhas da transcrição.
- Cobertura rastreável não significa que propostas foram aprovadas ou implementadas. A entrega é documental; não houve alteração de código nem execução de testes da aplicação.

## Baseline funcional anterior (FR-only)

Unidade de contagem: uma afirmação/decisão atômica derivada de `FR-01` a `FR-13`; formulações repetidas em outros trechos não são contadas de novo. `Direta` exige suporte explícito para toda a unidade; `Parcial` identifica o trecho sustentado e a qualificação/proposta/inferência que não está fechada ou cuja fonte não foi revalidada. O ID `R-*` identifica a unidade do denominador; os IDs `T-*` e `C-*` remetem à matriz de evidências abaixo e `A-01` à análise condicional após a matriz.

| ID | Unidade reconstruída (PRD §5) | Classificação | Evidência | Limite / justificativa |
|---|---|---|---|---|
| R-01 | FR-02: criar, consultar, atualizar e remover configurações/destinos. | Direta | [T-02](#t-02) | CRUD consta da reunião. |
| R-02 | FR-01: qualquer papel autenticado pode operar configurações por ora. | Direta | [T-02](#t-02), [T-12](#t-12) | O limite “por ora” é parte do registro; isso não concede acesso entre clientes. |
| R-03 | FR-02: cada configuração escolhe os status de destino que quer receber. | Direta | [T-02](#t-02), [T-33](#t-33) | A seleção pelo cliente está registrada; o formato do campo HTTP não está. |
| R-04 | FR-04: filtrar pela inscrição no status de destino ao inserir na outbox; não inserir evento se nenhuma configuração corresponder. | Direta | [T-33](#t-33) | A reunião posiciona o filtro na inserção da outbox. |
| R-05 | FR-01: a reunião não definiu associação/autorização de `customer_id`; a identidade autenticada representa usuário, e o ID do cliente foi discutido como vindo de body/path, não do JWT. | Direta | [T-24](#t-24), [T-34](#t-34) | Registra a lacuna e o contexto que a reunião forneceu, sem escolher uma solução. |
| R-06 | FR-01/FR-12: derivar escopo do cliente no servidor e bloquear a exposição de configurações/histórico até implementar e testar autorização e isolamento. | Parcial | [T-24](#t-24), [T-34](#t-34) | O problema de autorização está registrado; controles e gate são recomendação de segurança, não decisão da reunião. |
| R-07 | FR-03: a plataforma gera secret exclusivo por endpoint e o retorna na criação. | Direta | [T-02](#t-02), [T-28](#t-28) | Geração, exclusividade e retorno estão cobertos. |
| R-08 | FR-03: cliente pode solicitar rotação pela API; o secret anterior continua válido por 24 horas. | Direta | [T-29](#t-29) | O comportamento e a janela estão registrados. |
| R-09 | FR-03: o caminho e o payload HTTP exatos para solicitar rotação ainda não estão especificados. | Parcial | [T-29](#t-29) | A reunião decidiu solicitação pela API e validade paralela do secret anterior por 24 horas; não fechou o caminho nem o payload HTTP. |
| R-10 | FR-04: mudança de status e evento de outbox são persistidos na mesma transação; falha na outbox causa rollback. | Direta | [T-03](#t-03) | Decisão transacional explicitamente registrada. |
| R-11 | FR-04: cardinalidade do fan-out quando há correspondências permanece aberta. | Parcial | [T-33](#t-33) | O filtro está decidido; a cardinalidade exata é uma lacuna inferida, não um detalhe fechado na reunião. |
| R-12 | FR-05: um único worker separado da API no primeiro corte. | Direta | [T-04](#t-04) | Decisão explícita. |
| R-13 | FR-05: worker reutiliza a stack e o banco existentes. | Direta | [T-15](#t-15) | Reutilização registrada na reunião. |
| R-14 | FR-05: o worker consulta a outbox a cada 2 segundos. | Direta | [T-14](#t-14) | Cadência explícita. |
| R-15 | FR-05: processar primeiro eventos pendentes mais antigos, em lote pequeno. | Direta | [T-32](#t-32) | “Mais antigos” e lote pequeno estão registrados. |
| R-16 | FR-05: usar `created_at` como chave operacional de ordenação das pendências. | Direta | [T-32](#t-32) | A reunião afirma explicitamente que, com um único worker, o processamento ocorre em ordem de `created_at` do outbox. |
| R-17 | FR-05: há expectativa implícita de ordenação por `order_id` no fluxo normal, sem ordenação global. | Direta | [T-22](#t-22) | Limita-se à expectativa registrada, não a uma garantia estrita da ordem final. |
| R-18 | FR-05: retries/replay podem permitir que evento posterior ultrapasse anterior; ordenação final estrita e ordenação do replay não foram definidas. | Parcial | [T-35](#t-35), [T-39](#t-39), [A-01](#a-01) | Ultrapassagem é possibilidade técnica condicional, não discutida como decisão na reunião. |
| R-19 | FR-05: tamanho exato do lote, locking/reserva e recuperação do worker permanecem pendentes. | Parcial | [T-40](#t-40) | O lote pequeno foi decidido; mecanismos e valores específicos não foram. |
| R-20 | FR-06: entregar por HTTPS com timeout outbound de 10 segundos. | Direta | [T-11](#t-11) | Ambos os limites estão explícitos. |
| R-21 | FR-06: rejeitar payload acima de 64 KB, sem truncá-lo. | Direta | [T-11](#t-11) | Limite e tratamento registrados. |
| R-22 | FR-07: assinar o payload com HMAC-SHA256. | Direta | [T-06](#t-06) | Algoritmo decidido; codificação/digest do wire format não está incluída nesta unidade. |
| R-23 | FR-08: permitir reentregas que podem gerar duplicatas; a reunião nomeou o modelo at-least-once. | Direta | [T-05](#t-05), [T-25](#t-25) | Classificação direta para o rótulo/possibilidade de duplicata, não como garantia incondicional de sucesso. |
| R-24 | FR-08: `X-Event-Id` identifica o evento, permanece estável entre tentativas e viabiliza deduplicação do consumidor. | Direta | [T-18](#t-18) | Uso e estabilidade registrados. |
| R-25 | FR-08: com retries finitos e DLQ, o evento não tem garantia de chegar ao endpoint sem replay manual bem-sucedido. | Parcial | [T-05](#t-05), [T-07](#t-07), [T-17](#t-17) | É uma conclusão técnica a partir da política finita; a reunião também usou o rótulo at-least-once sem essa ressalva. |
| R-26 | FR-04/FR-09: capturar snapshot do pedido no momento da inserção na outbox. | Direta | [T-09](#t-09) | Momento do snapshot registrado. |
| R-27 | FR-09: incluir identificador, tipo, timestamp e os campos básicos de pedido discutidos (`order_id`, `order_number`, `customer_id`, `from_status`, `to_status`, `total_cents`). | Direta | [T-42](#t-42) | Campos básicos registrados; nomes/aninhamento finais são outra unidade pendente. |
| R-28 | FR-09/FR-13: não incluir `items`; buscar detalhes completos por `GET /orders/:id`. | Direta | [T-19](#t-19) | A reunião registra a omissão e a rota relativa de consulta. |
| R-29 | FR-10: a reunião registra simultaneamente cinco tentativas totais e cinco intervalos (`1m / 5m / 30m / 2h / 12h`). | Direta | [T-07](#t-07), [T-23](#t-23) | Direta como registro da inconsistência; não implica que a política esteja reconciliada. |
| R-30 | FR-10: interpretar os cinco intervalos como cinco retries após a tentativa inicial, totalizando seis envios. | Parcial | [T-07](#t-07), [T-23](#t-23) | É uma proposta para aprovação e diverge do registro de cinco tentativas totais. |
| R-31 | FR-10: encaminhar falhas esgotadas a uma tabela DLQ separada. | Direta | [T-17](#t-17) | Destino das falhas persistentes registrado. |
| R-32 | FR-11: replay manual por `POST /admin/webhooks/dead-letter/:id/replay`, restrito a `ADMIN`, auditável e recolocando o item na outbox como pendente. | Direta | [T-08](#t-08), [T-12](#t-12) | Método/caminho relativo e comportamento são decisões; prefixo e contrato de resposta permanecem fora desta unidade. |
| R-33 | FR-12: consultar as 100 entregas mais recentes em `GET /webhooks/:id/deliveries`, incluindo sucesso/falha, payload, resposta e tempo de resposta. | Direta | [T-10](#t-10) | Método/caminho relativo, limite e informações foram registrados. |
| R-34 | FR-12: escopo do histórico, semântica de `:id`, prefixo `/api/v1`, retenção e contrato detalhado permanecem pendentes. | Parcial | [T-10](#t-10), [T-38](#t-38) | O caminho relativo foi decidido; o status pendente dos detalhes é reconstruído por ausência de decisão explícita. |
| R-35 | FR-13: o prefixo existente da rota de consulta de pedido é `/api/v1`, resultando em `GET /api/v1/orders/:id`. | Direta | [T-19](#t-19), [C-08](#c-08) | T-19 registra a rota relativa; C-08 confirma a composição atual dos mounts `/api/v1` e `/orders`. |

## Baseline ampla reconstruída do PRD

### Escopo e método

Esta baseline responde ao escopo amplo escolhido: inventaria itens estruturados e distintos dos §§3–12 do PRD (necessidades/personas, métricas/resultados, FRs, NFRs, decisões, escopo, critérios de aceite, riscos, questões e testes), excluindo a prosa narrativa dos §§1–2. Foram identificadas **73 ocorrências estruturais antes da normalização**; esse número é o total das ocorrências-fonte, não o denominador. Para tornar a contagem reproduzível, §8 inclui como uma ocorrência o parágrafo explícito sob o subtítulo “Incluído” (embora não seja bullet), além dos cinco itens de fora de escopo/adiados. A normalização abaixo consolida repetição semântica em unidades `B-*`, preserva obrigações verificáveis independentes e aponta toda ocorrência a pelo menos uma unidade canônica; uma ocorrência composta pode resultar em mais de uma unidade.

A matriz de evidências permanece limitada às fontes primárias já registradas: transcrição (`T-*`) e código (`C-*`). O PRD é a população sendo auditada, não evidência independente de si mesmo. RFC, FDD e ADRs são contexto e destino de rastreabilidade, não suporte primário. Referências `C-*` não revalidadas nesta rodada não são tratadas como prova direta. `A-01` é análise condicional e não é contada como evidência. As unidades `B-01`–`B-35` mantêm, uma a uma, o conteúdo e a classificação da baseline funcional anterior `R-01`–`R-35`; sua inclusão aqui não altera retroativamente o resultado FR-only.

### Unidades canônicas e classificação

| ID | Categoria | Localizador PRD | Unidade rastreável | Classificação | Evidência primária | Limite / justificativa |
|---|---|---|---|---|---|---|
| B-01 | Funcional | §5 FR-02 | Criar, consultar, atualizar e remover configurações/destinos. | Direta | [T-02](#t-02) | CRUD consta da reunião. |
| B-02 | Acesso | §5 FR-01 | Qualquer papel autenticado pode operar configurações por ora. | Direta | [T-02](#t-02), [T-12](#t-12) | Não concede acesso entre clientes. |
| B-03 | Funcional | §5 FR-02 | Cada configuração escolhe os status de destino que quer receber. | Direta | [T-02](#t-02), [T-33](#t-33) | Formato HTTP do campo não fechado. |
| B-04 | Funcional | §5 FR-04 | Filtrar pela inscrição no status de destino ao inserir na outbox; sem correspondência, não inserir evento. | Direta | [T-33](#t-33) | Filtro e ausência de evento sem correspondência registrados. |
| B-05 | Acesso | §5 FR-01 | A reunião não definiu associação/autorização de `customer_id`; o JWT não foi estabelecido como fonte do escopo do cliente. | Direta | [T-24](#t-24), [T-34](#t-34) | Registra a lacuna e o contexto, sem escolher solução. |
| B-06 | Segurança | §5 FR-01/FR-12; §9 CA-11 | Derivar escopo do cliente no servidor e bloquear exposição de configurações/histórico até implementar e testar autorização e isolamento. | Parcial | [T-24](#t-24), [T-34](#t-34) | O problema está registrado; controles e gate são recomendação, não decisão da reunião. |
| B-07 | Segurança | §5 FR-03 | Gerar secret exclusivo por endpoint e retorná-lo na criação. | Direta | [T-02](#t-02), [T-28](#t-28) | Geração, exclusividade e retorno registrados. |
| B-08 | Segurança | §5 FR-03 | Permitir rotação via API e manter o secret anterior válido por 24 horas. | Direta | [T-29](#t-29) | Caminho/payload exatos não incluídos nesta unidade. |
| B-09 | API pendente | §5 FR-03; §11 Q-03 | Caminho e payload HTTP da solicitação de rotação permanecem sem especificação. | Parcial | [T-29](#t-29) | Solicitação e janela de sobreposição decididas; contrato HTTP não. |
| B-10 | Persistência | §5 FR-04 | Persistir mudança de status e evento de outbox na mesma transação; falha na outbox causa rollback. | Direta | [T-03](#t-03) | Decisão transacional explícita. |
| B-11 | Persistência | §5 FR-04; §11 Q-02 | Cardinalidade do fan-out por transição ou por endpoint permanece aberta. | Parcial | [T-33](#t-33) | Filtro decidido; cardinalidade é lacuna não fechada. |
| B-12 | Operação | §5 FR-05 | Usar um único worker separado da API no primeiro corte. | Direta | [T-04](#t-04) | Decisão explícita. |
| B-13 | Operação | §5 FR-05 | Worker reutiliza a stack e o banco existentes. | Direta | [T-15](#t-15) | Reutilização registrada. |
| B-14 | Operação | §5 FR-05 | Consultar a outbox por polling a cada 2 segundos. | Direta | [T-14](#t-14) | Cadência explícita. |
| B-15 | Operação | §5 FR-05 | Priorizar eventos pendentes mais antigos e usar lote pequeno. | Direta | [T-32](#t-32) | “Mais antigos” e lote pequeno registrados. |
| B-16 | Operação | §5 FR-05 | Usar `created_at` como chave operacional de ordenação das pendências. | Direta | [T-32](#t-32) | Não constitui garantia estrita da ordem final. |
| B-17 | Ordenação | §5 FR-05 | Há expectativa implícita de ordenação por `order_id` no fluxo normal, sem ordenação global. | Direta | [T-22](#t-22) | Expectativa registrada; não equivale a garantia estrita. |
| B-18 | Ordenação | §5 FR-05; §11 Q-02 | Possível ultrapassagem durante retry/replay e necessidade de ordenação final estrita permanecem sem decisão. | Parcial | [T-35](#t-35), [T-39](#t-39), [A-01](#a-01) | Ultrapassagem é possibilidade técnica condicional; `A-01` não conta como evidência. |
| B-19 | Operação | §5 FR-05; §11 Q-02 | Tamanho exato do lote, locking/reserva e recuperação do worker permanecem pendentes. | Parcial | [T-40](#t-40) | Lote pequeno foi decidido; mecanismos/valores específicos não. |
| B-20 | Entrega | §5 FR-06 | Entregar por HTTPS com timeout outbound de 10 segundos. | Direta | [T-11](#t-11) | Ambos os limites explícitos. |
| B-21 | Entrega | §5 FR-06 | Rejeitar payload acima de 64 KB, sem truncá-lo. | Direta | [T-11](#t-11) | Limite e tratamento registrados. |
| B-22 | Segurança | §5 FR-07 | Assinar o payload com HMAC-SHA256. | Direta | [T-06](#t-06) | Codificação/digest do wire format são unidade pendente separada. |
| B-23 | Entrega | §5 FR-08 | Permitir reentregas que podem gerar duplicatas; a reunião nomeou o modelo at-least-once. | Direta | [T-05](#t-05), [T-25](#t-25) | Direta quanto ao rótulo/possibilidade, não como garantia incondicional de sucesso. |
| B-24 | Entrega | §5 FR-08 | `X-Event-Id` identifica o evento, permanece estável entre tentativas e viabiliza deduplicação do consumidor. | Direta | [T-18](#t-18) | Uso e estabilidade registrados. |
| B-25 | Entrega | §5 FR-08 | Com retries finitos e DLQ, não há garantia de chegada ao endpoint sem replay manual bem-sucedido. | Parcial | [T-05](#t-05), [T-07](#t-07), [T-17](#t-17) | Conclusão técnica da política finita; reunião também usou at-least-once sem a ressalva. |
| B-26 | Payload | §5 FR-04/FR-09 | Capturar snapshot do pedido no momento da inserção na outbox. | Direta | [T-09](#t-09) | Momento do snapshot registrado. |
| B-27 | Payload | §5 FR-09 | Incluir identificador, tipo, timestamp e campos básicos discutidos (`order_id`, `order_number`, `customer_id`, `from_status`, `to_status`, `total_cents`). | Direta | [T-42](#t-42) | Nomes/aninhamento finais são unidade pendente separada. |
| B-28 | Payload/API | §5 FR-09/FR-13 | Omitir `items`; consultar detalhes completos por `GET /orders/:id`. | Direta | [T-19](#t-19) | Omissão e rota relativa registrados. |
| B-29 | Retry | §5 FR-10 | A reunião registra simultaneamente cinco tentativas totais e cinco intervalos (`1m / 5m / 30m / 2h / 12h`). | Direta | [T-07](#t-07), [T-23](#t-23) | Registro direto da inconsistência, não de política reconciliada. |
| B-30 | Retry | §5 FR-10 | Interpretar os cinco intervalos como cinco retries após a tentativa inicial, totalizando seis envios. | Parcial | [T-07](#t-07), [T-23](#t-23) | Proposta para aprovação que diverge de cinco tentativas totais. |
| B-31 | Retry/DLQ | §5 FR-10 | Encaminhar falhas esgotadas a uma tabela DLQ separada. | Direta | [T-17](#t-17) | Destino das falhas persistentes registrado. |
| B-32 | Operação/API | §5 FR-11 | Replay manual por `POST /admin/webhooks/dead-letter/:id/replay`, restrito a `ADMIN`, auditável e recolocando item na outbox como pendente. | Direta | [T-08](#t-08), [T-12](#t-12) | Prefixo e contrato de resposta não fazem parte desta unidade. |
| B-33 | Histórico | §5 FR-12 | Consultar as 100 entregas mais recentes em `GET /webhooks/:id/deliveries`, com sucesso/falha, payload, resposta e tempo de resposta. | Direta | [T-10](#t-10) | Método/caminho relativo, limite e informações registrados. |
| B-34 | Histórico pendente | §5 FR-12; §11 Q-05 | Escopo do histórico, semântica de `:id`, prefixo `/api/v1`, retenção e contrato detalhado permanecem pendentes. | Parcial | [T-10](#t-10), [T-38](#t-38) | Caminho relativo decidido; detalhes não fechados. |
| B-35 | API | §5 FR-13 | Prefixo existente da consulta do pedido é `/api/v1`, resultando em `GET /api/v1/orders/:id`. | Direta | [T-19](#t-19), [C-08](#c-08) | `C-08` foi revalidada especificamente para a composição da rota. |
| B-36 | Meta | §4 métrica 1; §6 NFR-01 | Meta de entrega inferior a 10 segundos. | Direta | [T-01](#t-01) | O limite foi registrado; condições estatísticas estão em B-37. |
| B-37 | Métrica pendente | §4 nota; §6 NFR-01; §9 CA-10; §11 Q-06 | População, percentil/estatística, janela e condições de medição para o alvo `<10s` não foram definidos. | Direta | [T-36](#t-36) | Direta como registro da lacuna, não como definição de métrica. |
| B-38 | Transação pendente | §6 NFR-06; §9 CA-05; §11 Q-06 | Efeito da rejeição de payload >64 KB sobre a transação de status não foi fechado. | Parcial | [T-03](#t-03), [T-11](#t-11) | Transação atômica e rejeição são conhecidas; a interação entre ambas não foi decidida. |
| B-39 | Engenharia | §6 NFR-08 | Reutilizar padrões atuais de módulos, schemas Zod, `AppError`, Pino e middleware centralizado de erros. | Direta | [T-43](#t-43) | Direta para o direcionamento registrado; fontes de código não revalidadas não são usadas como prova. |
| B-40 | Convenção | §6 NFR-08 | Usar prefixo `WEBHOOK_*` nos códigos de erro. | Direta | [T-43](#t-43) | Prefixo acordado; códigos individuais e status HTTP seguem propostos. |
| B-41 | Compatibilidade | §6 NFR-08 | Não alterar comportamento de endpoints existentes ao adicionar a funcionalidade. | Parcial | [T-43](#t-43) | Reutilização foi orientada; invariância de comportamento não foi especificada/testada. |
| B-42 | Decisão arquitetural | §7 decisão 1 | Reutilizar outbox MySQL em vez de adicionar broker externo no primeiro corte, evitando nova infraestrutura/operação. | Direta | [T-16](#t-16), [T-27](#t-27) | Decisão de trade-off registrada. |
| B-43 | Fora de escopo | §8 fora de escopo 1 | Dashboard operacional fica fora do primeiro corte. | Direta | [T-13](#t-13) | Adiado, não rejeitado em definitivo. |
| B-44 | Fora de escopo | §8 fora de escopo 2 | E-mail de falha fica fora do primeiro corte/próxima fase. | Direta | [T-20](#t-20) | Escopo adiado registrado. |
| B-45 | Fora de escopo | §8 fora de escopo 3 | Arquivamento de eventos entregues após aproximadamente 30 dias fica fora do primeiro corte. | Direta | [T-21](#t-21) | Prazo aproximado registrado; retenção final não definida. |
| B-46 | Ordenação/escopo | §8 fora de escopo 4 | Garantia estrita de ordenação, especialmente global, fica fora do primeiro corte. | Parcial | [T-22](#t-22), [T-35](#t-35) | Ausência de garantia global foi registrada; garantia estrita por pedido/endpoint permanece aberta. |
| B-47 | Fora de escopo | §8 fora de escopo 5 | Rate limiting é adiado até observar o impacto. | Direta | [T-41](#t-41) | Adiamento registrado. |
| B-48 | Aceite/API | §9 CA-02; §7 decisão 1 | A escrita do status não deve aguardar uma chamada ao endpoint externo. | Direta | [T-26](#t-26) | Rejeição do envio síncrono registrada. |
| B-49 | Segurança/rollout | §9 CA-12; §11 Q-04 | Reservar e realizar pelo menos dois dias úteis de revisão de segurança antes do deploy, especialmente de HMAC/secrets. | Parcial | [T-45](#t-45) | A reunião registra a reserva solicitada, não a revisão concluída. |
| B-50 | Segurança/histórico | §9 CA-09 | Não expor secrets no histórico de entregas. | Sem evidência | — | Critério explícito no PRD; nenhuma fonte primária identificada para esse controle. |
| B-51 | Risco | §10 risco 1 | Lacuna de autorização pode permitir acesso de pessoa autenticada a configuração/histórico de outro cliente. | Parcial | [T-24](#t-24), [T-34](#t-34) | A lacuna tem suporte; probabilidade/impacto são avaliação documental, não medição. |
| B-52 | Risco | §10 risco 2 | Worker único pode ficar indisponível ou não acompanhar volume e violar `<10s`. | Parcial | [T-01](#t-01), [T-04](#t-04), [T-14](#t-14), [T-32](#t-32) | Componentes do cenário têm suporte; indisponibilidade/capacidade e avaliação de risco não foram medidas. |
| B-53 | Risco | §10 risco 3 | Reentregas podem duplicar e falhas após retries finitos podem permanecer na DLQ. | Parcial | [T-05](#t-05), [T-07](#t-07), [T-17](#t-17) | Cenário é suportado; probabilidade/impacto e mitigação são avaliação/proposta do PRD. |
| B-54 | Risco | §10 risco 4 | URL HTTPS pode ser usada para SSRF/alcance de rede interna. | Sem evidência | — | Risco e mitigação são propostas documentais; HTTPS sozinho não demonstra controle de SSRF. |
| B-55 | Risco | §10 risco 5 | Secrets ou payloads sensíveis podem aparecer em logs/histórico. | Parcial | [T-10](#t-10), [T-28](#t-28) | Há contexto de histórico e exposição de segredo, mas não comprovação de log/histórico do serviço; avaliação e mitigação são propostas. |
| B-56 | Risco | §10 risco 6 | Divergência entre contagem de tentativas e agenda pode encaminhar à DLQ cedo/tarde. | Parcial | [T-07](#t-07), [T-23](#t-23) | Inconsistência registrada; probabilidade/impacto e efeito temporal são avaliação documental. |
| B-57 | Risco | §10 risco 7 | Retenção não definida para histórico/DLQ pode aumentar custo e exposição de dados. | Parcial | [T-21](#t-21), [T-38](#t-38) | Lacuna de retenção tem suporte; consequências e classificação do risco são inferências/propostas. |
| B-58 | Questão aberta | §11 Q-01 | Definir qual resposta HTTP conta como entrega bem-sucedida. | Direta | [T-36](#t-36) | Direta como pendência registrada, não como política resolvida. |
| B-59 | Questão aberta | §11 Q-03 | Definir header/codificação HMAC e os bytes exatos assinados. | Direta | [T-06](#t-06), [T-37](#t-37) | Algoritmo foi decidido; wire format permanece em aberto. |
| B-60 | Questão aberta | §11 Q-05 | Definir se replay preserva o `event_id` e o tratamento do registro original da DLQ. | Direta | [T-39](#t-39) | Registra pendência, não semântica implementada. |
| B-61 | Questão aberta | §11 Q-05 | Fechar nomes, estrutura/aninhamento e contrato exato do payload. | Direta | [T-42](#t-42) | Campos básicos foram discutidos; forma final não foi fechada. |
| B-62 | Questão aberta | §11 Q-05 | Definir retenção da DLQ. | Direta | [T-38](#t-38) | Direta como pendência; decisão de prazo/expurgo ausente. |
| B-63 | Estratégia de teste | §12 item 1 | Planejar teste de commit/rollback conjuntos entre status, histórico e outbox, inclusive falha de persistência e payload excedente. | Parcial | [T-03](#t-03), [T-11](#t-11) | Comportamentos-base têm suporte; estratégia é proposta e não há evidência de teste executado. |
| B-64 | Estratégia de teste | §12 item 2 | Planejar testes de CRUD, validação HTTPS/limites, papel ADMIN e isolamento/autorização por cliente. | Parcial | [T-02](#t-02), [T-11](#t-11), [T-12](#t-12), [T-24](#t-24), [T-34](#t-34) | Requisitos-base têm suporte; plano de teste e execução não são corroborados. |
| B-65 | Estratégia de teste | §12 item 3 | Planejar simulações de sucesso, timeout, erro HTTP, indisponibilidade/recuperação, cadência, retries, DLQ e auditoria do replay. | Parcial | [T-04](#t-04), [T-08](#t-08), [T-14](#t-14), [T-17](#t-17), [T-20](#t-20) | Decisões-base têm suporte; cenários de teste são proposta, sem execução comprovada. |
| B-66 | Estratégia de teste | §12 item 4 | Planejar validação de HMAC, rotação, ausência de secrets em logs e proteções contra SSRF/redirecionamento. | Parcial | [T-06](#t-06), [T-11](#t-11), [T-28](#t-28), [T-29](#t-29) | HMAC/rotação/HTTPS têm suporte; vetores, logging e SSRF são detalhes propostos, sem testes comprovados. |
| B-67 | Estratégia de teste | §12 item 5 | Planejar validação do payload/`X-Event-Id`, ausência de `items`, limite de 64 KB, histórico de 100 registros e latência sob carga/condições aprovadas. | Parcial | [T-01](#t-01), [T-10](#t-10), [T-11](#t-11), [T-18](#t-18), [T-19](#t-19), [T-42](#t-42) | Comportamentos-base têm suporte; carga/condições e execução dos testes não são evidência disponível. |
| B-68 | Questão aberta | §11 Q-01 | Definir quais erros de entrega são permanentes e quais são retryable. | Sem evidência | — | O PRD formula a questão, mas T-36 só registra a definição de sucesso HTTP e da métrica; as evidências sobre retry/DLQ não classificam quais erros pertencem a cada categoria. |

### Crosswalk das 73 ocorrências estruturais

Cada linha abaixo é uma ocorrência de origem contada uma única vez no total pré-normalização. `Mapeamento/duplicata` significa que a ocorrência é coberta por unidade canônica já listada, sem criar outra unidade no denominador. Uma linha composta pode apontar para várias unidades quando contém obrigações independentes; as subdivisões aparecem como `B-*` distintos. A nota narrativa de §4 sobre métrica ainda indefinida é indicada junto a §4 e mapeada a B-37, mas não acrescenta uma ocorrência à contagem estrutural de 73.

| Origem PRD | Unidades canônicas | Normalização |
|---|---|---|
| §3 necessidade 1 | B-01, B-03, B-07, B-22, B-27, B-28 | Necessidade agregadora; decomposta em configuração, segurança e conteúdo, sem linha extra. |
| §3 necessidade 2 | B-24, B-28, B-35 | Necessidade agregadora; duplicata de identificação/deduplicação e consulta do pedido. |
| §3 necessidade 3 | B-32, B-33, B-34 | Necessidade agregadora; coberta por replay, histórico e pendências do contrato. |
| §3 necessidade 4 | B-10, B-12, B-14, B-20, B-25, B-29, B-31, B-36, B-48 | Necessidade agregadora de não interromper o status e tratar disponibilidade/tempo; B-48 registra que a escrita não aguarda o endpoint. |
| §4 métrica/resultado 1 | B-36 | Unidade nova: alvo quantitativo `<10s`; não duplicar quando reaparece em NFR/aceite. |
| §4 métrica/resultado 2 | B-14 | Mapeamento/duplicata da cadência de polling. |
| §4 métrica/resultado 3 | B-21 | Mapeamento/duplicata do limite de corpo e rejeição sem truncamento. |
| §4 métrica/resultado 4 | B-33 | Mapeamento/duplicata do limite de 100 entregas. |
| §4 métrica/resultado 5 | B-04, B-10 | Resultado agregado; filtro sem correspondência e atomicidade já têm unidades. |
| §4 métrica/resultado 6 | B-23, B-25, B-29, B-31 | Falha/retry/DLQ e possibilidade de duplicatas cobertos pelas unidades funcionais; não criam duplicatas. |
| §4 métrica/resultado 7 | B-22, B-24 | Autenticidade e deduplicação são obrigações distintas; mapeadas às unidades já criadas. |
| §5 FR-01 | B-02, B-05, B-06 | Dividido entre autenticação/role, lacuna de associação e gate de segurança recomendado. |
| §5 FR-02 | B-01, B-03 | CRUD e seleção de status são unidades independentes. |
| §5 FR-03 | B-07, B-08, B-09 | Dividido em geração/retorno, janela de rotação e contrato HTTP pendente. |
| §5 FR-04 | B-04, B-10, B-11, B-26 | Dividido em filtro, transação, fan-out pendente e snapshot. |
| §5 FR-05 | B-12, B-13, B-14, B-15, B-16, B-17, B-18, B-19 | Decomposto em processo, cadência, ordenação, lote/locking e recuperação. |
| §5 FR-06 | B-20, B-21 | HTTPS/timeout e limite/rejeição são verificáveis independentemente. |
| §5 FR-07 | B-22 | HMAC-SHA256; wire format fica em B-59. |
| §5 FR-08 | B-23, B-24, B-25 | Dividido em duplicatas, identidade estável e ausência de garantia após esgotamento. |
| §5 FR-09 | B-26, B-27, B-28 | Dividido em snapshot, campos básicos e omissão de `items`/consulta. |
| §5 FR-10 | B-29, B-30, B-31 | Preserva conflito registrado, separa proposta de interpretação e destino DLQ. |
| §5 FR-11 | B-32 | Replay, role, auditoria e retorno à outbox compõem a decisão registrada. |
| §5 FR-12 | B-33, B-34 | Dividido entre consulta/límite/conteúdo e contrato/escopo/retenção pendentes. |
| §5 FR-13 | B-28, B-35 | Omissão de itens e rota com prefixo são obrigações distintas. |
| §6 NFR-01 | B-36, B-37 | Alvo de latência e definição de métrica são unidades distintas. |
| §6 NFR-02 | B-10 | Mapeamento/duplicata da atomicidade. |
| §6 NFR-03 | B-23, B-24, B-25, B-29, B-30, B-31 | Mapeamento/duplicata das unidades de entrega, retry e DLQ. |
| §6 NFR-04 | B-20 | Mapeamento/duplicata de HTTPS e timeout. |
| §6 NFR-05 | B-07, B-08, B-22 | Mapeamento/duplicata de secrets e assinatura. |
| §6 NFR-06 | B-21, B-38 | Limite do corpo é duplicata; efeito transacional da rejeição é uma questão independente. |
| §6 NFR-07 | B-12, B-14 | Mapeamento/duplicata do worker e polling. |
| §6 NFR-08 | B-39, B-40, B-41 | Dividido em padrões reutilizados, convenção de erro e compatibilidade. |
| §7 decisão 1 | B-10, B-42, B-48 | Outbox/transação, escolha MySQL vs broker e rejeição de HTTP síncrono. |
| §7 decisão 2 | B-12, B-13, B-14, B-15, B-16, B-17, B-18, B-19 | Reafirmações de worker/cadência/ordenação; B-18/B-19 preservam pendências e não são classificadas como decisões fechadas. |
| §7 decisão 3 | B-23, B-24, B-25 | Semântica de duplicatas e limite de entrega. |
| §7 decisão 4 | B-26, B-27, B-28 | Snapshot, campos e omissão/consulta. |
| §7 decisão 5 | B-29, B-30, B-31, B-60 | Conflito de retry, proposta separada, DLQ e pendência sobre identidade/tratamento do item no replay. |
| §8 escopo incluído | B-01, B-03, B-04, B-07, B-10, B-12, B-14, B-20, B-22, B-23, B-24, B-26, B-29, B-31, B-32, B-33, B-48 | Declaração agregada de inclusão; cada função já é rastreada na unidade pertinente. |
| §8 fora de escopo 1 | B-43 | Unidade nova: dashboard excluído/adiado. |
| §8 fora de escopo 2 | B-44 | Unidade nova: e-mail excluído/adiado. |
| §8 fora de escopo 3 | B-45 | Unidade nova: arquivamento após ~30 dias adiado. |
| §8 fora de escopo 4 | B-12, B-17, B-18, B-46 | B-12 registra um worker no primeiro corte; B-17 preserva a expectativa implícita por `order_id`, e B-18 a falta de decisão sobre ordenação estrita final; B-46 registra a exclusão de garantia global. Múltiplos workers não são uma rejeição definitiva. |
| §8 fora de escopo 5 | B-47 | Unidade nova: rate limiting adiado. |
| §9 CA-01 | B-04, B-10 | Critério de atomicidade/filtragem, mapeado às unidades funcionais. |
| §9 CA-02 | B-48 | Unidade nova: escrita não espera endpoint externo. |
| §9 CA-03 | B-14, B-20 | Cadência e transporte/timeout já rastreados. |
| §9 CA-04 | B-07, B-08 | Criação/rotação de secret já rastreadas. |
| §9 CA-05 | B-21, B-28, B-38 | Limite/omissão já rastreados; interação com rollback mantém unidade própria. |
| §9 CA-06 | B-23, B-24 | Duplicatas e ID estável/deduplicação já rastreados. |
| §9 CA-07 | B-29, B-30, B-31 | Tentativas, interpretação pendente e DLQ já rastreadas. |
| §9 CA-08 | B-32 | Replay administrativo/auditável é duplicata da decisão funcional. |
| §9 CA-09 | B-33, B-50 | Limite do histórico é duplicata; não exposição de secrets é obrigação distinta sem evidência. |
| §9 CA-10 | B-37 | Unidade nova sobre definição da métrica de aceite. |
| §9 CA-11 | B-06 | Gate de autorização/isolamento já rastreado, classificação parcial. |
| §9 CA-12 | B-49 | Unidade nova: planejamento/revisão de segurança antes do deploy. |
| §10 risco 1 | B-51 | Unidade nova; risco e avaliação são separados de requisito de autorização. |
| §10 risco 2 | B-52 | Unidade nova; cenário de capacidade/disponibilidade e avaliação inicial. |
| §10 risco 3 | B-53 | Unidade nova; consequências de duplicata/esgotamento e avaliação inicial. |
| §10 risco 4 | B-54 | Unidade nova; risco SSRF sem evidência primária identificada. |
| §10 risco 5 | B-55 | Unidade nova; risco de exposição em logs/histórico, suporte apenas parcial. |
| §10 risco 6 | B-56 | Unidade nova; risco relacionado à ambiguidade dos retries. |
| §10 risco 7 | B-57 | Unidade nova; risco de retenção indefinida. |
| §11 questão 1 | B-29, B-30, B-58, B-68 | Contagem/proposta de retry já rastreadas; sucesso HTTP (B-58) e classificação de erros permanentes/retryable (B-68) são obrigações independentes. A segunda não tem evidência primária identificada. |
| §11 questão 2 | B-11, B-17, B-18, B-19 | Fan-out, expectativa/garantia de ordem e locking/lote já rastreados. |
| §11 questão 3 | B-05, B-06, B-08, B-09, B-22, B-59 | Autorização, regra de rotação de 24 horas, contrato HTTP de rotação e HMAC já rastreados; contrato de fio HMAC é B-59. |
| §11 questão 4 | B-49 | Reafirmação do compromisso de revisão; duplicata, não nova unidade. |
| §11 questão 5 | B-34, B-60, B-61, B-62 | Histórico já coberto; identidade do replay, contrato do payload e retenção de DLQ são unidades próprias. |
| §11 questão 6 | B-37, B-38 | Métrica e efeito transacional são as unidades já identificadas. |
| §12 teste 1 | B-63 | Unidade nova: proposta de teste transacional; não evidencia execução. |
| §12 teste 2 | B-64 | Unidade nova: proposta de testes de API/autorização; não duplica os requisitos de comportamento. |
| §12 teste 3 | B-65 | Unidade nova: proposta de testes de worker/entrega/recuperação. |
| §12 teste 4 | B-66 | Unidade nova: proposta de testes de segurança do webhook. |
| §12 teste 5 | B-67 | Unidade nova: proposta de testes de contrato/operação. |

**Reconciliação:** 4 necessidades + 7 métricas/resultados + 13 FRs + 8 NFRs + 5 decisões + 6 declarações de escopo + 12 critérios + 7 riscos + 6 questões + 5 estratégias de teste = **73 ocorrências**. As repetições da mesma obrigação não aumentam o denominador. Uma ocorrência composta é dividida somente quando gera obrigações independentemente verificáveis ou decidíveis (por exemplo, FR-10, FR-12, NFR-08 e a questão §11 Q-01, separada entre sucesso HTTP e classificação de erros); o crosswalk explicita o mapeamento. As três unidades sem evidência (B-50, B-54 e B-68) foram mantidas no denominador.

### Resultado da baseline ampla

- **Diretas:** 42
- **Parciais:** 23
- **Sem evidência:** 3
- **Denominador canônico:** 68 unidades `B-*` distintas
- **Cobertura direta:** **42/68 = 61,8%**
- **Meta estrita (>80%):** são necessárias **55 diretas** (54/68 = 79,4%; 55/68 = 80,9%); portanto, esta baseline está **13 unidades diretas abaixo** do limiar numérico. Isso não autoriza reclassificar pendências, inferências, propostas ou testes ainda não executados como diretos.

Os resultados continuam sendo populações diferentes: a estimativa histórica **59/81 = 72,8%** não é reproduzível sem a lista-fonte de 81; a baseline funcional anterior **27/35 = 77,1%** cobre somente os FRs; e a baseline ampla **42/68 = 61,8%** cobre os itens estruturados distintos definidos neste escopo. Não se deve compará-las como se tivessem o mesmo denominador ou afirmar que a lista histórica foi recuperada.

## Itens e evidências

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| <a id="t-01"></a>T-01 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Meta | Notificar consumidores B2B sobre mudança de status em menos de 10 segundos. | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos, linhas 18–22 |
| <a id="t-02"></a>T-02 | [docs/PRD.md](PRD.md), [docs/FDD.md](FDD.md) | Requisito | CRUD autenticado para configurações; cliente seleciona status para receber eventos (exemplos `SHIPPED` e `DELIVERED`); criação recebe URL/filtros e retorna secret gerada pela plataforma. | TRANSCRICAO | [09:31] Marcos, linha 184; [09:33] Bruno, linhas 192–194; [09:37] Sofia, linhas 214–216 |
| <a id="t-03"></a>T-03 | [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md), [docs/PRD.md](PRD.md), [docs/FDD.md](FDD.md) | Decisão | Inserir o evento na outbox MySQL na mesma transação da mudança de status; falha ao gravar a outbox causa rollback. | TRANSCRICAO | [09:06] Diego, linha 48; [09:08] Larissa, linha 58; [09:40] Bruno, linha 238; [09:41] Diego, linha 240 |
| <a id="t-04"></a>T-04 | [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md) | Decisão | Worker separado da API; no primeiro corte, um único worker. | TRANSCRICAO | [09:11] Diego, linhas 70–76; [09:12] Diego, linha 80 |
| <a id="t-05"></a>T-05 | [docs/adrs/ADR-005-at-least-once-delivery.md](adrs/ADR-005-at-least-once-delivery.md), [docs/PRD.md](PRD.md) | Decisão | A reunião chama a entrega de at-least-once e exige deduplicação; essa intenção de reentrega não é garantia incondicional de sucesso ao endpoint sob retries finitos e DLQ. | TRANSCRICAO | [09:24] Diego, linha 146; [09:25] Diego, linha 154; [09:26] Larissa, linha 158; política finita/DLQ: [T-07](#t-07), [T-17](#t-17) |
| <a id="t-06"></a>T-06 | [docs/adrs/ADR-004-endpoint-hmac-secrets.md](adrs/ADR-004-endpoint-hmac-secrets.md), [docs/FDD.md](FDD.md) | Decisão | Assinar o payload com HMAC-SHA256. A reunião não fechou a codificação/digest do wire format. | TRANSCRICAO | [09:20] Sofia, linhas 120 e 124; [09:22] Sofia, linha 134 |
| <a id="t-07"></a>T-07 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md) | Decisão / pendência | O resumo final registra cinco tentativas no total e a agenda `1m / 5m / 30m / 2h / 12h`; esclarecer como os intervalos se relacionam às tentativas. | TRANSCRICAO | [09:17] Diego, linha 104; [09:17] Larissa, linha 108; [09:48] Larissa, linha 282 |
| <a id="t-08"></a>T-08 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Decisão / detalhes em aberto | A reunião decidiu replay manual por `POST /admin/webhooks/dead-letter/:id/replay`, com papel `ADMIN`, auditoria de quem executou e reinserção na outbox como pendente. O prefixo de API e os detalhes do contrato não foram fechados. | TRANSCRICAO | [09:18] Diego, linhas 110 e 114; [09:19] Larissa, linha 116; [09:36] Sofia, linha 210; [09:36] Larissa, linha 212 |
| <a id="t-09"></a>T-09 | [docs/adrs/ADR-006-order-status-event-payload.md](adrs/ADR-006-order-status-event-payload.md), [docs/PRD.md](PRD.md), [docs/FDD.md](FDD.md) | Decisão | Bruno pergunta se a outbox guardaria o payload ou apenas `order_id` para renderizar na entrega; Larissa prefere materializar o snapshot na inserção, Diego concorda e Bruno confirma. | TRANSCRICAO | [09:52] Bruno, linha 308; Larissa, linha 310; Diego, linha 312; Bruno, linha 314 |
| <a id="t-10"></a>T-10 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Decisão / questão de escopo | A reunião decidiu consultar as 100 entregas mais recentes por `GET /webhooks/:id/deliveries`, mostrando sucesso/falha, payload, resposta e tempo de resposta. O escopo do limite, a semântica de `:id`, o prefixo de API e os demais detalhes do contrato permanecem em aberto. | TRANSCRICAO | [09:34] Marcos, linha 202 |
| <a id="t-11"></a>T-11 | [docs/PRD.md](PRD.md), [docs/FDD.md](FDD.md) | Restrição | Somente HTTPS; timeout outbound de 10 segundos; payload máximo de 64 KB deve ser rejeitado, sem truncamento. | TRANSCRICAO | [09:23] Sofia, linha 138; [09:24] Diego, linha 142; [09:24] Larissa, linha 144; [09:42] Diego, linha 250 |
| <a id="t-12"></a>T-12 | [docs/PRD.md](PRD.md), [docs/FDD.md](FDD.md) | Autorização | CRUD de configuração pode ser usado por qualquer papel autenticado por ora; replay exige ADMIN e auditoria. | TRANSCRICAO | [09:36] Sofia e Larissa, linhas 210–212; [09:37] Sofia, linhas 214–216 |
| <a id="t-13"></a>T-13 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md) | Exclusão | Dashboard visual não faz parte desta fase; a interface do escopo é via endpoints. | TRANSCRICAO | [09:39–09:40] Marcos e Larissa, linhas 232–236 |
| <a id="t-14"></a>T-14 | [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/PRD.md](PRD.md) | Decisão | Polling do worker a cada 2 segundos; a equipe aceitou a cadência em relação à meta abaixo de 10 segundos. | TRANSCRICAO | [09:09] Diego, linha 60; [09:10] Marcos, linha 66; [09:10] Larissa, linha 68 |
| <a id="t-15"></a>T-15 | [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/FDD.md](FDD.md) | Decisão | Worker é outro processo Node, mas reutiliza stack e banco; usa PrismaClient próprio por processo. | TRANSCRICAO | [09:11] Diego, linhas 70 e 76; [09:11] Bruno, linha 74; [09:30] Bruno, linha 178; [09:30] Larissa, linha 180 |
| <a id="t-16"></a>T-16 | [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md), [docs/RFC.md](RFC.md) | Trade-off | Reutilizar MySQL existente em vez de adicionar Redis Streams/Cluster e infraestrutura de broker. | TRANSCRICAO | [09:07] Larissa e Diego, linhas 50–52 |
| <a id="t-17"></a>T-17 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/FDD.md](FDD.md) | Decisão | DLQ em tabela `webhook_dead_letter` separada, em vez de apenas marcar o registro como `failed` na outbox. | TRANSCRICAO | [09:17] Larissa, linha 108; [09:18] Diego, linha 110 |
| <a id="t-18"></a>T-18 | [docs/adrs/ADR-005-at-least-once-delivery.md](adrs/ADR-005-at-least-once-delivery.md), [docs/FDD.md](FDD.md) | Decisão | `X-Event-Id` usa UUID único gerado quando o evento entra na outbox e permite deduplicação pelo consumidor. | TRANSCRICAO | [09:25] Diego, linha 150; [09:26] Larissa, linha 158 |
| <a id="t-19"></a>T-19 | [docs/adrs/ADR-006-order-status-event-payload.md](adrs/ADR-006-order-status-event-payload.md), [docs/PRD.md](PRD.md) | Decisão | Payload não inclui `items`; consumidores podem consultar `GET /orders/:id` (rota relativa ao prefixo `/api/v1`, portanto `/api/v1/orders/:id` em runtime) para detalhes completos. | TRANSCRICAO | [09:43] Diego, linha 256 |
| <a id="t-20"></a>T-20 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md) | Exclusão | E-mail ao cliente após falhas fica fora desta fase e pode ser reconsiderado depois de medir impacto. | TRANSCRICAO | [09:37–09:38] Marcos e Larissa, linhas 218–222 |
| <a id="t-21"></a>T-21 | [docs/PRD.md](PRD.md), [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md) | Exclusão | Arquivamento de linhas entregues após aproximadamente 30 dias está fora desta feature. | TRANSCRICAO | [09:08] Diego, linha 56 |
| <a id="t-22"></a>T-22 | [docs/PRD.md](PRD.md), [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/adrs/ADR-005-at-least-once-delivery.md](adrs/ADR-005-at-least-once-delivery.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Restrição / pendência | A reunião registra um worker único e a expectativa implícita de ordenação por `order_id` no fluxo normal; priorizar pendências mais antigas por `created_at` é o critério operacional proposto. Marcos também registra que clientes não pediram ordenação global; a transcrição não define a ordem sob retries ou replay. | TRANSCRICAO | [09:08–09:09] Diego, linhas 56–60; [09:12–09:13] Diego e Larissa, linhas 78–86; [09:14] Marcos, linhas 88–89 |
| <a id="t-23"></a>T-23 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/PRD.md](PRD.md) | Decisão / pendência | Cinco tentativas totais aparecem no resumo final, enquanto também há cinco intervalos; confirmar a relação entre eles e o tempo até a DLQ. | TRANSCRICAO | [09:17] Diego, linha 104; [09:17] Larissa, linha 108; [09:48] Larissa, linha 282 |
| <a id="t-24"></a>T-24 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Restrição / questão | `customer_id` é enviado no body ou path, não vem do JWT atual; vínculo/autorização do usuário para o cliente precisa de definição. | TRANSCRICAO | [09:31] Marcos, linha 184; [09:32] Bruno e Marcos, linhas 186–188; [09:32] Larissa, linha 190 |
| <a id="t-25"></a>T-25 | [docs/adrs/ADR-005-at-least-once-delivery.md](adrs/ADR-005-at-least-once-delivery.md) | Trade-off | Exactly-once foi rejeitado por exigir coordenação complexa; a reunião adotou o rótulo at-least-once com deduplicação, sujeito à qualificação de que retries finitos/DLQ não garantem sucesso incondicional ao endpoint. | TRANSCRICAO | [09:25] Diego, linha 154; [09:26] Larissa, linha 158; política finita/DLQ: [T-07](#t-07), [T-17](#t-17) |
| <a id="t-26"></a>T-26 | [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md), [docs/RFC.md](RFC.md) | Trade-off | HTTP síncrono durante mudança de status foi rejeitado porque destino lento/indisponível bloquearia a transação ou o fluxo do pedido. | TRANSCRICAO | [09:04] Bruno, linhas 32–36; [09:06] Diego, linhas 42–44 |
| <a id="t-27"></a>T-27 | [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md), [docs/RFC.md](RFC.md) | Trade-off | Redis Streams/Cluster foi rejeitado nesta fase por acrescentar infraestrutura e operação para um time pequeno. | TRANSCRICAO | [09:07] Larissa e Diego, linhas 50–52 |
| <a id="t-28"></a>T-28 | [docs/adrs/ADR-004-endpoint-hmac-secrets.md](adrs/ADR-004-endpoint-hmac-secrets.md), [docs/PRD.md](PRD.md) | Decisão | Cada endpoint tem secret único, não uma secret global da plataforma. | TRANSCRICAO | [09:21] Sofia, linhas 126–130; [09:22] Sofia, linha 134 |
| <a id="t-29"></a>T-29 | [docs/adrs/ADR-004-endpoint-hmac-secrets.md](adrs/ADR-004-endpoint-hmac-secrets.md), [docs/FDD.md](FDD.md) | Decisão / pendência | Cliente solicita secret nova pela API; a antiga continua válida por 24 horas e depois expira. Caminho e contrato exatos não foram fixados. | TRANSCRICAO | [09:21] Sofia, linha 130; [09:22] Sofia, linha 134 |
| <a id="t-30"></a>T-30 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/RFC.md](RFC.md) | Trade-off | Retry indefinido foi rejeitado para evitar evento preso indefinidamente; foi escolhido um teto finito. | TRANSCRICAO | [09:15] Diego, linhas 92–96 |
| <a id="t-31"></a>T-31 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/RFC.md](RFC.md) | Trade-off | Três tentativas foram consideradas insuficientes diante de indisponibilidade planejada de até duas horas; a reunião escolheu cinco. | TRANSCRICAO | [09:16] Bruno e Diego, linhas 98–100; [09:17] Larissa, linha 108 |
| <a id="t-32"></a>T-32 | [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Requisito operacional | Worker lê pendências mais antigas em lote pequeno e, no fluxo de um único worker, processa em ordem de `created_at`; tabela deve ter índice em status e `created_at`. Tamanho do lote não foi quantificado. | TRANSCRICAO | [09:08] Diego, linha 56; [09:09] Diego, linha 60; [09:12] Diego, linha 80 |
| <a id="t-33"></a>T-33 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Decisão / questão em aberto | Decisão: aplicar filtro de status ao inserir na outbox e não inserir evento se nenhuma configuração do cliente estiver inscrita no status de destino. Em aberto: cardinalidade do fan-out (por transição ou por endpoint inscrito). | TRANSCRICAO | [09:33] Bruno, linha 192; Marcos, linha 194; [09:34] Diego, linha 196; Bruno, linha 198; Diego, linha 200 |
| <a id="t-34"></a>T-34 | [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Questão em aberto | Mapeamento de autorização entre usuário autenticado e `customer_id` não foi definido; JWT atual não é identidade do cliente. | TRANSCRICAO | [09:32] Bruno, Marcos e Larissa, linhas 186–190 |
| <a id="t-35"></a>T-35 | [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/adrs/ADR-005-at-least-once-delivery.md](adrs/ADR-005-at-least-once-delivery.md), [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Restrição / pendência | A expectativa implícita de ordenação por `order_id` refere-se ao fluxo normal com worker único; a reunião não exige ordenação global nem define uma garantia estrita da ordem final sob retries ou replay. | TRANSCRICAO | [09:12–09:13] Larissa e Diego, linhas 78–86 |
| <a id="t-36"></a>T-36 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Questão em aberto | Definir sucesso HTTP e métrica/população para validar `<10s`; a reunião registrou o alvo, sem percentil, janela, carga ou condições. | TRANSCRICAO | [09:02] Marcos, linha 22; [09:10] Larissa, linha 68; [09:42] Diego, linha 250 |
| <a id="t-37"></a>T-37 | [docs/FDD.md](FDD.md), [docs/RFC.md](RFC.md) | Sugestão / questão de fio | Foram sugeridos `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type`; a discussão associa timestamp à proteção contra replay e o ID à identificação da configuração. Nomes, encoding, bytes assinados e semântica final continuam sem contrato fechado. | TRANSCRICAO | [09:44] Diego, linha 262; [09:44] Sofia, linha 264; [09:45] Diego, linha 266 |
| <a id="t-38"></a>T-38 | [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md), [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md) | Questão em aberto | Retenção de histórico e DLQ não foi definida; arquivamento de entregues após aproximadamente 30 dias foi explicitamente deixado fora desta feature. | TRANSCRICAO | [09:08] Diego, linha 56; [09:34] Marcos, linha 202 |
| <a id="t-39"></a>T-39 | [docs/adrs/ADR-003-retry-schedule-and-dead-letter-queue.md](adrs/ADR-003-retry-schedule-and-dead-letter-queue.md), [docs/adrs/ADR-005-at-least-once-delivery.md](adrs/ADR-005-at-least-once-delivery.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Decisão / questão em aberto | Decisão: replay coloca o item novamente na outbox como pendente. Em aberto: preservar ou gerar outro `event_id` e copiar ou mover o registro original da DLQ. | TRANSCRICAO | [09:18] Diego, linha 114 |
| <a id="t-40"></a>T-40 | [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Questão operacional | Mecanismo de locking/reserva, tamanho exato do lote e recuperação após falha permanecem pendentes; a reunião menciona lote pequeno e processo separado, sem definir estratégias. | TRANSCRICAO | [09:08–09:11] Diego, linhas 56–76 |
| <a id="t-41"></a>T-41 | [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Questão futura | Rate limiting de chamadas outbound será observado e decidido depois, caso o volume cause problema. | TRANSCRICAO | [09:38–09:39] Diego e Larissa, linhas 224–230 |
| <a id="t-42"></a>T-42 | [docs/adrs/ADR-006-order-status-event-payload.md](adrs/ADR-006-order-status-event-payload.md), [docs/FDD.md](FDD.md) | Conteúdo discutido | Envelope JSON proposto: `event_id`, `event_type`, timestamp ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`; nomes/aninhamento finais precisam de revisão. | TRANSCRICAO | [09:43] Diego, linha 256 |
| <a id="t-43"></a>T-43 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md) | Convenção / integração | Reutilizar ao máximo os padrões existentes: estrutura de módulos, schemas Zod, `AppError`, Pino e middleware centralizado de erro. Convenção de prefixar os códigos do módulo com `WEBHOOK_`; os códigos individuais permanecem propostas. | TRANSCRICAO | [09:27] Bruno, linha 162; [09:28] Diego, linhas 164 e 168; Bruno, linhas 166 e 170; [09:29] Larissa, linha 172; Bruno, linha 174; [09:30] Larissa, linha 180 |
| <a id="t-44"></a>T-44 | [docs/adrs/ADR-001-mysql-transactional-outbox.md](adrs/ADR-001-mysql-transactional-outbox.md), [docs/adrs/ADR-002-single-polling-worker.md](adrs/ADR-002-single-polling-worker.md), [docs/RFC.md](RFC.md) | Discussão / decisão operacional | Trigger de banco foi discutido como possível mecanismo de reatividade do worker; a limitação apontada foi que executa SQL, mas não notifica diretamente processo externo. Arquivo/endpoint foram considerados improvisos; polling de 2 segundos foi aceito. A conversa não o tratou como alternativa à outbox transacional. | TRANSCRICAO | [09:09] Bruno, linha 62; Diego, linha 64; [09:10] Marcos, linha 66; Larissa, linha 68 |
| <a id="t-45"></a>T-45 | [docs/PRD.md](PRD.md), [docs/RFC.md](RFC.md), [docs/FDD.md](FDD.md), [README.md](../README.md) | Compromisso de planejamento | Reservar pelo menos dois dias úteis para revisão de segurança antes do deploy, com atenção a HMAC e geração de secrets; registro de planejamento, não evidência de que a revisão ocorreu. | TRANSCRICAO | [09:46] Sofia, linha 274; [09:47] Larissa, linha 276; [09:49] Sofia, linha 288 |
| <a id="c-01"></a>C-01 | [docs/FDD.md](FDD.md), [docs/RFC.md](RFC.md) | Integração existente | `OrderService.changeStatus` altera status e grava `OrderStatusHistory` dentro de `$transaction`. | CODIGO | `src/modules/orders/order.service.ts:126-179` |
| <a id="c-02"></a>C-02 | [docs/FDD.md](FDD.md) | Integração existente | Rotas atuais de pedido aplicam `authenticate`, sem `requireRole` no router. | CODIGO | `src/modules/orders/order.routes.ts:12-27` |
| <a id="c-03"></a>C-03 | [docs/FDD.md](FDD.md), [docs/RFC.md](RFC.md) | Integração existente | `AuthUser` expõe `id`, `email`, `role` (`ADMIN`/`OPERATOR`); `requireRole` é separado e o JWT não expõe `customer_id`. | CODIGO | `src/middlewares/auth.middleware.ts:6-25,27-61` |
| <a id="c-04"></a>C-04 | [docs/FDD.md](FDD.md) | Integração existente | Schemas Zod existentes validam parâmetros UUID e status do pedido. | CODIGO | `src/modules/orders/order.schemas.ts:1-35` |
| <a id="c-05"></a>C-05 | [docs/FDD.md](FDD.md) | Integração existente | `validate()` aplica schemas a body/query/params e encaminha erros ao middleware. | CODIGO | `src/middlewares/validate.middleware.ts:1-37` |
| <a id="c-06"></a>C-06 | [docs/FDD.md](FDD.md) | Integração existente | `AppError` permite status, código e detalhes customizados; classes HTTP comuns já existem. | CODIGO | `src/shared/errors/app-error.ts:1-16`; `src/shared/errors/http-errors.ts:3-63` |
| <a id="c-07"></a>C-07 | [docs/FDD.md](FDD.md) | Integração existente | Middleware central trata AppError, Zod e Prisma e registra metadados básicos da requisição. | CODIGO | `src/middlewares/error.middleware.ts:14-65` |
| <a id="c-08"></a>C-08 | [docs/FDD.md](FDD.md) | Integração existente | A aplicação monta a API em `/api/v1` e inclui o router de pedidos em `/orders`. | CODIGO | `src/app.ts:67`; `src/routes/index.ts:28` |
| <a id="c-09"></a>C-09 | [docs/FDD.md](FDD.md) | Integração existente | `OrderStatusHistory.changedById` é obrigatório e relaciona o registro a `User`. | CODIGO | `prisma/schema.prisma:116-130` |


### Nota de análise técnica (fora da matriz de evidências)

<a id="a-01"></a>**A-01 — Reordenação condicional por retry.** Sob a proposta de worker único, se um evento anterior ficar inelegível até seu próximo retry e não houver bloqueio por pedido, um evento posterior elegível pode ser entregue primeiro. Não se afirma que isso ocorra na implementação. A reunião não definiu a ordem sob retries nem a do replay. Esta é uma inferência condicional, não uma afirmação sustentada diretamente por transcrição ou código; portanto, fica fora da tabela de rastreabilidade. As questões correspondentes são registradas em [T-07](#t-07), [T-22](#t-22), [T-32](#t-32), [T-35](#t-35) e [T-39](#t-39).

## Questões em aberto consolidadas

1. Como mapear usuário autenticado para `customer_id` e proteger configurações entre clientes? ([T-24](#t-24), [T-34](#t-34))
2. Como reconciliar cinco tentativas totais com cinco intervalos e qual tempo máximo precede a DLQ? ([T-07](#t-07), [T-23](#t-23))
3. O sucesso do destino é qualquer 2xx? Como definir janela, carga e métrica para `<10s`? ([T-01](#t-01), [T-36](#t-36))
4. Qual é a cardinalidade do fan-out e qual semântica de ordem por `order_id` se espera no fluxo normal e após retries/replay? ([T-22](#t-22), [T-33](#t-33), [T-35](#t-35), [A-01](#a-01))
5. Quais headers/formato de digest e bytes são definitivos, e como o cliente solicita/consome rotação? ([T-06](#t-06), [T-29](#t-29), [T-37](#t-37))
6. Qual retenção vale para histórico e DLQ? ([T-21](#t-21), [T-38](#t-38))
7. Replay conserva o mesmo `event_id`? ([T-39](#t-39))
8. Qual lote/locking/reserva e recuperação serão usados? ([T-32](#t-32), [T-40](#t-40))
9. Deve existir rate limiting outbound nesta fase ou será decidido após observar o volume? ([T-41](#t-41))
