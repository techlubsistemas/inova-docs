# inova-api

Backend NestJS — fonte única de verdade do ecossistema Inova.

**Repo:** [github.com/techlubsistemas/inova-api](https://github.com/techlubsistemas/inova-api)

## Stack

- **Framework:** NestJS 11
- **ORM:** Prisma 6 + PostgreSQL
- **Auth:** JWT (módulo customizado)
- **Storage:** Cloudflare R2
- **Validação:** class-validator + Zod (env)
- **Excel:** ExcelJS (templates de importação)
- **Sync mobile:** módulo dedicado (`/sync`)

## Estrutura de módulos

```
src/modules/
├── account/       admin, accessLevel
├── apk/           APK upload (super admin)
├── catalog/       catálogos de materiais
├── cms-*          7 módulos do site institucional (auth, articles, cases,
│                  content, glossary, health, leads, public, sectors,
│                  settings, tracking)
├── company/       empresas
├── dashboard/     indicadores (KPIs)
├── entitlement/   módulos contratados por empresa (gestão dos entitlements)
├── oil-analysis/  coleta e análise de amostras de óleo
├── training/      treinamentos (catálogo + execução pelo worker)
├── academy/       trilhas comerciais, aulas, público, progresso e eventos
├── s360/          proxy seguro de resultados laboratoriais por obra/empresa
├── file/          upload genérico para R2 (POST /file, auth required)
├── layout/        área, setor, equipamento, set/subset/cip, lookups operacionais
│                  (~30 controllers de entidade)
├── model/         areaModel, sectorModel, equipmentModel, setModel, etc.
├── quiz/          inova-diagnosis (POC interno)
├── safety-condition/  lookup específico
├── sync/          /sync/batch (offline-first) + bootstrap + photoAttach
└── worker/        worker + worker-auth (auth CPF)
```

## Endpoints principais

### Auth

| Endpoint | Quem usa | O que faz |
|---|---|---|
| `POST /admin/signin` | admin web + mobile-app | Login com email/senha → JWT |
| `POST /auth/worker/login` | worker-app | Login com CPF/senha → JWT |
| `POST /auth/worker/first-access` | worker-app | Troca senha temporária |
| `POST /cms-auth/signin` | inova-admin | Login CMS → JWT |

### Cadastros (CRUD padrão)

Padrão de endpoints por entidade:

```
GET    /:entity              Lista (com ?companyId= se company-scoped)
GET    /:entity/single/:id   Detalhe
POST   /:entity/single       Criar 1
POST   /:entity/multi        Criar em lote
PUT    /:entity/single/:id   Editar 1
PUT    /:entity/multi        Editar em lote
DELETE /:entity?:plural=     Deletar (query param com IDs separados por vírgula)
```

**Entidades com CRUD completo seguindo o padrão:**
- `equipment`, `equipment-model`
- `area`, `sector`, `area-model`, `sector-model`
- `material`, `material-type`, `material-family`
- `service`, `service-model`, `service-type`
- `worker` (variante: usa `/workers/:id` em vez de `/workers/single/:id`)
- 25+ lookups (priority, period, manufacturer, etc.)

### Endpoints especiais

| Endpoint | Propósito |
|---|---|
| `GET /equipment/template` | Download XLSX template para importação de equipamentos |
| `GET /equipment-model/template` | Idem para modelos |
| `POST /equipment/multi` + `POST /equipment-model/multi` | Importação em lote (após parse cliente do XLSX) |
| `POST /file` | Upload de arquivo (200MB max). Retorna `{ url, fullUrl }`. **Requer auth.** |
| `POST /sync/batch` | Drena outbox dos apps mobile offline (ver `decisions/005-offline-first.md`) |
| `GET /sync/bootstrap` | Dump inicial de dados para apps recém-instalados |
| `GET /entitlement/me` | Módulos contratados da empresa (super admin informa `?companyId=`) |
| `PUT /entitlement/:companyId` | Define os módulos contratados de uma empresa (super admin) |

## Multi-tenancy (companyId resolution)

Para endpoints company-scoped, a API resolve o `companyId` assim:

```typescript
// Pattern em endpoints que aceitam ambos:
const finalCompanyId = jwtCompanyId === 'admin'
  ? bodyOrQueryCompanyId
  : jwtCompanyId;

if (!finalCompanyId || finalCompanyId === 'admin') {
  throw new BadRequestException('Empresa não selecionada.');
}
```

- **Admin de empresa:** `companyId` vem do JWT, ignora valor do body/query (segurança)
- **Super admin:** `companyId` precisa vir explícito no body/query (não pode usar JWT="admin")

## Controle de acesso por módulo (entitlements)

Cada empresa contrata um subconjunto de módulos; a API libera apenas o
contratado. A trava é aplicada por:

- **`@RequiresModule(CompanyModule.X)`** — decorator de classe nos controllers
  de cada módulo.
- **`EntitlementGuard`** — guard global (`APP_GUARD`), após o `AuthGuard`. No-op
  onde não há `@RequiresModule`; onde há, retorna `403` se a empresa não tiver o
  módulo. **Super admin** (`companyId === 'admin'`) ignora o gate.

O login do worker devolve os `modules` habilitados, e o gate vale igualmente para
as rotas consumidas pelo app do colaborador (o `companyId` do JWT do worker é
resolvido pelo `AuthGuard`).

Lookups/parâmetros e endpoints de infraestrutura (auth, company, `/file`,
`/sync`, etc.) **não** são gateados. Detalhes, mapa módulo→controller e regras de
retrocompatibilidade em
[overview/modulos-contratados.md](../overview/modulos-contratados.md).

## Schema do banco

Schema completo em `prisma/schema.prisma`. Tabelas principais
no [data-model.md](../overview/data-model.md).

**Migrations:** `prisma/migrations/` — algumas com nome vazio
(`20260401185655_`) dificultam auditoria histórica.

## Variáveis de ambiente

Definidas em `src/shared/env/env.ts` (validado via Zod):

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `JWT_SECRET` | ✅ | Segredo do JWT |
| `JWT_EXPIRES_IN` | ✅ | Ex: `7d` |
| `CLOUDFLARE_ACCOUNT_ID` | ✅ | R2 |
| `CLOUDFLARE_R2_ACCESS_KEY` | ✅ | R2 |
| `CLOUDFLARE_R2_SECRET_KEY` | ✅ | R2 |
| `CLOUDFLARE_R2_BUCKET` | ✅ | R2 bucket name |
| `CLOUDFLARE_URL` | ✅ | URL pública do CDN R2 |
| `PORT` | – | Default `3333` |

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-api
cd inova-api
npm install
cp .env.example .env  # preencher
npx prisma migrate dev
npx prisma db seed    # cria empresas Alpha/Beta + admins de teste
npm run start:dev     # :3333
```

**Credenciais de teste após seed:**
- `admin@inova.com` (super admin — senha pessoal, não default)
- `admin@alpha.com` / `Senha@123` (admin empresa Alpha)
- `admin@beta.com` / `Senha@123` (admin empresa Beta)

## Smoke test

Script em `scripts/smoke-test.sh` valida 27 cenários backend
(Fase 0 reparos, endpoints novos, templates XLSX, CRUD genérico).

```bash
EMAIL=admin@alpha.com PASSWORD='Senha@123' bash scripts/smoke-test.sh
```

## Decisões arquiteturais relevantes

- [005 — Offline-first mobile](../decisions/005-offline-first.md)
- [003 — Fechar endpoints públicos sensíveis](../decisions/003-fechar-endpoints-publicos.md)
- [004 — Refactor Team-WorkerRole](../decisions/004-team-worker-role.md)
