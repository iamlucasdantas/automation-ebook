# AUDIT — Conferência contra a UI real do HighLevel

Auditoria contra `help.gohighlevel.com`. Aqui ficam os achados acionáveis.
Tabela completa de status por entry em [AUDIT-TABLE.md](./AUDIT-TABLE.md).

## Como cada item foi verificado

- ✅ **Confirmado por WebSearch** — agente puxou resumo da página oficial e comparou
- ⚠ **Aplicar com revisão** — discrepância encontrada mas precisa olho humano antes de mexer
- 🔍 **Pendente** — ainda não auditado

## Status geral

| Lote | Status | Itens | Confirmados |
|------|--------|------:|-----------:|
| **Gatilhos cat01-cat12** | ✅ | 76 | 76 |
| **Ações cat01** (Contact) | ✅ | 16 | 16 |
| **Ações cat02** (Comunicação) | ✅ | 25 | 22 (3 c/ flag) |
| **Ações cat03** (Webhooks) | ✅ | 4 | 4 |
| **Ações cat04** (Workflow logic) | ✅ | 17 | 17 |
| **Ações cat05** (AI) | ✅ | 5 | 5 (2 renames recomendados) |
| **Ações cat06** (Appointments) | ✅ | 3 | 3 (A2/A3 fake removidas, substituídas por Book Appointment + Create Appointment Note) |
| **Ações cat07** (Opportunities) | ✅ | 9 | 5 (2 renames + 2 sem doc) |
| **Ações cat08** (Payments) | ✅ | 5 | 3 (2 sem doc dedicada) |
| **Ações cat09** (Campaigns) | ✅ | 5 | 5 (campaigns deprecadas pra workflows) |
| **Ações cat10** (Affiliates) | ✅ | 6 | 4 (A4/A5 sem doc) |
| **Ações cat11** (Memberships) | ✅ | 2 | 2 |
| **Ações cat12** (IVR) | ✅ | 5 | 4 (A4 rename) |
| **Ações cat13** (Communities) | ✅ | 6 | 4 (A5/A6 sem doc) |
| **Ações cat14** (Certificados) | ✅ | 1 | 1 |
| **Total** | **✅** | **185** | **170/185 (92%)** |

## ✅ Fixes aplicados nesta auditoria

### Gatilhos
1. **Cat01 G3 Contact DND** — adicionado filtro DND Direction (Inbound/Outbound/Both)
2. **Cat01 G5 Engagement Score** — adicionado filtro Business Niche
3. **Cat11 G2** renomeado: "Group Removal" → "Group Access Revoked"
4. **Cat11 G4** renomeado: "Private Channel Access Removed" → "Private Channel Access Revoked"

### Ações
Nenhum fix aplicado nesta rodada — todos os achados acionáveis precisam de
validação humana contra a UI real do HL antes de aplicar (rename de ações
afeta como o usuário busca elas no builder).

## ⚠ Discrepâncias com fonte oficial mas NÃO aplicadas

Pra cada item: você abre o HL Workflow Builder e me diz se o nome/campo é
realmente como o agente reportou. Aí eu aplico o fix.

### Ações cat02 — Comunicação
- **A5 Voicemail**: agente flagou campo "Created via Source" no painel HL que não pertence — copy-paste do trigger Contact Created? Verificar
- **A20 AI Content Generation**: docs mencionam Model selector (GPT/Claude) — não temos no painel
- **A21 Send From Specific Number**: mockup tem "Tag Operation"/"Tag" que não deveriam estar (copy-paste de Tag Action?)
- **A22 Send From Number Pool**: mockup tem campos extras (Campaign/Subject/Schedule) que não pertencem
- **A23 GMB Confirmation**: official talvez seja "GMB Verification Reply"
- **A24 Shortcode SMS**: mockup mistura PT (Código/Mensagem) com EN — uniformizar

### Ações cat05 — AI
- **A3**: nosso `acao-en` diz "Summarize Conversation" — doc oficial é **"AI Summarize"** (https://help.gohighlevel.com/support/solutions/articles/155000005886-workflow-action-ai-summarize)
- **A5**: nosso `acao-en` diz "AI Classify" — doc oficial é **"AI Intent Detection"** (https://help.gohighlevel.com/support/solutions/articles/155000005885-workflow-action-ai-intent-detection)

### Ações cat07 — Opportunities
- **A6**: nosso "Delete Opportunity" — doc oficial é **"Remove Opportunity"**
- **A7**: nosso "Assign Opportunity Owner" — doc oficial é **"Add Owner to Opportunity"**

### Ações cat12 — IVR
- **A4**: nosso "Transfer Call" — doc oficial é **"Connect Call"** (https://help.gohighlevel.com/support/solutions/articles/155000003371-workflow-action-ivr-connect-call)

### Gatilhos pendentes do round anterior (recap)
- Cat02 G13 Page View: doc menciona UTM Medium além de Campaign/Source
- Cat07 G7 Refund: ⚠ "Stripe direct refunds NÃO disparam" — adicionar nota
- Cat09 G1 IVR: ⚠ "1 IVR por LC phone number" — adicionar destaque

## 🟢 Ações sem doc oficial dedicada (NÃO é erro)

Estas ações existem na nossa lista mas o WebSearch não achou um artigo
oficial dedicado. Significa que ou (a) são features que rodam dentro de
outras ações, (b) features novas/experimentais, ou (c) docs sparse:

- **Cat04 A9 Cancel All Events** — sem doc dedicada
- ~~Cat06 A2 Reassign Appointment~~ — **REMOVIDA** (usuário confirmou que não existe; substituída por Book Appointment). A antiga A3 Cancel Appointment também não existia (cancelar = Update Appointment Status → Cancelled) e virou Create Appointment Note
- **Cat07 A3/A4 Move Pipeline/Between Pipelines** — provavelmente parte de Update Opportunity
- **Cat07 A8/A9 Add/Remove Opportunity Tag** — sem doc dedicada
- **Cat08 A1 Create Invoice** — só achou "Send Invoice" e "Send Recurring Invoice"
- **Cat08 A3 Update Payment Status** — sem doc dedicada
- **Cat09 A1/A2 Campaign actions** — Campaigns foram deprecados em favor de Workflows
- **Cat10 A4/A5 Approve/Pay Commission** — sem doc dedicada
- **Cat13 A5/A6 Leaderboard Level/Post to Community** — gamification docs sparse

Não significa que estão erradas — só que não foi possível auto-validar.
Pra qualquer uma, abra o HL e me diga se a action existe como está.

## 🆕 Rodada 2026-07-10 — Checagem de novidades nativas

Rotina automática comparou os 187 (76 gatilhos + 110 ações — já incluindo
o Scheduler e o Add Followers to Opportunity da rodada anterior) itens do
guia contra `help.gohighlevel.com` em busca de gatilhos/ações nativos
lançados recentemente e não cobertos ainda.

### ✅ Adicionados nesta rodada (fonte oficial confirmada)
1. **Gatilho — Email Recebido (Inbound Email)** · cat02 G20. Dispara em
   qualquer email novo numa caixa conectada, incl. remetentes frios
   (diferente de "Contato Respondeu" e "Eventos de Email").
   [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007650-workflow-trigger-inbound-email)
2. **Ação — Código Customizado (Custom Code)** · cat03 A5. Roda JavaScript
   dentro do workflow via `InputData`, com Test your Code obrigatório e
   AI-Powered Code Generation. Ação Premium.
   [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000002253-workflow-action-custom-code)
3. **Ação — Agente de IA (AI Agent)** · cat05 A6. Ação autônoma multi-step:
   recebe instruções em linguagem natural e decide sozinha quais
   ferramentas usar. Ação Premium.
   [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007600-workflow-action-ai-agent)
4. **Gatilho — Usuário Respondeu (User Replied)** · cat02 G21. Adicionado
   a pedido do usuário depois de confirmação adicional na fonte oficial.
   Dispara quando um usuário/membro do time responde o contato — oposto
   do "Contato Respondeu". Filtros: Reply Channel, Specific User,
   Assigned User. Integra com Wait (User Replied) e Goal Event.
   [Changelog oficial](https://ideas.gohighlevel.com/changelog/workflow-trigger-user-replied)

Totais atualizados: **79 gatilhos + 112 ações = 191 entries** (homepage,
search-index.json e AUDIT-TABLE.md já regenerados).

### 🐛 Drift corrigido nesta rodada (não era novidade do HL, era bug nosso)
- `search-index.json` estava desatualizado (185 ao invés de 187) — não
  tinha sido regenerado depois do Scheduler/Add Followers da rodada anterior.
- `index.html`: tab-counts e section-labels ainda diziam 76/109 enquanto os
  hero-stats já diziam 77/110.
- `acoes-highlevel-cat03.html`: side-nav e hero-stats esqueceram a A4 (Send
  Conversion Event), mostrando "3 ações" quando já eram 4.

### 🔍 Candidatos encontrados, NÃO aplicados (precisam de validação humana)
Achados com menos certeza sobre campos exatos — fica pra próxima rodada
com confirmação humana antes de montar o mockup com fidelidade real:
- **AI Decision Maker** (ação premium — roteamento por linguagem natural,
  alternativa ao If/Else manual)
- **Client Portal File Uploaded** (gatilho — contato sobe arquivo no
  Client Portal)
- **AI Translate** (ação — traduz texto dentro do workflow)

~~Communities: Rejected Join Request / New Post / New Comment~~ — **aplicado**
em 2026-07-10 (cat11 g6-g9). ~~Update Conversation AI Bot and Status~~ —
**aplicado** em 2026-07-20 (cat05 A7, ver CHANGELOG).

### ⚠ Rename já sinalizado — **aplicado em 2026-07-29**
- Nosso "AI Extract Info" → doc oficial é **"AI Extract Data"** (mesma
  função). Renomeado em `acoes-highlevel-cat05.html` A4, tag Premium
  adicionada (doc confirma custo por execução).

## 🆕 Rodada 2026-07-29 — Checagem de novidades nativas

Rotina automática comparou o guia contra `help.gohighlevel.com` e
`ideas.gohighlevel.com` em busca de itens nativos lançados desde a rodada
de 2026-07-10.

### ✅ Adicionados nesta rodada (fonte oficial confirmada)
1. **Ação — Conceder Pontos na Classificação (Grant Community Group
   Leaderboard Points)** · cat13 A7. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000004080-gamification-leaderboard-triggers-and-actions-for-community-groups)
2. **Ação — Mistral AI** (Create Chat Completion / Create Embeddings /
   Analyze Image) · cat05 A8. Beta, requer API key própria da Mistral.
   [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007779-mistral-ai-workflow-actions)
3. **Gatilho — AI Studio — Formulário Enviado (AI Studio Form Submitted)**
   · `guia-highlevel-cat02.html` G22 (novo, a pedido). Inicialmente tratado
   como nota de filtro no G5 (Form Submitted) — depois desmembrado em
   entrada própria com sidebar, mockup e painel de config dedicados,
   já que é assim que o item aparece no changelog oficial da HighLevel.
   [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007599-connect-forms-and-calendars-in-ai-studio)

Totais atualizados: **87 gatilhos + 122 ações = 209 entries**.

### 🔍 Candidatos encontrados, NÃO aplicados (precisam de validação humana)
Achados nesta rodada — integrações nativas reais, mas com múltiplos
sub-itens cada, o que pede confirmação humana de campos antes de montar
os mockups com fidelidade real:
- **Browse AI** — 1 gatilho ("New Completed Task", instantâneo, filtra por
  Robot) + 4 ações (Run Task, Bulk Run Tasks, Get Task, Get Bulk Run).
  Premium, requer API key própria da Browse AI. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008028-browse-ai-workflow-actions-and-trigger)
- **OpenRouter** — ações/gatilhos (não detalhado ainda, achado só pelo
  changelog). [Changelog](https://ideas.gohighlevel.com/changelog/openrouter-actions-triggers)
- **Manus** — ações/gatilhos. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007351-manus-actions-triggers-in-workflows)

## 🆕 Rodada 2026-08-24 — Checagem de novidades nativas

Rotina automática comparou o guia (87 gatilhos + 175 ações = 262 painéis,
estado da rodada 2026-08-10) contra o changelog oficial da HighLevel em
busca de itens nativos lançados desde então. `ideas.gohighlevel.com` está
bloqueado por egress direto neste ambiente — a checagem usou busca web
para ler o conteúdo do changelog indiretamente.

### ✅ Aplicado nesta rodada (enhancement a itens já existentes, sem novo total)
1. **AI Agent** (`acoes-highlevel-cat05.html` A6) — desde 20/08/2026 o
   seletor de modelo deixou de ser exclusivo OpenAI: agora lista também
   Anthropic (Claude) e Google (Gemini), com interface redesenhada pra
   escolher provedor + modelo + nível de raciocínio. Adicionados campos
   **Model Provider** e **Reasoning Effort** ao painel de config e ao
   mockup, e nota explicativa no texto.
2. **Eventos de Email** (`guia-highlevel-cat02.html` G3) — desde
   19/08/2026, Opened/Clicked carregam um **Message ID** único disponível
   como custom value dentro do Send Webhook — colapsa aberturas
   duplicadas do mesmo email num único registro. Nota adicionada ao texto
   do gatilho.

Nenhum dos dois muda a contagem de gatilhos/ações — são melhorias em
campos de itens já existentes, não itens novos.

### 🔍 Candidatos encontrados, NÃO aplicados (precisam de validação humana)
- **Badge Issued** (gatilho) — dispara quando um badge é emitido; anunciado
  no changelog oficial (~20-21/08/2026) mas sem artigo dedicado com os
  campos exatos de filtro ainda. A ação companion **Issue Badge** está
  marcada pela própria HighLevel como "em desenvolvimento" — hoje o
  workaround é usar a ação **Issue Certificate** já existente
  (`acoes-highlevel-cat14.html` A1) selecionando um template de Badge em
  vez de Certificado. [Changelog](https://ideas.gohighlevel.com/changelog/badge-automation-is-now-available-in-workflows)
- **Monday.com** — ações/gatilhos nativos pra automação em tempo real com
  boards do Monday (elimina Zapier/Make). Campos não detalhados ainda.
  [Changelog](https://ideas.gohighlevel.com/changelog/mondaycom-actions-and-triggers)
- **Jira** — ações/gatilhos nativos. Campos não detalhados ainda.
  [Changelog](https://ideas.gohighlevel.com/changelog/jira-workflow-actions-and-triggers)
- **Linear** — conexão nativa via OAuth (sem tokens de API pra gerenciar);
  12 gatilhos instantâneos + 13 ações cobrindo issues, projects,
  customers, customer needs, initiatives e documents. Volume grande —
  precisa de rodada dedicada pra levantar os nomes exatos de cada um dos
  25 itens antes de montar mockups. [Changelog](https://ideas.gohighlevel.com/changelog/linear-workflow-actions-triggers)
- **Housecall Pro** — ações/gatilhos adicionais (a integração já existente
  ganhou mais itens). Campos não detalhados ainda. [Changelog](https://ideas.gohighlevel.com/changelog/housecall-pro-more-workflow-actions-triggers)
- **Apify** — ações/gatilhos nativos pra rodar robôs de scraping/automação
  dentro do workflow. Campos não detalhados ainda. [Changelog](https://ideas.gohighlevel.com/changelog/apify-actions-and-triggers-in-workflows)

Igual às rodadas anteriores (Browse AI, OpenRouter, Manus — ainda
pendentes desde 2026-07-29): são integrações nativas reais, mas com
campos/sub-itens que precisam de confirmação humana antes de montar
mockup com fidelidade real. Não foram inventados campos pra nenhum desses.

### 🐛 Bug de manutenção corrigido nesta rodada
`scripts/auto-refine.py` tinha uma lista `HAND_CRAFTED` desatualizada —
não incluía `guia-highlevel-cat13.html` nem `acoes-highlevel-cat15/16/17.html`
(as páginas de Google Integrações, Objetos & Empresas e Bots & Agentes,
todas escritas à mão depois que a lista foi congelada). Rodar
`auto-refine.py` nelas **destruía** o `configData` de vários nós — o
regenerador mecânico não reconhece a estrutura mais rica desses painéis e
colapsava o conteúdo pra 1 campo genérico por nó. A rotina semanal teria
aberto um PR corrompendo essas 4 páginas na próxima segunda-feira. Corrigido
adicionando as 4 aos `HAND_CRAFTED`; `--check` confirma 0 drift agora.

## 🆕 Rodada 2026-08-31 — Checagem de novidades nativas

Rotina automática comparou o guia (87 gatilhos + 175 ações = 262 painéis,
estado da rodada 2026-08-24) contra `help.gohighlevel.com` e o changelog
oficial em busca de itens nativos lançados desde então. `help.gohighlevel.com`
e `ideas.gohighlevel.com` continuam bloqueados por egress direto neste
ambiente (`WebFetch` recusa qualquer domínio — testado também contra
`en.wikipedia.org` pra confirmar que é bloqueio geral de rede, não algo
específico do HighLevel) — toda a checagem usou `WebSearch` pra ler o
conteúdo indiretamente, igual às rodadas anteriores.

### ✅ Adicionado nesta rodada (fonte oficial confirmada)
1. **Ação — OpenRouter (Generate Response)** · `acoes-highlevel-cat05.html`
   A11. Resolve o candidato "OpenRouter" pendente desde 2026-07-29: conecta
   o workflow a mais de 300 modelos de IA (Claude, GPT, Gemini, Perplexity,
   Llama…) via API key própria da OpenRouter, no mesmo padrão da ação
   Mistral AI (A8) — Connect OpenRouter, Model Selection, System Prompt,
   Prompt, e opções avançadas (Temperature, Max Tokens, Output Format).
   Ação Premium. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007330-workflow-action-openrouter-generate-response)

Totais atualizados: **87 gatilhos + 176 ações = 263 painéis** (mockups
interativos: 210 → 211).

### 🐛 Bug de drift pré-existente corrigido nesta rodada
Ao montar o mockup do A11 percebi que `acoes-highlevel-cat05.html` já tinha
**10** ações reais no HTML (A9 Tradução com IA / AI Translate e A10 Decisor
com IA / AI Decision Maker foram implementadas numa rodada passada) mas o
hero-stat, o `side-section-label`, o `hero-desc`, o rodapé da categoria e as
meta tags ainda diziam **"8 ações"** — nunca tinham sido atualizados quando
A9/A10 entraram. Pior: `index.html` (o card da categoria na home) dizia
**"7 ações"**, ainda mais desatualizado. `search-index.json` sempre esteve
certo (ele é gerado varrendo os `acao-block` reais do HTML, não os labels
manuais), então isso nunca afetou o total do site (175/262 já contavam os
10 reais) — só os textos *dentro* da própria página cat05 e o card da home
estavam errados. Corrigido: side-nav (com o link da A11 e sem a tag `<a>`
mal-fechada que já existia — o item 08 abria um `<a>` que só fechava depois
do item 09, aninhando duas tags `<a>`, HTML inválido), hero-stat, section
label, hero-desc, rodapé, as 3 meta tags (description/og/twitter), e o
`cat-stat` da categoria 05 em `index.html` — todos agora refletem **11**
(10 pré-existentes + 1 nova).

### 🔍 Candidatos encontrados, NÃO aplicados (precisam de validação humana)
Repasse dos candidatos acumulados desde 2026-07-29, com o que o WebSearch
conseguiu confirmar a mais nesta rodada — e 3 integrações novas que eu não
tinha visto até agora:

- **Calendly** *(novo achado)* — integração nativa lançada em ~06/2026: 5
  gatilhos (booking, cancelamento pelo convidado, cancelamento pelo host —
  este via polling de 5min por não ter webhook nativo —, no-show,
  submissão de routing form) + 9 ações (criação de reunião avulsa, booking
  do lado do convidado, find/cancel de evento, marcar no-show, CRUD de
  contato, lookup de usuário). Nomes de campo exatos por item não
  confirmados. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008110-calendly-workflow-actions-triggers)
- **HubSpot** *(novo achado)* — 1 gatilho instantâneo (**New Contact
  Created**) + 5 ações (Create Contact: Email/First Name/Last Name/Phone +
  custom properties; Find Contact: por Record ID, email ou filtro; Create
  Association: contato ↔ empresa/deal; mais 2 ações de lookup não
  nomeadas com precisão). [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007955-hubspot-workflow-actions-trigger)
- **Basecamp** *(novo achado)* — doc oficial confirmada
  ("Basecamp Actions & Triggers in HighLevel Workflows"), mas o WebSearch
  não trouxe nenhum campo/nome de gatilho ou ação específico ainda.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000006399-basecamp-actions-triggers-in-workflows)
- **Browse AI** — agora com bem mais detalhe que 2026-07-29: 1 gatilho
  **New Completed Task** (filtro Robot + Select Operator opcional) + 4
  ações — **Run Task** (Robot ID + input params), **Bulk Run Tasks** (Robot
  ID + inputs em lote), **Get Task** (Task ID) confirmadas com campo; **Get
  Bulk Run** ainda sem detalhe. Ainda não decidido em qual categoria entra
  (não é IA generativa como Mistral/OpenRouter — é scraping/RPA; não existe
  categoria "Integrações" genérica nas Ações hoje) — fica pra próxima
  rodada resolver categoria + últimos campos antes de montar o mockup.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008028-browse-ai-workflow-actions-and-trigger)
- **OpenRouter** — ~~pendente~~ **aplicado nesta rodada** (ver acima).
- **Manus** — ainda sem detalhe de campo via WebSearch. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007351-manus-actions-triggers-in-workflows)
- **Monday.com** — mais detalhe que antes: gatilhos ainda marcados "Coming
  Soon" pela própria HighLevel (Any Column Value Changed, Any Item Moved to
  Group, New Board/Item/Subitem/Update — nenhum lançado ainda); ações já
  no ar (Create Board/Group/Column/Item/Subitem, Update Item/Subitem, Get
  Board Items, Find Items by Column Value, Find Items by ID) mas sem
  schema de campo por ação. Esperar os gatilhos saírem de "Coming Soon"
  antes de montar isso. [Changelog](https://ideas.gohighlevel.com/changelog/mondaycom-actions-and-triggers)
- **Jira** — confirmado 2 gatilhos + 11 ações (issue created/updated;
  create/update/link/comment/watch/attach/log work/move to sprint). Campos
  exatos por ação ainda não. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008219-jira-workflow-actions-and-triggers)
- **Linear** — confirmado 12 gatilhos + 13 ações (issues, projects,
  customers, customer needs, initiatives, documents), OAuth nativo, tudo
  Premium. Volume grande, campos exatos por item ainda não — precisa de
  rodada dedicada. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007978-linear-integration-in-highlevel-workflows)
- **Housecall Pro** — confirmado 9 gatilhos (criação = polling 5min;
  scheduled/finished/canceled = polling 10min) + 14 ações (CRUD de
  customer/job/estimate/lead + job-appointment). Create Customer tem campo
  confirmado (First/Last Name obrigatórios, Email/Company/Mobile/Home
  opcionais) — os outros 13 ainda não. [Changelog](https://ideas.gohighlevel.com/changelog/housecall-pro-more-workflow-actions-triggers)
- **Apify** — sem novo detalhe de campo desde 2026-08-24. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000007631-apify-actions-triggers-in-workflows)
- **Badge Issued** (gatilho) / **Issue Badge** (ação) — sem mudança desde
  2026-08-24: `Issue Badge` continua "em desenvolvimento" pela própria
  HighLevel, o workaround documentado continua sendo `Issue Certificate`
  com template de Badge. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000005887-automate-badge-issuance-in-workflows-using-issue-certificate-action-)

Nenhum campo foi inventado pra nenhum desses — onde o WebSearch não trouxe
o nome exato do campo, o item ficou de fora do mockup.

### Nota informativa (não é gatilho/ação novo)
- **"Smoother Integration Setup with Field Previews"** — mudança de UX no
  HL Workflow Builder: painéis de ações/gatilhos que dependem de conta
  conectada (HubSpot, Jira, Linear, etc.) agora mostram uma pré-visualização
  "locked" dos campos antes de conectar, e o botão Connect abre a conexão
  numa aba nova sem perder o progresso no workflow. Não é um nó novo, é
  comportamento de UI — não muda nenhum mockup existente.
  [Changelog](https://ideas.gohighlevel.com/changelog/triggers-actions-smoother-integration-setup-with-field-previews)

## 🆕 Rodada 2026-09-14 — Checagem de novidades nativas

Rotina automática comparou o guia (87 gatilhos + 176 ações = 263 painéis,
estado da rodada 2026-08-31) contra o changelog oficial da HighLevel em
busca de itens nativos lançados desde então. Igual à rodada anterior,
`help.gohighlevel.com` e `ideas.gohighlevel.com` estão bloqueados por
egress direto neste ambiente — a checagem usou WebSearch pra ler o
conteúdo indiretamente. Dessa vez o WebSearch não conseguiu isolar
resultados por data (a mesma lista de itens aparece independente de o
termo de busca pedir "agosto 2026" ou "setembro 2026"), então não dá pra
afirmar com certeza que algo foi lançado depois de 31/08 especificamente.

### ✅ Aplicado nesta rodada
Nenhum item novo aplicado a partir desta auditoria — nenhuma novidade
nativa foi confirmada com confiança suficiente (nome exato + campos
exatos) pra virar mockup fiel. (Separadamente, a pedido do usuário, a
ação Mistral AI foi removida do cat05 nesta mesma janela — ver
CHANGELOG.md — o que muda o total pra **87 gatilhos + 175 ações = 262
painéis**, não uma novidade de auditoria.)

### 🔍 Candidatos encontrados, NÃO aplicados (precisam de validação humana)
- **Typeform** *(novo achado)* — integração nativa confirmada (doc
  oficial: [Typeform Actions & Triggers in HighLevel Workflows](https://help.gohighlevel.com/support/solutions/articles/155000006676-typeform-actions-triggers-in-workflows),
  lançada ~julho/2026). Hoje o guia só cita "Typeform" como exemplo de
  webhook externo genérico (`guia-highlevel-cat01.html` G1,
  `acoes-highlevel-cat01.html` A1) — não tem gatilho/ação dedicados.
  Campos exatos ainda não confirmados.
- **Calendly** — já logado na rodada 2026-08-31 acima (5 gatilhos + 9
  ações) — segue pendente, sem novo detalhe desta vez.
- **Slack** *(novo achado)* — merece revisão humana, não uma correção
  automática: o changelog oficial da HighLevel descreve Slack como
  "Premium Trigger & Action" nativo (mesma leva que lançou o Google
  Sheets nativo, já documentado em `acoes-highlevel-cat03.html` A2 com a
  tag "Integração nativa"). No guia hoje, `acoes-highlevel-cat02.html`
  A3 já tem um painel com cara de integração nativa (dropdown "Slack
  Channel", aviso de pré-requisito "Slack precisa estar conectado em
  Settings → Integrations") mas o nome em inglês ainda é "Outbound
  Webhook (Slack)" — resquício de quando o `auto-refine.py` tratava
  Slack como não-nativo e convertia pra webhook genérico (ver
  `acoes-highlevel-cat01.html` A11-3 e `acoes-highlevel-cat10.html`
  A3-2, que ainda mostram URL de Incoming Webhook do Slack ao invés do
  dropdown nativo). Pode ser um rename (`Outbound Webhook (Slack)` →
  `Slack`) mais unificação dos poucos nós de mockup que ainda usam o
  webhook antigo — mas rename de ação afeta como o usuário busca ela no
  builder, então fica pra confirmação humana antes de mexer.
- **HubSpot / Basecamp / Browse AI / Manus / Monday.com / Jira / Linear
  / Housecall Pro / Apify / Badge Issued** — mesmos candidatos pendentes
  desde 24/08 e 31/08 (ver rodada acima), sem novo detalhe de campo
  encontrado nesta busca.

Nenhum campo foi inventado pra nenhum desses. Igual às rodadas
anteriores: são integrações nativas reais, mas exigem confirmação humana
do nome e dos campos exatos antes de virar mockup com fidelidade real.

## 🆕 Rodada 2026-11-12 — Checagem de novidades nativas

Comparação do guia (87 gatilhos + 175 ações = 262, estado da `main` em
14/09) contra o changelog oficial (`ideas.gohighlevel.com/changelog`), a
central de ajuda (`help.gohighlevel.com`) e o post oficial do LevelUp Day
2026. Esses hosts continuam bloqueados pra acesso direto neste ambiente —
a verificação foi feita via WebSearch, que devolve resumos dessas páginas.
Só entrou o que tem fonte oficial com nome exato; os campos dos painéis
usam apenas o que as fontes descrevem.

### ✅ Aplicados — 11 gatilhos

| Gatilho | Página | Fonte oficial |
|---|---|---|
| Association Created (Labs) | `guia-highlevel-cat01.html` G13 | changelog "Association Created Trigger: Start Workflows When CRM Records Are Linked" |
| Company Created | `guia-highlevel-cat01.html` G14 | help "Company Based Workflows - Company Triggers & Actions" (155000006688) |
| Company Changed | `guia-highlevel-cat01.html` G15 | help "Workflow Trigger - Company Changed" (155000006494) |
| Event Registration (Labs) | `guia-highlevel-cat03.html` G3 | help "Events and Workflows Integration" (155000008431) |
| Client Portal File Uploaded | `guia-highlevel-cat06.html` G13 | changelog "Workflow Trigger for file uploads via Client Portal" |
| Estimates | `guia-highlevel-cat07.html` G11 (em 19/11 passou a ser o G3 "Orçamento (Estimate)" vindo da `main`) | help "Trigger - Estimates" (155000003704) |
| Viewed Product | `guia-highlevel-cat08.html` G4 | post LevelUp Day 2026 (categoria Ecommerce Stores) |
| Add to Cart | `guia-highlevel-cat08.html` G5 | post LevelUp Day 2026 (categoria Ecommerce Stores) |
| Product Review Submitted | `guia-highlevel-cat08.html` G6 | help 155000007386 |
| Social Planner Posts | `guia-highlevel-cat10.html` G4 | changelog "Create Workflows with Social Planner Posts" |
| Requested to Join Group | `guia-highlevel-cat11.html` G10 | help "Automate Group Join Requests with Workflows" (155000008439) |

### ✅ Aplicados — 9 ações

| Ação | Página | Fonte oficial |
|---|---|---|
| WhatsApp Typing Indicator | `acoes-highlevel-cat02.html` A38 | changelog "WhatsApp typing indicator action for workflows" (10/11) |
| Add Internal Comment | `acoes-highlevel-cat02.html` A39 | changelog "Conversations: Add Internal Comments Using Workflows" |
| Router | `acoes-highlevel-cat04.html` A23 | changelog "Router: New Workflow Action" |
| Loop | `acoes-highlevel-cat04.html` A24 | changelog "Loop: New Workflow Action" |
| AI Image Generation | `acoes-highlevel-cat05.html` A11 | help 155000008497 + changelog (incl. reference images) |
| AI Video Generation | `acoes-highlevel-cat05.html` A12 | changelog "AI Video Generation: New Workflow Action" |
| Find Object Record | `acoes-highlevel-cat16.html` A10 | help 155000006483 |
| Find Company | `acoes-highlevel-cat16.html` A11 | help 155000006483 |
| Invoke Managed Agent | `acoes-highlevel-cat17.html` A13 | help 155000008858 |

### ⚠ Pontos pra conferir na UI real (aplicados com o que a fonte dá)

- **Viewed Product / Add to Cart** — o post oficial cita filtros "produto,
  valor do carrinho ou duração" sem dizer qual pertence a qual gatilho; um
  blog de terceiros lista outros (store, order source, checkout status).
  Documentei só os do post oficial.
- **Client Portal File Uploaded** — nenhuma fonte lista filtros; painel
  mostra o gatilho sem filtro obrigatório.
- **Router** — as fontes não dizem se existe branch de fallback/"None";
  não documentei nenhuma.
- **Loop** — as fontes não confirmam limite de iterações; não documentei.
- **Invoke Managed Agent** — rótulos exatos dos campos (Agent /
  Instructions) inferidos da descrição do release, não de screenshot.
- **Company Created / Company Changed / Association Created** foram pra
  cat01 (Contatos) por falta de categoria própria de gatilhos de
  Empresas/Objetos — vale decidir se merecem uma categoria nova.

### 🔍 Candidatos NÃO aplicados

- **Register for Ticketed Event / Register for RSVP Event** (ações do
  módulo Events) — nomes só aparecem num resumo de terceiros
  (netpartners.marketing, semana 12–16/10); o artigo oficial confirma só o
  gatilho. Sem campos.
- **AI Analyze Video** e **AI Analyze Image** — existem no changelog
  oficial, mas sem lista de campos. Analyze Image pode ser rename da nossa
  "AI Parse Image" (cat05 A2).
- **Google Sheets — 4 gatilhos premium** (planilha criada, aba criada,
  linha adicionada, linha atualizada) e **Slack — 5 gatilhos premium**:
  anunciados no LevelUp Day 2026, nomes exatos não obtidos.
- **Payment Failed** e **Form Partially Completed** (gatilhos) — só em
  resumo de terceiros (rsla.io).
- Integrações de terceiros vistas no changelog (Todoist, Linear, Browse
  AI, Jotform, Vapi, Mistral AI) — **fora do escopo** ("só nativos");
  Mistral foi removida a pedido em 14/09 e não foi recolocada.

### 🧹 Drift de contagem corrigido

Hero-stat, meta tags, hero-desc e rodapé de 18 páginas agora batem com o
número real de blocos no HTML (ex.: Ações cat02 dizia 29 e tinha 37;
cat08 dizia 5 e tinha 9; cat16/cat17 mostravam "1"). Os cards da home
também. O total do site (`search-index.json`) nunca esteve errado.

Totais: **98 gatilhos + 184 ações = 282 painéis** · 210 mockups
interativos (os 20 itens novos têm painel de configuração, sem mockup
animado).

## 🆕 Rodada 2026-11-13 — Checagem de novidades nativas

Comparação do guia (98 gatilhos + 184 ações = 282, estado da rodada
2026-11-12) contra o changelog oficial e a central de ajuda da HighLevel.
`ideas.gohighlevel.com` e `help.gohighlevel.com` continuam bloqueados pra
acesso direto neste ambiente — a verificação foi feita via WebSearch, que
devolve resumos dessas páginas. Nenhum gatilho/ação novo foi publicado
pela HighLevel entre 12/11 e 13/11; o que entrou nesta rodada são
pendências de rodadas anteriores que agora têm nome e campos em fonte
oficial.

### ✅ Aplicados — 4 gatilhos

| Gatilho | Página | Fonte oficial |
|---|---|---|
| Event Checked In (Labs) | `guia-highlevel-cat03.html` G4 | help "Events and Workflows Integration" (155000008431) |
| Google Sheets · New Spreadsheet (Premium) | `guia-highlevel-cat13.html` G4 | changelog "Google Sheets: Trigger Workflows from New Spreadsheets, Rows, and Worksheets" |
| Google Sheets · New Spreadsheet Row (Premium) | `guia-highlevel-cat13.html` G5 | idem |
| Google Sheets · New Worksheet (Premium) | `guia-highlevel-cat13.html` G6 | idem |

### ✅ Aplicado — 1 correção de ação (sem mudar o total)

- **AI Parse Image → AI Analyze Image** (`acoes-highlevel-cat05.html` A2).
  O artigo oficial "How to Use AI Analyze Image Action in HighLevel
  Workflows" (155000008506) e o changelog "AI Analyze Image: New Workflow
  Action" confirmam o nome e os campos reais: **Image URL** (link público
  e direto pro arquivo), **Prompt** (aceita custom values), **Detail**
  (Auto / High / Low) e **Model**. É ação Premium, processa uma imagem
  por ação, e a resposta sai pelo seletor de custom values — não existe
  campo "Save Output to", que foi removido do painel. Resolve o rename
  pendente de cat05 A2.

### ⚠ Pontos pra conferir na UI real

- **Event Checked In** — a fonte só confirma o filtro por evento
  (nome/tipo); documentei só esse.
- **Google Sheets** — a forma exata do painel (um gatilho "Google Sheets"
  com seletor de evento, ou três gatilhos separados na lista) não está
  clara nas fontes; o guia trata como três itens com campo **Event**. Um
  quarto gatilho ("linha atualizada"), citado no LevelUp Day, não aparece
  no changelog — não foi documentado.
- **AI Analyze Image** — o changelog cita nomes de modelos que não
  consegui confirmar em segunda fonte; o painel mostra o dropdown
  **Model** sem valor.

### 🔍 Candidatos NÃO aplicados

- **Slack — 5 gatilhos premium**: os nomes agora estão confirmados no
  artigo oficial "Slack Workflow Triggers: Setup, Filters & Examples"
  (155000009492) — New Reaction Added, New Direct Message, User Invited
  to Channel, New Mention, New Message Posted to Channel. Não entraram
  porque (a) não existe categoria de gatilhos onde eles caibam — precisa
  de decisão: categoria 14 nova ou outro lugar; (b) os filtros de New
  Reaction Added e New Message Posted to Channel não foram obtidos (os
  outros: canal obrigatório; DM com filtros opcionais de texto e
  remetente).
- **Register for Ticketed Event / Register for RSVP Event** — continuam
  só em resumo de terceiros.
- **AI Analyze Video**, **Payment Failed**, **Form Partially Completed**
  — sem fonte oficial com campos.

Totais: **102 gatilhos + 184 ações = 286 painéis** · 210 mockups
interativos (os 4 gatilhos novos têm painel de configuração, sem mockup
animado).

### ⚠ Processo — nada chegou à `main` desde 14/09

Esta rodada foi construída em cima da branch da rodada de 12/11
(`claude/friendly-meitner-wond0r`), que por sua vez parte da `main`. As
duas continuam **sem merge** — o site publicado segue no estado de 14/09
(87 gatilhos + 175 ações). Pra publicar, basta mergear
`claude/friendly-meitner-gwh4wb` na `main` (contém 12/11 + 13/11).

## 🆕 Rodada 2026-11-14 — Checagem de novidades nativas

Comparação do guia (102 gatilhos + 184 ações = 286, estado da rodada
2026-11-13) contra o changelog oficial e a central de ajuda da HighLevel.
`ideas.gohighlevel.com` e `help.gohighlevel.com` continuam bloqueados pra
acesso direto neste ambiente — a verificação foi feita via WebSearch, que
devolve resumos dessas páginas. Nenhum gatilho/ação novo foi publicado
pela HighLevel entre 13/11 e 14/11.

### ✅ Aplicado — 1 ação

- **AI Analyze Video** (`acoes-highlevel-cat05.html` A13). Fonte:
  changelog oficial "AI Analyze Video: New Workflow Action"
  (`ideas.gohighlevel.com/changelog/ai-analyze-video-new-workflow-action`).
  Fica em AI Actions; campos **Video URL** (link público pra MP4, MOV,
  WebM, MPEG, FLV, WMV ou 3GP, fixo ou dinâmico) e **Prompt** (aceita
  custom values). Ação Premium, cobrada por execução conforme tokens;
  uma URL de vídeo por ação; dá pra testar no builder antes de publicar.

### 🐛 Fix de navegação

- Side-nav do `acoes-highlevel-cat05.html`: o rótulo dizia "10 ações" e
  os itens 09 (Decisor com IA) e 10 (OpenRouter) apontavam pra `#a8` e
  `#a9`. Corrigido pra 13 ações, `#a9` e `#a10`.

### ⚠ Pontos pra conferir na UI real

- **AI Analyze Video** — o changelog não lista todos os rótulos do
  painel; documentei só Video URL e Prompt. Um resumo cita o Google
  Gemini como modelo, outro não confirma — o guia não cita modelo.

### 🔍 Candidatos NÃO aplicados

- **Slack — 5 gatilhos premium** — segue igual a 13/11: nomes
  confirmados, mas falta decidir a categoria e faltam os filtros de New
  Reaction Added e New Message Posted to Channel (o artigo oficial só
  mostra esses dois em captura de tela).
- **Register for Ticketed Event / Register for RSVP Event** — só em
  resumo de terceiros; o artigo oficial "Events and Workflows
  Integration" não cita essas ações.
- **Payment Failed**, **Form Partially Completed** — só em guia de
  terceiros.

Totais: **102 gatilhos + 185 ações = 287 painéis** · 210 mockups
interativos (a ação nova tem painel de configuração, sem mockup animado).

### ⚠ Processo

O PR #23 (`claude/friendly-meitner-gwh4wb`, rodadas de 12/11 e 13/11)
segue aberto. Esta rodada foi feita em cima dele, na branch
`claude/friendly-meitner-kedekw`, que contém as três rodadas. O site
publicado continua no estado de 14/09 (87 gatilhos + 175 ações).

## 🆕 Rodada 2026-11-15 — Checagem de novidades nativas

Comparação do guia (102 gatilhos + 185 ações = 287, estado da rodada
2026-11-14) contra o changelog oficial e a central de ajuda da HighLevel.
`ideas.gohighlevel.com` e `help.gohighlevel.com` continuam bloqueados pra
acesso direto neste ambiente — a verificação foi feita via WebSearch, que
devolve resumos dessas páginas.

### ✅ Aplicado — 1 ação nova

- **A/B Test** (`acoes-highlevel-cat04.html` A25). Fontes: help "How to
  Configure A/B Tests in HighLevel Workflows" (155000009305,
  `workflow-action-a-b-test`) e changelog "A/B Test Action: Compare
  Workflow Paths and Route Contacts to the Winner". Divide igualmente
  entre 2 a 10 caminhos; meta de conversão (cliques em emails
  selecionados do workflow, tag ou condição de custom field, pagamento
  concluído); fim do teste por contatos que entraram, metas atingidas ou
  data e hora; depois do vencedor, manda novos contatos pra ele ou segue
  dividindo igual; selo Winner no canvas; empate → primeiro caminho;
  Declare winner e Reset test. É ação separada do Split. Anunciada no
  LevelUp Day (27/10); a data da entrada no changelog não foi obtida.

### ✅ Aplicado — 1 ação atualizada (sem mudar o total)

- **Split** (`acoes-highlevel-cat04.html` A17). Fonte: changelog de
  12/11/2026 "Split Action: Now distribute contacts with Even split and
  Weighted split". Even split (rodízio igual), Weighted split (rodízio
  por percentuais inteiros que somam 100%) e Random split (o
  comportamento antigo, mantido). Distribuição trava depois que contatos
  entram num Even/Weighted split; Reset test destrava, zera as
  estatísticas e reinicia o rodízio. Título PT trocado de "Split (Teste
  A/B)" pra "Split (Divisão)".

### 🐛 Fix de navegação

- Side-nav do `acoes-highlevel-cat04.html`: rótulo dizia "17 ações";
  corrigido pra 25.

### ⚠ Pontos pra conferir na UI real

- **A/B Test** — as fontes descrevem as opções, mas não obtive os
  rótulos exatos dos campos em inglês. O painel usa rótulos descritivos
  em português e avisa isso. O post do LevelUp Day cita também
  "appointments" como critério de vencedor; o changelog não — ficou de
  fora.
- **Split** — o rótulo do dropdown que escolhe o tipo de distribuição não
  foi obtido (o painel mostra "Tipo de distribuição"). O limite "até 5
  branches" já estava no guia e vem de fonte de terceiros.
- O `configData` do nó de mockup `a17-2` (gerado pelo `auto-refine.py`)
  ainda mostra "Split Type: Random Percentage" e "Winner Metric", que
  não batem com a ação Split real. Não mexi — é regenerado
  mecanicamente; precisa de ajuste no mockup.

### 🔍 Candidatos NÃO aplicados

- **Slack — 5 gatilhos premium**, **Register for Ticketed Event /
  Register for RSVP Event**, **Payment Failed**, **Form Partially
  Completed** — sem mudança desde 14/11.
- Vistos nesta busca e que não são gatilho/ação: Workflow Maps (limpeza
  de workflows e pastas vazias, 10/11) e análises do Workflow AI (09/11).

Totais: **102 gatilhos + 186 ações = 288 painéis** · 210 mockups
interativos (a ação nova tem painel de configuração, sem mockup animado).

### ⚠ Processo

O PR #23 (`claude/friendly-meitner-gwh4wb`, rodadas de 12/11 e 13/11)
segue aberto. Esta rodada foi feita em cima da de 14/11, na branch
`claude/friendly-meitner-z80u3c`, que contém as quatro rodadas (12 a
15/11). O site publicado continua no estado de 14/09 (87 gatilhos + 175
ações).

## 🆕 Rodada 2026-11-19 — Checagem de novidades nativas + consolidação

Comparação do guia contra o changelog oficial e a central de ajuda da
HighLevel. `ideas.gohighlevel.com` e `help.gohighlevel.com` continuam
bloqueados pra acesso direto neste ambiente — a verificação foi feita via
WebSearch, que devolve resumos dessas páginas.

### ✅ Novidades nativas — nenhuma

Nada novo entre 15/11 e 19/11. As entradas do changelog oficial nesses
dias são de Managed Agents (análise de vídeo em 16/11, geração de imagem
em 17/11) e de Ad Manager — não são gatilho nem ação de workflow. Os
itens de workflow mais recentes (WhatsApp Typing Indicator de 10/11,
Split Even/Weighted de 12–13/11, A/B Test) já estão no guia.

### 🔀 Consolidação com a `main`

A `main` recebeu em 17/11 o PR #22 (gatilho Orçamento/Estimate em
`guia-highlevel-cat07.html` G3, com mockup animado). As rodadas de 12 a
15/11 tinham adicionado o mesmo gatilho como G11, sem mockup. Esta
rodada juntou as duas linhas na branch `claude/friendly-meitner-pg42nh`:

- Mantida a versão da `main` (G3, 5 status: Sent, Viewed, Accepted,
  Declined, Invoiced, com mockup). A versão G11 das rodadas anteriores
  foi descartada — o gatilho aparece uma vez só.
- Todo o resto das rodadas de 12 a 15/11 foi preservado.
- A rodada de 18/11 (`claude/friendly-meitner-9krycn`) partiu da `main`
  e refez um subconjunto do que já existia aqui (Router, Loop, Typing
  Indicator, Internal Comment, AI Image/Video, Analyze Video, Find
  Object Record/Company, Social Planner Posts). Nada dela faltava;
  não foi incorporada.

Totais: **102 gatilhos + 186 ações = 288 painéis** · **211** mockups
interativos (210 → 211 pelo mockup do Estimate).

### 🔍 Candidatos NÃO aplicados

Sem mudança desde 15/11: 5 gatilhos do Slack, Register for Ticketed
Event / Register for RSVP Event, Payment Failed, Form Partially
Completed (os dois últimos só aparecem em fonte de terceiros).

### ⚠ Processo

Esta branch substitui o PR #23 e as branches das rodadas de 14, 15 e
18/11. O site publicado continua no estado de 17/11 da `main` (home
ainda mostrando 87 gatilhos + 175 ações, de 14/09) até o merge.

## 🆕 Rodada 2026-11-20 — Checagem de novidades nativas

Comparação do guia (102 gatilhos + 186 ações = 288 painéis) contra o
changelog oficial e a central de ajuda da HighLevel. `ideas.gohighlevel.com`
e `help.gohighlevel.com` continuam bloqueados pra acesso direto neste
ambiente — a verificação foi feita via WebSearch, que devolve resumos
dessas páginas.

### ✅ Novidades nativas — nenhum gatilho ou ação nova

Contagens inalteradas: **102 gatilhos + 186 ações = 288 painéis** ·
**211** mockups interativos.

### ✅ Aplicado nesta rodada (enhancement a itens já existentes)

**Workflows sem contato pra Oportunidades e Tarefas** — changelog oficial
de 18/11/2026: [Workflows: Now enroll opportunities and tasks without a
contact](https://ideas.gohighlevel.com/changelog/workflows-now-enroll-opportunities-and-tasks-without-a-contact). A rodada de 19/11 registrou "nada novo entre 15/11 e
19/11" e não pegou esta entrada.

O que a fonte oficial diz, e o que foi escrito no guia:

- Antes, uma oportunidade ou tarefa precisava de um contato associado pra
  entrar num workflow. Essa exigência foi removida.
- **Oportunidades**: o workflow inicia quando a oportunidade é criada,
  alterada, muda de estágio, muda de status ou fica ociosa, mesmo sem
  contato → nota em `guia-highlevel-cat04.html` G1, G2, G3, G4 e G5.
- **Tarefas**: Task added, Task completed e Task reminder funcionam pra
  tarefas sem contato → nota em `guia-highlevel-cat01.html` G10, G11 e G12.
- **Custom date reminder** com campo de data da Oportunidade inicia o
  workflow → nota em `guia-highlevel-cat01.html` G7.
- Ações que dependem de dados ou destinatário do contato ficam sem essas
  informações; em Internal Notification, o destinatário Assigned User é
  pulado se faltar contato; Enrollment History e Execution Logs filtram
  por objeto (Contacts, Opportunities, Tasks).

Só texto — nenhum campo novo foi adicionado aos painéis/mockups, porque a
fonte não descreve mudança nos campos de configuração.

### 🔍 Candidatos NÃO aplicados

- **User Signup (Client Portal / Memberships)** (gatilho) — existe no
  changelog oficial ([link](https://ideas.gohighlevel.com/changelog/introducing-user-signup-workflow-trigger-for-client-portal)),
  mas sem data visível e sem lista de filtros. O guia já tem **New
  Signup** (`guia-highlevel-cat06.html` G5), que o artigo oficial "A List
  of Workflow Triggers" descreve como inscrição em curso/oferta. Não deu
  pra confirmar se são dois gatilhos distintos no seletor ou o mesmo
  renomeado → precisa de olho humano no Workflow Builder.
- **Inbound Webhook com ações sugeridas** (contato, oportunidade, tarefa),
  datado de 18/11 — só aparece em fonte de terceiros; sem confirmação
  oficial.
- Sem mudança nos anteriores: 5 gatilhos do Slack, Register for Ticketed
  Event / Register for RSVP Event, Payment Failed, Form Partially
  Completed.

### ⚠ Processo

Esta rodada foi feita em cima da branch consolidada de 19/11
(`claude/friendly-meitner-pg42nh`) e está em
`claude/friendly-meitner-sdgzhw`. Nada disso está na `main` ainda: o site
publicado continua mostrando 87 gatilhos + 175 ações até o merge.

## 🆕 Rodada 2026-11-21 — Checagem de novidades nativas

Comparação do guia (102 gatilhos + 186 ações = 288 painéis) contra o
changelog oficial da HighLevel. `ideas.gohighlevel.com` e
`help.gohighlevel.com` continuam bloqueados pra acesso direto neste
ambiente — a verificação foi feita via WebSearch, que devolve resumos
dessas páginas.

### ✅ Adicionado nesta rodada (fonte oficial confirmada)

**User Signup (Client Portal / Memberships)** (gatilho) →
`guia-highlevel-cat06.html` G14. Fonte: [Introducing User Signup Workflow
Trigger for Client Portal](https://ideas.gohighlevel.com/changelog/introducing-user-signup-workflow-trigger-for-client-portal).

- A rodada de 20/11 deixou este item como candidato por não saber se era
  o mesmo gatilho que New Signup (G5). O texto oficial resolve: diz que
  antes não havia gatilho dedicado pra cadastro bem-sucedido no Portal do
  Cliente, e o nome no seletor é "User Signup (Client Portal /
  Memberships)". New Signup é de inscrição em curso/oferta — são dois
  gatilhos.
- ⚠ Data: um resumo aponta 20/11/2026, outro mostra a página como mais
  antiga. O nome e a função estão confirmados; a data não.
- Sem filtros no painel: a fonte só descreve "adicionar o gatilho e
  publicar". Sem mockup animado. Vale um olho no Workflow Builder pra
  confirmar se há filtros.

Totais: **103 gatilhos + 186 ações = 289 painéis** · **211** mockups.

### ✅ Aplicado nesta rodada (enhancement a item já existente)

**Internal Notification sem contato** — changelog oficial de 20/11/2026:
[Workflows: Now Send Internal Notifications Without Linking a
Contact](https://ideas.gohighlevel.com/changelog/workflows-now-send-internal-notifications-without-linking-a-contact)
→ nota em `acoes-highlevel-cat02.html` A10. In-App, Email ou SMS pra
usuários selecionados; Assigned User em Email/SMS é pulado se faltar
contato ou usuário atribuído. Só texto, nenhum campo novo.

### 🔍 Candidatos NÃO aplicados

Sem mudança: Inbound Webhook com ações sugeridas (só fonte de
terceiros), 5 gatilhos do Slack, Register for Ticketed Event / Register
for RSVP Event, Payment Failed, Form Partially Completed.

### ⚠ Processo

Feita em cima da branch de 20/11 e gravada em
`claude/friendly-meitner-pvi7hr`. Nada disso está na `main` ainda: o
site publicado continua mostrando 87 gatilhos + 175 ações até o merge.

## 🆕 Rodada 2026-11-25 — Checagem de novidades nativas

Comparação do guia (103 gatilhos + 186 ações = 289 painéis) contra o
changelog oficial da HighLevel. `ideas.gohighlevel.com` e
`help.gohighlevel.com` continuam bloqueados pra acesso direto neste
ambiente — a verificação foi feita via WebSearch, que devolve resumos
dessas páginas. Nada foi conferido dentro do Workflow Builder.

### ✅ Adicionado nesta rodada (fonte oficial confirmada)

- **Badge Issued** (gatilho) → `guia-highlevel-cat12.html` G2.
- **Issue Badge** (ação) → `acoes-highlevel-cat14.html` A2.

Fontes: [Badge automation is now available in Workflows](https://ideas.gohighlevel.com/changelog/badge-automation-is-now-available-in-workflows)
e [Automate Badge Issuance with Workflows](https://help.gohighlevel.com/support/solutions/articles/155000008492-automate-badge-issuance-with-workflows).
Resolve o candidato "Badge Issued / Issue Badge" pendente desde 24/08.
O gatilho dispara pra qualquer forma de emissão (manual, pela ação ou
outro meio); os badges precisam existir na conta.

- ⚠ O rótulo literal do campo/filtro não veio na fonte: o artigo diz
  "Select the Badge to Issue" na ação e não lista os filtros do gatilho.
  Os painéis mostram um único campo "Badge". Conferir no builder.
- Sem mockup animado nos dois.

Totais: **104 gatilhos + 187 ações = 291 painéis** · **211** mockups.

### ✅ Aplicado nesta rodada (enhancements a itens já existentes)

- **Custom Date Reminder** (`guia-highlevel-cat01.html` G7) — [changelog
  de 24/11/2026](https://ideas.gohighlevel.com/changelog/custom-date-reminders-access-opportunity-details-natively-no-find-opportunity-ne):
  em lembretes de campo de data da Oportunidade, os campos da
  oportunidade aparecem no seletor de custom values (menu Opportunity)
  sem Find Opportunity. Só texto.
- **Create Contact / Update Contact Field**
  (`acoes-highlevel-cat01.html` A1 e A3) — [Workflows: Populate Date-Time
  Contact Fields with Dynamic Values](https://ideas.gohighlevel.com/changelog/workflows-populate-date-time-contact-fields-with-dynamic-values):
  campos Date-Time aceitam valor dinâmico. Só texto, sem data na nota:
  um resumo aponta 24/11, o índice do changelog indica cerca de 61 dias
  atrás.

### 🔍 Candidatos NÃO aplicados

Sem mudança: Inbound Webhook com ações sugeridas, 5 gatilhos do Slack,
Register for Ticketed Event / Register for RSVP Event, Payment Failed,
Form Partially Completed. As entradas do changelog de 22 e 23/11 que a
busca devolveu não são de workflow (Media Library em Managed Agents).

### ⚠ Processo

Feita em cima da linha acumulada de 12–21/11
(`claude/friendly-meitner-pvi7hr`) e gravada em
`claude/friendly-meitner-a2wuvs`. As rodadas de 22, 23 e 24/11
recomeçaram da `main` e ficaram com 272–273 painéis cada; tudo o que
elas tinham já estava na linha acumulada, exceto os dois itens de Badge,
trazidos agora. Nada disso está na `main`: o site publicado continua em
87 gatilhos + 175 ações.

## 🆕 Rodada 2026-11-26 — Checagem de novidades nativas

Comparação do guia (104 gatilhos + 187 ações = 291 painéis) contra o
changelog oficial da HighLevel. `ideas.gohighlevel.com` continua
bloqueado pra acesso direto neste ambiente — a verificação foi feita via
WebSearch, que devolve resumos dessas páginas. Nada foi conferido dentro
do Workflow Builder.

### ✅ Itens novos

Nenhum. A busca não devolveu entrada de workflow datada de 25 ou 26/11;
as mais recentes continuam sendo as duas de 24/11, já aplicadas ontem.
Todos os nomes que voltaram nas buscas (User Signup, Client Portal File
Uploaded, User Login, 4 gatilhos de Communities, Scheduler, Inbound
Email, User Replied, Estimates, Create Appointment Note, Log External
Call, Merge Contact, Email Verification, AI Extract Data, Send Live Chat
Message, Badge Issued / Issue Badge) já estão no guia.

Totais mantidos: **104 gatilhos + 187 ações = 291 painéis** · **211** mockups.

### ✅ Aplicado nesta rodada (enhancement a itens já existentes)

- **Task Added / Task Reminder / Task Completed**
  (`guia-highlevel-cat01.html` G10–G12) e **Add Task**
  (`acoes-highlevel-cat01.html` A11) — [HighLevel Project Management
  Workflow Triggers & Actions](https://help.gohighlevel.com/support/solutions/articles/155000009157)
  (modificado em 30/10/2026). O artigo lista os três gatilhos e a ação
  Add Task pro Project Management: Add Task com Space, Folder (opcional),
  List, Status, Assignee, Priority (Urgent/High/Medium/Low), datas,
  descrição e campos personalizados; Task Reminder por data de
  vencimento, de início ou campo personalizado. Só texto.
  - ⚠ Os nomes são iguais aos dos itens que já existem, então entraram
    como nota e não como itens novos. Conferir no builder se o Add Task
    de Project Management é a mesma ação ou uma ação separada na lista —
    se for separada, vira +1 ação (e possivelmente +3 gatilhos).
  - ⚠ Os filtros exatos de Task Added e Task Completed não vieram na
    fonte; as notas só repetem o que o resumo do artigo diz.

### 🔍 Candidatos NÃO aplicados

Sem mudança em relação a 25/11: Inbound Webhook com ações sugeridas,
5 gatilhos do Slack, Register for Ticketed Event / Register for RSVP
Event, Payment Failed, Form Partially Completed. Integrações de
terceiros (Klaviyo, Cal.com, Todoist, Linear, Jira, Asana etc.) seguem
fora do escopo.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-a2wuvs` (rodada de 25/11) e
gravada em `claude/friendly-meitner-ol2tsv`. Nada disso está na `main`:
o site publicado continua em 87 gatilhos + 175 ações. O PR #23 aberto
aponta pra uma branch que parou em 13/11.

## 🆕 Rodada 2026-11-30 — Checagem de novidades nativas

Comparação do guia (104 gatilhos + 187 ações = 291 painéis) contra o
changelog oficial da HighLevel. `ideas.gohighlevel.com` e
`help.gohighlevel.com` continuam bloqueados pra acesso direto neste
ambiente — a verificação foi feita via WebSearch, que devolve resumos
dessas páginas. Nada foi conferido dentro do Workflow Builder.

### ✅ Itens novos

Nenhum. A busca não devolveu gatilho ou ação nova do Workflow Builder
datada de 26 a 30/11.

Totais mantidos: **104 gatilhos + 187 ações = 291 painéis** · **211** mockups.

### ✅ Aplicado nesta rodada (enhancement a itens já existentes)

- **Send Email** (`acoes-highlevel-cat02.html` A1) —
  [Introducing email action in company and custom object workflows](https://ideas.gohighlevel.com/changelog/introducing-email-action-in-company-and-custom-object-workflows).
  Ativar em Settings → Labs; destinatários por association label (todos
  os associados / o mais antigo / o mais recente); até 10 labels por
  ação; contato em mais de um label recebe um email só.
- **Send SMS** (`acoes-highlevel-cat02.html` A2) —
  [Send SMS Action for Custom Object & Company Workflows](https://ideas.gohighlevel.com/changelog/send-sms-action-for-custom-object-company-workflows).
  Ativar em Labs; destinatários por relationship label (todos / mais
  recente / mais antigo); Primary Company + outro label = todos os
  associados; um SMS por contato por execução; Statistics mostra quem
  recebeu.
  - ⚠ Nenhuma das duas entradas veio com data de publicação confiável
    (um comentário aponta 30/07/2026 pra de email). Entraram como nota
    porque ainda não estavam no guia, não porque sejam desta semana.
  - ⚠ São recursos de Labs: conferir no builder se já aparecem na conta.

### 🔍 Candidatos NÃO aplicados

- **Meeting Starting Soon / Meeting Ended** *(novo achado)* —
  [Introducing Meeting Triggers in Managed Agents](https://ideas.gohighlevel.com/changelog/introducing-meeting-triggers-in-managed-agents)
  (~25/11/2026). São gatilhos de Managed Agents (AI Agents → Agent
  Studio → Managed Agents), de 5 min a 24 h antes da reunião e até 24 h
  depois do fim agendado. Não aparecem no Workflow Builder, então ficam
  fora do guia.
- **Fathom** (ações e gatilhos em Workflows) — integração de terceiros,
  fora do escopo.
- Sem mudança nos anteriores: Inbound Webhook com ações sugeridas,
  5 gatilhos do Slack, Register for Ticketed Event / Register for RSVP
  Event, Payment Failed, Form Partially Completed.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-ol2tsv` (rodada de 26/11) e
gravada em `claude/friendly-meitner-atewzr`. As branches das rodadas de
18, 22, 23, 24 e 29/11 (que recomeçaram da `main`) foram comparadas item
a item pelo nome em inglês: nenhuma tem gatilho ou ação que falte aqui.
Nada disso está na `main`: o site publicado continua em 87 gatilhos +
175 ações. O PR #23 aberto aponta pra uma branch que parou em 13/11.

## 🆕 Rodada 2026-12-01 — Checagem de novidades nativas

Comparação do guia (104 gatilhos + 187 ações = 291 painéis) contra o
changelog oficial e a lista oficial de gatilhos/ações da HighLevel.
`ideas.gohighlevel.com` e `help.gohighlevel.com` continuam bloqueados
pra acesso direto neste ambiente — a verificação foi feita via
WebSearch, que devolve resumos dessas páginas. Nada foi conferido dentro
do Workflow Builder.

### ✅ Aplicados — 3 gatilhos

A busca não devolveu entrada nova de workflow no changelog datada de
30/11 ou 01/12. Os três gatilhos abaixo são antigos: constam na
[lista oficial de gatilhos](https://help.gohighlevel.com/support/solutions/articles/155000002292-a-list-of-workflow-triggers)
e nunca tinham sido comparados com o guia.

- **Service Booking** (`guia-highlevel-cat03.html` G5) —
  [Service Booking Workflow Trigger (Services v2)](https://help.gohighlevel.com/support/solutions/articles/155000006140-workflow-trigger-service-booking-services-v2-).
  Dispara na criação ou atualização de uma reserva, uma vez por reserva.
  Filtros: Appointment Status, Created By / Modified By, Has Tag, In
  Service, In Service Category, In Service Location. Só aparece com
  Services (v2) ativo. Order Submitted não dispara pra pedidos de
  reserva de serviço sem o filtro Order Source = Calendar.
- **Rental Booking** (`guia-highlevel-cat03.html` G6) — lista oficial,
  categoria Appointments: "Fires when a rental reservation is booked".
  - ⚠ Não há artigo dedicado e os filtros não estão documentados. O
    painel entrou só com Workflow Trigger Name. Conferir no builder.
- **Google Lead Form Submitted** (`guia-highlevel-cat02.html` G23) —
  [Google Lead Ads Integration](https://help.gohighlevel.com/support/solutions/articles/155000006989-google-lead-ads-integration)
  e lista oficial (categoria Google Ads). Filtros: Ad Account, Lead Form.
  - ⚠ No builder ele fica na categoria Google Ads; no guia entrou em
    Eventos, junto dos gatilhos de Facebook/TikTok/LinkedIn Lead Form.

Os três entram sem mockup animado. Totais: **107 gatilhos + 187 ações =
294 painéis** · **211** mockups.

### ✅ Aplicado nesta rodada (enhancement a item já existente)

- **Documents & Contracts** (`guia-highlevel-cat07.html` G6) — status
  **Declined** adicionado à descrição e à tabela de filtros (o painel já
  tinha). Fonte: [Decline Documents](https://help.gohighlevel.com/support/solutions/articles/155000006304-capture-feedback-and-automate-follow-ups-with-decline-documents-feature).
  O artigo do gatilho foi modificado em 30/11/2026.

### 🔍 Candidatos NÃO aplicados

- **Abandoned Checkout** *(novo achado)* — a lista oficial usa esse nome
  em Ecommerce Stores; o guia tem "Abandoned Cart" (cat08). Pode ser
  rename; a lista também cita "Shopify Abandoned Cart (Deprecating
  Soon)". Precisa de conferência no builder.
- **Call Details** *(novo achado)* — a lista oficial usa esse nome em
  Events; o guia tem "Call Status" (cat02 G2). Mesmo caso.
- **Send Invoice** — a lista oficial de ações tem "Send Invoice" em
  Payments; o guia segue com "Create Invoice" (cat08 A1), pendência já
  registrada.
- Sem mudança nos anteriores: Meeting Starting Soon / Meeting Ended
  (Managed Agents), Inbound Webhook com ações sugeridas, 5 gatilhos do
  Slack, Register for Ticketed Event / Register for RSVP Event, Payment
  Failed, Form Partially Completed. Integrações de terceiros seguem fora
  do escopo.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-atewzr` (rodada de 30/11) e
gravada em `claude/friendly-meitner-c1ostm`. Nada disso está na `main`:
o site publicado continua em 87 gatilhos + 175 ações. O PR #23 aberto
aponta pra uma branch que parou em 13/11.

## 🆕 Rodada 2026-12-03 — Checagem de novidades nativas

Comparação do guia (107 gatilhos + 187 ações = 294 painéis, estado da
rodada de 01/12) contra o changelog oficial da HighLevel.
`ideas.gohighlevel.com` e `help.gohighlevel.com` continuam bloqueados
pra acesso direto neste ambiente — a verificação foi feita via
WebSearch, que devolve resumos dessas páginas. Nada foi conferido dentro
do Workflow Builder.

### ✅ Aplicados — 12 gatilhos + 5 ações (Loyalty & Referral)

Entrada do [changelog oficial](https://ideas.gohighlevel.com/changelog)
datada de **01/12/2026**: o programa de fidelidade passou a funcionar
com Workflows, com **12 gatilhos e 5 ações** (achados buscando
"loyalty" no seletor). O slug da entrada não apareceu na busca — o link
aponta pra página geral do changelog.

**Gatilhos** (`guia-highlevel-cat07.html` G12–G23):

| # | Nome | Grupo no changelog |
|---|------|--------------------|
| G12 | Loyalty Customer Joined Campaign | Enrolment |
| G13 | Loyalty Points Earned | Earning |
| G14 | Loyalty Points Earned via Purchase ⚠ | Earning |
| G15 | Loyalty Points Earned via Birthday ⚠ | Earning |
| G16 | Loyalty Points Earned via Account Creation ⚠ | Earning |
| G17 | Loyalty Points Earned via Referral ⚠ | Earning |
| G18 | Loyalty Points Balance Reached | Earning |
| G19 | Loyalty Reward Issued | Redemption |
| G20 | Loyalty Referral Signup Completed | Referral |
| G21 | Loyalty Referred Customer's First Purchase | Referral |
| G22 | Loyalty Points Expiring Soon (7, 15 ou 30 dias antes) | Expiry |
| G23 | Loyalty Points Expired | Expiry |

**Ações** (`acoes-highlevel-cat08.html` A10–A14): Add to Loyalty
Campaign, Adjust Loyalty Points, Remove from Loyalty Campaign, Mark
Loyalty Reward Redeemed, Get Loyalty Referral Link.

Ressalvas:

- ⚠ **G14–G17: nome completo inferido.** O changelog lista esses quatro
  de forma abreviada ("Earned via Purchase, Birthday, Account Creation
  and Referral"). O guia usa "Loyalty Points Earned via …" seguindo o
  padrão dos demais; cada página avisa isso. Conferir a grafia no
  builder.
- ⚠ **Filtros e campos não detalhados.** O changelog diz que os
  gatilhos têm filtros (programa, origem, canal, pontos, valor da compra
  e outros) e entregam custom values (pontos ganhos, novo saldo, ID do
  pedido, código do cupom, link de indicação), sem dizer quais pertencem
  a cada gatilho, e não lista os campos das ações. Os 17 painéis
  entraram só com o campo de nome. Nenhum campo foi inventado.
- ⚠ **Categoria.** Não há categoria de Fidelidade no guia; os itens
  entraram em Pagamentos (gatilhos cat07, ações cat08). Se o builder
  mostrar uma categoria própria, vale criar uma página separada.
- ⚠ **Disponibilidade.** Um post anterior da HighLevel (LevelUp Day
  2026) citava Loyalty & Rewards como beta privado; pode não estar em
  todas as contas.
- Pontos adicionados ou removidos manualmente não disparam workflows de
  fidelidade (registrado em cada gatilho).

Os 17 entram sem mockup animado. Totais: **119 gatilhos + 192 ações =
311 painéis** · **211** mockups.

### 🔍 Candidatos NÃO aplicados

- **Field Services** *(novo achado)* — entrada do changelog de
  01/12/2026: gatilhos e ações de workflow pra **requests, jobs e
  visits** do módulo Field Services (disponível pra agências no plano
  de US$ 497). A busca não devolveu o nome de nenhum gatilho ou ação.
  Sem nomes, nada foi criado.
- **Custom Value Updated** e **Media Storage Folder** *(novos achados,
  01/12/2026)* — são gatilhos de **Managed Agents**, não do Workflow
  Builder. Fora do escopo, igual a Meeting Starting Soon / Meeting
  Ended.
- Sem mudança nos anteriores: Abandoned Checkout, Call Details, Send
  Invoice, Inbound Webhook com ações sugeridas, 5 gatilhos do Slack,
  Register for Ticketed Event / Register for RSVP Event, Payment Failed,
  Form Partially Completed. Integrações de terceiros seguem fora do
  escopo.

### 🐛 Problema de estrutura encontrado, NÃO corrigido

Ao renderizar `acoes-highlevel-cat08.html`, as ações A2 em diante ficam
fora do `<main>` (deslocadas ~150px pra esquerda em telas de 1300px,
parte do bloco fica atrás da barra lateral). A causa é anterior a esta
rodada e já está no site publicado: o bloco A1 tem um resto de mockup
órfão depois do painel de configuração, com 4 `</div>` a mais. O mesmo
padrão (bloco com `</div>` sobrando) aparece em
`acoes-highlevel-cat01.html` (A1, A6), `acoes-highlevel-cat02.html`
(A1, A2), `acoes-highlevel-cat04.html` (A1), `guia-highlevel-cat02.html`
(G1) e `guia-highlevel-cat04.html` (G3). `validate-mockups.js` não pega
isso. Corrigir exige decidir o que fazer com cada resto de mockup — não
foi mexido nesta rodada.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-c1ostm` (rodada de 01/12) e
gravada em `claude/friendly-meitner-ebz2pr`. A rodada de 02/12
(`claude/friendly-meitner-0873qx`) partiu da `main` e refez itens que
esta linha já tinha; não trouxe nada que faltasse aqui. Nada disso está
na `main`: o site publicado continua em 87 gatilhos + 175 ações. O PR
#23 aberto aponta pra uma branch que parou em 13/11.

## 🆕 Rodada 2026-12-04 — Checagem de novidades nativas

Comparação do guia (119 gatilhos + 192 ações = 311 painéis, estado da
rodada de 03/12) contra o changelog oficial e as duas listas oficiais
("A List of Workflow Triggers" e "A List of Workflow Actions").
`ideas.gohighlevel.com` e `help.gohighlevel.com` continuam bloqueados
pra acesso direto neste ambiente — a verificação foi feita via
WebSearch, que devolve resumos dessas páginas. Nada foi conferido dentro
do Workflow Builder.

A busca não devolveu nenhuma entrada de workflow no changelog posterior
à de Loyalty & Referral (01/12). Os itens abaixo saíram do cruzamento
das listas oficiais com o índice do guia: já existiam na HighLevel e
nunca tinham entrado.

### ✅ Aplicados — 2 gatilhos + 1 ação

1. **Gatilho — Cupom Resgatado (Coupon Code Redeemed)** ·
   `guia-highlevel-cat07.html` G24, grupo Cupons. Dispara só depois que
   a transação é concluída; sem filtro, dispara pra todo cupom
   resgatado; com mais de um cupom no pedido, avalia cada um
   separadamente. Filtros da doc: Coupon Code, Coupon Name, Coupon Type,
   Coupon Value, Order Value (Before Discount), Product Collection,
   Product Type, Product(s) in Order, Redemption Count (per coupon),
   Source. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000005658-workflow-trigger-coupon-code-redeemed)
2. **Gatilho — Anúncio Click to WhatsApp (Click to WhatsApp Ads)** ·
   `guia-highlevel-cat02.html` G24. Dispara quando o cliente (Android ou
   iOS) manda mensagem a partir de um anúncio Click-to-WhatsApp ou do
   botão de CTA da Página do Facebook. Filtros opcionais: Ad/Post ID,
   URL, Headline, Source Type. [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000005602-workflow-trigger-click-to-whatsapp-ads-facebook-page-cta)
3. **Ação — Analisador de Email com IA (AI Email Parser)** ·
   `acoes-highlevel-cat05.html` A14. Fica em AI Actions e exige o
   gatilho Inbound Email. Campos: Email Content (Body / Full Body ou
   custom value), About This Email, Fields to Extract (templates New
   Lead, Order Details, Inquiry, Appointment; nome, tipo de dado e
   descrição por campo; botão Add Data). Não grava nada sozinha.
   [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008742-workflow-action-ai-email-parser)

Ressalvas:

- ⚠ **Grafia do Click to WhatsApp Ads.** O artigo do gatilho escreve
  "Click to WhatsApp Ads"; a lista geral escreve "Click To WhatsApp
  Ads". O guia usa a primeira. Conferir no builder.
- ⚠ **Operadores e valores dos filtros** dos dois gatilhos não estão na
  fonte; os valores do painel são exemplos. Uma segunda doc cita filtros
  dependentes de Price/Variant no Coupon Code Redeemed, mas a tabela de
  filtros do próprio artigo não os lista — ficaram de fora.
- ⚠ **AI Email Parser:** a doc não lista os tipos de dado nem diz se é
  ação Premium; nenhum dos dois foi afirmado na página. O artigo oficial
  mistura trechos de "AI Extract Data" (parece cópia), então vale
  conferir os rótulos no builder.
- Os 3 entram sem mockup animado.

Totais: **121 gatilhos + 193 ações = 314 painéis** · **211** mockups.

### 🔍 Candidatos NÃO aplicados

- **External Tracking Event** *(novo achado)* — o nome está na lista
  oficial de gatilhos (Events), mas a doc de External Tracking descreve
  dois gatilhos com outros nomes (Page View e Form Submission; filtros
  Domain, Page path, External form name, UTM parameters). Sem saber qual
  nome o builder mostra, nada foi criado.
- **Conversation AI Trigger** *(novo achado)* — nome na lista oficial,
  mas a única doc encontrada descreve a ação "Trigger a Workflow"
  configurada dentro do bot de Conversation AI, não um gatilho com
  filtros no Workflow Builder.
- **Custom Trigger** *(novo achado)* — nome na lista oficial; é o ponto
  de entrada de gatilhos de apps do Marketplace. Fora do escopo.
- **Field Services** — segue sem nomes: changelog e docs confirmam
  gatilhos e ações pra requests, jobs e visits, mas nenhuma página lista
  os nomes; a doc de notificações diz que o suporte a workflows está
  sendo ampliado durante o beta.
- Sem mudança nos anteriores: Abandoned Checkout, Call Details, Send
  Invoice, Inbound Webhook com ações sugeridas, 5 gatilhos do Slack,
  Register for Ticketed Event / Register for RSVP Event, Payment Failed,
  Form Partially Completed. Integrações de terceiros seguem fora do
  escopo.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-ebz2pr` (rodada de 03/12) e
gravada em `claude/friendly-meitner-2r5oy2`. A `main` continua no estado
de 17/11 (87 gatilhos + 175 ações na home, que na verdade já deveria
dizer 88 por causa do gatilho Estimate do PR #22). O PR #23 aberto
aponta pra uma branch que parou em 13/11. O problema de `</div>`
sobrando registrado na rodada de 03/12 continua sem correção.

## 🆕 Rodada 2026-12-05 — Checagem de novidades nativas

Comparação do guia (121 gatilhos + 193 ações = 314 painéis, estado da
rodada de 04/12) contra o changelog oficial. `ideas.gohighlevel.com` e
`help.gohighlevel.com` continuam bloqueados pra acesso direto neste
ambiente — a verificação foi feita via WebSearch, que devolve resumos
dessas páginas. Nada foi conferido dentro do Workflow Builder.

**Nenhum gatilho ou ação nativo novo** desde a rodada de 04/12. As
entradas do changelog de 03–04/12 não criam itens no builder.

### ✅ Aplicado — 2 notas de comportamento (sem mudança de contagem)

Ambas vêm do pacote "Calling improvements" do changelog oficial (cobre
22/10 a 30/11, listado junto das entradas de 04/12):

1. **Transcript Gerado (Transcript Generated)** ·
   `guia-highlevel-cat02.html` G18 — o gatilho passou a disparar também
   pra chamadas feitas por um workflow (antes não disparava).
2. **Transferir Ligação (Transfer Call / Connect Call)** ·
   `acoes-highlevel-cat12.html` A4 — se quem ligou desliga durante uma
   warm transfer, o workflow de IVR não fica mais preso na etapa
   Connect Call.

⚠ O slug exato da entrada no changelog não apareceu na busca; as duas
notas linkam pra raiz do changelog. A data exata de publicação da
entrada também não está confirmada.

Totais sem mudança: **121 gatilhos + 193 ações = 314 painéis** ·
**211** mockups.

### 🔍 Encontrados e NÃO aplicados

- **Affiliate Webhooks (Beta)** *(03/12)* — eventos Payment Failure,
  Onboarding Pending e Cancellation Attempt pra afiliados da agência.
  São webhooks (entram no workflow pelo Inbound Webhook já coberto),
  não gatilhos novos no builder.
- **WhatsApp business usernames** *(04/12)* — o @handle passa a aparecer
  em Conversations, bulk actions e workflows. A fonte não diz em qual
  campo de qual ação ele aparece; nada foi alterado.
- Sem mudança nos anteriores: Field Services (a fonte segue sem os
  nomes), External Tracking Event, Conversation AI Trigger, Custom
  Trigger, Abandoned Checkout, Call Details, Send Invoice, 5 gatilhos
  do Slack, Register for Ticketed Event / RSVP Event, Payment Failed,
  Form Partially Completed. Integrações de terceiros seguem fora do
  escopo.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-2r5oy2` (rodada de 04/12) e
gravada em `claude/friendly-meitner-ubflxa`. A `main` continua no estado
de 17/11; o PR #23 aberto aponta pra uma branch que parou em 13/11.

## 🆕 Rodada 2026-12-06 — Checagem de novidades nativas

Comparação do guia (121 gatilhos + 193 ações = 314 painéis, estado da
rodada de 05/12) contra o changelog oficial. `ideas.gohighlevel.com` e
`help.gohighlevel.com` continuam bloqueados pra acesso direto neste
ambiente — a verificação foi feita via WebSearch, que devolve resumos
dessas páginas. Nada foi conferido dentro do Workflow Builder.

**Nenhum gatilho ou ação nativo novo** desde a rodada de 05/12. A busca
não devolveu nenhuma entrada de changelog datada de dezembro além das já
registradas.

### ✅ Aplicado — campos calculados em workflows (sem mudança de contagem)

Fonte: [Workflows: Use calculated fields across contacts, opportunities,
companies and custom objects](https://ideas.gohighlevel.com/changelog/workflows-use-calculated-fields-across-contacts-opportunities-companies-and-cust).
A entrada não estava registrada em nenhuma rodada anterior.

1. **If/Else (If/Else Condition)** · `acoes-highlevel-cat04.html` A1 —
   condições aceitam campos calculados de contatos, oportunidades,
   empresas e custom objects, com operadores conforme o tipo de valor;
   Time since / Time until não aparecem em condições, filtros de gatilho
   nem custom values; copiar o workflow não cria os campos no destino.
2. **Alterações no Contato (Contact Changed)** ·
   `guia-highlevel-cat01.html` G2 — campos calculados não são
   selecionáveis nos filtros; mudança de valor calculado não inicia
   workflow.
3. **Oportunidade Alterada (Opportunity Changed)** ·
   `guia-highlevel-cat04.html` G2 — mesma restrição.
4. **Atualizar Campos do Contato (Update Contact Field)** ·
   `acoes-highlevel-cat01.html` A3 — campos calculados são somente
   leitura; nenhuma ação grava neles.

Ressalvas:

- ⚠ A data de publicação da entrada não apareceu na busca. As notas
  usam "incluída em 06/12/2026" (data em que entraram no guia), não a
  data do lançamento.
- ⚠ Campos calculados foram lançados em beta privado
  ([changelog](https://ideas.gohighlevel.com/changelog/introducing-calculated-fields-private-beta));
  não há confirmação de disponibilidade geral. As notas avisam pra
  conferir em Labs.
- A mesma restrição vale pra Record Changed e pros filtros de alteração
  de empresa, segundo a fonte. Esses painéis não receberam nota.

Totais sem mudança: **121 gatilhos + 193 ações = 314 painéis** ·
**211** mockups.

### 🔍 Encontrados e NÃO aplicados

- **Workflows API** e **Workflows no LeadConnector MCP Server** — beta
  privado; criam e publicam workflows por API ou assistente de IA. Não
  são gatilhos nem ações do builder.
- Sem mudança nos anteriores: Field Services (a fonte segue sem os
  nomes), External Tracking Event, Conversation AI Trigger, Custom
  Trigger, Abandoned Checkout, Call Details, Send Invoice, 5 gatilhos
  do Slack, Register for Ticketed Event / RSVP Event, Payment Failed,
  Form Partially Completed, Affiliate Webhooks, WhatsApp business
  usernames. Integrações de terceiros seguem fora do escopo.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-ubflxa` (rodada de 05/12) e
gravada em `claude/friendly-meitner-sn66t7`. A `main` continua no estado
de 17/11; o PR #23 aberto aponta pra uma branch que parou em 13/11.

## 🆕 Rodada 2026-12-07 — Checagem de novidades nativas

Comparação do guia (121 gatilhos + 193 ações = 314 painéis, estado da
rodada de 06/12) contra o changelog oficial, as duas listas oficiais e
os artigos de IVR. `ideas.gohighlevel.com` e `help.gohighlevel.com`
continuam bloqueados pra acesso direto neste ambiente — a verificação
foi feita via WebSearch, que devolve resumos dessas páginas. Nada foi
conferido dentro do Workflow Builder.

A busca não devolveu nenhuma entrada de workflow no changelog posterior
às já registradas. Os itens abaixo já existiam na HighLevel e nunca
tinham entrado no guia.

### ✅ Aplicado — 1 ação nova

**Ação — Gravar Correio de Voz (Record Voicemail)** ·
`acoes-highlevel-cat12.html` A6. Ação de IVR: quem ligou grava um recado
durante a chamada. Aparece na lista oficial de ações (categoria IVR, ao
lado de Gather Input on Call, Play Message, Connect to Call e End Call),
no guia oficial de IVR e em artigo próprio. Campos: Add Voice
Instructions (opcional; texto pra voz ou áudio pré-gravado), Play Beep
(opcional), Stop Recording After (obrigatório; segundos de silêncio),
Stop Recording on Keypress (opcional; 0–9, * ou #), Max Recording Length
(obrigatório; segundos).
[Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000003373-workflow-action-record-voicemail) ·
[Guia de IVR](https://help.gohighlevel.com/support/solutions/articles/155000001200-interactive-voice-response-ivr-guide-triggers-actions) ·
[Changelog (Play Beep e Add Voice Instructions)](https://ideas.gohighlevel.com/changelog/play-beep-add-voice-instructions-record-voicemail-ivr)

Ressalvas:

- ⚠ **Max Recording Length:** o guia de IVR cita 1 a 14.400 segundos com
  padrão de 3.600; o artigo da ação usa 360 no exemplo. A página cita os
  dois e manda conferir no builder. As duas docs são antigas.
- ⚠ **Ordem e tipo dos campos no painel** não estão na fonte; o painel
  do guia é ilustrativo. Onde a gravação fica salva não foi afirmado.
- Entra sem mockup animado.

### ✅ Aplicado — 1 atualização (sem mudança de contagem)

**Login de Usuário (User Login)** · `guia-highlevel-cat06.html` G12 —
o gatilho dispara também nos logins da nova experiência do Client
Portal (antes, só no portal de cursos legado) e fica na categoria Client
Portal do seletor, junto de Client Portal File Uploaded. Workflows
existentes passam a receber esses logins sem ajuste.
[Changelog oficial](https://ideas.gohighlevel.com/changelog/client-portal-user-login-workflow-trigger-now-supports-the-new-client-portal-exp)

⚠ A data de publicação da entrada não apareceu na busca; a nota usa
"incluída em 07/12/2026". A mudança de categoria já estava citada no
painel G13 desde a rodada de 13/11.

Totais: **121 gatilhos + 194 ações = 315 painéis** · **211** mockups.

### 🔍 Encontrados e NÃO aplicados

- **Nomes das ações de IVR** — a lista oficial usa Play Message,
  Gather Input on Call, Connect to Call e End Call; o guia usa Say or
  Play Message, Gather Input, Transfer Call e Hangup Call, e tem um
  "IVR Menu" que não aparece na lista oficial. Rename não aplicado (o
  de A4 já estava sinalizado); precisa de conferência no builder.
- Sem mudança nos anteriores: Field Services (a fonte segue sem os
  nomes), External Tracking Event, Conversation AI Trigger, Custom
  Trigger, Abandoned Checkout, Call Details, Send Invoice, 5 gatilhos
  do Slack, Register for Ticketed Event / RSVP Event, Payment Failed,
  Form Partially Completed, Affiliate Webhooks, WhatsApp business
  usernames, Workflows API / MCP. Integrações de terceiros seguem fora
  do escopo.

### ⚠ Processo

Feita em cima de `claude/friendly-meitner-sn66t7` (rodada de 06/12) e
gravada em `claude/friendly-meitner-xjperz`. A `main` continua no estado
de 17/11; o PR #23 aberto aponta pra uma branch que parou em 13/11.

## Como agora prossegue

A auditoria automática está completa. Os próximos passos são humanos:

1. **Você abre HL** e valida os ~15 itens ⚠ dos rounds anteriores + os
   candidatos 🔍 acumulados (Typeform, Calendly, HubSpot, Basecamp,
   Browse AI, Manus, Monday.com, Jira, Linear, Housecall
   Pro, Apify) + o achado de rename do Slack — confirmar nome real do
   campo / da action antes de qualquer um virar mockup.
2. Me diz quais aplicar
3. Eu mexo no HTML + commito

Ou: você marca o estado atual como "good enough" e segue. O conteúdo
está em ~92% de fidelidade verificada contra docs oficiais.

## 🆕 Rodada 2026-12-09 — Checagem de novidades nativas

Comparação do guia (121 gatilhos + 194 ações = 315 painéis, estado da
rodada de 07/12) contra o changelog oficial e o help center via
WebSearch. `ideas.gohighlevel.com` não resolve neste ambiente; nada foi
conferido dentro do Workflow Builder.

### ✅ Aplicado — 1 atualização (sem mudança de contagem)

**Notificação Interna (Internal Notification)** ·
`acoes-highlevel-cat02.html` A10 — campos **CC** (visível) e **BCC**
(oculto) no tipo Email; não existe em In-App/SMS/WhatsApp; cada
destinatário conta no consumo de email; duplicatas removidas.
[Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000003202-workflow-action-internal-notification) ·
[Changelog](https://ideas.gohighlevel.com/changelog/workflows-cc-bcc-support-in-internal-email-notifications)

⚠ A entrada do changelog é antiga; o artigo foi modificado em
04/12/2026. Ordem exata dos campos no painel não confirmada.

### Já cobertos / fora de escopo

- Correções de chamadas de 04/12 (IVR travado em Connect Call, Transcript
  Generated em ligações do workflow) — já anotadas na rodada de 05/12.
- WhatsApp @username (04/12) e Campaign Sync com Google Ads no Ad Manager
  (07/12) — não são gatilhos nem ações.
- Scheduler, User Replied, Inbound Email, Client Portal File Uploaded,
  User Signup, AI Extract Data, AI Analyze Video, Badge Issued/Issue Badge
  — já estão no guia.
- Browse AI — integração de terceiros, fora de escopo.

Totais: **121 gatilhos + 194 ações = 315 painéis** · **211** mockups.

## 🆕 Rodada 2026-12-10 — Checagem de novidades nativas

Comparação do guia (121 gatilhos + 194 ações = 315 painéis, estado da
rodada de 09/12) contra o changelog oficial e o help center via
WebSearch. `ideas.gohighlevel.com` e os agregadores (ghlweekly.app,
subaccounthq.com) não resolvem neste ambiente; nada foi conferido dentro
do Workflow Builder.

### Resultado: nenhum gatilho ou ação nativa nova

- Nenhuma entrada de workflow no changelog oficial com data de 09 ou
  10/12/2026. As entradas de 07/12 são de Conversation AI (respostas em
  várias partes) e Ad Manager (Campaign Sync com Google Ads) — não são
  gatilhos nem ações.
- **Custom Value Updated** e **Media Storage Folder** — seguem fora de
  escopo: são gatilhos de **Managed Agents**, não do Workflow Builder
  (mesma conclusão da rodada de 03/12).
- **Loyalty & Referral** (12 gatilhos + 5 ações de 01/12) — já no guia
  desde a rodada de 03/12.
- **Montar workflows pelo Ask AI** (agregador, 08/12) — recurso de
  criação de workflow, não é gatilho nem ação; não confirmado na fonte
  oficial.
- **Payment Failed** e **Form Partially Completed** — seguem sem doc
  oficial dedicada. O help center confirma que falha de pagamento é
  coberta pelo filtro Payment Status do gatilho Payment Received e pela
  opção Failed do gatilho Subscription, que já estão no guia.

### Conferência da homepage

Contagens de `index.html` (hero, meta tags, abas e os 30 cards de
categoria) batem com `search-index.json`: 121 gatilhos, 194 ações, 315
painéis. `auto-refine.py --check` sem drift.

Totais: **121 gatilhos + 194 ações = 315 painéis** · **211** mockups.

## 🆕 Rodada 2026-12-14 — Checagem de novidades nativas

Comparação do guia (121 gatilhos + 194 ações = 315 painéis, estado da
rodada de 10/12) contra o changelog oficial e o help center via WebSearch.

### Aplicado

- **Video Testimonial Received** (gatilho, Reputação): doc oficial no help
  center. Entrou em `guia-highlevel-cat02.html` G25, sem mockup animado.
- **Start IVR Trigger aceita number pools** (changelog oficial,
  screenshot de 11/12/2026): nota em `guia-highlevel-cat09.html` G1.

### Revisto e mantido fora

- **Product Viewed / Add Products To Cart**: já no guia como Viewed
  Product (cat08 G4) e Add to Cart (cat08 G5).
- **Router, Loop, AI Analyze Video, AI Video Generation, WhatsApp Typing
  Indicator, Add Internal Comment, Invoke Managed Agent, Association
  Created, Client Portal File Uploaded, Loyalty & Referral**: já no guia.
- **Register for Ticketed Event / RSVP Event**, **Updated Spreadsheet
  Row**, **Payment Failed**, **Form Partially Completed**: seguem sem
  doc oficial com campos.
- **Custom Value Updated / Media Storage Folder**: gatilhos de Managed
  Agents, fora do Workflow Builder.

Totais: **122 gatilhos + 194 ações = 316 painéis** · **211** mockups.
`auto-refine.py --check` limpo; `validate-mockups.js` 30/30 OK.

## 🆕 Rodada 2026-12-17 — Checagem de novidades nativas

Comparação do guia (122 gatilhos + 194 ações = 316 painéis, estado da
rodada de 14/12) contra o changelog oficial e o help center via WebSearch.
`ideas.gohighlevel.com` e os sites de resumo semanal seguem bloqueados pra
acesso direto neste ambiente.

### Aplicado

Nenhum item novo. Nenhuma entrada de workflow no changelog posterior a
14/12 apareceu nas buscas (as entradas de 14–15/12 são de Managed Agents,
fora do Workflow Builder).

### Revisto e mantido fora

- **Itens das rodadas avulsas de 15/12 e 16/12** (Router, Loop, A/B Test,
  AI Analyze Video, AI Video Generation, WhatsApp Typing Indicator,
  Social Planner Posts, Google Sheets New Spreadsheet/Row/Worksheet,
  Community leaderboard, User Replied, Create Appointment Note): já no
  guia.
- **Slack — 5 gatilhos premium**: segue pendente de decisão humana
  (categoria nova ou não; filtros de New Reaction Added e New Message
  Posted to Channel sem fonte oficial).
- **Jotform — 2 gatilhos**: integração de terceiros, fora do escopo
  "só nativos".
- **Inbound DND**: já coberto (Contact DND G3 com DND Direction).

Totais: **122 gatilhos + 194 ações = 316 painéis** · **211** mockups.

## 🆕 Rodada 2026-12-18 — Checagem de novidades nativas

Comparação do guia (122 gatilhos + 194 ações = 316 painéis, estado da
rodada de 17/12) contra o changelog oficial e o help center via WebSearch.
`ideas.gohighlevel.com` e os sites de resumo semanal (subaccounthq,
ghlweekly) seguem bloqueados pra acesso direto neste ambiente.

### Aplicado

Nenhum item novo. Nenhuma entrada de gatilho ou ação de workflow
posterior a 17/12 apareceu nas buscas.

### Revisto e mantido fora

- **Conversation AI — 4 gatilhos outbound (15/12)** (cancelamento,
  no-show, ligação concluída, pesquisa enviada): são gatilhos do bot de
  Conversation AI, não do Workflow Builder.
- **Managed Agents — acesso a qualquer contato (15/12)** e **pastas de
  Trigger Links (14–15/12)**: fora do Workflow Builder.
- **Add Internal Comment, Scheduler, Client Portal File Uploaded, User
  Signup, Update Custom Value, Social Planner, Loyalty & Referral**: já
  no guia.
- **Custom Value Updated / Media Storage Folder**: gatilhos de Managed
  Agents, fora do Workflow Builder (mesma conclusão de 03/12).
- **Slack (5 gatilhos premium)**: segue pendente de decisão humana.

Totais: **122 gatilhos + 194 ações = 316 painéis** · 13 + 17 = 30
categorias. Homepage conferida contra `search-index.json` (hero, meta
tags, abas e os 30 cards batem). `auto-refine.py --check` limpo.

## 🆕 Rodada 2026-12-22 — Checagem de novidades nativas

Comparação do guia (122 gatilhos + 194 ações = 316 painéis, estado da
rodada de 18/12) contra o changelog oficial e o help center via WebSearch.
`ideas.gohighlevel.com` e `help.gohighlevel.com` seguem bloqueados pra
acesso direto: a leitura foi dos resumos da busca, não das páginas.

### Aplicado

- **Help Desk — 5 gatilhos + 6 ações** (cat02 G27–G31 e A40–A45).
  [Anúncio oficial](https://ideas.gohighlevel.com/announcements/help-desk-now-in-labs): "5 ticket triggers (created, updated, customer
  replied, SLA warning, SLA breached) and 6 actions (create, update, find,
  assign, email reply, internal note)".
- **Conversation SLA** (cat02 G26). Tinha ficado de fora em 12/11 por falta
  de fonte; agora há [changelog oficial](https://ideas.gohighlevel.com/changelog/conversations-sla-workflow-trigger-permissions).
- Notas em Internal Notification (A10) e Meta Conversion API (cat03 A4).

### ⚠ Conferir numa conta real

- Rótulos exatos dos itens de Help Desk no seletor. Só "Create ticket", "SLA
  Warning" e "SLA Breached" aparecem como nome próprio nas fontes; os outros
  8 foram montados a partir da lista do anúncio.
- Filtros e campos dos 11 itens de Help Desk (sem documentação oficial).
- Plano: o anúncio cita US$ 497; a doc de Ticketing cita "Founders plan".

### Revisto e mantido fora

- **Custom Object Record (21/12)**: gatilho de Managed Agents.
- **Conversation AI outbound (22/12)**: configurado no bot, não no Workflow
  Builder.
- **AI Agent, seleção de várias ferramentas (17/12)**: só interface.
- **Rodada avulsa de 21/12** (`friendly-meitner-ab2l4a`): partiu de base
  antiga; Association Created, Find Company e Find Object Record já estão no
  guia.
- **Slack (5 gatilhos)**: segue pendente de decisão humana. **Browse AI,
  Jotform**: terceiros.

Totais: **128 gatilhos + 200 ações = 328 painéis** · 13 + 17 = 30
categorias. Homepage conferida contra `search-index.json`.

## 🆕 Rodada 2026-12-23 — Checagem de novidades nativas

Comparação do guia (128 gatilhos + 200 ações = 328 painéis, estado da
rodada de 22/12) contra o changelog oficial e o help center via WebSearch.
`ideas.gohighlevel.com` e `help.gohighlevel.com` seguem bloqueados pra
acesso direto: a leitura foi dos resumos da busca, não das páginas.

### Aplicado

- **Register for Ticketed Event** e **Register for RSVP Event** (cat06 A5 e
  A6). [Anúncio oficial de 23/12](https://ideas.gohighlevel.com/announcements/automate-your-event-registrations-with-workflows).
- **Help Desk**: campos, filtros e avisos da
  [doc de automação](https://help.gohighlevel.com/support/solutions/articles/155000009670-automate-ticketing-with-workflows)
  nos 11 painéis criados em 22/12. Resolve parte da pendência daquela rodada.
- **AI Agent** (cat05 A6): nota sobre a página de chat compartilhável. A
  data de publicação não apareceu na busca.

### ⚠ Conferir numa conta real

- Campos das duas ações de Events, e como a de ingresso trata evento pago e
  contato já inscrito. Nada disso está nas fontes.
- Rótulos e ordem dos campos nos painéis de Create, Update e Assign Ticket:
  os campos vêm da doc, mas o texto exato de cada rótulo não foi confirmado.
- Nome do gatilho Customer Replied (G29) no seletor.

### Revisto e mantido fora

- **Conversation AI, SMS ou WhatsApp por gatilho (22/12)**: configurado no
  bot, não no Workflow Builder.
- **Workflows API e MCP no Labs**: não são gatilhos nem ações.
- **Field Services**: a fonte segue sem os nomes dos gatilhos e ações.
- **Linear, Housecall Pro, Jira**: terceiros. **Slack**: segue pendente de
  decisão humana.

Totais: **128 gatilhos + 202 ações = 330 painéis** · 13 + 17 = 30
categorias. Homepage conferida contra `search-index.json`.

## 🆕 Rodada 2026-12-24 — Checagem de novidades nativas

Comparação do guia (128 gatilhos + 202 ações = 330 painéis, estado da
rodada de 23/12) contra o changelog oficial e o help center via WebSearch.
`ideas.gohighlevel.com` e `help.gohighlevel.com` seguem bloqueados pra
acesso direto: a leitura foi dos resumos da busca, não das páginas.

### Aplicado (itens antigos que faltavam, não são lançamentos)

- **Create / Update / Clear Fields of Company or Associated Contact** (cat16
  A12–A14): docs 155000006574, 155000006578 e 155000006617.
- **[Object] Created / [Object] Changed** (cat01 G16–G17) e **Create / Update
  / Clear fields of [Object] or Associated Record** (cat16 A15–A17): doc
  155000004389. O nome real usa o objeto da conta (ex.: "Home Created").

### ⚠ Conferir numa conta real

- A12 e A14: o artigo da ação fala só em Company-based Workflow; a tabela
  geral (155000006688) cita também os baseados em contato.
- A13 e A14: rótulo do seletor Company / Associated Contact ("Record type" no
  painel é aproximação).
- G16, G17 e A15–A17: filtros e campos do painel. A busca só trouxe nomes,
  descrição e um exemplo (Home Status → "Closed").

### Revisto e mantido fora

- **OTP por SMS em Meta Lead Forms** e **pedidos de restaurante na atividade
  do contato**: não são gatilhos nem ações.
- **Field Services**: a fonte segue sem os nomes dos gatilhos e ações.
- **Register for Ticketed / RSVP Event**: campos ainda não publicados.
- **Housecall Pro**: terceiros. **Slack**: segue pendente de decisão humana.

Totais: **130 gatilhos + 208 ações = 338 painéis** · 13 + 17 = 30
categorias. Homepage conferida contra `search-index.json`.

## 🆕 Rodada 2026-12-30 — Checagem de novidades nativas

Comparação do guia (130 gatilhos + 208 ações = 338 painéis, estado da
rodada de 24/12; 25 a 29/12 não tiveram mudança) contra o changelog oficial
e o help center via WebSearch. Os dois domínios seguem bloqueados pra acesso
direto: a leitura foi dos resumos da busca, não das páginas.

### Aplicado (sem mudança de contagem)

- **Inbound Webhook** (cat02 G1): campo **Authorization**, anunciado em
  30/12/2026 (Basic Auth, API Key, Bearer Token; padrão None; 401 quando a
  credencial falta ou está errada).

### ⚠ Conferir numa conta real

- Posição do campo Authorization no painel (colocado depois de HTTP Method)
  e rótulos dos subcampos de cada método.

### Revisto e mantido fora

- **AI Studio Form Submission** e **Voice AI Call Transcript** (28–29/12):
  gatilhos de Managed Agents, não do Workflow Builder.
- **Field Services**: a fonte segue sem os nomes dos gatilhos e ações.
- **Slack**: segue pendente de decisão humana.

Já cobertos: Loyalty & Referral (12 gatilhos + 5 ações), number pools no
Start IVR e Event Registration.

## 🆕 Rodada 2027-01-01 — Checagem de novidades nativas

Comparação do guia (130 gatilhos + 208 ações = 338 painéis, estado da
rodada de 30/12; 31/12 não teve mudança) contra o changelog oficial e o help
center via WebSearch. Os dois domínios seguem bloqueados pra acesso direto:
a leitura foi dos resumos da busca, não das páginas.

### Aplicado (itens que faltavam, sem data confirmada; sem mudança de contagem)

- **Transfer Call / Connect Call** (cat12 A4): Connect Call To, Timeout, Time
  Limit, Detect Voicemail e Record Call (doc 155000003371); **Call Whisper** e
  variáveis **Answered By User ID / Device / Phone Number** (changelog).

### ⚠ Conferir numa conta real

- O mockup da A4 ainda usa nomes antigos (Transfer Type, Target Users,
  Fallback) e mostra o Whisper em português. Não foi refeito: faltam os
  rótulos exatos do painel atual.

### Revisto e mantido fora

- **Field Services**: a fonte segue sem os nomes dos gatilhos e ações.
- **Restaurants**: gatilhos de pedido e reserva são pedidos de usuários, não
  lançamentos.
- **Managed Agents** (28/12): não é do Workflow Builder.
- **Slack**: segue pendente de decisão humana.
