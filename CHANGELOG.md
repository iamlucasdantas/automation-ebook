# Changelog

All notable changes to the HighLevel PT-BR Guide are logged here.

Format: each entry has a date, type (Deploy / Content / Automation / Hotfix),
and a short summary of what changed. The weekly auto-refine workflow appends
an entry whenever it detects drift and opens a PR.

For full diffs, follow the commit hash link or browse the PR.

---

## 2027-01-01 — Content
**Rodada 2027-01-01: Call Whisper e "quem atendeu" na ação Connect Call (IVR); data da home atualizada (totais inalterados)**

Checagem contra o changelog oficial e o help center, via WebSearch.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2027-01-01--checagem-de-novidades-nativas).

- **Transfer Call / Connect Call** (`acoes-highlevel-cat12.html` A4): campos
  da doc oficial, [Call Whisper](https://ideas.gohighlevel.com/changelog/connect-call-ivr-action-now-supports-call-whisper)
  e [variáveis Answered By](https://ideas.gohighlevel.com/changelog/assign-user-action-now-assign-to-ivr-responder-with-custom-variables).
  Itens que faltavam no guia; o changelog não mostrou a data de lançamento.
- Nenhum gatilho ou ação nova: **130 gatilhos + 208 ações = 338 painéis** ·
  211 mockups. `index.html`: "Última atualização: 1 de janeiro de 2027".

## 2026-12-30 — Content
**Rodada 2026-12-30: autenticação no gatilho Inbound Webhook; data da home atualizada (totais inalterados)**

Checagem contra o changelog oficial e o help center, via WebSearch.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-30--checagem-de-novidades-nativas).

- **Inbound Webhook** (`guia-highlevel-cat02.html` G1): novo campo
  **Authorization** (None, Basic Auth, API Key, Bearer Token) no texto, no
  passo a passo, nos filtros e no painel.
  [Anúncio oficial](https://ideas.gohighlevel.com/announcements/automations-authentication-for-the-inbound-webhook-trigger).
- Nenhum gatilho ou ação nova: **130 gatilhos + 208 ações = 338 painéis** ·
  211 mockups. `index.html`: "Última atualização: 30 de dezembro de 2026".

## 2026-12-24 — Content
**Rodada 2026-12-24: +2 gatilhos e +6 ações nativas de workflows de Empresa e de Custom Object; contagens e data da home atualizadas (330 → 338)**

Nenhum gatilho ou ação nova foi achado no changelog oficial depois de 23/12.
A conferência contra o help center achou itens nativos antigos que faltavam.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-24--checagem-de-novidades-nativas).

- **Novos gatilhos** · `guia-highlevel-cat01.html`: **[Object] Created**
  (G16) e **[Object] Changed** (G17).
- **Novas ações** · `acoes-highlevel-cat16.html`: **Create Company or
  Associated Contact** (A12), **Update Company or Associated Contact** (A13),
  **Clear Fields of Company or Associated Contact** (A14), **Create [Object]
  or Associated Record** (A15), **Update [Object] or Associated Record**
  (A16) e **Clear fields of [Object] or Associated Record** (A17).
- Corrigidos em `acoes-highlevel-cat16.html`: "Categoria 16/15" → "16/17" e o
  nome da categoria 15 no link "Anterior".
- Totais: **130 gatilhos + 208 ações = 338 painéis** · 211 mockups (os itens
  novos não têm mockup animado). `index.html`: "Última atualização: 24 de
  dezembro de 2026".

## 2026-12-23 — Content
**Rodada 2026-12-23: +2 ações nativas (Events), documentação oficial nos 11 painéis de Help Desk, nota no AI Agent; contagens e data da home atualizadas (328 → 330)**

Checagem contra o changelog oficial e o help center, via WebSearch.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-23--checagem-de-novidades-nativas).

- **Novas ações** · `acoes-highlevel-cat06.html`: **Register for Ticketed
  Event** (A5) e **Register for RSVP Event** (A6).
  [Anúncio oficial de 23/12](https://ideas.gohighlevel.com/announcements/automate-your-event-registrations-with-workflows).
  Painel resumido: os campos ainda não foram publicados.
- O gatilho **Event Registration** do mesmo anúncio já estava no guia
  (`guia-highlevel-cat03.html` G3); ganhou link pras duas ações.
- **Help Desk** (`acoes-highlevel-cat02.html` A40–A45,
  `guia-highlevel-cat02.html` G27–G31): "campos não publicados" trocado
  pelo que está na [doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000009670-automate-ticketing-with-workflows).
  Nomes corrigidos: Email Reply → **Send Email Reply** (A44) e Internal
  Note → **Add Internal Note** (A45).
- **AI Agent** (`acoes-highlevel-cat05.html` A6): nota sobre a página de
  chat compartilhável. [Changelog oficial](https://ideas.gohighlevel.com/changelog/shareable-agents-in-workflows-give-your-ai-agent-its-own-chat-page).
- `acoes-highlevel-cat06.html`: o menu lateral dizia "3 ações"; agora 6.
- `index.html`: **128 gatilhos** · **202 ações** · **330 painéis** · 211
  mockups; card Agendamentos (6 ações); "Última atualização: 23 de
  dezembro de 2026".

## 2026-12-22 — Content
**Rodada 2026-12-22: +6 gatilhos e +6 ações nativas (Help Desk, Conversation SLA), 2 atualizações; contagens e data da home atualizadas (316 → 328)**

Checagem contra o changelog oficial e o help center, via WebSearch.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-22--checagem-de-novidades-nativas).

- **Novos gatilhos** · `guia-highlevel-cat02.html`: Conversation SLA (G26),
  Ticket Created (G27), Ticket Updated (G28), Customer Replied em ticket
  (G29), SLA Warning (G30), SLA Breached (G31).
- **Novas ações** · `acoes-highlevel-cat02.html`: Create, Update, Find e
  Assign Ticket (A40–A43), Email Reply (A44), Internal Note (A45).
- Fontes: [Help desk now in Labs](https://ideas.gohighlevel.com/announcements/help-desk-now-in-labs) · [Conversation SLA](https://ideas.gohighlevel.com/changelog/conversations-sla-workflow-trigger-permissions).
- ⚠ Os 11 itens de Help Desk entram com painel resumido: a HighLevel não
  publicou filtros nem campos, e o rótulo exato no seletor precisa ser
  conferido numa conta com o Labs ligado.
- **Atualizações:** destinatário dinâmico na Internal Notification
  (`acoes-highlevel-cat02.html` A10); evento personalizado,
  `event_source_url` e `event_id` na Meta Conversion API
  (`acoes-highlevel-cat03.html` A4).
- `index.html`: **128 gatilhos** · **200 ações** · **328 painéis** · 211
  mockups; cards Eventos (31) e Comunicação (45); "Última atualização: 22
  de dezembro de 2026".

## 2026-12-18 — Content
**Rodada 2026-12-18: sem itens novos; data da home atualizada**

Checagem de novidades nativas desde a rodada de 17/12 (changelog oficial
+ help center, via WebSearch — `ideas.gohighlevel.com` segue bloqueado
pra acesso direto). Nenhum gatilho ou ação nativa nova do Workflow
Builder encontrada. Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-18--checagem-de-novidades-nativas).

- Revistos e mantidos fora: 4 gatilhos outbound do Conversation AI
  (15/12) e itens de Managed Agents / Trigger Links — não são do
  Workflow Builder.
- Homepage conferida contra `search-index.json`: hero, meta tags, abas e
  os 30 cards batem. Totais inalterados: **122 gatilhos + 194 ações =
  316 painéis**. `index.html`: "Última atualização: 18 de dezembro de
  2026".

## 2026-12-17 — Content
**Rodada 2026-12-17: sem itens novos; consolida as rodadas avulsas de 13–16/12; data da home atualizada**

Checagem de novidades nativas desde a rodada de 14/12 (changelog oficial
+ help center, via WebSearch — `ideas.gohighlevel.com` segue bloqueado
pra acesso direto). Nenhum gatilho ou ação nativa nova encontrada.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-17--checagem-de-novidades-nativas).

- As rodadas de 15/12 (`friendly-meitner-fubond`) e 16/12
  (`friendly-meitner-eoz7q5`) partiram da `main` (estado de 17/11) e não
  da linha de 14/12. Todos os itens que elas adicionaram (Router, Loop,
  A/B Test, AI Analyze Video, AI Video Generation, WhatsApp Typing
  Indicator, Social Planner Posts, 3 gatilhos do Google Sheets) já estão
  no guia. Ficaram de fora só os 5 gatilhos premium do Slack e os 2 do
  Jotform da rodada de 15/12 (ver AUDIT).
- Homepage conferida contra `search-index.json`: hero, meta tags, abas e
  os 30 cards batem. Totais inalterados: **122 gatilhos + 194 ações =
  316 painéis** · 211 mockups. `index.html`: "Última atualização: 17 de
  dezembro de 2026".

## 2026-12-14 — Content
**Rodada 2026-12-14: +1 gatilho nativo (Video Testimonial Received), pools de números no Start IVR; contagens e data da home atualizadas**

Checagem de novidades nativas desde a rodada de 10/12 (changelog oficial
+ help center, via WebSearch). Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-14--checagem-de-novidades-nativas).

- **Novo gatilho:** **Depoimento em Vídeo Recebido (Video Testimonial
  Received)** · `guia-highlevel-cat02.html` G25. Dispara quando chega um
  depoimento por um Video Testimonial Collector (Reputação). Filtros:
  Collector e Marketing Consent.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008582-workflow-trigger-video-testimonial-received)
- **Atualização:** **Start IVR Trigger** · `guia-highlevel-cat09.html` G1:
  nota sobre a seleção de **number pools** no gatilho (changelog de
  11/12/2026).
  [Changelog oficial](https://ideas.gohighlevel.com/changelog/ivr-trigger-now-route-number-pool-calls-to-an-ivr)
- Branches das rodadas de 13/12 (`friendly-meitner-5vyqwu`) e 14/12
  (`friendly-meitner-1urulq`) partiram de bases antigas (24/08 e 17/11) e
  repetiam itens que já estavam no guia. Esta rodada parte da de 10/12;
  só o Video Testimonial Received, que faltava, foi aproveitado.
- `index.html`: **122 gatilhos** · **194 ações** · **316 painéis** ·
  211 mockups; card Eventos 25 gatilhos; "Última atualização: 14 de
  dezembro de 2026".
- ⚠ Ainda **sem merge na `main`**: o site publicado segue no estado de
  17/11 (PR #25 cobre até 10/12).

## 2026-12-10 — Content
**Rodada 2026-12-10: sem itens novos; contagens da home conferidas; data da home atualizada**

Checagem de novidades nativas desde a rodada de 09/12 (changelog oficial
+ help center, via WebSearch — `ideas.gohighlevel.com` segue bloqueado
pra acesso direto). Nenhum gatilho ou ação nativa nova encontrada.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-10--checagem-de-novidades-nativas).

- Candidatos revistos e mantidos fora: Custom Value Updated e Media
  Storage Folder (gatilhos de Managed Agents), Ask AI montando workflows
  (não é gatilho/ação), Payment Failed e Form Partially Completed (sem
  doc oficial; falha de pagamento já coberta por Payment Received e
  Subscription).
- Homepage conferida contra `search-index.json`: hero, meta tags, abas e
  os 30 cards batem. Totais inalterados: **121 gatilhos + 194 ações =
  315 painéis** · 211 mockups. `index.html`: data de "Última
  atualização" → 10/12/2026.

## 2026-12-09 — Content
**Rodada 2026-12-09: sem itens novos; CC/BCC na Internal Notification; data da home atualizada**

Checagem de novidades nativas desde a rodada de 07/12 (changelog oficial
+ help center, via WebSearch — `ideas.gohighlevel.com` segue bloqueado
pra acesso direto). Nenhum gatilho ou ação nativa nova encontrada.
Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-12-09--checagem-de-novidades-nativas).

- **Notificação Interna (Internal Notification)** ·
  `acoes-highlevel-cat02.html` A10 — nota sobre os campos **CC** e
  **BCC**, só no tipo Email (doc oficial atualizada em 04/12/2026).
- Totais inalterados: **121 gatilhos + 194 ações = 315 painéis** ·
  211 mockups. `index.html`: data de "Última atualização" → 9/12/2026.

## 2026-12-07 — Content
**Rodada 2026-12-07: +1 ação nativa (Record Voicemail, IVR) e 1 atualização (User Login) (314 → 315)**

Checagem do guia contra o changelog e a documentação oficial da
HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-07--checagem-de-novidades-nativas).

- **Nenhuma entrada nova de workflow no changelog** desde a rodada de
  06/12. Os 2 itens abaixo saíram do cruzamento da documentação oficial
  com o índice do guia: já existiam na HighLevel e não estavam no guia.
- **Nova ação:** **Gravar Correio de Voz (Record Voicemail)** ·
  `acoes-highlevel-cat12.html` A6. Ação de IVR que deixa quem ligou
  gravar um recado. Campos da doc oficial: Add Voice Instructions, Play
  Beep, Stop Recording After, Stop Recording on Keypress, Max Recording
  Length.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000003373-workflow-action-record-voicemail)
- **Atualização:** **Login de Usuário (User Login)** ·
  `guia-highlevel-cat06.html` G12: nota de que o gatilho dispara também
  nos logins da nova experiência do Client Portal e fica na categoria
  Client Portal do seletor.
  [Changelog oficial](https://ideas.gohighlevel.com/changelog/client-portal-user-login-workflow-trigger-now-supports-the-new-client-portal-exp)
- Record Voicemail entra sem mockup animado, só com os campos da fonte.
  As duas docs oficiais divergem no valor de Max Recording Length
  (padrão 3.600 no guia de IVR, 360 no exemplo do artigo); a página diz
  isso. A data de publicação da entrada do User Login não apareceu na
  busca; a nota usa "incluída em 07/12/2026".
- **Não aplicado:** Field Services (a fonte segue sem os nomes) e os
  demais candidatos das rodadas anteriores (ver AUDIT).
- `index.html`: **121 gatilhos** · **194 ações** · **315 painéis** ·
  211 mockups; card de IVR (6 ações); "Última atualização: 7 de
  dezembro de 2026".
- Base: `claude/friendly-meitner-sn66t7` (rodada de 06/12). Gravada em
  `claude/friendly-meitner-xjperz`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue no estado de
  17/11. O PR #23 aberto cobre só até 13/11.

## 2026-12-06 — Content
**Rodada 2026-12-06: sem itens novos; campos calculados em workflows anotados em 4 painéis (314, sem mudança)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-06--checagem-de-novidades-nativas).

- **Nenhum gatilho ou ação nativo novo** desde a rodada de 05/12.
- **Campos calculados (calculated fields) em workflows** — entrada do
  changelog oficial que ainda não estava no guia
  ([link](https://ideas.gohighlevel.com/changelog/workflows-use-calculated-fields-across-contacts-opportunities-companies-and-cust)).
  Notas adicionadas em 4 painéis existentes:
  - **If/Else (If/Else Condition)** · `acoes-highlevel-cat04.html` A1:
    condições aceitam campos calculados de contatos, oportunidades,
    empresas e custom objects; Time since / Time until ficam de fora.
  - **Alterações no Contato (Contact Changed)** ·
    `guia-highlevel-cat01.html` G2 e **Oportunidade Alterada
    (Opportunity Changed)** · `guia-highlevel-cat04.html` G2: campos
    calculados não aparecem nos filtros, e a mudança de valor calculado
    não inicia workflow.
  - **Atualizar Campos do Contato (Update Contact Field)** ·
    `acoes-highlevel-cat01.html` A3: campos calculados são somente
    leitura.
- A data de publicação da entrada não apareceu na busca, e o recurso de
  campos calculados foi lançado em beta privado; as notas dizem isso.
- **Não aplicado:** Workflows API e Workflows no LeadConnector MCP
  Server (beta privado; não são gatilhos nem ações do builder).
- `index.html`: contagens sem mudança (**121 gatilhos** · **193 ações**
  · **314 painéis** · 211 mockups); "Última atualização: 6 de dezembro
  de 2026".
- Base: `claude/friendly-meitner-ubflxa` (rodada de 05/12). Gravada em
  `claude/friendly-meitner-sn66t7`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue no estado de
  17/11. O PR #23 aberto cobre só até 13/11.

## 2026-12-05 — Content
**Rodada 2026-12-05: sem itens novos; 2 notas de comportamento (Transcript Generated, Transfer Call) (314, sem mudança)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-05--checagem-de-novidades-nativas).

- **Nenhum gatilho ou ação nativo novo** desde a rodada de 04/12.
- **Transcript Gerado (Transcript Generated)** ·
  `guia-highlevel-cat02.html` G18: nota de que o gatilho agora dispara
  também pra chamadas feitas por um workflow.
- **Transferir Ligação (Transfer Call)** · `acoes-highlevel-cat12.html`
  A4: nota de que o workflow de IVR não fica mais preso em Connect Call
  quando quem ligou desliga durante uma warm transfer.
- Fonte das duas: pacote "Calling improvements" do changelog oficial.
  O slug da entrada não apareceu na busca; o link aponta pra raiz do
  changelog.
- **Não aplicado:** Affiliate Webhooks (Beta) — são webhooks, não
  gatilhos; WhatsApp business usernames — a fonte não diz em qual campo
  o @handle aparece (ver AUDIT).
- `index.html`: contagens sem mudança (**121 gatilhos** · **193 ações**
  · **314 painéis** · 211 mockups); "Última atualização: 5 de dezembro
  de 2026".
- Base: `claude/friendly-meitner-2r5oy2` (rodada de 04/12). Gravada em
  `claude/friendly-meitner-ubflxa`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue no estado de
  17/11. O PR #23 aberto cobre só até 13/11.

## 2026-12-04 — Content
**Rodada 2026-12-04: +2 gatilhos e +1 ação nativos (Coupon Code Redeemed, Click to WhatsApp Ads, AI Email Parser) (311 → 314)**

Checagem do guia contra o changelog e as listas oficiais de gatilhos e
ações da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-04--checagem-de-novidades-nativas).

- **Nenhuma entrada nova de workflow no changelog** desde a rodada de
  03/12. Os 3 itens abaixo não são lançamentos desta semana: estão na
  documentação oficial e nunca tinham entrado no guia.
- **Novo gatilho:** **Cupom Resgatado (Coupon Code Redeemed)** ·
  `guia-highlevel-cat07.html` G24. Dispara só depois da transação
  concluída (diferente de Coupon Code Applied). 10 filtros da doc
  oficial: Coupon Code, Coupon Name, Coupon Type, Coupon Value, Order
  Value (Before Discount), Product Collection, Product Type, Product(s)
  in Order, Redemption Count (per coupon), Source.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000005658-workflow-trigger-coupon-code-redeemed)
- **Novo gatilho:** **Anúncio Click to WhatsApp (Click to WhatsApp
  Ads)** · `guia-highlevel-cat02.html` G24. Dispara quando o cliente
  manda mensagem a partir de um anúncio Click-to-WhatsApp ou do CTA da
  Página do Facebook. Filtros opcionais: Ad/Post ID, URL, Headline,
  Source Type.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000005602-workflow-trigger-click-to-whatsapp-ads-facebook-page-cta)
- **Nova ação:** **Analisador de Email com IA (AI Email Parser)** ·
  `acoes-highlevel-cat05.html` A14. Exige o gatilho Inbound Email.
  Campos: Email Content (Body / Full Body), About This Email, Fields to
  Extract (templates New Lead, Order Details, Inquiry, Appointment; Add
  Data).
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000008742-workflow-action-ai-email-parser)
- Os 3 entram sem mockup animado, só com os campos confirmados na fonte.
  Operadores dos filtros e tipos de dado do AI Email Parser não estão
  na fonte e não foram inventados.
- **Não aplicado:** Field Services (a fonte segue sem os nomes),
  External Tracking Event, Conversation AI Trigger e Custom Trigger
  (ver AUDIT).
- `index.html`: **121 gatilhos** · **193 ações** · **314 painéis** ·
  211 mockups; cards de Eventos (24 gatilhos), Pagamentos (24 gatilhos)
  e Workflow AI (14 ações); "Última atualização: 4 de dezembro de 2026".
- Base: `claude/friendly-meitner-ebz2pr` (rodada de 03/12). Gravada em
  `claude/friendly-meitner-2r5oy2`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações e "Última atualização: 14 de setembro de
  2026". O PR #23 aberto cobre só até 13/11.

## 2026-12-03 — Content
**Rodada 2026-12-03: +12 gatilhos e +5 ações nativas de Loyalty & Referral (294 → 311)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-03--checagem-de-novidades-nativas).

- **Novidade no changelog (01/12/2026):** o programa de fidelidade
  passou a funcionar com Workflows — 12 gatilhos e 5 ações.
  Fonte: [changelog oficial](https://ideas.gohighlevel.com/changelog).
- **12 gatilhos novos** · `guia-highlevel-cat07.html` G12–G23: Loyalty
  Customer Joined Campaign, Loyalty Points Earned, Loyalty Points Earned
  via Purchase / Birthday / Account Creation / Referral, Loyalty Points
  Balance Reached, Loyalty Reward Issued, Loyalty Referral Signup
  Completed, Loyalty Referred Customer's First Purchase, Loyalty Points
  Expiring Soon, Loyalty Points Expired.
- **5 ações novas** · `acoes-highlevel-cat08.html` A10–A14: Add to
  Loyalty Campaign, Adjust Loyalty Points, Remove from Loyalty Campaign,
  Mark Loyalty Reward Redeemed, Get Loyalty Referral Link.
- ⚠ Os quatro "Earned via …" (G14–G17) têm o nome completo inferido da
  lista abreviada do changelog. Filtros e campos não estão detalhados na
  fonte: os 17 painéis entraram só com o campo de nome, sem mockup
  animado.
- **Não aplicado:** Field Services (gatilhos e ações pra requests, jobs
  e visits, changelog de 01/12) — a fonte não devolveu os nomes.
  Custom Value Updated e Media Storage Folder são gatilhos de Managed
  Agents, fora do escopo.
- `index.html`: **119 gatilhos** · **192 ações** · **311 painéis** ·
  211 mockups; cards de Pagamentos (23 gatilhos / 14 ações); "Última
  atualização: 3 de dezembro de 2026".
- 🐛 Achado, não corrigido: em 6 páginas há blocos com `</div>` sobrando
  que jogam as entradas seguintes pra fora do `<main>` (ver AUDIT).
- Base: `claude/friendly-meitner-c1ostm` (rodada de 01/12). Gravada em
  `claude/friendly-meitner-ebz2pr`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações. O PR #23 aberto cobre só até 13/11.

## 2026-12-01 — Content
**Rodada 2026-12-01: +3 gatilhos nativos (Service Booking, Rental Booking, Google Lead Form Submitted), Declined em Documents & Contracts (291 → 294)**

Checagem do guia contra o changelog e a lista oficial de gatilhos da
HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-12-01--checagem-de-novidades-nativas).

- **Nenhuma entrada nova de workflow no changelog** desde 30/11. Os 3
  itens abaixo não são lançamentos desta semana: estão na
  [lista oficial de gatilhos](https://help.gohighlevel.com/support/solutions/articles/155000002292-a-list-of-workflow-triggers)
  e nunca tinham entrado no guia.
- **Novo gatilho:** **Reserva de Serviço (Service Booking)** ·
  `guia-highlevel-cat03.html` G5. Filtros: Appointment Status, Created
  By / Modified By, Has Tag, In Service, In Service Category, In Service
  Location. Fonte: [artigo oficial](https://help.gohighlevel.com/support/solutions/articles/155000006140-workflow-trigger-service-booking-services-v2-).
- **Novo gatilho:** **Reserva de Locação (Rental Booking)** ·
  `guia-highlevel-cat03.html` G6. A fonte oficial não lista os filtros;
  o painel entrou sem nenhum.
- **Novo gatilho:** **Formulário de Lead do Google Enviado (Google Lead
  Form Submitted)** · `guia-highlevel-cat02.html` G23. Filtros: Ad
  Account, Lead Form. Fonte: [artigo oficial](https://help.gohighlevel.com/support/solutions/articles/155000006989-google-lead-ads-integration).
  Os três entram sem mockup animado.
- **Atualização em gatilho existente (só texto):** **Documents &
  Contracts** · `guia-highlevel-cat07.html` G6 — o status **Declined**
  já estava no painel e agora aparece também na descrição e na tabela de
  filtros ([fonte](https://help.gohighlevel.com/support/solutions/articles/155000006304-capture-feedback-and-automate-follow-ups-with-decline-documents-feature)).
- `index.html`: **107 gatilhos** · **187 ações** · **294 painéis** ·
  211 mockups; cards de Eventos (23) e Compromissos (6); "Última
  atualização: 1 de dezembro de 2026".
- Base: `claude/friendly-meitner-atewzr` (rodada de 30/11). Gravada em
  `claude/friendly-meitner-c1ostm`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações. O PR #23 aberto cobre só até 13/11.

## 2026-11-30 — Content
**Rodada 2026-11-30: nenhum gatilho ou ação nova; Send Email e Send SMS em workflows de Company / Custom Object (291 painéis, sem mudança)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-30--checagem-de-novidades-nativas).

- **Nenhum gatilho ou ação nativa nova** do Workflow Builder desde a
  rodada de 26/11.
- **Atualização em ações existentes (só texto):** **Send Email** (A1) e
  **Send SMS** (A2) · `acoes-highlevel-cat02.html` — nota sobre o uso em
  workflows de Company e de Custom Object (recurso de Labs; destinatários
  por association / relationship label). Fontes:
  [email](https://ideas.gohighlevel.com/changelog/introducing-email-action-in-company-and-custom-object-workflows)
  e [SMS](https://ideas.gohighlevel.com/changelog/send-sms-action-for-custom-object-company-workflows).
- **Fora do escopo, não aplicado:** "Meeting Starting Soon" e "Meeting
  Ended" (changelog de ~25/11) são gatilhos de **Managed Agents** no
  Agent Studio, não do Workflow Builder.
- `index.html`: contagens conferidas e mantidas — **104 gatilhos** ·
  **187 ações** · **291 painéis** · 211 mockups; "Última atualização:
  30 de novembro de 2026".
- Base: `claude/friendly-meitner-ol2tsv` (rodada de 26/11). Gravada em
  `claude/friendly-meitner-atewzr`. As rodadas de 22–24/11 e 29/11, que
  tinham recomeçado da `main`, foram conferidas: não têm nenhum item que
  falte nesta linha.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações. O PR #23 aberto cobre só até 13/11.

## 2026-11-26 — Content
**Rodada 2026-11-26: nenhum gatilho ou ação nova; notas de Project Management em 4 itens de Tarefa (291 painéis, sem mudança)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-26--checagem-de-novidades-nativas).

- **Nenhum gatilho ou ação nativa nova** desde a rodada de 25/11. A busca
  não devolveu entrada de workflow datada de 25 ou 26/11.
- **Atualização em itens existentes (só texto):** os gatilhos **Task
  Added**, **Task Reminder** e **Task Completed**
  (`guia-highlevel-cat01.html` G10–G12) e a ação **Add Task**
  (`acoes-highlevel-cat01.html` A11) ganharam uma nota sobre o uso com o
  **Project Management** do HighLevel (Space / Folder / List, Status,
  Assignee, Priority). Fonte: [artigo oficial](https://help.gohighlevel.com/support/solutions/articles/155000009157)
  (modificado em 30/10/2026; ainda não estava refletido no guia).
- `index.html`: contagens conferidas e mantidas — **104 gatilhos** ·
  **187 ações** · **291 painéis** · 211 mockups; "Última atualização:
  26 de novembro de 2026".
- Base: `claude/friendly-meitner-a2wuvs` (rodada de 25/11). Gravada em
  `claude/friendly-meitner-ol2tsv`.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações. O PR #23 aberto cobre só até 13/11.

## 2026-11-25 — Content
**Rodada 2026-11-25: +1 gatilho (Badge Issued), +1 ação (Issue Badge), 2 atualizações em itens existentes (289 → 291)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-25--checagem-de-novidades-nativas).

- **Novo gatilho:** **Badge Emitido (Badge Issued)** ·
  `guia-highlevel-cat12.html` G2. Filtro: Badge.
- **Nova ação:** **Emitir Badge (Issue Badge)** ·
  `acoes-highlevel-cat14.html` A2. Campo: Badge. Fontes:
  [changelog oficial](https://ideas.gohighlevel.com/changelog/badge-automation-is-now-available-in-workflows)
  e [artigo oficial](https://help.gohighlevel.com/support/solutions/articles/155000008492-automate-badge-issuance-with-workflows).
  Os dois entram sem mockup animado; vieram da rodada de 24/11, que tinha
  ficado numa branch separada.
- **Atualização em gatilho existente:** **Custom Date Reminder** ·
  `guia-highlevel-cat01.html` G7 — em lembretes de campo de data da
  Oportunidade, os dados da oportunidade ficam disponíveis sem Find
  Opportunity ([changelog de 24/11/2026](https://ideas.gohighlevel.com/changelog/custom-date-reminders-access-opportunity-details-natively-no-find-opportunity-ne)).
- **Atualização em ações existentes:** **Create Contact** (A1) e
  **Update Contact Field** (A3) · `acoes-highlevel-cat01.html` — campos
  Date-Time aceitam valor dinâmico (Standard/Dynamic)
  ([changelog oficial](https://ideas.gohighlevel.com/changelog/workflows-populate-date-time-contact-fields-with-dynamic-values)).
- `index.html`: 103 → **104 gatilhos** · 186 → **187 ações** · 289 →
  **291 painéis** · 211 mockups; cards Certificados (gatilhos e ações)
  1 → 2; "Última atualização: 25 de novembro de 2026".
- Base desta rodada: a linha acumulada de 12–21/11
  (`claude/friendly-meitner-pvi7hr`), não a `main`. As rodadas de 22, 23
  e 24/11 tinham recomeçado da `main` e não trouxeram nada além dos dois
  itens de Badge.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações.

## 2026-11-21 — Content
**Rodada 2026-11-21: +1 gatilho nativo (User Signup do Portal do Cliente) e Internal Notification sem contato (288 → 289)**

Checagem do guia contra o changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-21--checagem-de-novidades-nativas).

- **Novo gatilho:** **Cadastro de Usuário no Portal do Cliente (User
  Signup (Client Portal / Memberships))** · `guia-highlevel-cat06.html`
  G14. Fonte: [changelog oficial](https://ideas.gohighlevel.com/changelog/introducing-user-signup-workflow-trigger-for-client-portal).
  Sem mockup animado e sem filtros (a fonte não lista nenhum).
- **Atualização em ação existente:** **Notificação Interna (Internal
  Notification)** · `acoes-highlevel-cat02.html` A10 — agora roda em
  workflows sem contato. Fonte: [changelog oficial de 20/11/2026](https://ideas.gohighlevel.com/changelog/workflows-now-send-internal-notifications-without-linking-a-contact).
- `index.html`: 102 → **103 gatilhos** · 186 ações · 288 → **289
  painéis** · 211 mockups; card Cursos 13 → 14 gatilhos; "Última
  atualização: 21 de novembro de 2026".
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações.

## 2026-11-20 — Content
**Rodada 2026-11-20: gatilhos de Oportunidade e Tarefa agora rodam sem contato**

Checagem do guia (102 gatilhos + 186 ações = 288 painéis) contra o
changelog oficial da HighLevel. Detalhe em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-20--checagem-de-novidades-nativas).

- **Nenhum gatilho ou ação nativa nova.** Contagens inalteradas:
  102 gatilhos · 186 ações · 288 painéis · 211 mockups.
- **Atualização em 9 gatilhos existentes** (changelog oficial de
  18/11/2026, [Workflows: Now enroll opportunities and tasks without a
  contact](https://ideas.gohighlevel.com/changelog/workflows-now-enroll-opportunities-and-tasks-without-a-contact)) — a rodada de 19/11 não tinha pego esta entrada:
  - `guia-highlevel-cat04.html` G1–G5 (Opportunity Created, Opportunity
    Changed, Opportunity Status Changed, Pipeline Stage Changed, Stale
    Opportunities): a oportunidade entra no workflow mesmo sem contato
    associado.
  - `guia-highlevel-cat01.html` G10–G12 (Task Added, Task Reminder, Task
    Completed): funcionam pra tarefas sem contato.
  - `guia-highlevel-cat01.html` G7 (Custom Date Reminder): aceita campo
    de data da Oportunidade.
- `index.html`: data de "Última atualização" → 20 de novembro de 2026.

## 2026-11-19 — Content
**Checagem de novidades nativas (nada novo) + consolidação das rodadas de 12–15/11 com a `main`**

Detalhe em [AUDIT.md](./AUDIT.md#-rodada-2026-11-19--checagem-de-novidades-nativas--consolidação).

- **Novidades nativas:** nenhuma entre 15/11 e 19/11 (changelog oficial
  só trouxe Managed Agents e Ad Manager nesses dias).
- **Consolidação:** as rodadas de 12 a 15/11 (PR #23 + duas rodadas
  seguintes) foram juntadas com a `main`, que em 17/11 ganhou o gatilho
  Orçamento (Estimate) pelo PR #22. O gatilho existia nas duas linhas;
  ficou a versão da `main` (`guia-highlevel-cat07.html` G3, com mockup e
  o status Invoiced) e a duplicata G11 saiu.
- `index.html`: 102 gatilhos · 186 ações · 288 painéis · mockups 210 →
  211; card Pagamentos 10 → 11 mockups; "Última atualização: 19 de
  novembro de 2026". `search-index.json` e `AUDIT-TABLE.md` regenerados;
  `validate-mockups.js` OK nas 30 páginas; `auto-refine.py --check` sem
  drift.
- ⚠ Ainda **sem merge na `main`** — o site publicado segue mostrando
  87 gatilhos + 175 ações.

## 2026-11-15 — Content
**Checagem de novidades nativas: +1 ação (A/B Test) e Split com 3 modos (287 → 288)**

Rotina automática comparou o guia contra o changelog oficial e a central
de ajuda da HighLevel. Detalhe, fontes e pendências em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-15--checagem-de-novidades-nativas).

- **Ação nova (1):** **A/B Test** (`acoes-highlevel-cat04.html` A25) —
  divide igualmente entre 2 a 10 caminhos, mede contra uma meta de
  conversão, declara vencedor e pode mandar os novos contatos pra ele.
  Fontes: help "Workflow Action - A/B Test" (155000009305) e changelog
  "A/B Test Action: Compare Workflow Paths and Route Contacts to the
  Winner".
- **Ação atualizada:** **Split** (`acoes-highlevel-cat04.html` A17) —
  changelog de 12/11 "Split Action: Now distribute contacts with Even
  split and Weighted split". Texto e painel agora cobrem Even split,
  Weighted split e Random split, a trava de configuração e o Reset test.
  Título PT passa de "Split (Teste A/B)" pra "Split (Divisão)", pra não
  confundir com a ação A/B Test.
- **Fix de navegação:** side-nav do `acoes-highlevel-cat04.html` dizia
  "17 ações"; agora diz 25.
- **Não aplicados:** 5 gatilhos do Slack, Register for Ticketed/RSVP
  Event, Payment Failed, Form Partially Completed (mesmos motivos de
  14/11).
- `index.html`: 102 gatilhos · 186 ações · 288 painéis · 210 mockups;
  card Ferramentas Internas 24 → 25; "Última atualização: 15 de novembro
  de 2026". `search-index.json` e `AUDIT-TABLE.md` regenerados;
  `validate-mockups.js` OK nas 30 páginas; `auto-refine.py --check` sem
  drift.
- ⚠ As rodadas de 12/11 a 15/11 seguem **sem merge na `main`** — o site
  publicado continua no estado de 14/09.

## 2026-11-14 — Content
**Checagem de novidades nativas: +1 ação (AI Analyze Video) (286 → 287)**

Rotina automática comparou o guia contra o changelog oficial e a central
de ajuda da HighLevel. Detalhe, fontes e pendências em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-14--checagem-de-novidades-nativas).

- **Ação nova (1):** **AI Analyze Video** (`acoes-highlevel-cat05.html`
  A13) — Video URL + Prompt, ação Premium em AI Actions. Era pendência
  das rodadas de 12/11 e 13/11; o changelog oficial "AI Analyze Video:
  New Workflow Action" agora dá os campos.
- **Fix de navegação:** side-nav do `acoes-highlevel-cat05.html` dizia
  "10 ações" e os itens 09 e 10 apontavam pra âncora errada (`#a8` e
  `#a9`); agora diz 13 e aponta pra `#a9` e `#a10`.
- **Não aplicados:** 5 gatilhos do Slack, Register for Ticketed/RSVP
  Event, Payment Failed, Form Partially Completed (mesmos motivos de
  13/11).
- Nenhum gatilho ou ação novo foi publicado pela HighLevel entre 13/11 e
  14/11.
- `index.html`: 102 gatilhos · 185 ações · 287 painéis · 210 mockups;
  "Última atualização: 14 de novembro de 2026". `search-index.json` e
  `AUDIT-TABLE.md` regenerados; `validate-mockups.js` OK nas 30 páginas;
  `auto-refine.py --check` sem drift.
- ⚠ As rodadas de 12/11, 13/11 e esta seguem **sem merge na `main`** — o
  site publicado continua no estado de 14/09.

## 2026-11-13 — Content
**Checagem de novidades nativas: +4 gatilhos, 1 ação corrigida (282 → 286)**

Rotina automática comparou o guia contra o changelog oficial e a central
de ajuda da HighLevel. Detalhe, fontes e pendências em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-13--checagem-de-novidades-nativas).

- **Gatilhos novos (4):** Event Checked In (`guia-highlevel-cat03.html`
  G4) · Google Sheets — New Spreadsheet, New Spreadsheet Row, New
  Worksheet (`guia-highlevel-cat13.html` G4–G6).
- **Ação corrigida:** `acoes-highlevel-cat05.html` A2 passa de "AI Parse
  Image" pra **AI Analyze Image** (nome oficial), com os campos reais —
  Image URL, Prompt, Detail, Model — e sem o campo "Save Output to", que
  não existe na ação.
- **Não aplicados:** 5 gatilhos do Slack (nomes confirmados, mas sem
  categoria onde caibam e com filtros incompletos), Register for
  Ticketed/RSVP Event, AI Analyze Video, Payment Failed, Form Partially
  Completed.
- Nenhum item novo foi publicado pela HighLevel entre 12/11 e 13/11 — os
  5 itens acima eram pendências que ganharam fonte oficial.
- `index.html`: 102 gatilhos · 184 ações · 286 painéis · 210 mockups;
  "Última atualização: 13 de novembro de 2026". `search-index.json` e
  `AUDIT-TABLE.md` regenerados; `validate-mockups.js` OK nas 30 páginas;
  `auto-refine.py --check` sem drift.
- ⚠ Esta rodada e a de 12/11 seguem **sem merge na `main`** — o site
  publicado continua no estado de 14/09.

## 2026-11-12 — Content + Automation
**Checagem de novidades nativas: +11 gatilhos, +9 ações (262 → 282)**

Rotina automática comparou o guia contra o changelog oficial e a central
de ajuda da HighLevel. Detalhe completo, fontes e pendências em
[AUDIT.md](./AUDIT.md#-rodada-2026-11-12--checagem-de-novidades-nativas).

- **Gatilhos novos (11):** Association Created, Company Created, Company
  Changed (`guia-highlevel-cat01.html` G13–G15) · Event Registration
  (`cat03` G3) · Client Portal File Uploaded (`cat06` G13) · Estimates
  (`cat07` G11) · Viewed Product, Add to Cart, Product Review Submitted
  (`cat08` G4–G6) · Social Planner Posts (`cat10` G4) · Requested to Join
  Group (`cat11` G10).
- **Ações novas (9):** WhatsApp Typing Indicator, Add Internal Comment
  (`acoes-highlevel-cat02.html` A38–A39) · Router, Loop (`cat04` A23–A24)
  · AI Image Generation, AI Video Generation (`cat05` A11–A12) · Find
  Object Record, Find Company (`cat16` A10–A11) · Invoke Managed Agent
  (`cat17` A13).
- **Não aplicados** (sem nome/campos confirmados em fonte oficial):
  Register for Ticketed/RSVP Event, AI Analyze Video/Image, gatilhos
  premium de Google Sheets e Slack, Payment Failed, Form Partially
  Completed. Integrações de terceiros ficaram de fora (só nativos).
- 🐛 **Drift de contagem corrigido em 18 páginas** — hero-stat, meta
  tags e rodapé agora batem com o número real de blocos; cards da home
  idem.
- ⚠ **Processo:** as ~60 rodadas diárias entre 15/09 e 11/11 foram
  commitadas cada uma numa branch `claude/friendly-meitner-*` própria, a
  partir de um snapshot de 24/08, e nenhuma chegou à `main` — o site
  publicado ficou parado em 14/09. Esta rodada partiu da `main` atual e
  consolida, revalidando contra fonte oficial, o que aquelas rodadas
  tinham encontrado. Itens delas que não entraram: integrações de
  terceiros (Jotform, Browse AI, Mistral) e itens sem fonte localizável
  (Conversation SLA, Video Testimonial Received, "Invoked via API").
- `index.html`: 98 gatilhos · 184 ações · 282 painéis · 210 mockups;
  "Última atualização: 12 de novembro de 2026". `search-index.json` e
  `AUDIT-TABLE.md` regenerados; `validate-mockups.js` OK nas 30 páginas;
  `auto-refine.py --check` sem drift.

## 2026-09-14 — Content
**Reconcile Mistral AI removal with concurrent OpenRouter addition**

O PR que removeu a ação Mistral AI (abaixo) foi aberto a partir do
estado de 24/08, mas nesse meio-tempo a rodada de 31/08 (ver abaixo)
já tinha rodado direto na `main` e adicionado a ação **OpenRouter**
(A11) na mesma categoria (`acoes-highlevel-cat05.html`). Ao trazer a
`main` pra dentro desta branch antes de publicar, resolvido o conflito
mantendo as duas mudanças: Mistral removida, OpenRouter mantida.

- `acoes-highlevel-cat05.html` final: A1-A7 inalteradas, A8 Tradução
  com IA, A9 Decisor com IA, A10 OpenRouter (renumerada de A11) — 10
  ações reais na categoria. `configData` do mockup do Mistral (a8-1/2/3)
  removido; mockup e `configData` do OpenRouter preservados como a10-*.
- Totais finais depois da reconciliação: **87 gatilhos + 175 ações =
  262 entries** (o "174" logado no commit de remoção do Mistral e o
  "176" logado no commit do OpenRouter — abaixo — eram totais parciais,
  cada um sem ver a mudança do outro). Mockups interativos: 210.
  `index.html`, `search-index.json` e `AUDIT-TABLE.md` regenerados;
  `validate-mockups.js` confirma as 30 páginas OK.

## 2026-08-31 — Content
**Checagem de novidades nativas: +1 ação (OpenRouter) + fix de drift no cat05**

Rotina automática comparou o guia (87 gatilhos + 175 ações = 262 painéis)
contra `help.gohighlevel.com` e o changelog oficial da HighLevel em busca de
itens nativos lançados desde a rodada de 2026-08-24. Detalhe completo em
[AUDIT.md](./AUDIT.md#-rodada-2026-08-31--checagem-de-novidades-nativas).

- **Ação — OpenRouter (Generate Response)** (`acoes-highlevel-cat05.html`
  A11): conecta o workflow a mais de 300 modelos de IA via API key própria
  da OpenRouter — Connect OpenRouter, Model Selection, System Prompt,
  Prompt, Temperature/Max Tokens/Output Format. Resolve o candidato
  pendente desde 2026-07-29.
- 🐛 **Fix de drift pré-existente**: `acoes-highlevel-cat05.html` já tinha
  10 ações reais no HTML (não 8) desde que A9/AI Translate e A10/AI
  Decision Maker foram implementadas numa rodada passada — hero-stat,
  section label, meta tags e rodapé da própria página nunca foram
  atualizados, e o card da categoria em `index.html` ainda dizia "7 ações".
  `search-index.json` sempre esteve correto (gerado varrendo o HTML real),
  então o total do site nunca esteve errado — só os labels manuais dentro
  da página e o card da home. Corrigido junto com a adição da A11, agora
  todos os lugares dizem 11. Também corrigida uma tag `<a>` mal-fechada no
  side-nav (item 08 aninhava o item 09 dentro do próprio link).
- 9 candidatos encontrados mas **não aplicados** (campos exatos ainda sem
  confirmação): Calendly e HubSpot (achados novos), Basecamp (achado novo,
  sem campo nenhum ainda), Browse AI, Manus, Monday.com, Jira, Linear (25
  itens), Housecall Pro, Apify (Browse AI/Monday/Jira/Linear/Housecall Pro
  com mais detalhe de contagem que na rodada anterior, mas ainda sem schema
  de campo item-a-item).
- Totais atualizados: **87 gatilhos + 176 ações = 263 painéis** (mockups
  interativos: 210 → 211). `index.html`: data de "Última atualização"
  recontada para hoje.

## 2026-09-14 — Content
**Add tutorial video to Update Conversation AI Bot and Status action (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição da ação
  **Atualizar Bot de IA e Status (Update Conversation AI Bot and
  Status)** · `acoes-highlevel-cat05.html` A7, a pedido do usuário.

## 2026-09-14 — Content
**Add tutorial video to Order Submitted trigger (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Ordem Submetida (Order Submitted)** ·
  `guia-highlevel-cat07.html` G4, a pedido do usuário.

## 2026-09-14 — Content
**Add tutorial video to Order Form Submission trigger (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Ordem em Formulário (Order Form Submission)** ·
  `guia-highlevel-cat07.html` G3, a pedido do usuário.

## 2026-09-14 — Content
**Remove Mistral AI action from cat05 (requested)**

- Removida a ação **Mistral AI** (`acoes-highlevel-cat05.html`, era A8:
  Create Chat Completion / Create Embeddings / Analyze Image) a pedido
  do usuário. Ações seguintes renumeradas (A9 Tradução com IA → A8,
  A10 Decisor com IA → A9) — sidebar, hero-stats, footer, meta tags e
  `configData` do mockup atualizados. De quebra, corrigido um bug de
  markup pré-existente na sidebar (o link "Mistral AI" tinha uma tag
  `<a>` nunca fechada, que engolia os dois links seguintes).
- Contagem real da categoria corrigida de 7 pra 9 ações (o "7" no
  `index.html` já estava desatualizado desde antes desta rodada — nunca
  tinha sido corrigido depois que Tradução com IA/Decisor com IA foram
  adicionadas em 10/08).
- Totais atualizados: **87 gatilhos + 174 ações = 261 entries**.
  `search-index.json` e `AUDIT-TABLE.md` regenerados via
  `auto-refine.py` / `build-audit.py`; `validate-mockups.js` confirma as
  30 páginas OK.

## 2026-09-14 — Content + Automation
**Checagem de novidades nativas (sem novo total)**

Rotina automática comparou o guia (87 gatilhos + 175 ações = 262 painéis)
contra o changelog oficial da HighLevel em busca de itens nativos
lançados desde a rodada de 2026-08-24. Detalhe completo em
[AUDIT.md](./AUDIT.md#-rodada-2026-09-14--checagem-de-novidades-nativas).

- `help.gohighlevel.com` e `ideas.gohighlevel.com` continuam bloqueados
  por egress direto neste ambiente; a checagem via WebSearch não
  conseguiu isolar resultados por data desta vez, então nenhum item foi
  confirmado como lançado especificamente depois de 24/08.
- Nenhum gatilho/ação novo aplicado — nada encontrado com confiança
  suficiente (nome + campos exatos) pra virar mockup fiel.
- 2 novos candidatos encontrados (não aplicados, precisam de validação
  humana): **Typeform** e **Calendly** — ambas já são integrações
  nativas reais do HighLevel mas hoje só aparecem no guia como exemplos
  genéricos de webhook, sem gatilho/ação dedicados.
- Candidato **Linear** (pendente desde 24/08) ganhou mais detalhe: 12
  gatilhos + 13 ações confirmados por doc oficial, mas ainda sem os 25
  nomes exatos — segue precisando de rodada dedicada.
- Achado de possível rename: nossa ação "Outbound Webhook (Slack)"
  (`acoes-highlevel-cat02.html` A3) pode já corresponder ao Slack nativo
  anunciado no changelog de "Premium Triggers & Actions" (mesma leva do
  Google Sheets, que já está documentado como nativo) — precisa de
  confirmação humana antes de renomear, já que isso afeta a busca da
  ação no builder.
- `index.html`: data de "Última atualização" recontada para hoje.
  Nenhuma contagem mudou.

## 2026-08-24 — Deploy
**SEO audit + fix: duplicate titles/descriptions, missing canonicals, stale sitemap**

Requested SEO pass on the live site (`guia.magneticflows.com`). Found and fixed:

- **Duplicate title + meta description on 16 of 17 Ações pages.** Every
  category page from `acoes-highlevel-cat01.html` through `cat14.html`
  (plus `cat16`/`cat17`) shared the exact same `<title>` ("Ações do
  HighLevel — Guia Magnetic Funnels") and the exact same description —
  which described **Contact triggers**, not the actions on that page. Google
  treats near-duplicate title/description across 16 URLs as duplicate
  content and tends to index only one of them. Wrote a unique, accurate
  title + description + keywords + OG/Twitter tags for each of the 16
  pages, based on that page's real category and action count.
  `acoes-highlevel-cat15.html` already had unique content; only its stale
  "Parte 15/15" was corrected to "Parte 15/17" (17 Ações categories exist
  now).
- **No `<link rel="canonical">` anywhere.** Added one to all 31 pages
  (30 category pages + `index.html`), pointing at
  `https://guia.magneticflows.com/<page>`. This also backstops the
  duplicate-content issue above going forward.
- **Sitemap missing 4 pages.** `sitemap.xml` had 27 `<loc>` entries; the
  4 pages added in the 2026-08-10 round (`guia-highlevel-cat13.html`,
  `acoes-highlevel-cat15/16/17.html`) were never added. Fixed — now 31/31.
- **Stale "Parte NN/12" denominator on all 12 original Gatilhos pages.**
  `guia-highlevel-cat13.html` (added 2026-07-29) correctly says "13/13",
  but cat01–cat12 still said "/12" in their description/OG/Twitter tags.
  Corrected to "/13" across all 12.

Not done yet (needs a decision, not code): `og:image` — no page has one,
so link previews on social/WhatsApp show no image. Needs a real image
asset before it can be added. Also skipped: JSON-LD structured data —
lower priority, no blocker, can follow in a later round.

No trigger/action content changed — this is metadata/deploy-surface only.
`build-search-index.py` confirms 262 entries unchanged; `auto-refine.py
--check` reports 0 drift.
## 2026-08-24 — Content
**Add tutorial video to Appointment Status trigger (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Status de Compromisso (Appointment Status)** ·
  `guia-highlevel-cat03.html` G1, a pedido do usuário.

## 2026-08-24 — Content
**Add tutorial videos to 2 Pipeline/Opportunity triggers (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Mudança de Estágio no Pipeline (Pipeline Stage Changed)** ·
  `guia-highlevel-cat04.html` G4, a pedido do usuário.
- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Mudança de Status em Oportunidade (Opportunity Status Changed)** ·
  `guia-highlevel-cat04.html` G3, a pedido do usuário.

## 2026-08-24 — Content + Automation
**Checagem de novidades nativas + fix de bug no auto-refine**

Rotina automática comparou o guia (87 gatilhos + 175 ações = 262 painéis)
contra o changelog oficial da HighLevel em busca de itens nativos lançados
desde a rodada de 2026-08-10. Detalhe completo em [AUDIT.md](./AUDIT.md#-rodada-2026-08-24--checagem-de-novidades-nativas).

- **AI Agent** (`acoes-highlevel-cat05.html` A6): seletor de modelo agora
  também traz Anthropic e Google, além de OpenAI — campos **Model
  Provider** e **Reasoning Effort** adicionados ao painel e ao mockup.
- **Eventos de Email** (`guia-highlevel-cat02.html` G3): nota sobre o novo
  **Message ID** disponível como custom value no Send Webhook.
- Nenhuma das duas muda a contagem total (são enhancements a itens já
  existentes, não itens novos).
- 6 candidatos novos encontrados mas **não aplicados** — precisam de
  validação humana de campos antes de virar mockup: Badge Issued
  (gatilho), Monday.com, Jira, Linear (25 itens), Housecall Pro, Apify.
- 🐛 **Fix**: `scripts/auto-refine.py` tinha a lista `HAND_CRAFTED`
  desatualizada — não protegia `guia-highlevel-cat13.html` nem
  `acoes-highlevel-cat15/16/17.html`. Rodar o refine nelas destruía o
  `configData` de vários nós (colapsava painéis ricos pra 1 campo
  genérico). Corrigido antes que a rotina semanal abrisse um PR
  corrompendo essas 4 páginas.
- `index.html`: data de "Última atualização" recontada para hoje.

## 2026-08-10 — Content
**Fechamento do gap contra o painel real de Actions: +45 ações, 2 categorias novas**

Auditoria da lista completa do painel de Actions da UI real contra o ebook
encontrou 45 ações faltantes. Todas adicionadas:

- **cat01 Contatos** +2: Mesclar Contato, Verificação de Email
- **cat02 Comunicação** +8: Messenger/IG/TikTok Interativos, Live Chat,
  RCS (interativa + simples), Registrar Ligação Externa, Bot de Agendamento
  Conversation AI. Rename: GMB Confirmation → GMB Messaging
- **cat04 Interno** +1: Drip (liberação em lotes)
- **cat05 IA** +2 e renames: AI Translate, AI Decision Maker;
  Summarize Conversation → AI Summarize; AI Classify → AI Intent Detection
- **cat06 Agendamentos** +1: Gerar Link de Agendamento Único
- **cat07 Oportunidades** +2: Buscar Oportunidade, Remover Dono
- **cat08 Pagamentos** +4: Cobrança Única Stripe, Enviar Estimate,
  Docs & Contratos, Invoice Recorrente
- **cat09 Marketing** +3: Add ao Google Analytics, Add ao Google Ads,
  Relatório de Auditoria de Marketing
- **cat10 Afiliados**: a4/a5 substituídas (Approve/Pay Commission não
  existem no painel) por Adicionar Leads a um Afiliado e Venda Manual
- **cat13 Comunidades** +1: Notificação Push Inteligente
- **NOVA acoes-highlevel-cat16.html** · Objetos & Empresas (9): Custom
  Objects (3), Companies (3), Associations (3, uma em beta)
- **NOVA acoes-highlevel-cat17.html** · Bots & Agentes (12): fluxo interno
  do Conversation AI Bot (9), Eliza (2), Agent Studio (1)

Totais: 87 gatilhos + 175 ações = 262 painéis · 30 páginas · validador OK.

## 2026-08-03 — Content
**Add tutorial video to Contact DND trigger (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Contato Ativou DND (Contact DND)** · `guia-highlevel-cat01.html` G3,
  a pedido do usuário.

## 2026-08-03 — Content
**Add 3 native WhatsApp actions found missing (requested)**

User cross-checked the real HighLevel action list (screenshot of the
"Communication" category) against the guide and flagged 3 native WhatsApp
actions we didn't have yet:

- **Ação — WhatsApp: Verificar Janela de Atendimento (WhatsApp Customer
  Service Window Check)** · `acoes-highlevel-cat02.html` A27. Checks if the
  24h customer-service window is open for a number; branches the workflow
  into Open (free-form messages, no extra cost) / Closed (only approved
  templates). [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000003533-workflow-action-whatsapp-customer-service-window-check)
- **Ação — WhatsApp: Enviar Flow (WhatsApp: Send Flows)** · A28. Sends a
  Meta WhatsApp Flow (in-app guided form/booking) — only works inside the
  Open branch of A27, not supported on COEX integrations. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000003720-whatsapp-flows-in-app-appointment-booking)
- **Ação — WhatsApp: Mídia (WhatsApp Media)** · A29. Sends image/video/
  audio/document with optional caption (not for audio); only within the
  24h window; documented Meta size/type limits per media type. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000005235-how-to-send-whatsapp-media-images-videos-audio-document-via-workflow)
- Totais reais agora: **87 gatilhos + 126 ações = 213 entries**
  (`search-index.json` e `AUDIT-TABLE.md` regenerados); `index.html`
  atualizado (cat02: 26→29 ações; hero-stats, tab-count, section-label e
  "Mockups interativos" — 203→206 — recontados).

## 2026-08-03 — Content
**Add tutorial video to Contact Changed trigger (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Alterações no Contato (Contact Changed)** · `guia-highlevel-cat01.html`
  G2, a pedido do usuário.

## 2026-08-03 — Deploy
**Update trial CTA link across the whole guide (requested)**

- Replaced `https://magneticflows.com/30-dias` with the correct affiliate
  link `https://www.gohighlevel.com/highlevel-bootcamp?fp_ref=dantasghl`
  in all 117 occurrences across every page (sidebar CTA, footer CTA, hero
  CTA) — 28 category pages + `index.html`.

## 2026-08-03 — Content
**Add tutorial video to Contact Created trigger (requested)**

- Vídeo tutorial incorporado logo abaixo da descrição do gatilho
  **Criação de Contato (Contact Created)** · `guia-highlevel-cat01.html` G1,
  a pedido do usuário.

## 2026-08-03 — Content
**Add WhatsApp Interactive Messages action (requested) + tutorial video**

- **Ação — Mensagens Interativas do WhatsApp (WhatsApp Interactive Messages)**
  · `acoes-highlevel-cat02.html` A26. Nova ação nativa que envia mensagens
  interativas via API oficial do WhatsApp (Meta) — diferente da já
  existente "WhatsApp Oficial" (A12), que só manda templates estáticos.
  Suporta 4 tipos: Interactive Reply Buttons (até 3 botões), List Message,
  Location Message e Contact Message.
  [Doc oficial](https://help.gohighlevel.com/support/solutions/articles/155000006082-interactive-whatsapp-messages)
- Vídeo tutorial incorporado logo abaixo da descrição da ação (a pedido do
  usuário).
- 🐛 Fix de drift: "Mockups interativos" no `index.html` estava parado em
  42 há várias rodadas de crescimento de conteúdo; recontado
  programaticamente (`.ghl-mockup` por arquivo) e corrigido pra **203**.
- Totais reais agora: **87 gatilhos + 123 ações = 210 entries**
  (`search-index.json` e `AUDIT-TABLE.md` regenerados); `index.html`
  atualizado (cat02: 25→26 ações; hero-stats, tab-count e section-label
  batendo com o conteúdo real).

## 2026-07-29 — Content
**Add AI Studio Form Submitted as its own trigger (requested)**

The earlier round today treated "AI Studio Form Submitted" as a filter
note on the existing Form Submitted trigger (G5) instead of a separate
entry. On request, added it as a full standalone trigger instead:

- **Gatilho — AI Studio — Formulário Enviado (AI Studio Form Submitted)**
  · `guia-highlevel-cat02.html` G22, new "AI Studio" sidebar section.
  Same underlying Form Submitted engine, applied to forms embedded in an
  AI Studio site, with its own `Domain` / `External Form` filters (both
  required — a site can have more than one AI Studio domain/form). The
  filter note added earlier on G5 stays as a cross-reference. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000007599-connect-forms-and-calendars-in-ai-studio)
- Sidebar, hero-stats, footer, `index.html` (Eventos card + aggregate
  totals), `search-index.json` and `AUDIT-TABLE.md` updated.
- Totals now: **87 gatilhos, 122 ações, 209 entries**.

## 2026-07-29 — Content
**Check for new native GHL triggers/actions + fix count drift across 4 files**

Routine check against `help.gohighlevel.com` and `ideas.gohighlevel.com` for
native workflow items released since the 2026-07-10 round.

- **Ação — Conceder Pontos na Classificação (Grant Community Group Leaderboard
  Points)** · cat13 A7. Soma pontos ao leaderboard de um grupo da comunidade —
  diferente da A5 (Assign Leaderboard Level), que seta o nível direto. Não
  concede pontos se o contato não for membro do grupo. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000004080-gamification-leaderboard-triggers-and-actions-for-community-groups)
- **Ação — Mistral AI (Create Chat Completion / Create Embeddings / Analyze
  Image)** · cat05 A8. Native Beta integration — connects Mistral language,
  embedding and vision models to workflows using the user's own Mistral API
  key. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000007779-mistral-ai-workflow-actions)
- **Gatilho — Form Submitted**: documented the `Domain` / `External Form`
  filters used when the connected form lives on an AI Studio site (the "AI
  Studio Form Submitted" changelog item is the same native trigger, not a
  separate one — added as a filter note on `guia-highlevel-cat02.html` G5
  instead of a duplicate entry).
- **Rename** — our "AI Extract Info" → official doc now says **"AI Extract
  Data"** (same action, confirmed rename, flagged since the 2026-07-10
  audit). Tagged Premium per official doc (per-execution charge).
- **Count drift fixed** (found while auditing, not new HL features):
  - `index.html` tab-counts / section-labels still said 84 gatilhos / 117
    ações while hero-stats already said 86 / 120 (drift from the
    2026-07-20/21 commits that updated hero-stats but not these).
  - `acoes-highlevel-cat05.html` had three different action counts on one
    page (side-nav said 5, hero-desc said 7, hero-stat-num said 6) — the
    Update Conversation AI Bot and Status action (07-20) never got the
    counter bumped everywhere.
  - `acoes-highlevel-cat07.html` side-nav/hero said 9 ações while the page
    actually has 11 blocks — the Remove Followers action (07-21) had the
    same partial-update bug.
  - `CHANGELOG.md` was missing entries for both of those commits — backfilled
    below.
- Totals now: **86 gatilhos, 122 ações, 208 entries** — `search-index.json`
  and `AUDIT-TABLE.md` regenerated, `validate-mockups.js` run against all 28
  pages.
- **Found, not applied** (need a human to confirm exact fields before adding
  full mockups): **Browse AI** (1 trigger "New Completed Task" + 4 actions:
  Run Task, Bulk Run Tasks, Get Task, Get Bulk Run — all premium, own API
  key), **OpenRouter** actions/triggers, **Manus** actions/triggers. See
  `AUDIT.md` for links.

## 2026-07-21 — Content
**Add Remove Followers from Opportunity as cat07 A11**

*(Backfilled — this shipped in commit `2140ed4` without a changelog entry.)*

Companion to A10 (Add Followers): removes specific users — or all at once
via the Remove All Followers toggle — from the opportunity's follower list.
The specific-users picker is shown disabled while the toggle is ON, matching
the real panel behavior. Requires an opportunity in context; skipped
otherwise. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000004757-workflow-action-remove-followers-from-opportunity)

Sidebar, configData, index (120 ações / 206 painéis / cat07 card 11), meta
descriptions, search-index.json (206 entries) and AUDIT-TABLE updated at the
time. (The page's own hero/side-nav counters were left stale at 9 — fixed in
the 2026-07-29 round above.)

## 2026-07-20 — Content
**Add Update Conversation AI Bot and Status as cat05 A6/A7**

*(Backfilled — this shipped in commit `86099b3` without a changelog entry.)*

The per-contact Conversation AI bot control action was missing from the
ebook. Added to cat05 (AI actions) as an A6 (renumbered to A7 after a rebase
folded in a parallel session's AI Agent addition), "Atualizar Bot de IA e
Status" / "Update Conversation AI Bot and Status", verified against the
official doc. Covers the Conversation AI Bot dropdown, Bot Status
(Active/Inactive, per contact not global) and the conditional Sleep Timer.
[Official doc](https://help.gohighlevel.com/support/solutions/articles/155000003821-workflow-action-update-conversation-ai-bot-and-status)

Sidebar, hero description, index card, hero totals, meta descriptions and
AUDIT-TABLE were updated at the time. (The page's own hero/side-nav counters
were left stale at 5/6 — fixed in the 2026-07-29 round above.)

## 2026-07-10 — Content
**Document all 8 Wait action parameters + fix orphaned duplicate markup (requested)**

- `acoes-highlevel-cat04.html` A2 (Wait): the HL config panel only documented
  3 of the 8 real `Wait Type` modes (Time Delay, Wait Until Event, Wait
  Until Date). Rewrote it to cover all 8: Wait For (Time Delay), Wait
  Until (Date/Time), Recurring Schedule, Wait for Appointment/Booking/
  Invoice, Wait for Contact Reply (incl. User Replied + Live Chat
  channels), Wait for Event, Wait for Opportunity, Wait for Review
  Request — plus the general Resume On / Overall Timeout / Advance
  Window settings that apply regardless of mode.
  [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000002470-workflow-action-wait)
- Found and removed ~90 lines of orphaned duplicate mockup markup that
  had been left inside this same block from an earlier edit — unmatched
  closing `</div>` tags meant the DOM balanced to -4 at one point (browsers
  silently tolerate this, so `validate-mockups.js` never caught it, but it
  was dead/duplicate content sitting in the page).

## 2026-07-10 — Content
**Add User Replied trigger (requested)**

- Added **User Replied** trigger (`guia-highlevel-cat02.html` G21) — native
  trigger that fires when a team member/user (not the customer) replies
  to a contact, the opposite of Customer Replied. Filters: Reply Channel,
  Specific User, Assigned User. Confirmed via HighLevel's official
  changelog: [Workflow Trigger: User Replied](https://ideas.gohighlevel.com/changelog/workflow-trigger-user-replied).
  This was flagged as a pending candidate in the previous entry below and
  applied now on user request.
- Totals now: **79 gatilhos, 112 ações, 191 entries** — `search-index.json`
  and `AUDIT-TABLE.md` regenerated, all 26 pages pass validate-mockups.js.

## 2026-07-10 — Content
**Add 3 new native HighLevel workflow items + fix stale counts across the guide**

- **Inbound Email** trigger added (`guia-highlevel-cat02.html` G20) — native
  trigger for cold/warm inbound emails to a connected mailbox, distinct from
  Customer Replied and Email Events. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000007650-workflow-trigger-inbound-email)
- **Custom Code** action added (`acoes-highlevel-cat03.html` A5) — native
  JavaScript action (Input Data, Test your Code, AI-Powered Code
  Generation), distinct from Custom API Call. [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000002253-workflow-action-custom-code)
- **AI Agent** action added (`acoes-highlevel-cat05.html` A6) — new
  autonomous multi-step Workflow AI action (Premium). [Official doc](https://help.gohighlevel.com/support/solutions/articles/155000007600-workflow-action-ai-agent)
- Fixed count drift found while auditing: `search-index.json` hadn't been
  regenerated since the previous round's Scheduler + Add Followers
  additions (was reporting 185 instead of 187); `index.html` tab-counts
  and section-labels still said 76/109 while hero-stats said 77/110;
  `acoes-highlevel-cat03.html`'s side-nav/hero-stats were missing A4 (Send
  Conversion Event) entirely.
- All totals now match the real HTML content: **78 gatilhos, 112 ações,
  190 entries** — `search-index.json` and `AUDIT-TABLE.md` regenerated,
  homepage last-updated date added to the footer.
- See `AUDIT.md` for 6 additional candidate native items (AI Decision
  Maker, User Replied, Client Portal File Uploaded, 3 new Communities
  triggers, AI Translate, Update Conversation AI Bot and Status) found
  but not yet applied — pending human confirmation of exact fields.


## 2026-07-10 — Content
**Add 14 new native GHL triggers/actions: Communities, Google Integrations, AI Agent**

- **cat11 · Comunidades** — 4 new triggers added (g6–g9):
  Registrado em Evento do Grupo, Solicitação de Entrada Rejeitada,
  Nova Publicação no Grupo, Novo Comentário no Grupo.
  Counter: 5 → 9 gatilhos. New sidebar section "Engajamento".
- **cat05 · Workflow AI** — 1 new action added (a6):
  Agente de IA (AI Agent) with full interactive mockup.
  Counter: 5 → 6 ações.
- **cat12 · Certificados (Gatilhos)** — breadcrumb/nav updated: 12/12 → 12/13.
  Next nav now points to new cat13.
- **cat14 · Certificados (Ações)** — breadcrumb/nav updated: 14/14 → 14/15.
  Next nav now points to new cat15.
- **NEW: guia-highlevel-cat13.html** — Google Integrações (Gatilhos):
  3 new LC Premium triggers (g1–g3): Contato Google Criado,
  Novo Grupo de Contatos Google, Resposta em Formulário Google.
  Each with interactive mockup + static HL config panel.
- **NEW: acoes-highlevel-cat15.html** — Google Integrações (Ações):
  6 new LC Premium actions (a1–a6): Criar, Atualizar, Buscar,
  Buscar ou Criar Contato Google, Criar Grupo Google,
  Adicionar a Grupos Google. Interactive mockups for a4 and a6.
- **index.html** — stats updated: 76→83 gatilhos, 109→116 ações,
  185→199 painéis, 31→37 mockups. Tabs updated to 13 cat / 15 cat.
  New cards for cat13 and cat15. "Última atualização: 10 de julho de 2026."
- **search-index.json** — 14 new entries added. Total: 185 → 199.

## 2026-06-08 — Content
**Replace generic 'Configurar conforme necessidade' fallback with realistic params**
([8fd206c](../../commit/8fd206c))

- 89 nodes carrying the generic fallback got specific HighLevel field sets:
  Voicemail (Slydial drop), FB/IG Messenger (PSID + Public Reply),
  Webhook da Hotmart, "Tag Added · X" with extracted tag, "48h antes da
  consulta" → Custom Date Field + Timing, Opportunity Won/Status Changed,
  GMB Message Received, Campaign Blast, and ~20 others.
- 47 nodes got specific params; 42 had the lone bad param removed.
- 21 files updated, configData click panels regenerated.

## 2026-06-05 — Automation
**Add weekly auto-refine routine for mockups**
([f6e2da7](../../commit/f6e2da7))

- `scripts/auto-refine.py`: idempotent script that consolidates the
  mechanical refinements (label standardization, filter header
  normalization, Slack → Webhook, trigger-type specification, placeholder
  cleanup, configData regen). Run with `--check` for CI.
- `.github/workflows/weekly-refine.yml`: cron every Monday 09:00 BRT,
  opens a PR if drift is detected.
- `scripts/README.md`: documents the routine.
- Cleaned a non-idempotent "Template padrão da subconta da subconta…"
  suffix that was growing across 14 files.

## 2026-06-05 — Content
**Specify trigger node types (Trigger · X) across all category mockups**
([ac46b36](../../commit/ac46b36))

- 148 trigger nodes now show their specific trigger name in the type label
  (e.g., `Trigger · Inbound Webhook`, `Trigger · Form Submitted`) instead
  of the generic `Trigger`.
- 492 configData click-panel entries regenerated so the popup header
  reflects the specific trigger.

## 2026-06-05 — Content
**Replace generic placeholder values with realistic merge-field content**
([f477f70](../../commit/f477f70))

- 610 placeholders swapped for realistic content using `{{contact.first_name}}`
  and friends. Examples:
  - "Conteúdo da notificação" → "Lead {{contact.first_name}} pronto pra atendimento"
  - "Detalhes da tarefa" → "Confirmar próximos passos com {{contact.first_name}}"
  - "sender@empresa.com.br" → "lucas@magneticflows.com.br"

## 2026-06-05 — Content
**Standardize node icons to match action type across all category pages**
([89ad953](../../commit/89ad953))

- 69 mockup-node icons re-mapped: Send Email → @, Wait → ⏱, Set Event
  Date → 📅, Webhook → ↗, AI → 🤖, Task → ✓, Slack-as-Webhook → ↗,
  Remove from Workflows → ⊘, etc. Each icon class now matches the action
  being illustrated.

## 2026-06-05 — Content
**Enrich empty mockup nodes + regenerate form-style click panels everywhere**
([350f19b](../../commit/350f19b))

- 384 workflow nodes that had empty or sparse bodies received realistic
  HighLevel field sets per action type (Send Email gets From/Subject/
  Template; Internal Notification gets User/Type/Message; Wait gets
  Wait Type/Duration; etc.).
- 492 configData entries regenerated so the click panel mirrors the
  enriched visible nodes.

## 2026-06-04 — Content
**Generate form-style click panels from visible node params for all categories**
([46d15cc](../../commit/46d15cc))

- Auto-extracted every workflow node's visible parameters and rebuilt
  every file's configData JS object so the click-to-expand panel mirrors
  the real HighLevel action form (labels + filled values, dropdowns ▾,
  opt-chips for multi-select, 🟢/⚪ toggles).
- 134 entries generated across 19 files; 6 files preserved.

## 2026-06-04 — Content
**Apply HighLevel UI fidelity improvements to all 25 remaining category pages**
([44eaee3](../../commit/44eaee3))

- CSS: trigger purple stripe + gradient header, gear/menu hover
  controls, "+"-on-connector button.
- ~480 `<div class="ghl-node-controls">` injections so every node shows
  Settings (⚙) and More (⋮) on hover.
- ~50 filter headers standardized to "Filters".
- ~440 Portuguese category labels translated to real HL action names.
- ~37 `<div class="config-desc">` documentation paragraphs removed.
- 9 `Slack Message` instances converted to `Outbound Webhook (Slack)`.

## 2026-06-04 — Content
**Replace descriptive text with real form values across all 43 click panels (cat01)**
([8c579dd](../../commit/8c579dd))

- Rewrote every node's click-to-expand panel in cat01 (the gold
  standard) so each section shows the actual filled value
  ("lucas@empresa.com.br" with ▾ dropdown indicator, tag chips for
  multi-select, 🟢 ON / ⚪ OFF for toggles) instead of help text.
- Removed duplicate g12-1..g12-4 entries.

## 2026-06-03 — Content
**Show real values (not help text) in click-to-expand panel for G1 nodes**
([a846d0e](../../commit/a846d0e))

- Initial pilot of the click-panel refactor on G1's four nodes (trigger
  + Send Email + Assign to User + Internal Notification). Set the
  pattern used across all later refactors.

## 2026-06-03 — Content
**Audit and align mockup actions to real HighLevel UI**
([a03a053](../../commit/a03a053))

- Cross-checked every action node in cat01's 12 mockups against the
  real HighLevel action panels: Slack Message → Outbound Webhook,
  added missing required fields (Subject, From Email, Message), fixed
  Update Opportunity / Wait / Set Event Date / If/Else / Outbound
  Webhook / Remove from Workflows / Add Contact Tag structures, plus
  standardized action type labels from PT category names to the real
  HL action names.

## 2026-06-03 — Content
**Improve workflow mockup visual fidelity to HighLevel Advanced Builder**
([023afe8](../../commit/023afe8))

- Added the "+" connector button, hover controls on each node (gear +
  three-dot menu), purple left stripe on triggers with a subtle
  gradient header. Applied to all 43 nodes in cat01.

## 2026-06-03 — Content
**Standardize trigger panel headers and add missing G11 fields**
([2a950ff](../../commit/2a950ff))

- Normalized all 12 trigger-panel section headers ("Filters · AND
  logic" → "Filters") to match the real HL UI.
- Added the missing `When` (Before/After) dropdown and `Number of Days`
  input to the Task Reminder (G11) panel.

## 2026-06-03 — Hotfix
**Clean orphan mockup content + refine G1 trigger panel**
([c0b7bee](../../commit/c0b7bee))

- Removed two blocks of stale duplicate mockup HTML that earlier edits
  had left behind inside G1 and inside the footer (the G12 leftover
  was breaking the footer layout).
- Added the `Created via Source` filter row to the Contact Created
  (G1) panel.

## 2026-06-02 — Automation
**Auto-enable Pages in workflow**
([9bf41b8](../../commit/9bf41b8))

- `actions/configure-pages@v5` now uses `enablement: true` so the
  workflow can create the Pages site on demand. First run had failed
  because Pages wasn't enabled at trigger time.

## 2026-06-01 — Deploy
**Add GitHub Pages workflow and CNAME for guia.magneticflows.com**
([485b968](../../commit/485b968))

- `.github/workflows/pages.yml`: publishes `deploy-highlevel/` to
  GitHub Pages on push to `main`.
- `deploy-highlevel/CNAME` → `guia.magneticflows.com`.

## 2026-05-27 — Initial
**Add deploy-highlevel v3: HighLevel PT-BR guide static site**
([263fe1b](../../commit/263fe1b))

- Index + 12 trigger category pages (74 gatilhos) + 14 action category
  pages (107 ações) + 181 HighLevel panels + 28 interactive mockups.
