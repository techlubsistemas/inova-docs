# Módulos Contratados (Entitlements)

O Inova é comercializado por **módulos**: cada empresa cliente contrata um
subconjunto de funcionalidades, e o sistema libera apenas o que foi contratado.
O controle é **por empresa** e vale em toda a stack — API, painel web e apps
mobile.

A regra de ouro: **o backend é a trava efetiva**. O frontend esconde o que não
está contratado por questão de experiência de uso, mas mesmo um acesso direto
(URL ou chamada de API) é bloqueado no servidor.

## Os 7 módulos

Definidos no enum `CompanyModule` (`prisma/schema.prisma`):

| Módulo | Abrange |
|---|---|
| `CADASTROS` | Estrutura, equipamentos, modelos, áreas, setores, serviços, materiais e parâmetros |
| `PLANEJAMENTO` | Rotas e agendamento de serviços (planejamento / programação) |
| `ORDENS_SERVICO` | Ordens de serviço (admin e execução pelo worker) |
| `ANOMALIAS` | Anomalias / solicitações de serviço |
| `DASHBOARD` | Painel de indicadores |
| `TREINAMENTOS` | Catálogo de treinamentos e acompanhamento de conclusão |
| `ANALISE_OLEO` | Coleta e análise de amostras de óleo |

## Modelo de dados

```prisma
model CompanyEntitlement {
  companyId String        @db.Uuid
  module    CompanyModule
  enabled   Boolean       @default(true)
  // ...
  @@id([companyId, module])
}
```

- Uma linha por par **(empresa, módulo)**, com a flag `enabled`.
- **Retrocompatibilidade:** uma empresa **sem nenhum registro** em
  `company_entitlements` é tratada como **todos os módulos habilitados**. Isso
  preserva o comportamento de empresas anteriores ao controle por módulo.
- A lógica fica em `EntitlementService` (`getEnabledModules`, `isEnabled`,
  `setModules`). `setModules` faz upsert de todos os módulos de uma vez: os que
  não estão na lista enviada ficam `enabled = false`.

## Gestão dos módulos

Apenas o **super admin** define o que cada empresa contratou.

| Endpoint | Quem usa | O que faz |
|---|---|---|
| `GET /entitlement/me` | admin de empresa / super admin | Lista os módulos habilitados (super admin informa `?companyId=`) |
| `PUT /entitlement/:companyId` | super admin | Define o conjunto de módulos contratados da empresa |

No painel web, a tela **Empresas** (`/empresas`, visível só para super admin)
consome esses endpoints com caixas de seleção por módulo.

## Enforcement no backend

A trava é aplicada por dois componentes:

- **`@RequiresModule(CompanyModule.X)`** — decorator de classe aplicado em cada
  controller que pertence a um módulo (`src/shared/decorators/RequiresModule.decorator.ts`).
- **`EntitlementGuard`** — registrado como **guard global** (`APP_GUARD` em
  `app.module.ts`), logo após o `AuthGuard`. É no-op onde não há
  `@RequiresModule`; onde há, lê `request.companyId` e bloqueia (`403`) se a
  empresa não tiver o módulo.

Pontos importantes:

- O `AuthGuard` global popula `request.companyId` tanto para o JWT de **admin**
  quanto para o de **worker**, então o gate vale igualmente para o app do
  colaborador.
- **Super admin** (`companyId === 'admin'`) **ignora o gate** — enxerga tudo.
- O login do worker (`POST /auth/worker/login`) devolve os `modules` habilitados
  no objeto `worker`, para o app saber o que exibir sem uma chamada extra.

### Mapa módulo → controllers

| Módulo | Controllers gateados |
|---|---|
| `CADASTROS` | `area`, `sector`, `equipment`, `set`, `subset`, `cip`, `cipService`, `service`, `material`, `toolkit`, `serviceRequest`, `equipment-model` e os de `model/` (`areaModel`, `sectorModel`, `setModel`, `subsetModel`, `cipModel`, `cipModelService`, `serviceModel`) |
| `PLANEJAMENTO` | `route`, `planning`, `filterCatalogs`, `filterServices` |
| `ORDENS_SERVICO` | `workOrder` (rotas de admin e de worker) |
| `DASHBOARD` | `dashboard` |
| `TREINAMENTOS` | `training` (admin) + `worker-training` |
| `ANALISE_OLEO` | `oil-analysis` (admin) + `worker-oil` |

### O que NÃO é gateado (por desenho)

- **Lookups / Parâmetros** (priority, manufacturer, worker-role, unit, etc.) —
  dados de referência transversais, consumidos por vários módulos. Permanecem
  acessíveis; o painel só não os exibe quando `CADASTROS` está ausente.
- **Infraestrutura** — autenticação, empresas, usuários, upload de arquivo
  (`/file`), sincronização (`/sync`), APK e os módulos de CMS.
- **Leituras de referência do worker em campo** — `work-instruction/worker/me`
  e `service-problem-reason/worker/me` (read-only durante a execução).
- **`ANOMALIAS`** não tem controller dedicado no backend (anomalias hoje vivem
  embutidas em ordens de serviço / solicitações). Por isso esse módulo é
  refletido **apenas no frontend**.

## Enforcement no frontend

O frontend não substitui a trava do servidor — ele evita exibir o que a empresa
não contratou e tolera o `403` quando ele acontece.

### inova-adm (painel web)

- `EntitlementContext` busca `GET /entitlement/me` e expõe `hasModule(m)`.
- O **menu lateral** oculta os itens cujo módulo não está contratado.
- O **`ModuleRouteGuard`** (no layout do dashboard) bloqueia o acesso por URL
  direta a uma rota de módulo não contratado e redireciona para a primeira rota
  disponível.
- O item **Dashboard** está associado ao módulo `DASHBOARD`.

### inova-worker-app (app do colaborador)

- O login traz os `modules`, que ficam guardados junto com os dados do worker
  no SecureStore. `useAuth().hasModule(m)` expõe a checagem.
- A home oculta o atalho de **Treinamentos** e a lista de **Ordens de Serviço**
  conforme o contratado; o botão **Coletar amostra de óleo** depende de
  `ANALISE_OLEO`.
- Sessões antigas, sem `modules` salvos, liberam tudo no app (o backend continua
  travando).

### inova-app (cadastro em campo)

- `EntitlementProvider` busca `GET /entitlement/me` (JWT de admin) e expõe
  `hasModule(m)`.
- A home só apresenta os cadastros quando `CADASTROS` está contratado; caso
  contrário, exibe um aviso de módulo não contratado.

## Observações operacionais

- **Mudanças de contrato só refletem no próximo login** das sessões de admin e
  worker (os apps leem os módulos no login). O backend, porém, passa a aplicar a
  mudança imediatamente.
- O bootstrap inicial de uma empresa (módulos contratados) pode ser feito pela
  tela **Empresas** ou pelo seed de produção
  (`prisma/seed-production.ts`, ver [deploy](../guides/operations/deploy.md)).

Decisão de design: [decisions/007-entitlements-por-modulo.md](../decisions/007-entitlements-por-modulo.md).
