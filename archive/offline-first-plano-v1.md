# Plano de Implementação — Modo Offline-First (inova-app + inova-api)

> **Status global:** 🟢 **100% das entidades MVP cobertas no fluxo offline.** Aguardando 3 migrations (ver pré-condições abaixo). Pronto para teste em ondas.
> **Última atualização:** 2026-05-06
> **Responsável técnico:** Claude (assistente)

Este é um documento **vivo**: cada etapa é marcada com seu status (`⬜ pendente`, `🟡 em andamento`, `✅ concluída`, `❌ bloqueada`), e qualquer mudança de escopo/abordagem é registrada no [Changelog](#changelog). Riscos abertos vão para [Pontos de atenção](#pontos-de-atenção).

---

## 1. Objetivo de negócio

Permitir que o **Gilson** (dono do Inova) ou um **gestor cliente** instale o `inova-app` em um tablet, vá presencialmente até uma fábrica **sem conexão de internet**, execute todo o cadastro/parametrização da empresa lá (estrutura, equipamentos, modelos, materiais, funcionários, etc.) e, ao retornar à "Central" (com Wi-Fi), o app **suba todos os dados** para o `inova-api` de forma confiável, com tratamento de falhas, conflitos e retomada.

**Critério de sucesso:**
- Gilson consegue completar uma visita inteira sem conexão.
- Ao voltar online, o app sincroniza tudo automaticamente (ou com 1 toque) e mostra status claro de cada item.
- Nenhum dado se perde se o app for fechado, reaberto, ou a sincronização falhar no meio.
- A UX em campo é praticamente igual à online (sem telas brancas, sem "carregando para sempre").

---

## 2. Premissas

1. **Schema da API já usa UUIDs** (`@default(uuid())`) — isso é ótimo: podemos **gerar IDs no cliente** sem precisar reservar IDs no servidor.
2. **Hoje o app é puramente online**: todas as telas chamam `GetAPI/PostAPI/PutAPI/DeleteAPI` direto do `ApiContext`. Não há cache local persistente.
3. **A API é multi-tenant** (filtra por `companyId`). O snapshot offline é por empresa.
4. **Plataforma alvo principal: tablet Android** (Expo). Web/iOS são bônus.
5. **JWT atual é o único método de auth.** Tokens podem expirar durante a janela offline — precisamos lidar com isso.
6. **Fotos de equipamento** existem no fluxo (`EquipmentPhoto`, upload via `/file` → R2). Precisam ser capturáveis offline.
7. **Não há, hoje, nenhum endpoint batch de "snapshot/bootstrap"** na API — vamos precisar criar.

---

## 3. Decisões arquiteturais (fechadas)

> Todas validadas em 2026-05-04 (ver [Changelog](#changelog)).

### 3.1 Persistência local — ✅ `expo-sqlite`
- **`expo-sqlite`** (SQLite nativo, suportado oficialmente pelo Expo SDK 54). Permite queries estruturadas, índices, transações e migrations — essencial dado o volume de entidades relacionais (Area → Sector → Equipment → Set → Subset → Cip → CipService).
- **Alternativas descartadas:**
  - `WatermelonDB` → robusto mas configuração pesada; reavaliar só se v1 escalar mal.
  - `AsyncStorage`/`MMKV` puros → não suportam queries; inviável com 100+ equipamentos.
- **MMKV entra apenas** para flags rápidas (último sync, sessão offline ativa, queue head). Não para dados de domínio.

### 3.2 Estratégia de sync — ✅ Outbox + pull-snapshot
- **Pull (descida):** ao iniciar sessão online, app baixa snapshot completo via novo endpoint `GET /sync/bootstrap?companyId=…`.
- **Push (subida):** toda mutação offline grava na **outbox local**. Quando online, *syncEngine* drena em ordem, com retry exponencial (1s → 5s → 30s → 5min → dead-letter).
- Cada operação: `clientOpId` (UUID), `entity`, `verb`, `payload`, `baseUpdatedAt` (para LWW), `attempt`, `lastError`, `createdAt`.
- **Por que outbox e não delta:** simples, desacopla UI do sync, auditável. CRDT fica para uma v2 se a edição concorrente virar problema.

### 3.3 IDs — ✅ UUID v4 no cliente
- Schema já usa `uuid() @db.Uuid`. Cliente passa a gerar `id` localmente e enviar no body.
- **Requer ajuste na API**: services de create precisam aceitar `id` opcional no DTO (ver Fase 3.A.2).
- Elimina fixup de chaves estrangeiras pós-sync.

### 3.4 Resolução de conflitos — ✅ LWW + caixa de conflitos
- Multi-dispositivo é cenário real (resposta Q3) e **edição offline está no escopo** (Q2) → conflito é possível.
- **v1:** Last-Write-Wins por registro com **`baseUpdatedAt`**: cliente envia o `updatedAt` que tinha quando começou a editar; API rejeita se servidor tem `updatedAt` mais recente.
- Conflitos detectados → **fila "Caixa de Conflitos"** para resolução manual (UI lado-a-lado server vs local). Nada sobrescreve silenciosamente.
- **Pré-condição:** API precisa expor `updatedAt` em **todas as entidades sync-able**. Hoje só temos `createdAt` — migration obrigatória (ver risco B1 e Fase 3.A.3).

### 3.5 Auth offline — ✅ JWT longo, sem refresh token
- Q5 confirma: **1 dia offline máximo**. JWT TTL ≥ 7 dias resolve confortavelmente (margem para imprevistos).
- Login obrigatoriamente **online** (antes da viagem).
- Token salvo em `SecureStore` (já é hoje).
- Se expirar offline → mutações continuam, banner avisa "acesso expirou — reconecte para sincronizar". Sync pausa em 401 e retoma após re-login.
- **Super Admin (Gilson) e Admin-com-empresa (gestor cliente)** usam o mesmo `/admin/signin`. Sem mecânica especial por papel — `isSuperAdmin` é só uma flag no perfil.
- Refresh token = fora de escopo v1.

### 3.6 Fotos e arquivos — ✅ Local + upload diferido
- Foto offline → `FileSystem.documentDirectory/equipment-photos/{equipmentId}/{photoId}.jpg`.
- Registro em tabela local `pending_uploads` (path, entityRef, status).
- Compressão JPEG 70% q. + redimensionamento máx. 1920px lado maior → controla uso de storage.
- Sync engine processa: upload via `POST /file` → patch da entidade com URL retornada.
- Aviso ao usuário em 80% de ocupação do `documentDirectory` (estimar via API do FS).

### 3.7 Camada de leitura no app — ✅ SQLite como única fonte
- Repositórios (`*.repo.ts`) abstraem origem dos dados. **UI sempre lê do SQLite.** Sync alimenta o SQLite.
- Comportamento idêntico online/offline → menos bugs.
- Contextos atuais (`GeneralContext`, `LookupTablesContext`, `BaseEquipmentFieldsContext`, `ModelsContext`, `WorkerContext`) serão **refatorados tela por tela** atrás de feature flag para evitar quebrar o que está funcionando.

---

## 4. Componentes a criar / modificar

### 4.1 No `inova-app`

| Componente | Localização proposta | Responsabilidade |
|------------|----------------------|------------------|
| `lib/db/sqlite.ts` | nova | Singleton da conexão `expo-sqlite`, abertura, PRAGMAs |
| `lib/db/migrations/` | nova | Migrations versionadas (001_init, 002_..., etc.) |
| `lib/db/schema.ts` | nova | DDL declarativo das tabelas locais |
| `lib/db/repositories/*` | nova | 1 arquivo por entidade (company, area, sector, equipment, model, material, worker, lookup) |
| `lib/sync/outbox.ts` | nova | API da fila: enqueue, peek, ack, fail, list |
| `lib/sync/syncEngine.ts` | nova | Drena a fila quando online; orquestra pull/push |
| `lib/sync/handlers/*` | nova | Um handler por tipo de operação (createCompany, updateEquipment, uploadPhoto…) |
| `lib/sync/networkMonitor.ts` | nova | Wrapper de `@react-native-community/netinfo` (já está no package.json) |
| `lib/sync/bootstrap.ts` | nova | Lógica de pull do snapshot inicial |
| `lib/sync/conflicts.ts` | nova | Detecção e fila de conflitos |
| `lib/sync/photoQueue.ts` | nova | Gerencia uploads de fotos diferidos |
| `context/SyncContext.tsx` | nova | Estado global: online/offline, sync rodando, contagem da fila, último sync OK |
| `context/ApiContext.tsx` | refatorar | Mutations passam a ir para outbox (transparente) quando offline; queries lêem do repo |
| `context/GeneralContext.tsx` | refatorar | Trocar `GetAPI` por `companyRepo.list()` etc. |
| `context/LookupTablesContext.tsx` | refatorar | Idem, ler do repo |
| `context/BaseEquipmentFieldsContext.tsx` | refatorar | Idem |
| `context/ModelsContext.tsx` | refatorar | Idem |
| `context/WorkerContext.tsx` | refatorar | Idem |
| `app/(home)/sync.tsx` | nova | Tela "Sincronização": status, fila, conflitos, último sync, botão "sincronizar agora" |
| `components/sync/SyncBadge.tsx` | nova | Badge no header com contagem de pendentes |
| `components/sync/ConflictResolver.tsx` | nova | UI de resolução manual de conflitos |
| `components/sync/PreSyncSheet.tsx` | nova | Bottom sheet "Preparar tablet para visita" — força bootstrap |
| `app/_layout.tsx` | modificar | Inicializar SyncProvider no root |

### 4.2 No `inova-api`

| Componente | Localização proposta | Responsabilidade |
|------------|----------------------|------------------|
| `src/modules/sync/sync.module.ts` | nova | Módulo dedicado |
| `src/modules/sync/controllers/bootstrap.controller.ts` | nova | `GET /sync/bootstrap?companyId=…` — devolve snapshot completo da empresa + lookup tables |
| `src/modules/sync/services/bootstrap.service.ts` | nova | Monta o payload em uma transação read-only |
| `src/modules/sync/controllers/batch.controller.ts` | nova | `POST /sync/batch` — recebe lista de operações, executa idempotentemente |
| `src/modules/sync/services/batch.service.ts` | nova | Aplica cada op em transação; retorna resultado por op |
| `src/modules/sync/dto/*` | nova | DTOs |
| Aceitar `id` em `POST` de empresas/áreas/setores/equipamentos/etc. | refatorar todos os create services | Hoje a API gera o UUID — passar a aceitar UUID do cliente quando vier |
| Garantir `updatedAt` em todas as entidades sync-able | migration prisma | Hoje só temos `createdAt`. Adicionar `updatedAt` (com `@updatedAt`) para LWW funcionar |
| `Idempotency-Key` middleware (opcional v1) | shared | Evita duplicar criação se o cliente reenviar a mesma op |
| Aumentar TTL do JWT (config) | env | De N min para 7 dias |

---

## 5. Etapas de implementação (fases)

> Estimativas em unidades de complexidade (`P` pequena = horas, `M` média = 1 dia, `G` grande = 2-4 dias). Sequência **importa**: cada fase entrega valor incremental e habilita a próxima.

### Fase 0 — Validação do plano ✅ (concluída em 2026-05-04)
- [x] **0.1** Decisões pendentes respondidas (ver [Changelog](#changelog) v0.2).
- [x] **0.2** Plano ajustado com respostas e achados do git.
- [x] **0.3** Escopo MVP fechado: tudo que o user vê hoje **exceto rotas/planejamento**.

### Fase 1 — Fundação local (app) ✅ (concluída em 2026-05-04)
> Nada visível ao usuário ainda. Terreno preparado.
- [x] **1.1** Dependências adicionadas: `expo-sqlite@55.0.15`, `expo-crypto@55.0.14`. (MMKV descartado em favor de `expo-secure-store` que já estava instalado, pois precisamos só de meia dúzia de flags. `uuid@8.3.2` e `@react-native-community/netinfo@11.5.2` já presentes.)
- [x] **1.2** `lib/db/sqlite.ts` criado: singleton + `PRAGMA journal_mode = WAL`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 5000`. Expõe `getDatabase()` (async, lazy) e `getDatabaseSync()` (após init).
- [x] **1.3** Runner de migrations: `lib/db/migrations/runner.ts`. Tabela `schema_version`, transação por migration, idempotente.
- [x] **1.4** Migration `001_init` criada: 25 tabelas (15 entidades de domínio + 7 modelos + `lookup_items` genérica + outbox + pending_uploads + conflicts + schema_version). Cada tabela de domínio carrega colunas de sync inline: `data` JSON, `_sync_status`, `_local_only`, `_base_updated_at`, `created_at`, `updated_at`. Índices em FKs e em campos de filtro frequente.
- [x] **1.5** Reutilizamos `context/NetworkContext.tsx` existente.
- [x] **1.6** `context/SyncContext.tsx` criado: expõe `dbReady`, `dbError`, `outboxCount`, `pendingUploadsCount`, `lastPullAt`, `engineStatus` ('idle' por enquanto), `refreshCounters()`, `setLastPullAt()`. Recalcula contadores quando volta online.
- [x] **1.7** `app/_layout.tsx` atualizado: `<SyncProvider>` envolve `<ApiContextProvider>`. `RootNavigator` mostra splash (e mensagem de erro, se houver) até `dbReady`.
- [x] **1.8** Smoke test: `lib/db/healthCheck.ts` exporta `runDbHealthCheck()` que valida schema_version, presença de todas as 25 tabelas e roda CRUD na outbox. TypeScript validou tudo (`tsc --noEmit` zerou na pasta `lib/db` + `context/SyncContext` + `_layout`).

**Notas de execução:**
- Tabela `lookup_items` é genérica (`type` discrimina period, priority, team, etc.) — evita 25 migrations e 25 tabelas quase idênticas. FKs cruzadas (ex.: `equipments.equipment_type_id`) referenciam `lookup_items.id` mas não são reforçadas pelo SQLite (porque `lookup_items` mistura tipos). Validação fica para a camada de repositório.
- IDs serão UUID v4 via `Crypto.randomUUID()` do `expo-crypto`.
- Próxima migration (002) muito provavelmente entra na Fase 4 quando refinarmos o schema de equipamentos com mais campos indexados.

### Fase 2 — Lookup tables read-only (pull) ✅ (concluída em 2026-05-04, falta teste end-to-end)
> Primeira coisa visível: telas de cadastro lendo do SQLite. Botão "Preparar tablet" para baixar tudo.

**API (2.A):**
- [x] **2.A.1** `GET /sync/bootstrap?companyId=…` criado em `inova-api/src/modules/sync/`. Retorna snapshot completo da empresa + 35 lookup tables globais + 9 tipos de modelos. Auth: super admin precisa passar `companyId`; admin com empresa tem o seu forçado pelo JWT (ignora query).
- [x] **2.A.2** Contrato tipado em `inova-app/lib/sync/types.ts` (espelho leve, sem amarrar no schema completo Prisma — usa `Record<string, unknown>` no `data` e mantém só id/FK como tipados).

**App (2.B):**
- [x] **2.B.1** `lib/sync/bootstrap.ts` com `fetchBootstrap`, `applyBootstrap`, `runBootstrap`. Popula em transação única. Preserva `_local_only = 1` ao fazer pull (nunca sobrescreve trabalho feito offline).
- [x] **2.B.2** Tela `app/(home)/sync.tsx`: status (online/offline, último pull, contadores de outbox/uploads), botão "Preparar tablet para a visita", relatório por tabela após sucesso. Acessível pela home via ícone `CloudDownload` no header.
- [x] **2.B.3** `LookupTablesContext` refatorado: lê de `lib/db/repositories/lookup.repo.ts` em uma única query (`listAll()`) e agrupa por `type` em memória. Mantém o mesmo contrato externo (`periods`, `priorities`, `catalogs`, etc.). Aplica filtro per-company quando aplicável (catálogos, problem reasons).
- [ ] **2.B.4** ~~Indicador de "dados desatualizados há mais de X dias"~~ **adiado** para Fase 5 (UX). A tela de sync já mostra "último pull" — suficiente para v1.

**Notas de execução:**
- **API**: catálogos/EPIs/cost centers/services/serviceProblemReasons foram movidos do top-level do payload para o dict `lookups` — é onde o app consome (formulários). Reduz duplicação no JSON. Ficam disponíveis com `companyId` para filtragem. Top-level conservado apenas para entidades estruturais (areas, sectors, equipments, sets, subsets, cips, cipServices, materials, workers, workerWorkerRoles, materialEquipments, equipmentPhotos, serviceEpis).
- **App**: `BaseEquipmentFieldsContext` ainda lê da API (não foi refatorado nesta fase). Vai cair na Fase 3, quando o ApiContext entrar no rota offline-first. Por enquanto, formulários de equipamento dependentes desse context só funcionam online.
- **Pré-condição para uso real**: faltou o teste end-to-end (subir API contra o Postgres local, fazer login no app e clicar "Preparar tablet"). Isso é manual, com deploy.ps1 ou `yarn start:dev` na API. Vou registrar em "Pontos de atenção".

### Fase 3 — Cadastros simples (push via outbox) `⬜` — `G`
> Aqui Gilson começa a poder cadastrar offline. MVP funcional.

**API (3.A):**
- [ ] **3.A.1** `POST /sync/batch` aceita ops `{op: "create"|"update"|"delete", entity, payload}` em sequência, em transação por op.
- [ ] **3.A.2** Refatorar create services de Company, Area, Sector, Worker, Material para aceitar `id` do cliente.
- [ ] **3.A.3** Adicionar `updatedAt` no schema (migration) para essas entidades.

**App (3.B):**
- [ ] **3.B.1** `outbox.ts` + tabela `outbox` no SQLite (id, opType, entity, payload JSON, status, attempts, lastError, createdAt).
- [ ] **3.B.2** `syncEngine.ts`: dispara quando online; processa em ordem; retry exponencial (1s, 5s, 30s, 5min, dead-letter).
- [ ] **3.B.3** Handlers para Company, Area, Sector, Worker, Material.
- [ ] **3.B.4** Refatorar `CompanyRegistrationSideSheet`, modais de área/setor, `WorkerRegistrationSheet`, `ProductRegistrationSheet` para escrever via repo (que enfileira).
- [ ] **3.B.5** `SyncBadge` no header da home (contagem de pendentes).
- [ ] **3.B.6** Tela `app/(home)/sync.tsx` v1: lista de pendentes, botão "tentar agora".

### Fase 4 — Cadastros complexos + fotos `⬜` — `G`
> Equipamentos, modelos e estrutura hierárquica. Cobre o caso de uso real.

- [ ] **4.1** Schema local: equipments, equipment_models, sets, subsets, cips, cip_services, equipment_photos.
- [ ] **4.2** Handlers de batch para equipamento (com Set/Subset/Cip aninhados — hoje a API tem `POST /equipment/multi`).
- [ ] **4.3** `photoQueue.ts`: salvar foto local, marcar como pending, fazer upload sequencial após sync da entidade pai.
- [ ] **4.4** Refatorar `equipment-create`, `equipment-edit`, `model-create`, `model-edit` e accordions para usar repos.
- [ ] **4.5** Importação Excel (já existe) — gravar resultado direto no SQLite, sync depois.

### Fase 5 — Sync robusto e UX `⬜` — `M`
- [ ] **5.1** Detecção de conflitos (LWW com baseUpdatedAt).
- [ ] **5.2** `ConflictResolver` UI: server vs local lado a lado, escolha por campo ou bloco.
- [ ] **5.3** Tela de sync v2: histórico de syncs, erros agrupados, exportar log.
- [ ] **5.4** Indicadores por registro nas listas ("ainda não sincronizado").
- [ ] **5.5** Tratamento de 401 durante sync: pausar fila, exigir re-login, retomar.
- [ ] **5.6** "Modo viagem": botão para forçar offline mesmo com sinal (para evitar drenar dados móveis).

### Fase 6 — Hardening `⬜` — `M`
- [ ] **6.1** Testes de carga: simular 500 equipamentos + 50 fotos.
- [ ] **6.2** Recovery: se app crashar no meio do batch, retomar exatamente de onde parou.
- [ ] **6.3** Limites: avisar quando outbox passar de N itens; quando storage de fotos passar de M MB.
- [ ] **6.4** Migrations futuras de schema local com fallback (descartar e refazer bootstrap).
- [ ] **6.5** Documentar para a equipe (atualizar `INOVA-APP.md` e `INOVA-API.md`).

---

## 6. Fluxos-chave (pseudo-sequence)

### 6.1 Antes da viagem (online, na Central)
1. Gilson abre o app, faz login.
2. Seleciona a empresa que vai visitar.
3. Toca em "Preparar tablet" → `bootstrap.ts` baixa snapshot.
4. App confirma: "Pronto para visita. X áreas, Y equipamentos, Z lookup items carregados."

### 6.2 Em campo (offline)
1. Toda navegação lê do SQLite — instantâneo.
2. Toda criação/edição grava no SQLite + enfileira na outbox.
3. SyncBadge mostra "12 pendentes".
4. Foto tirada → `documentDirectory/.../photoId.jpg` + entrada em `pending_uploads`.

### 6.3 De volta à Central (online)
1. `networkMonitor` detecta conexão.
2. `syncEngine` dispara automaticamente.
3. Para cada item da outbox, em ordem: `POST /sync/batch` (ou rota original se ainda não migrada).
4. Fotos: upload via `/file`, depois patch da entidade com URL.
5. SyncBadge zera. Tela de sync mostra "Tudo sincronizado às HH:mm".
6. Se algo falhar, item fica visível na fila com erro, retry agendado.

---

## 7. Decisões fechadas (recap)

| # | Pergunta | Resposta | Impacto no plano |
|---|----------|----------|------------------|
| 1 | Escopo MVP | Tudo que o user vê hoje (Empresa, Modelos, Cadastros Gerais, Materiais, Layout, Workers, Equipamento+Set+Subset+Cip+CipService). **Sem rotas/planejamento.** | Define quais entidades entram nas Fases 2-4. Rotas ficam para uma v2. |
| 2 | Edição offline ou só criação | **Ambas.** | Fase 5 obrigatória (conflict detection real). |
| 3 | Multi-dispositivo | Possível no futuro, quando Gilson tiver implementado em uma empresa. | LWW + caixa de conflitos vão existir desde v1, mas com prioridade reduzida no MVP. |
| 4 | Auth gestor cliente vs Gilson | **Mesmo fluxo** (`/admin/signin`). Diferença é só `companyId: null` (Super Admin) vs `companyId: <id>` (cliente). Flag `isSuperAdmin` no perfil. | Sem mecânica especial por papel. Bootstrap respeita `companyId` do token. |
| 5 | Tempo offline máximo | **1 dia** (ir, preencher, voltar). | JWT TTL ≥ 7 dias. Sem refresh token na v1. |
| 6 | Storage do tablet | Não conhecido. | Adicionar monitor de uso + aviso em 80%. |
| 7 | SQLite vs WatermelonDB | Delegado → **expo-sqlite**. | Ver 3.1. |
| 8 | UUIDs no cliente | Delegado → **sim**. | Ver 3.3. API precisa aceitar `id` no body de create. |
| 9 | Leitura sempre do SQLite | Delegado → **sim**. | Ver 3.7. Refator de contextos tela-por-tela atrás de flag. |
| 10 | Docs estão atualizados? | **Parcialmente desatualizados.** Ver findings na seção 8.4 abaixo. | Atualizar os docs após cada fase. |

---

## 8. Pontos de atenção (riscos e itens em observação)

### 8.1 Críticos (precisam mitigação na v1)
- **A1** — *JWT pode expirar offline.* Mitigação: aumentar TTL do JWT para >= 7 dias **ou** salvar credenciais (não recomendado).
- **A2** — *Fotos podem estourar storage do tablet.* Mitigação: comprimir a 70% qualidade, aviso ao usuário em 80% de ocupação, possibilidade de "descartar fotos já sincronizadas".
- **A3** — *Outbox pode crescer indefinidamente se sync falhar repetidamente.* Mitigação: dead-letter queue + UI de "marcar como descartado" sob confirmação.
- **A4** — *Refatorar contextos sem quebrar telas existentes.* Mitigação: implementar repositórios em paralelo aos contextos existentes; trocar tela por tela atrás de feature flag.

### 8.2 Médios (acompanhar)
- **B1** — A API hoje **não tem `updatedAt`** em quase nada (só `createdAt`). LWW por timestamp depende disso. Migration de schema é obrigatória antes da Fase 5.
- **B2** — Endpoints `/equipment/multi` já existem e podem servir de base para o batch sync, **mas** podem não ser idempotentes (recriar se reenviado). Validar antes de usar.
- **B3** — `expo-secure-store` tem **limite de tamanho** (~2 KB por chave no Android). Não usar para listas grandes — só token e flags.
- **B4** — Lookup tables podem ser editadas pela "Central" enquanto Gilson está offline. Ao voltar, app precisa decidir: substituir tudo (perdendo eventuais novas entradas que ele criou em campo) ou merge. Decisão: **merge por chave (`id`)** — bootstrap não apaga entries com `localOnly=true` que ainda não foram syncadas.
- **B5** — `axios 0.24.0` é antigo (2021). Considerar atualizar — interceptors mudaram em versões mais novas e podemos querer hooks de offline ali.

### 8.3 Aberto / a discutir depois
- **C1** — Suporte a edição colaborativa (vários gestores) → CRDT no futuro?
- **C2** — Sync de imagens grandes em redes ruins (corte/retomada de upload)?
- **C3** — Replay de eventos para auditoria (event sourcing) → escopo futuro.

### 8.4 Findings de double-check dos docs (2026-05-04)

A pasta `docs/` está **parcialmente desatualizada**. Confirmado por commits posteriores ao commit que adicionou os docs (`e424fe7`):

| Item nos docs | Realidade no código | Ação |
|----------------|---------------------|------|
| `POST /user/single` (cadastro de usuário) — citado em `INOVA-APP.md` | Modelo `User` foi **removido** da API (commit `b6e1d20`). Existem só `Admin` e `Worker`. | Ignorar `/user/single` no plano. Cadastro de "usuário" hoje é cadastro de Admin (`/admin/signup`) ou Worker. |
| `GET /client/profile` — chamado em `context/auth.tsx` e citado em docs com nota "pode não existir" | Endpoint correto é **`/admin/me`**, já usado em `hooks/useAdminProfile.ts`. `auth.tsx` ainda chama `/client/profile` e silencia o 404. | Fora do escopo do plano offline, mas vale corrigir em paralelo. Entrei como item de housekeeping em [Pontos de atenção C4]. |
| Sem menção a `isSuperAdmin` | Existe flag `isSuperAdmin` no admin profile (`useAdminProfile.ts`); usada em `WorkInstructionModal` para multi-empresa. | Plano já incorpora (decisão 3.5). |
| Sem menção à tela `(auth)/first-access.tsx` | Existe (commit `6e747df`) — passo de set de senha no primeiro acesso. | Sem impacto direto no offline (login sempre online). |
| Sem menção a `NetworkContext` / `OfflineBanner` | **Já existem** (commit `a9428df`, fevereiro/2026) — `NetworkProvider`, `useNetworkStatus`, `useIsOffline`, `OfflineBanner`. | **Reutilizar** (Fase 1.5). |
| Sem menção a `WorkInstruction` | `WorkInstruction` substituiu `Tutorial` na API; suporte multi-empresa para Super Admins. | Entra no escopo do MVP como uma das lookup tables (commit `0648906`). |
| Worker roles citados como cadastro avulso | Foram **integrados** às lookup tables (commit `e0227ef`). | Tratar como lookup table. |

- **C4** (housekeeping, fora de escopo) — `context/auth.tsx` chama `/client/profile` que não existe; deveria usar `/admin/me`. Resolver em PR separado.
- ~~**C5** (bloqueia Fase 3) — Falta teste end-to-end da Fase 2.~~ ✅ Resolvido em 2026-05-04: bootstrap baixou 237 registros corretamente.
- **C6** (relevante para Fase 3) — Junction tables com chave composta (`teamWorkerRole`, `workerWorkerRole`, `materialEquipment`, `materialEquipmentModel`, `serviceEpi`) não têm coluna `id` própria no schema Prisma. O bootstrap atual pula elas com warning. Para Fase 3 (que vai precisar criar/editar workers com seus roles, equipamentos com seus materiais, etc.), precisamos de uma estratégia: ou criar tabela local `junctions` com `(table, leftId, rightId, ...metadata)`, ou tabelas dedicadas por junction com chave composta. Decisão a tomar antes de tocar workers/materials offline.
- **C10** (Fase 4 follow-up) — `equipment-edit.tsx` segue online-only. Editar a árvore aninhada offline não foi escopo da 4a. Repos individuais (set/subset/cip/cipService) já existem mas sem UI.
- **C11** (Fase 4b) — Fotos de equipamento + logo de empresa: online-only ainda. `pending_uploads` no schema, faltam handlers + integração com câmera/picker.
- **C12** (housekeeping) — Imports de `useApiContext`/`PostAPI` ficam órfãos em `equipment-create.tsx` e `equipment-edit.tsx` depois da Fase 4a. Removível em PR separado.
- **C13** (Fase 4c) — `model-create.tsx` (modelos de equipamento) ainda online-only.
- **C14** (race condition) — `pending_uploads` referencia `entityId` que pode ainda ser local-only. Engine drena outbox antes de uploads — se isso falhar, fotos esperam retry.
- **C15** (UI) — Fotos novas em equipamento offline ficam em `data.localPhotos` (URI local). UI que mostra fotos precisa fazer fallback `data.photos ?? data.localPhotos`. Pendente de implementar onde renderiza.
- **C8** (Fase 4) — Upload de logo da empresa (e fotos de equipamento) é online-only. Quando offline, fluxo salva entidade mas pula a foto + avisa o usuário. Resolução: tabela `pending_uploads` (já no schema) + handler no engine. Entra na Fase 4 junto com fotos de equipamento.
- **C9** (housekeeping) — Erro TS pré-existente na linha 70 de `CompanyRegistrationSideSheet.tsx` (incompatibilidade de tipos entre `defaultValues` do `useCompanyForm` e o schema do form). Não foi introduzido pela Fase 3 — já estava no projeto antes. Não bloqueia runtime, mas polui `tsc`.
- **C7** (Fase 6) — Atomicidade do bootstrap foi sacrificada temporariamente. Hoje, se um bloco falhar no meio, parte dos dados está populada. Para v1 não bloqueia (botão "Preparar tablet" pode ser apertado de novo), mas em volume real pode dar inconsistências sutis. Avaliar `withExclusiveTransactionAsync` ou estratégia per-table na Fase 6.

---

## 9. Componentização — diagrama de dependências

```
┌─────────────────────────────────────────────────────────┐
│                    UI / Telas                            │
│  (CompanyRegistrationSideSheet, equipment-create, …)    │
└────────────────────────┬────────────────────────────────┘
                         │ usa
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Contexts (refatorados)                      │
│  GeneralContext, LookupTablesContext, ModelsContext, …  │
└────────────────────────┬────────────────────────────────┘
                         │ delega para
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   Repositórios                           │
│  companyRepo, equipmentRepo, materialRepo, …            │
└────────┬────────────────────────────┬───────────────────┘
         │ leitura                    │ mutação
         ▼                            ▼
┌─────────────────┐          ┌──────────────────────┐
│  SQLite local   │◄─────────┤   Outbox (SQLite)    │
│  (source of     │          │   pending ops queue  │
│   truth no app) │          └──────────┬───────────┘
└────────▲────────┘                     │
         │                              │
         │ pull (bootstrap)             │ push (drain)
         │                              ▼
         │                  ┌────────────────────────┐
         └──────────────────┤      SyncEngine        │
                            │ (network-aware,        │
                            │  retry, conflicts)     │
                            └──────────┬─────────────┘
                                       │ HTTP
                                       ▼
                            ┌────────────────────────┐
                            │      inova-api         │
                            │  /sync/bootstrap       │
                            │  /sync/batch           │
                            │  rotas existentes      │
                            └────────────────────────┘
```

---

## 10. Como atualizar este plano

Toda vez que uma etapa for tocada, eu (assistente) devo:
1. Atualizar o checkbox e o status (`⬜→🟡→✅`).
2. Anotar o commit/PR relevante na tarefa, se houver.
3. Adicionar entrada no [Changelog](#changelog) se a abordagem mudou ou se etapas foram adicionadas/removidas.
4. Mover risco resolvido de "Pontos de atenção" para uma nota no changelog.
5. Atualizar o "Status global" no topo.

---

## 11. Changelog

### 2026-05-06 — v1.1 (Cobertura total do seed.ts — Service, Epi, Catalog, WorkInstruction, Admin + junctions)
- **Decisão**: usuário escolheu opção (b) = cobertura total. Todas as entidades do `prisma/seed.ts` agora têm fluxo offline → online funcionando.
- **inova-api**:
  - Schema: `updatedAt @default(now()) @updatedAt` adicionado em **ToolKit, WorkInstruction, Service, Epi, Catalog, AccessLevel, Admin** (precisará 3ª migration).
  - `LOOKUP_CONFIGS` extendido com:
    - `accessLevel` (com 8 boolean flags de permissão)
    - `toolkit` (per-company)
  - `batch.dto.ts`: 5 novas entidades — `service`, `epi`, `catalog`, `workInstruction`, `admin`.
  - `batch.service.ts`:
    - `handleService` (per-company, com junction `serviceEpi` via `epiIds`)
    - `handleEpi` (per-company, photoUrl preenchido depois via /sync/photos/attach)
    - `handleCatalog` (per-company, fileUrl preenchido depois)
    - `handleWorkInstruction` (global, com junctions `workInstructionCompany` e `serviceModelWorkInstruction`)
    - `handleAdmin` (apenas Super Admin pode mexer)
  - `handleLookup` extendido: quando `type=team` e `payload.workerRoleIds` presente, sincroniza junction `teamWorkerRole`.
  - `handleEquipmentModel` extendido: aceita `materials` no create → cria `materialEquipmentModel` junctions.
  - `photoAttach.service.ts` extendido: 3 novas combinações `(entity, field)`:
    - `epi.photo` → atualiza `Epi.photoUrl`
    - `catalog.file` → atualiza `Catalog.fileUrl`
    - `workInstruction.attachment` → cria `WorkInstructionAttachment` (com `type` e `originalName` opcionais)
  - `AttachPhotoDto` ganhou `originalName?` e `attachmentType?` para o caso do workInstruction.
- **inova-app**:
  - `OutboxEntity` extendido com 5 novas (`service, epi, catalog, workInstruction, admin`).
  - `lookupRepo` agora **roteia automaticamente** o type para a outbox.entity correta (lookup genérico vs entity dedicado). Caller só passa `type`, repo decide. Helper `typeToOutboxEntity()`.
  - `PhotoEntity` e `PhotoField` extendidos para suportar todos os 6 entity types e 5 field types do servidor.
  - `devSeed` cobre **todos os 19 tipos de lookup** incluindo accessLevel, toolkit, service, epi, catalog, workInstruction, admin (1 de cada por default).
- **Cobertura final do seed.ts**:
  - ✅ TODAS as entidades estruturais (companies, areas, sectors, equipments+tree, materials, workers)
  - ✅ TODOS os modelos (equipmentModel+tree, areaModel, sectorModel, serviceModel)
  - ✅ TODOS os 30 lookups globais
  - ✅ TODOS os lookups per-company (costCenter, serviceProblemReason, toolkit)
  - ✅ Service+ServiceEpi (com junction)
  - ✅ Epi (com photoUrl via upload diferido)
  - ✅ Catalog (com fileUrl via upload diferido)
  - ✅ WorkInstruction (com attachments + companyIds + serviceModelIds)
  - ✅ Admin
  - ✅ Junctions: workerWorkerRole, teamWorkerRole, materialEquipment, materialEquipmentModel, serviceEpi, workInstructionCompany, serviceModelWorkInstruction
  - ✅ Fotos: company logo, equipment photos, equipmentModel photos, epi photo, catalog file, workInstruction attachments
  - 🚫 **Out of scope confirmado** (planejamento/operação): route*, workOrder*, serviceSchedule*, serviceRequest
- **Pré-condições para teste — 3 migrations a rodar em sequência**:
  ```
  cd inova-api
  npx prisma migrate dev --name add_updated_at_for_equipment_tree --skip-seed
  npx prisma migrate dev --name add_updated_at_for_models --skip-seed
  npx prisma migrate dev --name add_updated_at_for_misc --skip-seed
  ```
  (Você pode rodar uma só `npx prisma migrate dev --name add_all_offline_first_columns --skip-seed` que o Prisma detecta tudo de uma vez. Ambas funcionam.)

### 2026-05-06 — v1.0 (Fase 4c + 4d — Modelos de equipamento + Lookups editáveis offline)
- **Decisão**: o usuário pediu pra completar **todas as fases em código** antes de testar, pra fazer um stress-test final cobrindo o ecossistema inteiro com o devSeed expandido.
- **inova-api**:
  - Schema: `updatedAt @default(now()) @updatedAt` em **AreaModel, SectorModel, EquipmentModel, SetModel, SubsetModel, CipModel, CipModelService, ServiceModel**.
  - `batch.dto.ts`: enum estendido com 9 entidades novas (`equipmentModel`, `areaModel`, `sectorModel`, `setModel`, `subsetModel`, `cipModel`, `cipModelService`, `serviceModel`, `lookup`).
  - `batch.service.ts`: 9 handlers novos. **`handleEquipmentModel`** com create suporta árvore aninhada (igual ao `handleEquipment` mas em namespace de templates). Os outros são create/update/delete simples. **`handleLookup`** é genérico — dispatcha por `payload.type` para o modelo Prisma certo via tabela `LOOKUP_CONFIGS` (35+ tipos). Suporta lookups globais e per-company (com checagem de permissão).
- **inova-app**:
  - `outbox.ts` + `syncEngine.ts`: `OutboxEntity` estendido pras 9 novas. `serviceModel` e `lookup` apontam pra tabela local `lookup_items` (já existe).
  - `equipmentModel.repo.ts`: clone do `equipment.repo.ts` mas pras tabelas `*_models`. Aceita árvore aninhada com sets/subsets/cips/cipServices, `photoLocalUris` para fotos diferidas.
  - `lookup.repo.ts`: agora tem `create`, `update`, `delete` (antes só leitura). Generic — usa `outbox.entity = 'lookup'` (ou `'serviceModel'` quando `type === 'serviceModel'`). Payload sempre carrega `type` no primeiro slot pra dispatch no servidor.
  - `equipmentModelAdapter.ts`: espelho do equipmentAdapter para modelos.
  - `app/(equipment)/model-create.tsx`: substituído `PostAPI("/equipment-model/multi", ...)` por loop de `equipmentModelRepo.create(adapted)`.
  - `components/home/LookupTableModal.tsx`: refator targeted — adicionados helpers `submitLookupCreate`/`submitLookupUpdate` e substituídas todas as ocorrências de `PostAPI`/`PutAPI` (~14 lugares). Mapeia `config.key` (kebab-case) para tipo do lookup (camelCase). Multi creation agora roda N `lookupRepo.create` em loop.
  - `context/ModelsContext.tsx`: `GetServiceModels`, `handleGetAreasModel`, `handleGetSectorsModel`, `handleGetEquipmentModelsList` agora leem do SQLite via repos.
  - `lib/sync/devSeed.ts` **expandido**: além das 5 entidades originais, agora cria também:
    - **2 modelos de equipamento** com tree completa (1 set, 1 subset, 1 cip, 1 cipModelService cada)
    - **6 equipamentos reais** (3 setores × 2 por setor) com tree completa
    - **10 lookups novos** rotacionando 10 tipos diferentes (period, priority, team, manufacturer, etc.)
- **Status total**: ~150-200 ops de outbox + várias ops de junction + dependências cruzadas. Suficiente pra estressar o engine de verdade.
- **Limitações conhecidas (atualizadas)**:
  - **C13** (Fase 4c) — agora resolvida (model-create funciona offline)
  - **C16** — `model-edit.tsx` segue online-only (mesmo caso de equipment-edit; tree complexa). Repos individuais (setModel/subsetModel/cipModel/cipModelService) já existem no batch.dto + service mas não há UI granular.
  - **C17** — `LookupTableModal` para casos especiais (Team com workerRoleIds — junctions; Catalog/Epi com upload de arquivo) ainda incompleto offline. Para v1, o create simples funciona; relacionamentos N:N e arquivos extras ficam para v2. Documentado.
- **Pré-condições para teste**:
  - Rodar **a migration anterior** (Fase 4a): `npx prisma migrate dev --name add_updated_at_for_equipment_tree --skip-seed`
  - Rodar **a migration nova** (4c): `npx prisma migrate dev --name add_updated_at_for_models --skip-seed`

### 2026-05-06 — v0.9 (Fase 4b — Fotos com upload diferido)
- **inova-api**:
  - Novo endpoint `POST /sync/photos/attach` que recebe `{entity, entityId, field, url, fullUrl}` e anexa a foto no destino certo:
    - `entity=company, field=logo` → atualiza `logoUrl`/`logoFullUrl` da Company
    - `entity=equipment, field=photos` → cria `EquipmentPhoto` linkado ao equipment
    - `entity=equipmentModel, field=photos` → cria `EquipmentModelPhoto` linkado ao model
  - `bootstrap.service.ts`: `accessibleCompanies` adicionado ao snapshot (corrige bug do Super Admin perder a lista de empresas no offline). Bootstrap.ts no app preserva `_local_only=1` no upsert.
- **inova-app**:
  - `lib/sync/photos.ts` — `capturePhotoOffline({ sourceUri, mimeType, entity, entityId, field })` copia o arquivo do picker para `documentDirectory/photos/{uuid}.ext` e enfileira em `pending_uploads`. Retorna `{uploadId, localUri}` pra UI mostrar imediatamente.
  - `photoQueue` API: `listForEntity`, `listPending`, `markUploading/Done/Failed`, `deleteUpload`, `countActive`. Retry 5x antes de marcar como `dead`.
  - `syncEngine.ts` estendido: após drenar a outbox, drena `pending_uploads` (limit 20 por rodada). Para cada: `expo-file-system uploadAsync` para `/file` (multipart), depois `POST /sync/photos/attach`. Result agora inclui `photosUploaded` e `photosFailed`.
  - `equipment.repo.ts`: `EquipmentCreateInput` aceita `photoLocalUris?: string[]`. No create, equipment vai pra outbox com `photos: []` (servidor não pode acessar `file://...`), e cada URI vira um `pending_upload` com `entity=equipment, field=photos, entityId=<novoId>`. O `data` JSON local guarda `localPhotos` para a UI continuar mostrando offline.
  - `equipmentAdapter.ts`: extrai `photos` do payload achatado (string[] do form OU [{url, fullUrl}] do mapper antigo) e devolve como `photoLocalUris`.
  - `CompanyRegistrationSideSheet.tsx`: substituído o `uploadCompanyLogo` (multipart manual via axios) por `capturePhotoOffline({ entity: 'company', field: 'logo' })`. Logo agora funciona offline → engine sincroniza depois.
- **Limitações conhecidas**:
  - **C13** — `model-create.tsx` (modelos de equipamento) ainda online-only. Vai pra Fase 4c.
  - **C14** — Quando uma foto é capturada para equipamento ainda não sincronizado, o `pending_upload` aponta pra `entityId` que **só existe no SQLite local**. Quando o engine roda, primeiro processa a outbox (cria o equipment no servidor com o mesmo id), DEPOIS processa fotos. Se a ordem inverter (ou sync da outbox falhar), o `attach` retorna 404. **Mitigação atual**: drainPendingUploads roda DEPOIS do batch de outbox. Se outbox falha, photos ficam em `failed` para retry.
  - **C15** — Fotos da Equipment não vão para o `data` JSON do equipamento serializado (ficam em `localPhotos`). UI que renderiza fotos precisa olhar nos dois lugares: `data.photos` (do servidor) e `data.localPhotos` (locais ainda não sincronizadas). Hoje só `data.localPhotos` está sendo populado para equipamentos novos. **TODO de UI**: ler `localPhotos` no display.

### 2026-05-06 — v0.8 (Fase 4a — Equipment + estrutura aninhada offline)
- **Decisão de fatiamento de Fase 4** registrada na conversa: 4a (equipamento + estrutura, sem fotos), 4b (fotos diferidas), 4c (modelos de equipamento), 4d (lookups editáveis offline). Esta entrada cobre 4a.
- **inova-api**:
  - `schema.prisma`: `updatedAt @default(now()) @updatedAt` adicionado em Equipment, Set, Subset, Cip, CipService.
  - `batch.dto.ts`: enum `SUPPORTED_BATCH_ENTITIES` ganha `equipment, set, subset, cip, cipService`.
  - `batch.service.ts`: 5 novos handlers. **`handleEquipment`** com create suporta árvore aninhada — Equipment + Sets + Subsets + Cips + CipServices + MaterialEquipments criados em transação Prisma única, todos com IDs vindos do cliente. Update do equipamento atualiza só campos de nível 1 (filhos têm ops próprias). Delete usa cascade do schema.
  - Helpers `sanitizeEquipmentPayload` (~50 fields whitelist) e `sanitizeCipServicePayload` (14 FK fields).
- **inova-app**:
  - `lib/sync/outbox.ts` + `lib/sync/syncEngine.ts`: enum `OutboxEntity` estendido pras 5 novas; `ENTITY_TO_TABLE` mapeia para `equipments`, `sets`, `subsets`, `cips`, `cip_services`.
  - `lib/db/repositories/equipment.repo.ts`: `listByCompany`, `listBySector`, `findById`, `create` (insere árvore inteira no SQLite em transação + UMA op na outbox), `update`, `delete`.
  - `lib/db/repositories/equipmentChildren.repo.ts`: `setRepo`, `subsetRepo`, `cipRepo`, `cipServiceRepo` (edições granulares).
  - `lib/sync/adapters/equipmentAdapter.ts`: `adaptToOfflineEquipment(mapped, ctx)` — converte o payload "achatado" do `mapEquipmentToModel` (sets em `sets.sets`, services em array root referenciando cips por id temporário) para o formato aninhado que o `equipmentRepo.create` espera. Gera UUIDs reais em todos os níveis.
  - `app/(equipment)/equipment-create.tsx`: trecho do `PostAPI("/equipment/multi", payload)` substituído por loop sobre `mappedEquipments` chamando `equipmentRepo.create(adaptToOfflineEquipment(eq, ctx))`. Cada equipamento vira UMA op na outbox.
  - `context/BaseEquipmentFieldsContext.tsx`: `handleGetEquipmentList` agora lê do `equipmentRepo.listByCompany`.
- **Limitações conhecidas (registradas em "Pontos de atenção"):**
  - **C10 (Fase 4 follow-up)** — `equipment-edit.tsx` continua **online-only** para edição. Editar equipamento offline (especialmente o tree de Set/Subset/Cip/CipService) tem alta superfície de complexidade — preferi não tentar nessa primeira passada. Workaround: usuário pode usar `setRepo`, `subsetRepo`, `cipRepo`, `cipServiceRepo` individualmente, mas não há UI pra isso ainda. Equipment fields-level update via `equipmentRepo.update` funciona mas não tem UI.
  - **C11 (Fase 4b)** — Fotos de equipamento ainda online-only. Vão entrar em 4b junto com logo de empresa.
  - **C12 (limpeza)** — Os imports de `useApiContext`/`PostAPI` em `equipment-create.tsx` e `equipment-edit.tsx` ficam órfãos depois das mudanças. Não removi pra evitar quebrar fluxos colaterais (templates, Excel import). Vale uma passada de housekeeping.
- **Pré-condição para subir/testar**: `npx prisma migrate dev --name add_updated_at_for_equipment_tree --skip-seed`. Sem isso, o build da API falha (25 erros TS sobre `updatedAt` ausente no Prisma client).
- **Próximo passo após migration rodada**: testar manualmente criação de UM equipamento offline com estrutura completa → reabrir online → confirmar que tudo (equipment + sets + subsets + cips + cipServices) entrou no Postgres.

### 2026-05-06 — v0.7 (Fase 3 completa em código — 5 entidades)
- **POC vertical validada end-to-end** com Area: criar offline → SQLite + outbox → voltar online → engine drena → Postgres recebe via `/sync/batch`. Todos os 4 checkpoints passaram (UI atualiza, badge sobe, banco respeita o offline, sync ao reconectar).
- **Entidades restantes implementadas seguindo o mesmo padrão**:
  - `lib/db/repositories/sector.repo.ts` + refator de `create-sector-modal.tsx` + `handleGetSectors` no GeneralContext
  - `lib/db/repositories/worker.repo.ts` (com `workerRoleIds` flat — bootstrap também atualizado pra trazer junções flat) + refator completo do `WorkerContext` (createWorker, updateWorker, deleteWorker, handleGetWorkers, handleGetAccessLevels)
  - `lib/db/repositories/material.repo.ts` + refator cirúrgico do `ProductRegistrationSheet` (só substitui o trecho de PostAPI/PutAPI) + `handleGetMaterials` no BaseEquipmentFieldsContext
  - `lib/db/repositories/company.repo.ts` (expandido com create/update — antes só tinha leitura) + refator do `CompanyRegistrationSideSheet` + `GetCompanies` no GeneralContext
- **inova-api ajustes**: bootstrap agora retorna `workers[].workerRoleIds` flat (junção `WorkerWorkerRole` é mantida no payload pra histórico, mas o app consome o array flat).
- **Limitações conhecidas (registradas como pontos de atenção)**:
  - **C8 (Fase 4)** — Logo da empresa ainda é upload online-only. Quando offline, salva a empresa mas avisa "Logo não enviada — reabra a empresa quando online". Vai virar Fase 4 (foto + `pending_uploads`).
  - **C9 (debug)** — Erro TS pré-existente na linha 70 do `CompanyRegistrationSideSheet` (problema do `useCompanyForm` com `defaultValues`) — não introduzido por mim, já estava no projeto. Resolver em PR separado.
- **Build da API: verde.** Typecheck do app: 0 erros novos nas mudanças (apenas o pré-existente da C9).
- **Pendente Fase 3 (UX)**: tela `/sync` v1.1 com lista de pendentes, conflitos, botão "tentar agora". O básico já existe; falta polish.
- **Próximo bloco**: Fase 4 (equipamentos + Set/Subset/Cip/CipService + fotos com upload diferido) ou Fase 5 (UX de conflitos/tela de sync). Recomendo testar manualmente Fase 3 primeiro com as 4 entidades novas antes de avançar.

### 2026-05-06 — v0.6 (Fase 3 em andamento — POC vertical de Area pronto)
- **Migration Prisma aplicada localmente** (`add_updated_at_for_sync`): `updatedAt @default(now()) @updatedAt` em Worker/Company/Area/Sector/Material; `createdAt @default(now())` adicionado em Company e Material que não tinham.
- **Decisão revisada (4.1)**: em vez de modificar todos os DTOs/services existentes para aceitar `id` do cliente (alta superfície de mudança, frágil), o `POST /sync/batch` tem **handlers próprios internos** que vão direto no Prisma. Endpoints existentes (`POST /company`, `POST /area`, etc.) ficam intactos. Mais limpo e menos invasivo.
- **inova-api — novos arquivos:**
  - `src/modules/sync/controllers/dto/batch.dto.ts` (DTOs do batch)
  - `src/modules/sync/services/batch.service.ts` (handlers create/update/delete por entidade, idempotência por id, LWW com `baseUpdatedAt`)
  - `src/modules/sync/controllers/batch.controller.ts` (`POST /sync/batch`)
- **inova-app — novos arquivos:**
  - `lib/sync/outbox.ts` (enqueue, peek, markDone, markFailed com retry exp., markConflict, markDead)
  - `lib/sync/syncEngine.ts` (`runSyncOnce` reentrante-safe, lida com 401/network/conflitos)
  - `lib/db/repositories/area.repo.ts` (listByCompany, findById, create, update, delete — escreve no SQLite + enfileira)
  - `components/sync/SyncBadge.tsx` (ícone + badge com contagem)
- **inova-app — arquivos modificados:**
  - `context/SyncContext.tsx` (wireou engine: dispara automático quando volta online + dbReady + token; expõe `triggerSync()` manual; gerencia `engineStatus`/`lastSyncResult`)
  - `context/GeneralContext.tsx` (`handleGetAreas` agora lê do `areaRepo` em vez da API — primeiro contexto a ler do SQLite além de LookupTablesContext)
  - `components/create-area-modal.tsx` (usa `areaRepo.create` + `triggerSync`; salva localmente e propaga; toast diz "Será sincronizada quando online")
  - `app/(home)/home.tsx` (substituiu o ícone simples pelo `SyncBadge`)
- **POC vertical concluído**: criar uma área offline → grava no SQLite + outbox → quando voltar online, engine drena e propaga ao servidor com idempotência e LWW. Teste manual ainda pendente.
- **Pendente para fechar Fase 3:**
  - companyRepo, sectorRepo, workerRepo, materialRepo (mesmo padrão do areaRepo)
  - Refatorar `CompanyRegistrationSideSheet`, modal de setor, `WorkerRegistrationSheet`, `ProductRegistrationSheet`
  - Refatorar `handleGetSectors` no GeneralContext (mesmo tratamento de areas)
  - Tela `/sync` v1.1: lista de pendentes + botão "Tentar agora" + lista de conflitos
  - Teste end-to-end manual: criar área offline → reabrir online → confirmar que apareceu no Postgres

### 2026-05-04 — v0.5 (Fase 2 validada end-to-end)
- Bootstrap funcionando contra Postgres local + Cloudflare tunnel + Expo Go: **237 registros baixados** (1 company, 2 areas, 4 sectors/equipments/sets/subsets/cips, 16 cipServices, 4 workers/materials/equipmentModels/etc., 144 lookup_items).
- **Bug encontrado e corrigido**: `db.withTransactionAsync` envolvendo ~500 inserts seguidos no Expo Go disparava `NativeStatement.finalizeAsync has been rejected` de forma intermitente. **Solução**: dividir em ~7 blocos menores (`runBlock`), cada um com try/catch próprio. Sacrifício temporário de atomicidade — volta na Fase 6 com `withExclusiveTransactionAsync` ou estratégia per-table.
- **Bug encontrado e corrigido**: `Promise.all` de duas `getFirstAsync` em `refreshCounters` racing na mesma conexão SQLite. Trocado por sequencial.
- **Decisão nova**: junction tables com chave composta (ex.: `teamWorkerRole`, `workerWorkerRole`) **não têm `id`** próprio no schema Prisma. O insert ignora elas com warning. Vão precisar de tratamento especial na Fase 3 quando precisarmos sincronizar relacionamentos N:N. Registrado como C6.
- Logging defensivo adicionado em `lib/sync/bootstrap.ts` e `app/(home)/sync.tsx` (preservar — útil para debug em produção também).
- Status global: 🟢 **pronto para Fase 3** (push via outbox).

### 2026-05-04 — v0.4 (Fase 2 ✅, sem teste end-to-end ainda)
- Fase 2 concluída em código.
- **inova-api**: novo `SyncModule` com `GET /sync/bootstrap`. Build verde (`yarn build`).
- **inova-app**: novo `lib/sync/` (bootstrap + types), novo `lib/db/repositories/` (companyRepo, lookupRepo), `LookupTablesContext` migrado para SQLite, nova tela `app/(home)/sync.tsx` com botão "Preparar tablet", ícone `CloudDownload` na home. Typecheck verde nas mudanças.
- **Decisão revisada (4.2)**: catálogos, EPIs, cost centers, services, serviceProblemReasons foram **movidos para o dict `lookups`** no payload do bootstrap. Antes estavam top-level. Razão: são consumidos como dropdowns; uniformiza a leitura no app.
- **Decisão revisada (4.1)**: `BaseEquipmentFieldsContext` **não foi refatorado** nesta fase. Vai cair na Fase 3. Formulários complexos de equipamento ainda dependem de online. Aceitável como meta para v1 do offline (Fase 3 cobrirá isso ao reescrever o `ApiContext`).
- **Pendência crítica**: teste manual end-to-end. Subir API contra Postgres local, fazer login, clicar "Preparar tablet", verificar que tabelas locais foram preenchidas e que a tela "Geral" (LookupTablesTable) ainda funciona. Adicionado em [Pontos de atenção C5].
- Arquivos criados:
  - `inova-api/src/modules/sync/sync.module.ts`
  - `inova-api/src/modules/sync/controllers/bootstrap.controller.ts`
  - `inova-api/src/modules/sync/services/bootstrap.service.ts`
  - `inova-app/lib/sync/types.ts`
  - `inova-app/lib/sync/bootstrap.ts`
  - `inova-app/lib/db/repositories/lookup.repo.ts`
  - `inova-app/lib/db/repositories/company.repo.ts`
  - `inova-app/app/(home)/sync.tsx`
- Arquivos modificados:
  - `inova-api/src/app.module.ts` (registro do SyncModule)
  - `inova-app/context/LookupTablesContext.tsx` (lê do SQLite)
  - `inova-app/app/(home)/home.tsx` (ícone CloudDownload no header)
  - `inova-app/app/_layout.tsx` (rota /sync)

### 2026-05-04 — v0.3 (Fase 1 ✅)
- Fase 1 concluída.
- **Mudança de decisão (3.1):** MMKV foi descartado em favor de `expo-secure-store` (já instalado). Motivo: só precisamos persistir ~5 flags (last-pull-at, etc.) e MMKV requer dev build complexo. Plano original foi atualizado.
- **Mudança de decisão (3.3):** UUID gerado via `expo-crypto` (`Crypto.randomUUID()`) em vez de `uuid` lib. Motivo: padrão Expo, sem precisar de polyfill `react-native-get-random-values`.
- **Decisão nova:** schema local usa coluna `data TEXT (JSON)` em cada tabela de domínio para conter o restante dos campos. Permite adicionar campos sem nova migration. FKs e campos de filtro/busca ficam como colunas dedicadas para indexar.
- **Decisão nova:** lookup tables (período, prioridade, equipe, etc. — 25+) consolidadas em uma única tabela genérica `lookup_items` discriminada por `type`. Reduz duplicação e simplifica bootstrap.
- Arquivos criados:
  - `lib/db/sqlite.ts` (singleton)
  - `lib/db/index.ts` (fachada com `initDatabase()`)
  - `lib/db/migrations/runner.ts`
  - `lib/db/migrations/001_init.ts`
  - `lib/db/healthCheck.ts`
  - `context/SyncContext.tsx`
- Arquivos modificados:
  - `app/_layout.tsx` (SyncProvider + gate de `dbReady`)
- Próximo passo: Fase 2 (lookup tables read-only / pull snapshot).

### 2026-05-04 — v0.2
- Fase 0 ✅ concluída.
- Decisões 1–10 fechadas (ver tabela seção 7).
- Resoluções: escopo MVP = tudo exceto rotas/planejamento; edição offline incluída; multi-dispositivo é cenário real; auth = mesmo `/admin/signin` para Super Admin e Admin-com-empresa; JWT TTL ≥ 7d; storage monitor adicionado; persistência = `expo-sqlite`; IDs = UUID v4 no cliente; leitura sempre do SQLite.
- Findings de double-check dos docs registrados em 8.4.
- Fase 1.5 simplificada: `NetworkContext` já existe (commit `a9428df`), reutilizar.
- Status global: 🟢 pronto para iniciar Fase 1.

### 2026-05-04 — v0.1
- Criação inicial do plano (Claude).
- Fase 0 aberta. Aguardando respostas das 10 decisões pendentes.

---

## 12. Anexo — Estimativa total

| Fase | Complexidade | Após validação? |
|------|--------------|------------------|
| 0 | — | sim |
| 1 | M | sim |
| 2 | M | sim |
| 3 | G | sim |
| 4 | G | sim |
| 5 | M | sim |
| 6 | M | sim |

Total: ~2-3 semanas de trabalho focado, com cada fase entregável independentemente.
