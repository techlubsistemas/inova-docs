# Plano V2 — Sync offline-first sem fricção

> **Status global:** 🟢 Todas as 6 fases implementadas em código em 2026-05-11. Aguardando teste manual.
> **Substitui:** `OFFLINE-FIRST-PLANO.md` (V1, parado por UX ruim — bootstrap manual obrigatório e mono-empresa).
> **Responsável técnico:** Claude (assistente).

## 1. Contexto

O plano V1 entregou plumbing sólida (SQLite local, repositórios, outbox, batch endpoint, fotos diferidas, LWW) mas com UX ruim:

- `GET /sync/bootstrap` é mono-empresa → Super Admin precisa selecionar.
- Botão "Preparar tablet" é passagem obrigatória → se esquecer, chega no pátio sem lookups.
- Não suporta Super Admin criando empresa nova do zero offline com fluidez.

V2 mantém a plumbing e **redesenha apenas a orquestração + UX**.

## 2. Princípio guia

> **"O usuário abre o app e usa."** Sem tela de preparação. Sem seleção de empresa para sync. Auto-pull silencioso quando online; offline é só "o mesmo app, sem rede".

## 3. Premissas (validadas com o usuário em 2026-05-11)

| # | Premissa |
|---|----------|
| P1 | Super Admin (Gilson) tem ~5 empresas-cliente — cacheamos todas, sem workspace seletivo. |
| P2 | Gilson não tem conforto com tecnologia → "abrir e usar" é prioridade absoluta. |
| P3 | Admin-com-companyId só vê/cacheia a própria empresa. |
| P4 | Auto-pull em foreground/login + botão manual opcional. |
| P5 | Aviso de dados antigos se ficou >7 dias offline. |
| P6 | Super Admin pode cadastrar **todos** os campos do `seed.ts` offline (globais e per-company). |
| P7 | Lookups globais existem por padrão, mas todos editáveis offline (criar novos entries). |
| P8 | Tela `sync.tsx` vira tela de status/diagnóstico, sem CTA bloqueante. |
| P9 | `devSeed` mantido como stress-test sintético. |
| P10 | Login sempre online; JWT TTL longo. |

## 4. O que aproveitamos (não tocar)

- Schema SQLite + migrations + repositórios.
- Outbox + syncEngine + retry exponencial + handlers.
- `POST /sync/batch` (handlers de ~20 entidades, LWW, idempotência).
- `POST /sync/photos/attach` + upload diferido.
- Migrations Prisma com `updatedAt` em todas entidades sincronizáveis.
- `NetworkContext` + `SyncContext` (estrutura geral).

## 5. O que removemos ou invertemos

- Tela `app/(home)/sync.tsx` deixa de ser passagem obrigatória.
- Botão "Preparar tablet" deixa de ser CTA principal.
- `GET /sync/bootstrap?companyId=X` deixa de exigir `companyId` para Super Admin.
- `selectedCompany` deixa de ser pré-condição para sync (continua sendo só filtro de UI).

---

## 6. Fases

### Fase A — API: bootstrap multi-empresa — ✅

- [x] **A.1** `bootstrap.service.ts` já tratava multi-empresa para Super Admin (sem `companyId` na query → retorna todas). Auditado, mantido.
- [x] **A.2** `serverTime` já presente no envelope.
- [x] **A.3** `scope.companyIds` no envelope cobre o caso (renomeio para `accessibleCompanyIds` adiado — opcional).
- [x] **A.4** JWT TTL aumentado de `7d` para `30d` em `auth.module.ts`.

### Fase B — App: sync invisível — ✅

- [x] **B.1** `lib/sync/autoPull.ts` criado com `maybeAutoPull({ force })` — throttle 5min via `SecureStore`, coalesce de chamadas concorrentes, skip offline/sem-token/db-not-ready.
- [x] **B.2** Triggers integrados no `SyncContext`: AppState=active, login (primeira vez com token+rede+db), mudança de rede para online.
- [x] **B.3** `runBootstrap` já tratava multi-empresa (`accessibleCompanies`).
- [x] **B.4** `sync.tsx` já não bloqueia por `selectedCompany`; `SyncContext` também não.
- [x] **B.5** `_layout.tsx` mostra overlay "Baixando dados…" enquanto `isFirstPullRunning` (flag nova no SyncContext, ativa só quando `lastPullAt === null`).

### Fase C — Super Admin cria empresa nova offline — ✅ (auditoria)

- [x] **C.1** Fluxo `CompanyRegistrationSideSheet` → `companyRepo.create` → outbox `company.create` → API `handleCompany` verificado. `isSuperAdmin` permite criar qualquer companyId, idempotente por `op.id`.
- [x] **C.2** Lookups per-company já passam `companyId` no payload do `handleLookup`. Aceito que a empresa pode ainda não existir no servidor — ordem do outbox garante company.create vir antes.
- [x] **C.3** Lookups globais editáveis via `LookupTableModal` + `lookupRepo.create` confirmado.
- [x] **C.4** Outbox preserva ordem de inserção; batch executa sequencialmente.

> Ressalva: não foi feita auditoria caso-a-caso dos ~35 tipos de lookup. Testar empiricamente via Fase F (devSeed sem companyId).

### Fase D — Tela de status — ✅

- [x] **D.1** `sync.tsx`:
  - Título alterado para "Status de sincronização".
  - Banner explicativo no topo: sync é automático, esta tela é diagnóstico.
  - Botão "Atualizar dados do servidor" rebaixado para botão outline pequeno ("Forçar atualização agora").
- [x] **D.2** `SyncBadge` no header já apenas navega para `/sync` (sem disparar bootstrap).

### Fase E — Banner de dados antigos — ✅

- [x] **E.1** `OfflineBanner` mostra cor amarelo-escuro + texto "Dados desatualizados (há X dias)" se `lastPullAt > 7 dias`.
- [x] **E.2** Vermelho + texto "Você nunca sincronizou" se `lastPullAt === null` e offline.

### Fase F — devSeed como stress test — ✅

- [x] **F.1** `runDevSeed` agora aceita `companyId` opcional; quando ausente, força `createCompany: true` e usa a empresa nova como alvo dos dependentes (simula o cenário Super Admin offline criando empresa do zero).
- [x] **F.2** Botão na tela de status mostra label diferente conforme cenário ("popular empresa atual" vs "criar empresa nova do zero").

**Protocolo de stress test:**
1. Login online com Super Admin → primeiro bootstrap roda.
2. Ativar modo avião.
3. Em `/sync`, sem empresa selecionada (ou após reset), clicar "Stress-test: criar empresa nova do zero".
4. Conferir que `outboxCount` sobe pra ~100.
5. Desativar modo avião. Engine drena automaticamente.
6. Conferir que empresa + áreas + setores + equipamentos + lookups aparecem no Postgres.

**Total estimado:** 6–7 dias úteis, cada fase mergeable independente.

## 7. Pontos abertos

- Tempo aceitável de primeiro bootstrap (se >30s, considerar paralelismo).
- Valor real do throttle do auto-pull (5 min é chute, ajustar em campo).
- Comportamento se token expira mid-sync (pausa + banner sem interromper).

## 8. Changelog

### 2026-05-11 — v2.1 (todas as 6 fases concluídas em código)
- **Achado importante**: ao auditar Fase A, descobri que o `bootstrap.service.ts` já implementava multi-empresa para Super Admin. O verdadeiro problema do V1 era a UX (botão "Preparar tablet" obrigatório) e não a API. Isso encurtou A.1–A.3 para zero trabalho.
- **API**:
  - `inova-api/src/shared/auth/auth.module.ts`: JWT TTL `7d` → `30d`.
- **App** — arquivos criados:
  - `inova-app/lib/sync/autoPull.ts` — módulo dedicado com throttle 5min e coalesce de chamadas concorrentes.
- **App** — arquivos modificados:
  - `inova-app/context/SyncContext.tsx`: integrou `autoPull`, adicionou triggers AppState/login/online, expõe `isFirstPullRunning`.
  - `inova-app/app/_layout.tsx`: overlay "Baixando dados…" no primeiro pull após login.
  - `inova-app/app/(home)/sync.tsx`: título "Status de sincronização", banner explicativo, botão pull rebaixado, devSeed adapta label.
  - `inova-app/components/OfflineBanner.tsx`: 3 níveis (offline+nunca / offline+>7d / offline+recente).
  - `inova-app/lib/sync/devSeed.ts`: `companyId` opcional → quando ausente, cria empresa nova e usa como alvo.
- **Verificações**: typecheck OK em todos os arquivos tocados (no inova-app e inova-api).
- **Pendente**: teste manual end-to-end (subir API contra Postgres, app no Expo, simular cenário Super Admin criando empresa do zero offline).

### 2026-05-11 — v2.0 (criação do plano)
- Plano V1 considerado completo em código mas com UX inaceitável.
- 10 perguntas respondidas pelo usuário em 2026-05-11.
- Plano V2 escrito com 6 fases focadas em UX e multi-empresa.
- Início imediato pela Fase A.
