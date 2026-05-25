# Diagnóstico do Ecossistema Inova — Estado real x documentado

> Data: 11/05/2026  
> Escopo: `inova-api`, `inova-adm`, `inova-app`, `inova-worker-app`, `inova-portal`  
> Premissa de cliente: Gilson decidiu **não desenvolver** mais o `inova-diagnosis`/`inova-quiz` e quer redirecionar esse "orçamento" para fechar o core (cadastro → planejamento → execução).
> Objetivo deste documento: oferecer uma base honesta do que está pronto, parcial, abandonado ou nunca começou, para a próxima conversa com Gilson.

---

## 0. TL;DR — leitura de 2 minutos

O **núcleo operacional está muito mais maduro do que a documentação sugere**. Há gaps claros, mas eles são localizados e nomeáveis. Resumo bruto:

| Sistema | Núcleo do escopo | Veredito |
|---|---|---|
| **inova-api** | Toda a API REST do ecossistema | **80% pronto.** Falta: completar `Equipment.create/editMany` e `EquipmentModel.create/editMany` (4 funções deixadas como `throw new Error('not yet fully implemented')`), faltam endpoints de foto de execução de WO e dashboard agregado para o adm. Riscos sérios de segurança em `/scripts/*` (3 endpoints públicos destrutivos), `inova.pem` e `api.zip` versionados. |
| **inova-adm** | Planejamento + Programação + OS + Anomalias + Usuários | **Pronto** no caminho crítico. Pendências: tela de Dashboard `/` ainda é 100% dummy; **Materiais** e **Configurações** são UIs estáticas; falta fluxo "Esqueci minha senha"; muita doc desatualizada. |
| **inova-app** | Cadastros offline-first (empresa, layout, modelos, equipamentos, materiais, workers, lookups) | **Pronto** no caminho crítico (a Fase 6 do offline-first foi marcada como concluída em 11/05). Pendências: 4 fluxos ainda chamam API direta (`equipment-edit`, `model-edit`, ServiceRegistrationSheet, ServiceModelRegistrationSheet), telas legadas (signup, forgot-password) chamam endpoints removidos, 3 chaves de SecureStore conflitantes para token, ~10 tipos de lookup sem UI na aba "Geral", blocos "Operação" e "Relatórios" da home nunca implementados. |
| **inova-worker-app** | Login + listagem `GET /work-order/worker/me` + execução de OS + relato de anomalia + pause/resume | **Pronto para campo no fluxo de OS-de-1-serviço.** Gap real: tela `route/[routeId]` não navega para cada serviço da rota — então para OS-em-rota com múltiplos serviços o worker fica preso. Sem offline support. `console.log` que vaza senha no AuthContext. |
| **inova-portal** | 22 PDFs em 3 módulos + login Admin/Worker | **Pronto** como repositório de tutoriais. Sem dívida. |

**Diagnóstico/Quiz:** apenas resquícios no backend (módulo `quiz` + model `QuizSubmission` + migração `20260417145202_add_quiz_submissions` + CRM completo no schema). Zero referência nos 4 frontends. Decisão: arrancar do API ou deixar dormente.

**Veredito global:** o ecossistema está mais perto da entrega do que parece. O risco maior **não é** o tamanho do que falta, é a **dívida de limpeza** e a **dessincronização entre código e documentação** — o time perdeu visão do que está realmente pronto.

---

## 1. Decisão sobre inova-diagnosis / inova-quiz

### O que existe hoje
- **inova-diagnosis** e **inova-quiz** **não estão presentes** no `current-workspace`. Só sobreviveram as docs `INOVA-DIAGNOSIS.md` espalhadas pelos repositórios.
- No **inova-api**, sobrou:
  - `src/modules/quiz/` (controller + service)
  - Model `QuizSubmission` (`schema.prisma:1333-1391`) com toda infraestrutura de CRM: `assignedTo`, UTM, `QuizLeadStatus` enum (`NEW/CONTACTED/IN_NEGOTIATION/WON/LOST`), `QuizProfile` enum (`MADURO/EM_EVOLUCAO/REATIVO/CRITICO`)
  - Migração `20260417145202_add_quiz_submissions`
- Nos 4 frontends: **zero referências** a `diagnos`, `quiz`, `diagnóstico`.

### Recomendação
- **Decidir com Gilson** se a infraestrutura de quiz no backend fica dormente (custo zero) ou se devemos arrancar. Como o módulo está isolado, manter dormente custa muito pouco.
- **Não mexer no schema** se houver risco de já existirem leads salvos em produção.

---

## 2. Cross-check: feature documentada x implementada

Esta é a tabela mais importante deste documento. Ela compara o que cada doc descreve (escopo prometido) com o que realmente existe no código.

### 2.1 inova-api

| Feature na doc | Estado real | Onde |
|---|---|---|
| `POST /auth/worker/login`, `POST /auth/worker/first-access` | **Pronto** | `src/modules/worker/controllers/worker-auth.controller.ts` |
| `GET /work-order/worker/me` (visibilidade por team/role + atribuído) | **Pronto** | `workOrder.controller.ts:84-91` + `workOrder.service.ts:fetchByWorkerId` |
| `PUT /work-order/single/:id` (status, cancellationReason, pause, resume) | **Pronto, com extras** | `workOrder.controller.ts:132-172` |
| Endpoints `/planning/*` (auto-generate, shift-period, workload, schedules) | **Pronto, todos os 9 endpoints** | `planning.controller.ts` |
| `POST /sync/batch`, `GET /sync/bootstrap`, `POST /sync/photos/attach` | **Pronto** — 25 entidades no batch | `src/modules/sync/` |
| Refatoração Team/WorkerRole/WorkerWorkerRole/TeamWorkerRole (remover WorkerTeam) | **Pronto** | schema + `/worker-role` controller |
| User signin / signup / password-code | **Removido** (migração `20260406155706_remove_user_model_and_add_temp_password`) | doc cita mas não existe mais |
| `Equipment.create` (singular), `Equipment.editMany`, `EquipmentModel.create`, `EquipmentModel.editMany` | **Quebrados (`throw new Error('not yet fully implemented')`)** | `equipment.service.ts:107-113`, `:1408`, `equipmentModel.service.ts:20-26`, `:988` |
| Filtro de EPI em filterCipServices | **Silenciosamente ignorado** | `filterCipServices.service.ts:238-243` |
| Endpoint de foto de execução em `WorkOrderCipService` | **Não existe** (PhotoAttach só cobre 6 entidades — equipment, equipmentModel, epi, catalog, company.logo, workInstruction) | — |
| Dashboard agregado para o adm (`GET /admin/dashboard/summary`) | **Não existe** | doc do adm assume painel — backend não entrega |
| ApkModule, WorkInstruction (instruções de trabalho com anexos), ServiceProblemReason+ServiceRequest, paused status, time-entries automáticos | **Pronto** (não estavam na doc original — escopo expandido) | `src/modules/layout/*` |

### 2.2 inova-adm

| Tela / Feature | Estado real | Notas |
|---|---|---|
| `/login` | **Pronto** | |
| `/first-access` (admin) | **Pronto** | a doc não menciona |
| `/` (Dashboard com KPIs, ScheduleWidget, SupplyAlertsWidget) | **100% mock** | `kpi-cards.tsx:66-95`, `schedule-widget.tsx:8-49`, `supply-alerts.tsx:6-31`. Não está no sidebar — só acessível por URL direta. Login redireciona para `/planejamento` |
| `/equipamentos` lista + detalhe (4 abas: overview, structure, parameters, history) | **Pronto** — incluindo Histórico que **a doc INOVA-ADM.md diz ser mock** mas está integrado em `history-tab.tsx:144-176` | doc desatualizada |
| `/materiais` lista + detalhe (3 abas) | **100% mock** | `materials-table.tsx:16-65`, todas abas têm dados hardcoded |
| `/pessoas` | **Removido** (foi substituído por `/usuarios`); `components/people/team-table.tsx` órfão | doc ainda cita |
| `/planejamento` aba "Organização de Rotas" | **Pronto** | full CRUD + filter-services |
| `/planejamento` aba "Planejamento" — Modo Planejamento (calendário com toggle dia/semana/mês/ano + drag/drop) | **Pronto** | `PlanningCalendarContainer`, `AdvancedMonthlyCalendar`, `AdvancedAnnualView`, `AdvancedDayView` |
| `/planejamento` Modo Programação (emissão em lote, atribuição de workers, shift-period) | **Pronto** | `ProgramacaoCalendarContainer`, `BulkProgramacaoModal`, `AssignWorkersModal`, `ShiftPeriodModal` |
| Plano avançado de planejamento (`ANALISE-PLANEJAMENTO-AVANCADO.md`): PlanningService, geração automática, workload 🟢🟡🔴, visão mensal/anual, capacidade de workers | **Implementado quase 100%**. Únicos faltantes: `PlanningAutoGeneration` (auditoria/rollback — marcado opcional na doc) e `lastExecutionDate` em serviços (TODO em `PlanningCalendarContainer.tsx:306`) | |
| `/programacao` (página standalone) | **Pronto** | mesma engine do "Modo Programação" da `/planejamento` |
| `/ordens-servico` | **Pronto** | `GET /work-order/company/:id` + `POST /filter-services` |
| `/anomalias` | **Pronto** | `/service-request`, stats, update |
| `/usuarios` (Workers + Admins) | **Pronto** | criar, listar, reemitir senha temporária |
| `/apk-manager` (Super Admin) | **Pronto, escondido** — só acessível por URL direta | não tem entrada no sidebar |
| `/configuracoes` | **100% mock** | UI estática, botão "Salvar" sem `onClick` |
| Fluxo "Esqueci minha senha" | **Não existe** | login só tem link para `/first-access` |
| Doc `CALENDARIO-PLANEJAMENTO.md` | **Defasada** | descreve calendário antigo (só semanal, só rotas) |
| Doc `INOVA-ADM.md` | **Defasada** | descreve Programação como mock, History como mock, cita `/pessoas` que foi removida |

### 2.3 inova-app

| Tela / Feature | Estado real | Notas |
|---|---|---|
| Login `POST /admin/signin` | **Pronto** | |
| First-access `POST /admin/first-access` | **Pronto** | |
| Signup `POST /user/single` | **Quebrado** — `User` foi removido do backend. Tela existe mas sem navegação. | |
| Forgot-password (`/password-code/*`) | **Suspeito/Quebrado** — provavelmente o endpoint sumiu com o User. Tela existe sem navegação. | |
| `GET /client/profile` em `context/auth.tsx:62` | **Endpoint inexistente** | correto seria `/admin/me` (já usado em outro lugar) |
| Persistência de token | **Inconsistente** — 3 chaves SecureStore distintas em uso (`palheta-token`, `inova-token`, `userToken`) | `context/auth.tsx:12`, `home.tsx:90`, `login.tsx:71` |
| Dashboard (home.tsx) — 4 blocos Cadastros/Planejamento/Operação/Relatórios | **Bloco visual comentado** (`home.tsx:158-188`). Hoje só mostra as sub-tabs de Cadastros. Operação e Relatórios são `disabled: true` no array, **sem telas criadas**. | |
| Cadastros de empresa | **Pronto offline-first** | Brasil API + ViaCEP + OpenAI cartão CNPJ |
| Lookups gerais (28 tipos) | **Pronto offline-first** | |
| Lookups com handler dedicado (~10 tipos: accessLevel, toolkit, service, epi, admin, costCenter, extraTeam, etc.) | **Sem UI na aba "Geral"** | só editáveis em modais dedicados |
| Modelos de equipamento — criar | **Pronto offline-first** | |
| Modelos de equipamento — editar | **Parcial** — PutAPI direto, **sem outbox** | `model-edit.tsx:510` |
| Materiais — criar/editar | **Pronto offline-first** | |
| Materiais — listar | **Parcial** — listagem online via `BaseEquipmentFieldsContext` | |
| Layout (áreas/setores) | **Pronto offline-first** | |
| Equipamentos — criar | **Pronto offline-first** | |
| Equipamentos — editar | **Parcial** — PutAPI direto | `equipment-edit.tsx:715` |
| Workers — cadastro | **Parcial** — salva offline; **bug** de filtragem em `worker-table.tsx:28-44` (filtra por `accessLevel` objeto mas só popula `accessLevelId`); UI de senha temporária quebrada offline | |
| WorkerRoles + Teams como lookups | **Pronto** | |
| Service / ServiceModel | **Parcial** — `ServiceRegistrationSheet` e `ServiceModelRegistrationSheet` ainda chamam API direto, fora do outbox | `ServiceRegistrationSheet.tsx:163,169` |
| Offline-first (autoPull, outbox, batch, devSeed, banner, repos SQLite) | **Pronto** — Fase 6 declarada completa em 11/05, aguardando teste manual | zero TODOs em `lib/sync/` |
| JWT TTL 30d | **Aplicado** no backend | `auth.module.ts` |
| Excel import (equipamentos e modelos) | **Pronto** | |
| OpenAI cartão CNPJ | **Pronto** | |
| Operação (bloco da home) | **Não iniciado** — `disabled: true`, sem telas | |
| Relatórios (bloco da home) | **Não iniciado** — `disabled: true`, sem telas | |
| `app/(category-dashboard)/category-dashboard.tsx` | **Parcial** — apenas tab `equipamento` renderiza; outras (servico, colaborador, material, layout) renderizam `<></>` |  `category-dashboard.tsx:303-309` |
| `app/startmodel.tsx` | **Dead code** — tela de debug sem navegação | |
| Dependências | `openai` package não usado (código usa fetch cru); `axios 0.24.0` (versão muito antiga, CVEs conhecidos) | |
| Doc `OFFLINE-FIRST-PLANO-V2.md` | **Atualizada** — única doc que reflete o estado real |  |
| Doc `INOVA-APP.md` | **Defasada** — assume User signin (removido) e omite stack offline-first | |

### 2.4 inova-worker-app

| Feature da spec | Estado real | Notas |
|---|---|---|
| Login `POST /auth/worker/login` | **Pronto** | `AuthContext.tsx:71-111` |
| First-access | **Pronto** | |
| `GET /work-order/worker/me` + abas "A Fazer/Em Andamento/Concluídas" | **Pronto** | `WorkOrdersContext` + `workOrdersView.tsx` |
| Cards mostram WO individual ou rota agrupada | **Pronto** | `WorkOrderCard`, `RouteCard` |
| Tela ordem-de-1-serviço (`order/[orderId]`) — iniciar/pausar/retomar/concluir/relatar | **Pronto, com extras** (pause/resume não estavam na spec) | `app/order/[orderId].tsx` |
| Relatar anomalia com motivos pré-cadastrados + texto livre | **Pronto, mais elaborado que a spec** | usa `GET /service-problem-reason/worker/me` |
| Persistência "ordem iniciada" em SecureStore (StartedOrdersContext) | **Pronto** | inclui migração de chave legada |
| Tela de rota (`route/[routeId]`) | **Parcial** — lista os serviços da rota mas **não navega serviço a serviço** dentro da rota. Para WO em rota com múltiplos serviços o worker fica preso na tela. | `app/route/[routeId].tsx:170-217` |
| Inova University / lessons / banners | **Abandonado** — `inovaUniversity.tsx` foi removido; `lessonModal.tsx` está órfão; `aiBanner.tsx` é placeholder visual sem dados/CTA | |
| Offline support | **Faltando** (não exigido pela spec, mas crítico em fábrica) | sem AsyncStorage, sem fila de mutações |
| Mocks/Código morto | **Significativo**: `context/RouteContext.tsx`, `routesView.tsx`, `routesCard.tsx`, `routesHeader.tsx`, `itemModal.tsx`, `lessonModal.tsx`, `modalContext.tsx`, `hooks/useWorkOrders.ts` (versão antiga), e telas-stub `routes.tsx`, `routeEquipment.tsx`, `startedRoute.tsx` | |
| Segurança | **`console.log("Payload:", { cpf, password })`** em `AuthContext.tsx:75` vaza credenciais. Default `API_URL=http://localhost:3333` em prod. Nome do app `inova-app-04`, package `com.gabrielmfernandes.inovaapp04` | |
| Testes | **Zero** | |
| Doc `INOVA-WORKER-APP.md` | **Completamente desatualizada** — descreve POC mock antigo | |
| Doc `ESPECIFICACAO-APP-WORKER-INOVA.md` | **Aderente ao código real** | |

### 2.5 inova-portal

Portal simples de PDFs em 3 módulos:

- **Módulo 1 — App de Cadastros**: 8 PDFs (login, empresa, gerais, materiais, modelos, colaboradores, layout, equipamentos)
- **Módulo 2 — Sistema Administrativo**: 7 PDFs (login, rotas, planejamento automático, visões, ações especiais, programação OS, tutoriais)
- **Módulo 3 — App do Colaborador**: 7 PDFs (login, home/universidade, OS visão geral, execução, pausa/retomada, relato, conclusão)

- Login funciona via `POST /admin/signin` ou `POST /auth/worker/login` (`src/services/api.js`).
- Páginas: Home, Login, Search, Details, ModuleDetails, ModulesList, Downloads.
- **Sem dívida técnica relevante.** Apenas o portal entre os 5 que não tem itens incompletos.

**Atenção:** o portal cita **"Universidade TechLub"** (`presentations.js:155`), que não existe nem no inova-app nem no worker-app. O PDF descreve uma feature ausente. Confirmar com Gilson se ela faz parte do escopo.

---

## 3. Lista consolidada — o que falta para fechar o core

Organizado por prioridade para a conversa com Gilson.

### 3.1 Bloqueadores funcionais (causa falha visível ao usuário)

| # | Item | Repo | Impacto | Esforço estimado |
|---|---|---|---|---|
| 1 | Completar `EquipmentService.create` (singular) e `editMany` | inova-api | UI não consegue criar 1 equipamento via formulário (só lote); editar em lote falha | Médio (services originais eram 654 linhas, foram simplificados) |
| 2 | Completar `EquipmentModelService.create` (singular) e `editMany` | inova-api | Mesmo problema para modelos (services eram 913 linhas) | Médio |
| 3 | Tela `route/[routeId]` no worker-app precisa permitir navegar para cada serviço da rota | inova-worker-app | Worker em OS multi-serviço fica preso, não consegue executar nem concluir | Baixo-Médio |
| 4 | Filtro de EPI em filterCipServices está silenciosamente ignorado | inova-api | Filtro de planejamento mente para o usuário | Baixo |
| 5 | `equipment-edit.tsx` e `model-edit.tsx` no inova-app não usam offline-first | inova-app | Quebra promessa do plano V2: usuário em campo edita um equipamento e o PUT falha em modo offline | Médio |
| 6 | 3 chaves de SecureStore conflitantes para token no inova-app (`palheta-token`, `inova-token`, `userToken`) | inova-app | "Sessão fantasma" entre upgrades; UX imprevisível | Baixo |
| 7 | `worker-table.tsx` no inova-app filtra por `w.accessLevel` (objeto) mas `WorkerContext` só popula `accessLevelId` | inova-app | Tabela de workers aparenta vazia | Baixo |
| 8 | UI de "senha temporária do worker" depende de retorno do servidor que offline-first não dá | inova-app | Inconsistência confusa para o operador que cadastra workers offline | Baixo |
| 9 | Endpoints `signup` (`POST /user/single`) e `forgot-password` (`/password-code/*`) no inova-app chamam endpoints removidos | inova-app | Sem links de UI hoje, mas se alguém acessar `/signup` ou `/forgot-password` por URL, quebra | Trivial (remover telas) |
| 10 | Fluxo "Esqueci minha senha" no inova-adm | inova-adm | Não existe; admin trancado fora precisa de outro admin | Médio (envolve backend) |

### 3.2 Pendências de UI documentadas mas nunca preenchidas com dados reais

| # | Tela | Repo | Estado |
|---|---|---|---|
| 11 | Dashboard `/` (KPIs, ScheduleWidget, SupplyAlertsWidget) | inova-adm | 100% mock; nem está no sidebar; login redireciona para `/planejamento`. **Decisão**: implementar com dados reais, redirecionar `/` para `/planejamento`, ou apagar |
| 12 | `/materiais` lista + detalhe (3 abas) | inova-adm | 100% mock. **Decisão**: backend tem CRUD; vale ligar à API ou apagar |
| 13 | `/configuracoes` | inova-adm | UI estática, botão "Salvar" sem handler. **Decisão**: ligar a `/company/:id` (workDays, businessHours, lunchBreak já existem na API) ou apagar |
| 14 | Blocos "Operação" e "Relatórios" da home do inova-app | inova-app | `disabled: true` no array; sem telas criadas. **Decisão**: confirmar com Gilson se entra no escopo ou some |
| 15 | Bloco dos 4 cards da home do inova-app (comentado `home.tsx:158-188`) | inova-app | "Planejamento" inalcançável pela home — só `select-company-routes` está disponível por código mas sem entrada | |
| 16 | Lookups extras (accessLevel, toolkit, service, epi, admin, costCenter, extraTeam, estimatedExtraTeamTime, serviceProblemReason adicionais) sem UI na aba "Geral" do inova-app | inova-app | Backend pronto, ainda inacessível para edição rápida |
| 17 | `category-dashboard.tsx` no inova-app — 4 sub-tabs (servico/colaborador/material/layout) renderizam `<></>` | inova-app | Tab `equipamento` funciona; resto vazio |
| 18 | `lastExecutionDate` em serviços avulsos no calendário | inova-adm | `PlanningCalendarContainer.tsx:306` é o único TODO no inova-adm |
| 19 | Endpoint de **foto de execução** anexada a WorkOrderCipService | inova-api | Worker hoje não consegue documentar visualmente o serviço executado |
| 20 | Endpoint(s) de **dashboard agregado** para o inova-adm | inova-api | Sem isso, dashboard real precisa orquestrar muitas chamadas |

### 3.3 Dívida técnica e código morto (não bloqueia, mas envenena o repo)

**inova-api:**
- `prisma/schema.prisma.append` (12 linhas com SafetyCondition duplicada) — apagar.
- `api.zip` e `inova.pem` versionados — `.gitignore` + **rotacionar a chave SSH exposta**.
- `src/modules/scripts/scripts.controller.ts` — 3 endpoints `@IsPublic()` destrutivos (`/scripts/drop-database`, `/scripts/cleanup-models`, `/scripts/create-user`). **Remover ou pôr atrás de guard antes de produção real.**
- `POST /file` é `@IsPublic()` aceitando 200MB sem auth.
- `prisma/worker_seed.ts` não está referenciado em `package.json` (apenas `seed.ts`).
- `README.md:33-34` ainda diz "só funcionalidades admin implementadas" — obsoleto.
- `INOVA-API.md` cita `user.controller.ts` e `recoverPasswordCode.controller.ts` que não existem mais.
- Migrações com nomes vazios (`20260401185655_`, `20260402124905_`, etc.) — dificultam auditoria histórica.
- 0 testes E2E (só `setup-e2e.ts`).
- `WorkerModule` decisão: rotacionar a chave SSH e remover o PEM do histórico do git.

**inova-adm:**
- `src/components/planning/` (4 arquivos: planning-calendar, planning-kanban, planning-list, planning-filters) — código morto, substituído por `planning-routes/` e `planning-advanced/`.
- `src/components/people/team-table.tsx` — órfão (substituído por `/usuarios`).
- `src/lib/planning-mock-data.ts` (553 linhas) — nunca importado.
- `src/lib/equipes-types.ts` — órfão.
- `src/context/SampleContext.tsx` — resíduo do template "base-project-web".
- Dependências: `openai`, possivelmente `moment` e `swiper` não usados.
- `README.md` é o boilerplate genérico do template.
- `eslint-config-next: 15.2.2` enquanto `next: 16.0.10`.
- Adicionar Materiais/Dashboard/Configurações/APK Manager ao sidebar **ou** remover as páginas.

**inova-app:**
- `context/ModalsContext.tsx` — orphan total.
- `components/home/EditServiceRegistrationSheet.tsx`, `services-model-table.tsx`, `create-supplier-sheet.tsx` — orphans.
- `app/(auth)/signup.tsx`, `app/(auth)/forgot-password.tsx`, `app/startmodel.tsx` — telas registradas no Stack mas inalcançáveis pela UI; chamam endpoints removidos.
- `package.json`: remover `openai` (não usado), subir `axios 0.24.0 → 1.x`.
- `InternalBytecode.js` na raiz — artefato Metro fora do `.gitignore`.
- `modelos_equipamento.xlsx` na raiz — provavelmente template de teste.
- `console.log` em `equipment-create.tsx`/`equipment-edit.tsx` espalhados — vazam payloads em produção.

**inova-worker-app:**
- `context/RouteContext.tsx` (mock antigo de 3 rotas hardcoded) — orphan.
- `components/routesView.tsx`, `routesCard.tsx`, `headers/routesHeader.tsx` — orphans.
- `components/modals/itemModal.tsx`, `lessonModal.tsx`, `context/modalContext.tsx` — orphans.
- `hooks/useWorkOrders.ts` — versão antiga, código morto (consumidores usam `@/context/WorkOrdersContext`).
- Telas `routes.tsx`, `routeEquipment.tsx`, `startedRoute.tsx` — apenas redirecionam para `/home`; ainda registradas em `_layout.tsx:80-89`.
- `console.log` da senha em `AuthContext.tsx:75`.
- `API_URL` default `localhost:3333` em produção.
- `app.json` nome `inova-app-04`, package Android `com.gabrielmfernandes.inovaapp04`.
- `eas-cli` em `dependencies` (deveria ser devDep).
- Zero testes.

**inova-portal:**
- Nenhum item significativo.

### 3.4 Documentação desatualizada (a maior fonte de confusão)

| Doc | Problema |
|---|---|
| `inova-api/docs/INOVA-API.md` | Lista `user.controller.ts`, `recoverPasswordCode.controller.ts` que foram removidos. Lista endpoints ainda corretos. |
| `inova-api/README.md` | "Apenas funcionalidades admin implementadas" — falso há meses. |
| `inova-adm/docs/INOVA-ADM.md` | Cita `/pessoas` removida; diz Programação é mock (é integrada); diz Histórico de equipamento é mock (é integrado). |
| `inova-adm/docs/CALENDARIO-PLANEJAMENTO.md` | Descreve calendário antigo (só semanal, só rotas). Sistema atual tem dia/semana/mês/ano + workload. |
| `inova-adm/docs/ANALISE-PLANEJAMENTO-AVANCADO.md` | É um **plano**, não estado. Mas praticamente todo o plano foi implementado — vale fechar com checkboxes preenchidos. |
| `inova-adm/README.md` | Boilerplate Next 15 / "base-project". Stack real é Next 16. |
| `inova-app/docs/INOVA-APP.md` | Assume User signin (removido); omite stack offline-first completa. |
| `inova-app/docs/CADASTROS-E-FLUXOS.md` | Coerente, mas omite menção a offline-first. |
| `inova-app/docs/OFFLINE-FIRST-PLANO-V2.md` | **Atualizada e correta**. Diz "aguardando teste manual". |
| `inova-worker-app/docs/INOVA-WORKER-APP.md` | **Completamente errada** — descreve POC mock antigo. Realidade é a `ESPECIFICACAO-APP-WORKER-INOVA.md`. |
| `inova-worker-app/docs/ESPECIFICACAO-APP-WORKER-INOVA.md` | Coerente com o código. |

A doc cruzada (RELACIONAMENTO-SISTEMAS-INOVA.md) ainda diz: "inova-worker-app: apenas auth/worker/login e auth/worker/first-access. Rotas e work orders ainda não são chamadas pelo app." — **falso hoje.**

---

## 4. Riscos críticos de segurança

Estes itens não podem ir para produção sem mitigação:

1. **`inova-api/inova.pem` versionado** — chave privada SSH para `ec2-18-222-144-113.us-east-2.compute.amazonaws.com` exposta no repo. **Ação imediata:** rotacionar a chave no AWS, remover do histórico do git (BFG/filter-repo), adicionar a `.gitignore`.
2. **`/scripts/drop-database`, `/scripts/cleanup-models`, `/scripts/create-user`** — três endpoints públicos sem autenticação, todos destrutivos. **Remover ou pôr atrás de `IS_PRODUCTION=false`.**
3. **`POST /file` é público** — qualquer pessoa pode subir 200MB para o bucket R2. Custos de storage e largura de banda crescem indefinidamente.
4. **`console.log("Payload:", { cpf, password })`** em `inova-worker-app/context/AuthContext.tsx:75` — credenciais do worker em logs do dispositivo.
5. **`API_URL` default `http://localhost:3333`** em `inova-worker-app/context/AuthContext.tsx:6` — se a env var não estiver setada no build, o app de produção tenta localhost.
6. **`Admin` criado por `/scripts/create-user`** com senha `123456` — credencial fraca conhecida (mesmo que o endpoint seja protegido depois, qualquer admin pré-existente pode ter ficado com essa senha).

---

## 5. O que está pronto e funcionando (para não esquecer)

Para equilibrar a leitura — o ecossistema entrega muito hoje:

- **Onboarding de empresa:** cadastro completo de empresa, layout, modelos, equipamentos, materiais, lookups, workers — tudo **offline-first** no inova-app (Fase 6 fechada em 11/05/2026).
- **Planejamento operacional:** **toda** a engenharia de calendário avançado (dia/semana/mês/ano, drag/drop, workload 🟢🟡🔴 por dia, geração automática, deslocamento de período, atribuição de workers, emissão em lote, split multi-dia, modo planejamento vs modo programação) está pronta no inova-adm.
- **Execução em campo:** worker faz login, vê suas OS filtradas por team/role, inicia ordem, pausa/retoma, conclui ou relata anomalia (com motivos pré-cadastrados ou texto livre). Tempo total contabilizado.
- **Instruções de trabalho com anexos:** vídeos/PDFs no Cloudflare R2, exibidos no worker-app.
- **Anomalias / ServiceRequests:** ao cancelar um serviço dentro de uma OS, o backend cria automaticamente um `ServiceRequest` pendente para o admin atender.
- **Portal de tutoriais:** 22 PDFs organizados em 3 módulos cobrindo todo o ecossistema.
- **Distribuição de APK:** Super Admin sobe versões; workers fazem download.
- **Multi-empresa:** Super Admin alterna entre empresas; admin de empresa fica trancado na sua.
- **Sync offline-first:** bootstrap multi-empresa, batch de 25 entidades com LWW e idempotência, fotos diferidas com upload assíncrono, banner de dados antigos (3 níveis), auto-pull silencioso com throttle.

---

## 6. Perguntas para Gilson (essenciais para definir próximos passos)

Estas são as decisões que precisam de input dele antes de qualquer outro trabalho:

1. **Diagnóstico/Quiz:** mantém a infraestrutura dormente no backend (custo zero, mas espaço de tabela e CRM no schema) ou arrancamos por completo?
2. **Blocos da home do inova-app — Operação e Relatórios:** entram no escopo (precisamos planejar) ou são descartados oficialmente?
3. **Inova-adm — telas mock (`/`, `/materiais`, `/configuracoes`):**
   - Dashboard `/`: implementar com dados reais (ele quer KPIs?), redirecionar `/` para `/planejamento` (login já faz isso), ou apagar?
   - Materiais: já há CRUD no backend; vale fazer a UI ou ele só usa o inova-app para cadastrar materiais?
   - Configurações: ligar a `/company/:id` (workDays/businessHours/lunchBreak já existem) ou descartar?
4. **APK Manager:** colocar no sidebar do Super Admin ou continua acessível só por URL?
5. **"Universidade TechLub"** (citada no PDF `3.2-Home-e-Universidade.pdf` e nas presentations do portal): faz parte do escopo? Hoje **não existe** no worker-app (apenas placeholder visual `aiBanner`).
6. **Esqueci minha senha (inova-adm):** precisa do fluxo? Hoje admin trancado precisa de outro admin para reemitir.
7. **Offline support no worker-app:** investe ou aceita que worker precisa de sinal? Em fábrica é comum área morta. (No inova-app já existe; replicar a infraestrutura é viável.)
8. **`/scripts/*` no backend:** podemos remover de vez ou Gilson usa para reset rápido em homologação?

---

## 7. Recomendação de roadmap (priorização sugerida)

Ordem proposta, em sprints curtos:

### Sprint 1 — Destravar caminho crítico (alto valor, esforço médio)
- Completar `EquipmentService.create` + `editMany` e `EquipmentModelService.create` + `editMany` (4 funções com `throw not implemented`).
- Corrigir bug do `worker-table.tsx:28-44`.
- Tela `route/[routeId]` no worker-app: permitir navegar para cada serviço da rota.
- Filtro de EPI em filterCipServices (não silenciar).

### Sprint 2 — Segurança e limpeza (não pode ir para produção sem)
- Rotacionar `inova.pem`, remover do git, remover `api.zip` do repo.
- Remover ou proteger `/scripts/*` e `POST /file`.
- Remover `console.log("Payload: { cpf, password }")` do worker-app.
- Corrigir `API_URL` default.
- Unificar chaves SecureStore no inova-app (1 chave, não 3).
- Migração `axios 0.24 → 1.x` no inova-app.
- Renomear `inova-app-04` → `inova-worker-app` no `app.json` + package Android.

### Sprint 3 — Decisões com Gilson aplicadas (depende das respostas acima)
- Implementar ou apagar Dashboard `/`, Materiais, Configurações no inova-adm.
- Implementar ou marcar como out-of-scope Operação/Relatórios no inova-app.
- Universidade TechLub: definir e implementar/remover.
- Esqueci senha (inova-adm): se sim, implementar (precisa de novo endpoint na API).
- Diagnóstico/Quiz: limpar do backend se decisão for arrancar.

### Sprint 4 — Cleanup técnico e docs
- Apagar todos os arquivos orphan listados em §3.3.
- Reescrever todos os docs `INOVA-*.md` para refletir o estado real (especialmente o `INOVA-WORKER-APP.md` que conflita com a especificação).
- Adicionar testes E2E mínimos no backend (auth/worker, work-order/worker/me, sync/batch).
- Fechar checkboxes no `ANALISE-PLANEJAMENTO-AVANCADO.md`.
- Atualizar `RELACIONAMENTO-SISTEMAS-INOVA.md` para refletir que worker-app já consome WOs.

### Sprint 5 — Itens de UX que valem o investimento
- Endpoint de **foto de execução** anexada ao `WorkOrderCipService` + UI no worker-app.
- **Offline support no worker-app** (replicar infraestrutura do inova-app).
- Endpoint **dashboard agregado** para o inova-adm + UI.
- Migrar `equipment-edit.tsx`, `model-edit.tsx`, `ServiceRegistrationSheet`, `ServiceModelRegistrationSheet` no inova-app para offline-first.
- Adicionar UI na aba "Geral" do inova-app para os ~10 lookups com handler dedicado.

---

## 8. Notas finais

- **A documentação espalhada pelos repos hoje engana mais do que ajuda.** Recomendo concentrar toda a doc em **um único lugar** (preferencialmente um wiki, ou um repo `inova-docs`), com data de atualização. A duplicação atual (cada repo tem a mesma pasta `docs/`) é o pior dos mundos: divergem, ninguém sabe qual é a versão correta.
- **A maior surpresa positiva da auditoria** foi o **planejamento avançado** no inova-adm: o documento `ANALISE-PLANEJAMENTO-AVANCADO.md` (que parecia um plano longo de 600 linhas) está quase 100% implementado, sem nenhum dos sprints/fases marcados como concluídos. Isso confirma que o time entrega, só não atualiza o que entrega.
- **A maior surpresa negativa** foi o `inova-worker-app`: a doc `INOVA-WORKER-APP.md` versionada em **todos** os repositórios diz que o app só faz login e tem mocks no resto — mas isso é falso há tempos. Qualquer pessoa lendo essa doc subestima dramaticamente o que está pronto.
- **Para a conversa com Gilson**, sugiro abrir com a Seção 0 (TL;DR) e a Seção 6 (Perguntas). Isso traz para a mesa **decisões**, não tarefas. O resto serve como anexo de prova.

---

*Documento gerado por auditoria estática em 2026-05-11. Nenhuma alteração de código foi feita.*
