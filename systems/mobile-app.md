# inova-app

Aplicativo mobile (tablet) para cadastro em campo com sincronização
offline-first.

**Repo:** [github.com/techlubsistemas/inova-app](https://github.com/techlubsistemas/inova-app)

## Stack

- **Framework:** React Native 0.81 + Expo 54
- **Roteamento:** expo-router
- **Storage local:** expo-sqlite + SecureStore
- **HTTP:** axios via `ApiContext`
- **State:** Context API (vários: GeneralContext, ModelsContext, SyncContext, LookupTablesContext, BaseEquipmentFieldsContext, etc.)
- **Styling:** NativeWind 4 (Tailwind para RN)
- **Excel:** lib `xlsx` (parsing client-side)
- **Tipos compartilhados:** `@types/equipmentStructure.ts`, `@types/models.ts`, etc.

## Telas principais

### Auth

| Rota | Tela |
|---|---|
| `app/(auth)/login.tsx` | Login email/senha |
| `app/(auth)/first-access.tsx` | Primeiro acesso (trocar senha temporária) |

### Home

| Rota | Tela |
|---|---|
| `app/(home)/home.tsx` | Dashboard inicial com cards de operação |
| `app/(home)/sync.tsx` | Status de sincronização (outbox + pending uploads) |
| `app/(home)/select-company-routes.tsx` | Seleção de empresa para super admin |
| `app/(home)/routes-organization.tsx` | Organização de rotas |

### Cadastro de Equipamentos

| Rota | Tela |
|---|---|
| `app/(equipment)/layout.tsx` | Layout Empresa → Área → Setor → Equipamento (tree view) |
| `app/(equipment)/equipment-create.tsx` | Criar 1+ equipamentos (com 7 acordeões + importação XLSX) |
| `app/(equipment)/equipment-edit.tsx` | Editar equipamento existente |
| `app/(equipment)/model-create.tsx` | Criar modelo de equipamento |
| `app/(equipment)/model-edit.tsx` | Editar modelo |

### Workers

| Rota | Tela |
|---|---|
| `app/(worker)/list.tsx` | Lista de colaboradores com criação rápida |

### Outras

| Rota | Tela |
|---|---|
| `app/(category-dashboard)/category-dashboard.tsx` | Categorias de cadastro (material, serviço, equipamento, etc.) |

## Offline-First

Detalhes completos em [decisions/005-offline-first.md](../decisions/005-offline-first.md).

**Resumo:**
1. Usuário cadastra qualquer entidade → grava em SQLite local
2. Entrada é enfileirada na `outbox` (tabela SQLite)
3. Ao conectar à internet, `syncEngine` drena outbox via `POST /sync/batch`
4. Conflitos resolvem por LWW (`updatedAt` mais recente vence)
5. Fotos sobem via `POST /file` (pending_uploads queue separada)

**Repositórios SQLite** em `lib/db/repositories/`:
- `area.repo.ts`, `sector.repo.ts`, `equipment.repo.ts`, `equipmentModel.repo.ts`
- `material.repo.ts`, `worker.repo.ts`, `lookup.repo.ts`
- `equipmentChildren.repo.ts` (sets/subsets/cips)
- `company.repo.ts`

**Migrations SQLite** em `lib/db/migrations/`.

**Adapters** (form data → SQLite shape) em `lib/sync/adapters/`.

## Hierarquia de Contexts

```
SessionProvider
  NetworkProvider
    SyncProvider
      ApiContextProvider
        GeneralContextProvider
          EntitlementProvider
            ModelsContextProvider
              ActionSheetProvider
                BaseEquipmentFieldsProvider
                  LookupTablesProvider
                    {App}
```

`EntitlementProvider` busca `GET /entitlement/me` e expõe `hasModule(m)`. A home
só apresenta os cadastros quando `CADASTROS` está contratado; caso contrário,
exibe um aviso de módulo não contratado. A trava efetiva é do backend (`403`).
Ver [overview/modulos-contratados.md](../overview/modulos-contratados.md).

## Cadastros — referência cruzada

A documentação detalhada dos campos e fluxos de cadastro (Equipment, Model,
Worker, Material) está consolidada nesta doc:

[guides/developer/cadastros-mobile.md](../guides/developer/cadastros-mobile.md)
*(em construção — será criado a partir de `CADASTROS-E-FLUXOS.md` original)*

## XLSX Import

Templates gerados pelo backend (`GET /equipment/template`, `GET /equipment-model/template`).
Parser local em `lib/equipmentExcelImport.ts` e `lib/modelExcelImport.ts`.

Estrutura do template (4 abas):
1. **Modelos** — campos base (1 linha por modelo)
2. **Estrutura** — Set/Subset/CIP (N linhas, agrupadas por "Nome do Modelo")
3. **Materiais** — materiais associados
4. **Servicos** — services com link via "Cip - Nome"

Células de FK no formato `Nome [ID: uuid]` para validação.

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-app
cd inova-app
npm install
# Configure EXPO_PUBLIC_API_URL no .env (ou eas.json para builds)
npx expo start
```

## Limitações conhecidas

- **10 erros TypeScript pré-existentes** em `mapEquipmentToModel` sobre tipagem de
  `AssemblySet[]` (não bloqueia build via Metro/Babel; precisa fix futuro com
  index signature ou cast).
- **Worker table** filtra por `accessLevel` (objeto) — refatoração antiga deixou
  o context populando só `accessLevelId`. Hoje a tela aparenta vazia (resolvido
  parcialmente, mas ainda pode aparecer).
- **Console.log em produção** silenciados via `if (__DEV__)` wrap.

## Decisões arquiteturais relevantes

- [005 — Offline-first mobile](../decisions/005-offline-first.md)
- [002 — Portar cadastros para o web](../decisions/002-portar-cadastros-para-web.md)
  (agora cadastros existem em paralelo no inova-adm)
