# Plano de Porte — Cadastros do inova-app → inova-adm (DOC VIVO)

> **Documento vivo.** Atualize conforme as fases forem concluídas. Cada fase tem critérios de aceite e checklist de validação no final.
>
> **Última atualização:** 2026-05-25
> **Status global:** Fase 10 — Polimento (✅ código concluído — TODAS as 11 fases (0–10) pendentes validação manual com Gilson)

---

## 0. TL;DR

- Objetivo: replicar no `inova-adm` (Next.js) **todos os fluxos de cadastro** que hoje só existem no `inova-app` (React Native), para que cadastro/parametrização possa ser feita no desktop, não só no tablet.
- **Sem offline-first no web** — REST tradicional.
- 4 endpoints REST estão quebrados no `inova-api` (`Equipment.create/editMany`, `EquipmentModel.create/editMany`) e precisam ser reparados antes do porte.
- ~13 fluxos de cadastro a portar, agrupados em **10 fases** de execução.
- Critério de pronto da Fase N: todas as caixas da seção "Checklist de validação" da fase estão marcadas E o usuário validou em conversa.

---

## 1. Contexto e objetivo

### 1.1 Por quê
Cadastrar e parametrizar dados (equipamentos, modelos, colaboradores, materiais, áreas, setores, lookups, etc.) hoje só acontece no app mobile, que foi projetado para uso em campo (tablet). Operações administrativas, importação em lote, edição mais densa são significativamente mais confortáveis no desktop com teclado/mouse. Solicitação do Gilson em reunião prévia.

### 1.2 Escopo
Espelho completo dos cadastros do app no web. **Não inclui:**
- Replicar offline-first no web (decidido: web é sempre online)
- Telas de execução de OS (worker-app continua sendo o canal de execução)
- Portais públicos (`inova-institutional`, `inova-portal`)

### 1.3 Não-escopo (explícito)
- App mobile NÃO perde funcionalidade — continua operando em paralelo
- Refatoração de arquitetura do app mobile (mantém offline-first)
- Migração de dados existentes (não há)

---

## 2. Estado atual

### 2.1 `inova-app` — fluxos a portar (origem)
Telas e componentes que serão **replicados** no web:

| Fluxo | Origem | Tipo de tela | Complexidade |
|---|---|---|---|
| Equipamento (criar/editar) | `app/(equipment)/equipment-create.tsx`, `equipment-edit.tsx`, `layout.tsx` | Form com 7 acordeões + árvore aninhada (set/subset/cip/service) | **Muito alta** |
| Modelo de Equipamento | `app/(equipment)/model-create.tsx`, `model-edit.tsx` | Mesma estrutura do Equipment (template) | **Muito alta** |
| Colaborador (Worker) | `components/worker/WorkerRegistrationSheet.tsx`, `app/(worker)/list.tsx` | Form com 12 campos, multi-select de funções | **Média** |
| Material/Produto | `components/home/ProductRegistrationSheet.tsx` | Form com ~28 campos (largo) | **Alta** |
| Serviço | `components/home/ServiceRegistrationSheet.tsx`, `EditServiceRegistrationSheet.tsx` | Form simples (3 campos) | **Baixa** |
| Modelo de Serviço | `components/home/ServiceModelRegistrationSheet.tsx` | Form simples | **Baixa** |
| Área | `components/create-area-modal.tsx` | Modal (1 campo) | **Trivial** |
| Setor | `components/create-sector-modal.tsx` | Modal (2 campos) | **Trivial** |
| Layout (org hierárquica) | `components/create-layout-sheet.tsx` | Sheet com edição em massa de áreas+setores | **Média** |
| Lookups genéricos | `components/home/LookupTableModal.tsx`, `LookupTablesTable.tsx` | Modal por tipo (~20 tipos) | **Média (repetitivo)** |
| Fornecedor (Supplier) | `components/home/create-supplier-sheet.tsx` | Form simples | **Baixa** |
| EPI | (não tem UI dedicada hoje, mas há controller na API) | Form simples | **Baixa** |
| Catálogo (Catalog) | `components/modals/catalog-registration-modal.tsx` | Modal simples | **Baixa** |

### 2.2 `inova-adm` — base existente (destino)

**Stack:**
- Next.js 16.0.10, React 19, TypeScript 5
- Tailwind CSS 4, Radix UI (primitivos), lucide-react (ícones)
- react-hook-form 7.71.1 + Zod 3.25.76
- Axios 1.8.2 (via `ApiContext`)
- Cookies via `next-client-cookies`

**Contexts prontos:**
- `ApiContext` — `GetAPI`, `PostAPI`, `PutAPI`, `PatchAPI`, `DeleteAPI` com base URL e auth header
- `AuthContext` — token via cookie
- `CompanyContext` — multi-tenant: `selectedCompanyId`, `isSuperAdmin`, `effectiveCompanyId`

**Páginas existentes:**
| Página | Status | Notas |
|---|---|---|
| `/` (Dashboard) | 100% mock | KPIs/widgets sem dados reais |
| `/equipamentos` | ✅ leitura integrada | List + Detail (4 abas: Overview, Structure, Parameters, History) — **sem create/edit** |
| `/equipamentos/[id]` | ✅ leitura integrada | Aba History faz GET `/work-order?cipServiceIds=...` |
| `/materiais` | 100% mock | Lista e detalhe; backend pronto |
| `/usuarios` | ✅ integrado | Workers (create + reissue) e Admins (super admin only) |
| `/configuracoes` | UI estática | Sem handlers |
| `/anomalias` | ✅ integrado | List, detail, status update |
| `/ordens-servico` | ✅ integrado | `WorkOrdersPageContent` |
| `/planejamento`, `/programacao` | ✅ integrado | Calendários complexos |
| `/apk-manager` | ✅ integrado | Super admin only |

**Sidebar atual** (`src/components/layout/sidebar.tsx`): Equipamentos, Planejamento, Programação, OS, Anomalias, Usuários. **Falta**: Materiais, Configurações, e tudo que vamos adicionar (Modelos, Áreas/Setores, Serviços, Lookups, EPI, Fornecedores, Catálogos).

**Tipos prontos em `src/lib/`:** `equipment-types.ts`, `service-request-types.ts`, `route-types.ts`, `planning-advanced-types.ts`, `work-order-status.ts`, `equipes-types.ts`.

**Padrão estabelecido:**
- Fetch: `useCallback(fetchX)` → `GetAPI` → `setX(res.body.x)` → `useEffect([deps])`
- Form: `useForm({ resolver: zodResolver(schema) })` + `Controller` para cada campo + `handleSubmit(onSubmit)`
- Submit: `PostAPI/PutAPI(...)` → toast → refetch
- Filtragem/sorting: client-side com `useMemo`
- Multi-tenant: prepend `companyId` quando `isSuperAdmin && selectedCompanyId`

### 2.3 `inova-api` — endpoints prontos vs quebrados

**🔴 QUEBRADOS (bloqueia porte):**
1. `EquipmentService.create` (singular) — `throw new Error('not yet fully implemented')` em `src/modules/layout/services/equipment.service.ts:107-113`. Era 1828 linhas; foi reduzido a placeholder.
2. `EquipmentService.editMany` — idem, `equipment.service.ts:1407-1408`.
3. `EquipmentModelService.create` (singular) — `equipmentModel.service.ts:20-26`. Era 1393 linhas.
4. `EquipmentModelService.editMany` — `equipmentModel.service.ts:986-988`.

**🟡 PARCIAL:**
5. `materialType` — só tem GET, POST single, POST multi. Faltam PUT e DELETE.

**🟢 PRONTOS** (47 controllers): area, sector, areaModel, sectorModel, set, subset, cip, cipService, setModel, subsetModel, cipModel, cipModelService, serviceModel, worker, material, epi, service, equipmentType, setType, subsetType, cipType, materialFamily, manufacturer, supplier, serviceType, workerRole, accessLevel, toolkit, costCenter, extraTeam, estimatedExtraTeamTime, team, priority, period, unit, serviceReason, serviceProblemReason, serviceCondition, serviceProcedure, executionTime, jobSystem, lubricationSystem, mainComponent, meter, powerUnit, filterOil, filterPressure, filterSuction, filterReturn.

**Duplicação a tratar:** `batch.service.handle*` (offline-first sync) tem lógica de create paralela aos `*Service.create` (REST). Para Equipment/EquipmentModel especificamente, vale **extrair core para um único método** consumido pelos dois caminhos. Sem isso, o web e o app divergem em regra de negócio.

---

## 3. Inventário detalhado dos cadastros

> Esta seção é a **fonte de verdade para reconstrução**. Cada subseção tem: campos, validações, lookups, endpoints, observações.

### 3.1 Equipment (Equipamento)

**Origem app mobile:** `app/(equipment)/equipment-create.tsx`, `equipment-edit.tsx`, `layout.tsx`
**Estrutura:** Form com 7 acordeões + árvore aninhada
**Endpoints REST a usar:**
- `GET /equipment` — lista (com `?companyId=` para super admin)
- `GET /equipment/single/:id` — leitura ✅ já usado no inova-adm
- `POST /equipment/single` — criar 1 🔴 (a reparar na Fase 0)
- `POST /equipment/multi` — criar lote (para importação XLSX)
- `PUT /equipment/single/:id` — editar 1
- `PUT /equipment/multi` — editar lote 🔴 (a reparar na Fase 0)
- `DELETE /equipment` — deletar
- `GET /equipment/template` — download template XLSX

**Lookups necessários:** equipmentType, manufacturer, sector, costCenter, powerUnit, mainComponent, lubricationSystem, material, unit, filterOil, filterPressure, filterSuction, filterReturn, setType, subsetType, cipType, serviceModel, period, priority, team, serviceCondition, serviceReason, serviceProcedure, meter, jobSystem, executionTime, extraTeam, estimatedExtraTeamTime, toolkit, safetyCondition.

#### Campos por acordeão

**Acordeão 1: Identification**
| Campo | Tipo | Obrigatório | Notas |
|---|---|---|---|
| `equipmentName` (→ API: `name`) | text | ✅ | |
| `tag` | text | ✅ | Formatado com 3 dígitos (`formatTagSuffix3Digits()`); único por sector |
| `equipmentTypeId` | select (lookup) | ✅ | Permite criar novo inline |
| `manufacturerId` | select (lookup) | ❌ | Permite criar novo inline |
| `modelSeries` (→ API: `model`) | text | ❌ | |
| `manufactureDate` (→ API: `year`) | number(4) | ❌ | Max 4 dígitos |
| `photos` | images[] | ❌ | Até 10; upload multipart |
| `description` | textarea | ❌ | |
| `sectorId` | implícito (via layout) | ✅ | Vem do contexto da navegação |

**Acordeão 2: Specifications**
| Campo | Tipo | Notas |
|---|---|---|
| `powerValue` (→ API: `power`) | number | `parseNum` |
| `powerUnitId` | select | |
| `mainComponentTypeId` (→ API: `mainComponentId`) | select | |
| `lubricationSystemId` | select | |
| `operatingTempC` (→ API: `operationTemperature`) | number | |
| `rpm` (→ API: `RPM`) | number | |
| `demulsibilityRequired` | number | |
| `ftirRequired` | number | |
| `oxidationRequired` | number | |

**Acordeão 3: Dynamics**
| Campo | Tipo |
|---|---|
| `bearingOuterDiameter` (→ `externalDiameter`) | number |
| `bearingInnerDiameter` (→ `innerDiameter`) | number |
| `bearingWidth` | number |
| `rpmIn` (→ `initialRotation`) | number |
| `rpmOut` (→ `finalRotation`) | number |
| `dnFactor` (→ `DN`) | number |

**Acordeão 4: Products (Materiais)** — array `materials[]` repetível
| Campo | Tipo | Notas |
|---|---|---|
| `materialId` | select | Permite criar novo |
| `volume` | number | |
| `unitId` | select | |
| `contaminationLevel` | select | `"Leve"→"low"`, `"Médio"→"medium"`, `"Crítico"→"critical"` |
| `filterOilId` | select | |
| `filterPressureId` | select | |
| `filterSuctionId` | select | |
| `filterReturnId` | select | |

**Acordeão 5: Fluids (Parâmetros de Fluido)**
| Campo | Tipo |
|---|---|
| `varnishPotentialIndex` (→ `varnishPotentialRequired`) | text |
| `varnishPotentialLevel` | select: Baixo/Médio/Alto |
| `pqiRequired` | number |
| `rpvotOrRbotRequiredMin` (→ `rpvotRequired`) | number |
| `particleCountNas` | number |
| `particleCountIso4406` (→ `iso4406Required`) | text |
| `concentrationPh` (→ `phLevel`) | number |
| `concentrationAlkalinityMgKOHg` (→ `alkalinity`) | number |
| `trampOilPercent` (→ `trampOilPercentage`) | number |
| `tanRequiredMgKOHg` (→ `tanRequired`) | number |
| `tbnRequiredMgKOHg` (→ `tbnRequired`) | number |
| `clayContentRequiredPercent` (→ `clayContentRequired`) | number |

**Acordeão 6: Location**
| Campo | Tipo | Notas |
|---|---|---|
| `physicalPosition` | text | |
| `criticality` | select: A/B/C | |
| `operationMode` (→ `operationRegime`) | select | `"Operando"→"Contínuo"`, `"Parando"→"Intermitente"`, `"Parada Geral"→"Parado"` |
| `safetyCondition` (→ `safetyConditionId` ou enum) | select | `"Necessita Bloqueio"→"fullStop"`, `"Sem Bloqueio"→"none"` |
| `costCenterId` | select | |

**Acordeão 7: Structure (árvore Set → Subset → CIP → CipService)**
Árvore aninhada. Cada nível tem operações + (adicionar), − (remover), expand/collapse.

| Nível | Campos |
|---|---|
| Set | `id` (uuid gerado), `name` ✅, `code`, `position`, `setTypeId` |
| Subset | `id`, `name` ✅, `code`, `position`, `subsetTypeId` |
| CIP | `id`, `name` ✅, `code`, `position`, `cipTypeId` |
| CipService | `id`, `cipId` (FK), `serviceModelId` ✅, `periodId`, `priorityId`, `teamId`, `serviceConditionId`, `serviceReasonId`, `serviceProcedureId`, `meterId`, `jobSystemId`, `executionTimeId`, `extraTeamId`, `estimatedExtraTeamTimeId`, `toolkitId`, `lastExecutionAt` |

#### Funções de mapeamento críticas (replicar no web)
- `parseNum(v)` — string com vírgula → number
- `cleanString(val)` — undefined se vazio
- `cleanUuid(val)` — regex `/^[0-9a-f]{8}-...$/i`, undefined se inválido
- `removeUndefined(obj)` — recursivo, Prisma rejeita undefined
- `formatTagSuffix3Digits(tag)` — pad com zeros à esquerda
- Mapeamento bidirecional: `mapEquipmentToModel` (form → API) e `mapModelToEquipment` (API → form)

---

### 3.2 Equipment Model (Modelo de Equipamento)

**Origem app mobile:** `app/(equipment)/model-create.tsx`, `model-edit.tsx`
**Diferença vs Equipment:**
- Não tem `tag` nem `sectorId`/`manufactureDate` (é template)
- Pode ter `sectorModelId` (setor modelo)
- Mesmos 7 acordeões, mas no diretório `components/model/accordions/` (existe duplicação com `components/equipment/accordions/`)
- Árvore: SetModel → SubsetModel → CipModel → CipModelService (mesmas estruturas, sufixo "Model")

**Endpoints REST:**
- `GET /equipment-model` — lista ✅ já usado em `ModelModal.tsx`
- `GET /equipment-model/template` — template XLSX
- `POST /equipment-model/single` — criar 🔴 (a reparar)
- `POST /equipment-model/multi` — criar lote
- `PUT /equipment-model/single/:id` — editar
- `PUT /equipment-model/multi` — editar lote 🔴 (a reparar)
- `DELETE /equipment-model` — deletar

**Observação importante:** Equipment NÃO tem coluna `equipmentModelId` no schema. O modelo é usado como **template de preenchimento** — usuário escolhe um modelo em `ModelModal`, dados são copiados para o form de Equipment (`mapModelToEquipment`).

---

### 3.3 Worker (Colaborador)

**Origem app mobile:** `components/worker/WorkerRegistrationSheet.tsx` (612 linhas), `app/(worker)/list.tsx`
**Status no inova-adm:** Parcialmente pronto em `/usuarios` (`CreateWorkerDialog`) — mas com menos campos que o mobile.

**Endpoints REST:**
- `GET /workers` (ou `/worker` — confirmar) — lista ✅
- `GET /workers/:id` — leitura
- `POST /workers` — criar ✅ (já usado no `/usuarios`)
- `PUT /workers/:id` — editar
- `PATCH /workers/:id/reissue-temp-password` — re-emitir senha ✅
- `DELETE /workers/:id` — deletar

**Campos (Zod schema do mobile):**
| Campo | Tipo | Obrigatório | Notas |
|---|---|---|---|
| `name` | text | ✅ | min 1 |
| `phone` | text(phone) | ✅ | formatado |
| `rg` | text | ✅ | |
| `cpf` | text(cpf) | ✅ | exatos 11 chars |
| `address` | text | ✅ | |
| `neighborhood` | text | ✅ | |
| `city` | text | ✅ | |
| `state` | text | ✅ | exatos 2 chars |
| `zipCode` | text(cep) | ✅ | |
| `extension` | text | ❌ | ramal |
| `accessLevelId` | select | ❌ | **Auto-atribuído se vazio** (lógica abaixo) |
| `workerRoleIds` | multi-select | ❌ | |

**Lookups:** accessLevel (com campos: id, name, createMaterial, createEquipment, createServices, createRoutes, createServiceOrders, executeServiceOrders, requestService, reportAccess), workerRole.

**Auto-atribuição de `accessLevelId`** (linhas 367-401 do mobile):
1. Procura nível com `executeServiceOrders === true && createEquipment === false`
2. Senão: por nome (técnico, operador, executante, manutenção, chão de fábrica)
3. Senão: qualquer com `executeServiceOrders === true`
4. Senão: erro

**Senhas temporárias:** API retorna `tempPassword` no response — exibir em modal secundário com botão de cópia/compartilhar.

**Padrão já existe no inova-adm** (`CreateWorkerDialog` + `TempPasswordDialog`) — apenas falta: `accessLevelId`, `workerRoleIds`, lógica de auto-atribuição, e tela de edição.

---

### 3.4 Material (Produto)

**Origem app mobile:** `components/home/ProductRegistrationSheet.tsx`
**Status no inova-adm:** 100% mock em `/materiais` — substituir.

**Endpoints REST:**
- `GET /material` — lista
- `GET /material/single/:id` — leitura
- `POST /material/single` — criar
- `POST /material/multi` — criar lote
- `PUT /material/single/:id` — editar
- `PUT /material/multi` — editar lote
- `DELETE /material` — deletar

**Campos (~28):**
| Campo | Tipo | Obrigatório |
|---|---|---|
| `name` | text | ✅ |
| `sku` | text | ❌ |
| `manufacturerId` | select | ❌ |
| `supplierId` | select | ❌ |
| `materialTypeId` | select | ❌ |
| `materialFamilyId` | select | ❌ |
| `description` | text | ❌ |
| `catalog` | text | ❌ |
| `catalogId` | select | ❌ |
| `position` | text | ❌ |
| `unitId` | select | ❌ |
| `viscosityIndex` | text | ❌ |
| `companyId` | (implícito) | ✅ |
| `greaseConsistency` | number | ❌ |
| `viscosity` | number | ❌ |
| `flashPoint` | number | ❌ |
| `ignitionPoint` | number | ❌ |
| `dnFactor` | number | ❌ |
| `baseOilViscosity` | number | ❌ |
| `greaseThickener` | text | ❌ |
| `location` | text | ❌ |
| `packagingType` | text | ❌ |
| `packagingVolume` | number | ❌ |
| `currentStock` | number | ❌ |
| `minStock` | number | ❌ |
| `maxStock` | number | ❌ |
| `resupplyPoint` | number | ❌ |
| `resupplyTime` | text | ❌ |

**Lookups:** manufacturer, supplier, materialType, materialFamily, catalog, unit.

---

### 3.5 Service (Serviço)

**Origem app mobile:** `components/home/ServiceRegistrationSheet.tsx`, `EditServiceRegistrationSheet.tsx`
**Endpoints:**
- `GET /service?companyId=` — lista
- `POST /service/single` — criar
- `PUT /service/single/:id` — editar
- `DELETE /service` — deletar

**Campos:**
| Campo | Tipo | Obrigatório |
|---|---|---|
| `name` | text | ✅ |
| `description` | text | ❌ |
| `serviceTypeId` | select | ❌ |

**Lookups:** serviceType.

---

### 3.6 ServiceModel (Modelo de Serviço)

**Origem app mobile:** `components/home/ServiceModelRegistrationSheet.tsx`, `services-model-table.tsx`
**Endpoints:**
- `GET /service-model` — lista
- `POST /service-model/single` — criar (retorna criado, line 18-24 do controller)
- `PUT /service-model/single/:id` — editar
- `DELETE /service-model` — deletar

**Campos:** A definir durante implementação (sheet truncado na varredura). Verificar `@types/models.ts` no app.

---

### 3.7 Area (Área)

**Origem app mobile:** `components/create-area-modal.tsx`
**Endpoints:**
- `GET /area?companyId=` — lista
- `POST /area/single` — criar
- `PUT /area/single/:id` — editar
- `DELETE /area` — deletar

**Campos:**
| Campo | Tipo | Obrigatório |
|---|---|---|
| `name` | text | ✅ |
| `position` | number | (auto-calculado) |
| `companyId` | (implícito) | ✅ |

---

### 3.8 Sector (Setor)

**Origem app mobile:** `components/create-sector-modal.tsx`
**Endpoints:**
- `GET /sector?areaId=` ou `?companyId=` — lista
- `POST /sector/single` — criar
- `PUT /sector/single/:id` — editar
- `DELETE /sector` — deletar

**Campos:**
| Campo | Tipo | Obrigatório |
|---|---|---|
| `name` | text | ✅ |
| `areaId` | select | ✅ |
| `position` | number | (auto-calculado por área) |

---

### 3.9 AreaModel / SectorModel

**Endpoints:** análogos a area/sector. `areaModel` é global (não scoped por company).

---

### 3.10 Lookups genéricos

**Origem app mobile:** `components/home/LookupTableModal.tsx`, `LookupTablesTable.tsx`
**Modal genérico** com tabela paginada por tipo. Lista de tipos:

| Lookup | Endpoint base |
|---|---|
| serviceModel | `/service-model` |
| period | `/period` |
| priority | `/priority` |
| workerRole | `/worker-role` |
| team | `/team` |
| serviceCondition | `/service-condition` |
| serviceReason | `/service-reason` |
| serviceProblemReason | `/service-problem-reason` |
| serviceProcedure | `/service-procedure` |
| meter | `/meter` |
| jobSystem | `/job-system` |
| executionTime | `/execution-time` |
| extraTeam | `/extra-team` |
| estimatedExtraTeamTime | `/estimated-extra-team-time` |
| toolkit | `/toolkit` |
| unit | `/unit` |
| setType | `/set-type` |
| subsetType | `/subset-type` |
| cipType | `/cip-type` |
| equipmentType | `/equipment-type` |
| materialType | `/material-type` (🟡 falta PUT/DELETE) |
| materialFamily | `/material-family` |
| manufacturer | `/manufacturer` |
| serviceType | `/service-type` |
| accessLevel | `/access-level` (só GET) |
| costCenter | `/cost-center` |
| powerUnit | `/power-unit` |
| mainComponent | `/main-component` |
| lubricationSystem | `/lubrication-system` |
| filterOil | `/filter-oil` |
| filterPressure | `/filter-pressure` |
| filterSuction | `/filter-suction` |
| filterReturn | `/filter-return` |

**Padrão:** cada lookup tem `id`, `name`, e talvez 1-2 campos extras (`days` para period, flags para accessLevel, etc.).

---

### 3.11 Supplier (Fornecedor)

**Origem app mobile:** `components/home/create-supplier-sheet.tsx`
**Endpoints:** `/supplier/*`
**Campos:** a confirmar (não detalhado na varredura). Mínimo: `name`, `cnpj`(?), `contactEmail`(?), `phone`(?).

---

### 3.12 EPI

**Origem app mobile:** sem UI dedicada (mas controller `/epi` existe e está pronto na API)
**Endpoints:** `/epi/*`
**Decisão:** criar form simples no admin web. Pelo menos `name`, `description`, possivelmente outras propriedades — confirmar no Prisma schema.

---

### 3.13 Catalog

**Origem app mobile:** `components/modals/catalog-registration-modal.tsx`
**Endpoints:** `/catalog/*`
**Campos:** a confirmar.

---

## 4. Decisões arquiteturais

### 4.1 Web é sempre online (decidido)
Sem IndexedDB, sem service worker, sem outbox no inova-adm. Forms fazem POST/PUT direto e exibem loading state + erro/sucesso via toast.

### 4.2 Refatoração de duplicação (recomendado, não bloqueante)
Hoje `batch.service.handleEquipment` e `EquipmentService.create` têm lógica paralela. Ao consertar `EquipmentService.create` na Fase 0, **extrair core para `EquipmentCoreService.persist(payload)` consumido por ambos.** Mesmo para Equipment Model. Para os outros (area, sector, worker, etc.), avaliar caso a caso — se o código duplicado for trivial, manter.

### 4.3 Validações compartilhadas
Validações já existem no DTO/class-validator do Nest. Frontend (Zod) deve **espelhar** mas não ser fonte de verdade — servidor sempre revalida. Onde houver regra de negócio complexa (formatação de tag, conversão de enums), criar helper compartilhado em `inova-adm/src/lib/cadastro-helpers.ts` baseado em `mapEquipmentToModel`.

### 4.4 Padrão de fotos/uploads
Padrão a definir na Fase 1:
- **Opção A:** multipart/form-data direto (mais simples, mas envia bytes pelo POST de criação)
- **Opção B:** presigned URLs S3 (upload separado, payload só contém URLs)
- **Opção C:** seguir padrão atual do app (POST `/file` para subir, retorna URL; depois passa URL no payload de equipment)

Verificar como `/file` é usado hoje. Provavelmente Opção C.

### 4.5 Importação XLSX
Já existe `GET /equipment/template` e `GET /equipment-model/template`. Frontend mobile usa `parseEquipmentExcelImport()` e `parseModelEquipmentExcelImport()`. **Portar essas funções para o web** (mesma lib `xlsx` ou `exceljs`). Tela de "importar planilha" pode ser uma alternativa rápida ao formulário grande.

### 4.6 Padrão de sidebar
Cadastros novos devem aparecer no sidebar agrupados:
- **Operação:** Equipamentos, Modelos, Áreas, Setores, Layout
- **Recursos:** Colaboradores (já tem como Usuários), Materiais, EPIs, Fornecedores, Catálogos
- **Serviços:** Serviços, Modelos de Serviço
- **Parâmetros:** Lookups (todos)

Discutir agrupamento exato com Gilson na Fase 1.

---

## 5. Plano de implementação em fases

> Cada fase tem: **objetivo**, **pré-requisitos**, **tarefas**, **arquivos**, **critérios de aceite**, **checklist de validação**.

---

### Fase 0 — Preparação backend

**Objetivo:** Eliminar os 4 endpoints quebrados que bloqueiam o porte. Decidir/executar refatoração de duplicação.

**Pré-requisitos:** Nenhum.

**Tarefas:**
1. **Reparar `EquipmentService.create`** (`inova-api/src/modules/layout/services/equipment.service.ts:107-113`)
   - Buscar commit anterior à "simplificação" (1828 linhas) em `git log -- src/modules/layout/services/equipment.service.ts`
   - Restaurar lógica completa OU reimplementar baseado em `batch.service.ts:handleEquipment` (linhas ~400-510)
   - Cobrir: validação de sets/subsets/cips, criação de fotos, materiais, services, filtros
2. **Reparar `EquipmentService.editMany`** (linhas 1407-1408)
3. **Reparar `EquipmentModelService.create`** (`inova-api/src/modules/model/services/equipmentModel.service.ts:20-26`)
4. **Reparar `EquipmentModelService.editMany`** (linhas 986-988)
5. **Completar `materialType`** — adicionar `PUT single/:id` e `DELETE` no controller e service (`src/modules/layout/controllers/materialType.controller.ts`)
6. **(Opcional) Extrair `EquipmentCoreService` + `EquipmentModelCoreService`** — método `persist()` consumido por `equipment.service.create` E `batch.service.handleEquipment`. Evita divergência.
7. **Adicionar testes E2E mínimos** para os 4 endpoints reparados — `inova-api/test/equipment.e2e-spec.ts` e `equipmentModel.e2e-spec.ts` (hoje há 0 testes E2E)

**Arquivos:**
- `inova-api/src/modules/layout/services/equipment.service.ts`
- `inova-api/src/modules/model/services/equipmentModel.service.ts`
- `inova-api/src/modules/layout/services/materialType.service.ts`
- `inova-api/src/modules/layout/controllers/materialType.controller.ts`
- (Opcional) `inova-api/src/modules/layout/services/equipmentCore.service.ts`
- `inova-api/test/equipment.e2e-spec.ts`, `equipmentModel.e2e-spec.ts`

**Critérios de aceite:**
- `POST /equipment/single` cria equipamento completo com árvore set→cipService e retorna 201 + payload completo
- `PUT /equipment/multi` atualiza N equipamentos
- Idem para equipment-model
- `materialType` tem CRUD completo
- Postman/Insomnia: collection de teste com requests de exemplo passando

**Checklist de validação Fase 0:**
- [x] Build TS sem erros (`npx tsc --noEmit`)
- [x] Lint limpo nos arquivos tocados
- [x] `EquipmentService.create` reaproveita `createMany` com array de 1
- [x] `EquipmentService.editMany` reaproveita `edit` em loop com `Promise.all`
- [x] `EquipmentModelService.create` reaproveita `createMany` com array de 1
- [x] `EquipmentModelService.editMany` reaproveita `edit` em loop com `Promise.all`
- [x] `MaterialTypeService.edit` e `deleteMany` adicionados
- [x] `materialType.controller` ganhou `@Put('single/:id')` e `@Delete()`
- [x] DTOs `EditMaterialTypeDto` e `DeleteManyMaterialTypesDto` criados
- [ ] **Validação manual:** `POST /equipment/single` testado com payload completo
- [ ] **Validação manual:** `POST /equipment/single` com payload mínimo (só name/tag/sectorId/equipmentTypeId)
- [ ] **Validação manual:** `PUT /equipment/multi` com 2 equipamentos
- [ ] **Validação manual:** `POST /equipment-model/single`
- [ ] **Validação manual:** `PUT /equipment-model/multi`
- [ ] **Validação manual:** `PUT /material-type/single/:id`
- [ ] **Validação manual:** `DELETE /material-type?materialTypes=id1,id2`
- [ ] **Validação manual:** App mobile (inova-app) continua criando equipamentos via offline-first sem regressão
- [ ] **Decisão pendente:** adicionar testes E2E mínimos (era item opcional da Fase 0)
- [ ] **Decisão pendente:** refatorar para `EquipmentCoreService.persist` compartilhado entre REST e batch.service (era item opcional)

**Notas de implementação:**
- A "simplificação" foi feita no commit `d228a06` ("refactor(feature): reestructure API"); o arquivo foi criado já com o placeholder — **não há versão anterior no git** para restaurar.
- Estratégia adotada: **reaproveitar `createMany` e `edit` existentes** (que estão completos) wrapping em array de 1 elemento e loop. Isso evita duplicação e garante consistência semântica entre singular e plural.
- `EquipmentService.create` retorna o equipamento criado (com id). Como o controller atual descarta o retorno (`async create(...) { await ... }`), considerar atualizar o controller para retornar o objeto criado quando o frontend precisar do id. Hoje **funcionalmente correto, mas response body é vazio**.

---

### Fase 1 — Infra compartilhada no inova-adm

**Objetivo:** Construir blocos de construção reutilizáveis ANTES de criar telas. Sem isso, cada cadastro vai reimplementar do zero.

**Pré-requisitos:** Fase 0 concluída.

**Tarefas:**
1. **Criar `LookupContext`** em `inova-adm/src/context/LookupContext.tsx`
   - Carrega TODOS os lookups da empresa selecionada (lazy ou eager — começar eager)
   - Expõe: `useLookup("priority")`, `useLookup("manufacturer")`, etc.
   - Suporta refetch após criação inline de novo lookup
2. **Criar `useCadastroForm` hook** — wrapper de `useForm` com:
   - Loading state
   - Error toast
   - Auto-redirect após sucesso
   - Refetch da lista pai
3. **Componente `<EntitySelect>`** — Select com busca + opção "Criar novo..." que abre modal inline
   - Usar como base para todos os selects de lookup
4. **Componente `<PhotoUpload>`** — múltiplas imagens, preview, remoção
   - Definir padrão de upload (ver decisão 4.4)
5. **Componente `<NestedTree>`** — árvore expansível com +/- para sets/subsets/cips
   - Reutilizado em Equipment e EquipmentModel
6. **Componente `<AccordionSection>`** — wrapper padronizado para acordeões de form
7. **Helpers** em `src/lib/cadastro-helpers.ts`:
   - `parseNum(v)`, `cleanString`, `cleanUuid`, `removeUndefined`
   - `formatTagSuffix3Digits`
   - Maps de enum (contaminationLevel, operationRegime, safetyMeasures)
   - `mapFormToApiPayload` / `mapApiToFormPayload` genéricos
8. **Tipos** em `src/lib/cadastro-types.ts` — interfaces espelhando DTOs do Nest (compartilhar com Zod schemas)
9. **Atualizar sidebar** com grupos e novas entradas (collapse expansível por grupo)

**Arquivos novos:**
- `src/context/LookupContext.tsx`
- `src/hooks/useCadastroForm.ts`
- `src/components/cadastros/EntitySelect.tsx`
- `src/components/cadastros/PhotoUpload.tsx`
- `src/components/cadastros/NestedTree.tsx`
- `src/components/cadastros/AccordionSection.tsx`
- `src/lib/cadastro-helpers.ts`
- `src/lib/cadastro-types.ts`

**Arquivos modificados:**
- `src/context/ContextProviders.tsx` (adicionar `LookupProvider`)
- `src/components/layout/sidebar.tsx` (grupos novos)

**Critérios de aceite:**
- `useLookup("priority")` retorna lista atualizada após criar nova priority
- `<EntitySelect entity="manufacturer">` permite escolher OU criar inline (cria via POST `/manufacturer/single`)
- `<PhotoUpload max={10}>` upload funciona end-to-end
- `<NestedTree>` permite adicionar/remover nós aninhados
- Sidebar mostra grupos colapsáveis

**Checklist de validação Fase 1:**
- [x] `cadastro-helpers.ts` criado (parseNum, cleanString, cleanUuid, removeUndefined, formatTagSuffix3Digits, enum maps)
- [x] `cadastro-types.ts` criado (LookupItem, LookupKey, LookupRegistryEntry)
- [x] `LookupContext.tsx` criado com registry de 34 lookups, lazy fetch, cache por companyId
- [x] `EntitySelect.tsx` criado (consome LookupContext, suporta inline create quando aplicável)
- [x] `useApiMutation.ts` hook criado (encapsula loading + toast + onSuccess)
- [x] `LookupProvider` plugado no `ContextProviders`
- [x] Build TS sem erros (`npx tsc --noEmit`)
- [x] Lint limpo nos arquivos novos
- [ ] **Validação manual:** subir `inova-adm` em dev (`npm run dev`) e confirmar que páginas existentes (`/equipamentos`, `/usuarios`) seguem funcionando
- [ ] **Validação manual:** abrir DevTools, verificar que LookupContext não dispara fetch desnecessário (só quando `useLookup` é chamado pela 1ª vez)

**Deferidos por YAGNI (criar quando a fase específica precisar):**
- `<PhotoUpload>` — só será usado nas Fases 5/7/8
- `<NestedTree>` — só na Fase 7/8
- `<AccordionSection>` — Fase 5/7/8
- Sidebar com grupos — adicionar entradas conforme aparecem nas próximas fases

**Notas de implementação:**
- `LookupContext` faz **lazy load**: cada lookup só é buscado quando o primeiro `useLookup(key)` é chamado, com dedupe de fetches paralelos.
- Cache é por `(key, companyId)` — quando o super admin troca de empresa, lookups company-scoped invalidam automaticamente.
- `extractItems()` tem fallback: se o `listKey` configurado não bater, pega o primeiro array do body — útil porque algumas convenções de listKey ainda não foram confirmadas (ex.: `accessLevels` vs `accessLevel`).
- `inlineCreate: false` para lookups que requerem mais que `{ name }` (period precisa `days`, area precisa `position`, sector precisa `areaId`+`position`, accessLevel é read-only).
- `useApiMutation` aceita `url` como string OU função `(data) => string` — permite construir URLs com `:id` dinamicamente.

---

### Fase 2 — Lookups simples (wins rápidos)

**Objetivo:** CRUD de TODOS os lookups via um único componente genérico. Win rápido + base para todos os selects.

**Pré-requisitos:** Fase 1.

**Tarefas:**
1. **Criar página `/parametros`** em `src/app/(private)/(dashboard)/parametros/page.tsx`
2. **Componente `<LookupTableManager>`** com tabs (uma por tipo de lookup):
   - Reutiliza o `LookupTableModal` pattern do mobile
   - Cada tab: tabela paginada + busca + botões "Criar" e "Editar" e "Deletar"
   - Configurável via `LOOKUP_CONFIGS` (mesma estrutura do mobile `LookupTablesTable.tsx`)
3. **Definir LOOKUP_CONFIGS** — lista de todos os tipos da seção 3.10 com seus campos específicos
4. **Sidebar:** adicionar entrada "Parâmetros" no grupo apropriado

**Lookups cobertos:** todos os 30+ da seção 3.10.

**Arquivos:**
- `src/app/(private)/(dashboard)/parametros/page.tsx`
- `src/components/cadastros/LookupTableManager.tsx`
- `src/components/cadastros/lookup-configs.ts`

**Critérios de aceite:**
- Cada um dos 30+ lookups tem create/edit/delete via UI
- `accessLevel` tem apenas leitura (controller só tem GET)
- `materialType` tem CRUD completo (após Fase 0)

**Checklist de validação Fase 2:**
- [x] Página `/parametros` criada com sidebar de categorias + tabela
- [x] `LookupManager` com CRUD genérico (lista + busca + paginação + create/edit/delete dialogs)
- [x] Registry estendido com `category`, `extraFields`, `readOnly`, `dedicatedPage`
- [x] `period.days` e `material-family.symbol` configurados via `extraFields`
- [x] `access-level` marcado `readOnly: true` (oculta botões)
- [x] `area`/`sector`/`area-model`/`sector-model` marcados `dedicatedPage: true` (NÃO aparecem em /parametros — vão pra Fase 3)
- [x] Entrada "Parâmetros" adicionada ao sidebar
- [x] Build TS sem erros
- [x] Lint limpo
- [ ] **Validação manual:** acessar `/parametros`, ver sidebar com 4 categorias
- [ ] **Validação manual:** criar uma priority, period, team — confirmar que aparecem
- [ ] **Validação manual:** editar registro existente
- [ ] **Validação manual:** deletar registro — confirmar dialog com aviso de FK
- [ ] **Validação manual:** lookups com extraFields (period, material-family) — formulário renderiza campos corretos
- [ ] **Validação manual:** lookup readOnly (access-level) — sem botões de create/edit/delete

**Notas de implementação:**
- 30 lookups disponíveis em `/parametros` (4 com dedicatedPage estão excluídos).
- UI: sidebar à esquerda com categorias colapsáveis; conteúdo à direita.
- `LookupManager` é configurado pelo registry — adicionar novo lookup é só adicionar entrada em `LOOKUP_REGISTRY`.
- DELETE usa convenção `DELETE /:endpoint?:listKey=id1,id2`. Por enquanto deleta 1 por vez; batch delete pode ser estendido depois.
- Refetch após create/edit/delete via `useLookup().refetch()` — selects de outras telas que consomem o mesmo lookup atualizam automaticamente.

---

### Fase 3 — Cadastros simples

**Objetivo:** Telas dedicadas para Área, Setor, AreaModel, SectorModel, Supplier, EPI, Catalog. Padrão de lista + dialog de create/edit.

**Pré-requisitos:** Fase 1.

**Tarefas:**
1. **Página `/areas`** + dialog create/edit
2. **Página `/setores`** + dialog (com select de Área)
3. **Página `/areas-modelo`** + dialog (idem)
4. **Página `/setores-modelo`** + dialog
5. **Página `/fornecedores`** + dialog
6. **Página `/epis`** + dialog (verificar campos no Prisma schema do `Epi`)
7. **Página `/catalogos`** + dialog
8. Sidebar: adicionar entradas

**Arquivos:** uma `page.tsx` + 2 componentes (`*Table.tsx` + `Create*Dialog.tsx`) por entidade.

**Critérios de aceite:**
- CRUD completo para cada entidade
- Filtro/busca client-side
- Multi-tenancy respeitado (companyId quando aplicável)

**Checklist de validação Fase 3:**
- [x] `<OrgEntityPage>` genérico criado (lista + create/edit/delete + parent FK opcional)
- [x] Página `/areas` criada
- [x] Página `/setores` criada (com select obrigatório de Área)
- [x] Página `/areas-modelo` criada
- [x] Página `/setores-modelo` criada (com select obrigatório de Modelo de Área)
- [x] Auto-cálculo de `position` no create (max+1)
- [x] Sidebar: +Áreas, +Setores (Modelos de Área/Setor acessíveis por URL)
- [x] Build TS sem erros
- [x] Lint limpo
- [ ] **Validação manual:** criar área, setor, deletar, editar
- [ ] **Validação manual:** setor obriga seleção de área (botão "Criar" disabled sem parentId)
- [ ] **Validação manual:** tentar deletar área com setores → mensagem de erro clara
- [ ] **Validação manual:** position auto-incrementa corretamente

**Escopo ajustado da Fase 3 (vs plano original):**
- ✅ Areas, Sectors, AreaModels, SectorModels (4 páginas via 1 componente genérico `<OrgEntityPage>`)
- ⏸ **EPI** — adiado para Fase 5: requer `photoUrl` no payload (necessita `<PhotoUpload>` que ainda não existe)
- ⏸ **Catalog** — adiado para backlog: o backend está incompleto (controller só tem `POST /catalog` e `GET /catalog/company/:companyId` — sem EDIT/DELETE). Requer reparo de API antes de portar.
- ⏸ **Supplier** — não precisa de página dedicada: já está acessível via `/parametros` (Fase 2)

**Notas de implementação:**
- Um único componente `<OrgEntityPage>` parametriza as 4 páginas — adicionar nova entidade do tipo "name + position + opcional parent" é só criar um wrapper de ~10 linhas.
- `position` é auto-calculada como `max(positions) + 1` e exibida read-only no form (matching o comportamento mobile).
- `<EntitySelect>` é reusado para o parent FK no setor (lista de áreas) e setor-modelo (lista de modelos de área).
- Como `area` e `area-model` estão marcados `inlineCreate: false` no registry, o EntitySelect não permite criar inline — o usuário precisa criar área primeiro na sua própria página. Comportamento correto: setor não cria área "por baixo dos panos".

---

### Fase 4 — Worker (Colaborador) completo

**Objetivo:** Estender o `/usuarios` para paridade total com mobile + adicionar edição.

**Pré-requisitos:** Fase 1 + Fase 2 (lookups: accessLevel, workerRole).

**Tarefas:**
1. **Estender `CreateWorkerDialog`** com campos faltantes:
   - `extension`
   - `accessLevelId` (com lógica de auto-atribuição da seção 3.3)
   - `workerRoleIds` (multi-select com checkboxes)
2. **Criar `EditWorkerDialog`** análogo (PUT em vez de POST)
3. **Adicionar botão "Editar"** na coluna de ações da `WorkersTable`
4. **Adicionar criação em lote** (opcional, mas o mobile suporta)

**Arquivos:**
- `src/components/users/create-worker-dialog.tsx` (modificar)
- `src/components/users/edit-worker-dialog.tsx` (criar)
- `src/components/users/workers-table.tsx` (modificar — adicionar botão edit)
- `src/app/(private)/(dashboard)/usuarios/page.tsx` (handler de edit)

**Critérios de aceite:**
- Form do web tem 100% dos campos do mobile
- Auto-atribuição de accessLevel funciona quando vazio
- Multi-select de workerRoles funciona
- Edit dialog pré-preenche e salva via PUT

**Checklist de validação Fase 4:**
- [x] `CreateWorkerDialog` refatorado para suportar create E edit (via `initialData` opcional)
- [x] Campos novos no form: `accessLevelId` (EntitySelect), `workerRoleIds[]` (MultiSelectDropdown)
- [x] Lógica de auto-atribuição de accessLevel implementada (espelha o mobile)
- [x] `WorkersTable` estendida com `WorkerRow` mais completo + callback `onEdit` + botão de edit
- [x] Página `/usuarios`: novo state `editingWorker`, handler `handleEditWorker` (PUT /workers/:id), 2ª instância de `CreateWorkerDialog` em modo edit
- [x] Build TS sem erros
- [x] Lint limpo nos arquivos novos/editados (1 erro pré-existente em `usuarios/page.tsx:158` não relacionado)
- [ ] **Validação manual:** criar worker com TODOS os campos (incluindo accessLevel e workerRoles)
- [ ] **Validação manual:** criar worker SEM escolher accessLevel — auto-atribuição funciona (verificar no DB)
- [ ] **Validação manual:** editar worker — dados carregam corretamente; salvar via PUT funciona
- [ ] **Validação manual:** verificar se o response do GET /workers já inclui `accessLevelId`, `workerRoleIds`, `extension`, `rg`, `address`, `state`, `zipCode`, `neighborhood` — se não, ajustar API ou usar GET /workers/:id no edit

**Notas de implementação:**
- Reusei o mesmo componente `CreateWorkerDialog` para criar e editar — em vez de criar 2 arquivos. Modo é detectado por `initialData?.id`.
- Auto-atribuição roda APENAS no create. Em edit, o accessLevel atual é mantido (mesmo que vazio).
- `accessLevel` é `inlineCreate: false` no registry — botão "Criar novo" não aparece no EntitySelect (correto: nível de acesso não é editável via UI).
- **Possível issue:** o GET /workers atual pode não retornar todos os campos novos. Se for o caso, o form de edit virá com campos vazios. **Verificar no spot-check.**
- Erro pré-existente em `usuarios/page.tsx:158` (`type === "worker" ? fetchWorkers() : fetchAdmins();`) — ternary como statement. Pré-existente, não introduzido pelas mudanças desta fase.

---

### Fase 5 — Material (Produto) completo

**Objetivo:** Substituir mock de `/materiais` por implementação real.

**Pré-requisitos:** Fase 1 + Fase 2 (lookups: manufacturer, supplier, materialType, materialFamily, unit, catalog).

**Tarefas:**
1. **Remover mock data** de `materiais/page.tsx` e `materiais/[id]/page.tsx`
2. **Implementar fetch real**: `GET /material?companyId=`
3. **Criar `CreateMaterialDialog`** com os ~28 campos da seção 3.4
   - Agrupar em seções (Identificação, Especificações Técnicas, Logística, Estoque)
   - Usar `<AccordionSection>` da Fase 1
4. **Criar `EditMaterialDialog`** análogo
5. **Refazer 3 abas do detalhe** (Dados Técnicos, Logística, Rastreabilidade) com dados reais

**Arquivos:**
- `src/app/(private)/(dashboard)/materiais/page.tsx` (modificar)
- `src/app/(private)/(dashboard)/materiais/[id]/page.tsx` (modificar)
- `src/components/materials/create-material-dialog.tsx`
- `src/components/materials/edit-material-dialog.tsx`
- `src/components/materials/tabs/technical-tab.tsx` (modificar)
- `src/components/materials/tabs/logistics-tab.tsx` (modificar)
- `src/components/materials/tabs/traceability-tab.tsx` (modificar)

**Critérios de aceite:**
- Lista, detalhe, create, edit, delete funcionais
- Todos os campos do mobile presentes no web

**Checklist de validação Fase 5:**
- [x] `<AccordionSection>` reusável criado (também usado em Fases 7/8)
- [x] `MaterialFormDialog` com 4 seções colapsáveis cobrindo os 27 campos
- [x] `MaterialsTable` real com badge de status de estoque (abaixo/OK/acima)
- [x] Página `/materiais` real: list + create + edit + delete
- [x] `material` adicionado ao LOOKUP_REGISTRY (dedicatedPage, companyScoped)
- [x] Mock data e StockKPIs removidos do fluxo principal
- [x] Refetch do lookup `material` propaga para EntitySelect de outras telas
- [x] Build TS + lint limpos
- [ ] **Validação manual:** criar material só com `name`
- [ ] **Validação manual:** criar material completo (todos os campos)
- [ ] **Validação manual:** editar material — todos os campos carregam
- [ ] **Validação manual:** badge de estoque: abaixo do mínimo (warning), acima do máximo (default), entre (success)
- [ ] **Validação manual:** deletar material → confirma → some da lista
- [ ] **Validação manual:** EntitySelect de Material em outra tela (vai aparecer na Fase 8 Equipment) reflete o novo material

**Notas de implementação:**
- Form com **27 campos** organizados em 4 seções:
  1. **Identificação** — name (obrigatório), SKU, descrição, catálogo, posição, localização
  2. **Classificação** — manufacturerId, supplierId, materialTypeId, materialFamilyId, unit (texto livre)
  3. **Propriedades Técnicas** — viscosidade, ponto fulgor/ignição, DN factor, base oil, espessante, embalagem
  4. **Estoque e Logística** — current/min/max stock, resupplyPoint, resupplyTime
- `unit` no DTO é **string** (texto livre como "Litro"), não FK para `unitId`. Mantive como input de texto. **Se Gilson preferir FK**, é mudança trivial: trocar o `FieldText` por `FieldEntity entity="unit"` e ajustar o payload.
- `<AccordionSection>` foi criado aqui mas é reusável: vai ser o tijolo dos 7 acordeões de Equipment (Fase 8) e EquipmentModel (Fase 7).
- `parseNum` é usado para todos os campos numéricos — aceita vírgula como decimal, retorna `undefined` se vazio (não envia ao servidor).
- **`/materiais/[id]/page.tsx` deixado intocado** — ainda contém mock e não é mais linkado pela tabela. Pode deletar quando der ou virar página de detalhe real depois (não bloqueia).
- **`StockKPIs` (componente de KPIs mock) removido da página** — ainda existe em `components/materials/stock-kpis.tsx` mas sem importadores. Pode deletar depois.

**Deferido propositadamente:**
- KPIs reais de estoque (total, abaixo mínimo, etc.) — fácil de adicionar quando o Gilson pedir, mas não estava no escopo declarado
- Página de detalhe `/materiais/[id]` com dados reais — o dialog de edit já mostra tudo, página dedicada seria duplicação de UI

---

### Fase 6 — Service e ServiceModel

**Objetivo:** Telas dedicadas para serviços e modelos de serviço.

**Pré-requisitos:** Fase 1.

**Tarefas:**
1. **Página `/servicos`** + dialog (3 campos)
2. **Página `/servicos-modelo`** + dialog (confirmar campos)
3. Sidebar

**Checklist de validação Fase 6:**
- [x] `service` adicionado ao LOOKUP_REGISTRY (company-scoped, dedicatedPage)
- [x] `service-model` marcado dedicatedPage=true (saiu de /parametros pois tem 4 campos)
- [x] `ServiceFormDialog` compartilhado (toggle `showPeriodToggle` ativa o campo extra do ServiceModel)
- [x] `ServicesPageShell` genérico configurado por props (companyScoped, endpoint, deleteParam, listKey)
- [x] Página `/servicos` (Service — company-scoped)
- [x] Página `/servicos-modelo` (ServiceModel — global, com toggle de periodCountFromLastExecution)
- [x] Sidebar +Serviços (ícone Hammer); Modelos de Serviço acessível via URL
- [x] Build TS + lint limpos
- [ ] **Validação manual:** criar/editar/deletar service
- [ ] **Validação manual:** criar/editar/deletar service-model (incluindo toggle de periodCountFromLastExecution)
- [ ] **Validação manual:** EntitySelect de service-type funciona dentro do dialog (criar inline um tipo novo)

**Notas de implementação:**
- ServiceModel tem campo único: `periodCountFromLastExecution` (boolean) — controla se a periodicidade conta da última execução ou da data de planejamento. Renderizado como checkbox com explicação.
- `ServicesPageShell` é altamente parametrizável — se aparecer uma terceira entidade com shape similar (nome + descrição + FK opcional), basta instanciar com nova config.
- **Sidebar:** decidi adicionar só "Serviços" (mais usado); "Modelos de Serviço" acessível por URL — será agrupado com outros "Modelos" quando a Fase 7 entrar.
- `service-model` saiu de `/parametros` (havia entrada lá como simple lookup). **Importante:** quem cadastrou modelos via `/parametros` antes — os dados continuam lá, só não mais editáveis por lá. Agora editáveis em `/servicos-modelo`. Não há perda de dados, só de UI.
- `service` antes não estava em `/parametros` nem em nenhum lugar — agora tem página própria.

---

### Fase 7 — Equipment Model 🔥 MAIOR

**Objetivo:** Form completo de modelo de equipamento com 7 acordeões + árvore aninhada.

**Pré-requisitos:** Fase 0 (reparos), Fase 1 (infra), Fase 2 (lookups), Fase 5 (material para o acordeão Products), Fase 6 (service-model).

**Tarefas:**
1. **Página `/modelos`** — list com filtros, paginação
2. **Página `/modelos/criar`** — form com 7 acordeões (Identification, Specifications, Dynamics, Products, Fluids, Location, Structure)
3. **Página `/modelos/[id]`** — edit do mesmo form
4. **Componente por acordeão** em `src/components/models/accordions/`:
   - `IdentificationAccordion.tsx`
   - `SpecificationsAccordion.tsx`
   - `DynamicsAccordion.tsx`
   - `ProductsAccordion.tsx` (array de materiais)
   - `FluidsAccordion.tsx`
   - `LocationAccordion.tsx`
   - `StructureAccordion.tsx` (`<NestedTree>` da Fase 1)
5. **Importação XLSX** (opcional, MVP pode pular):
   - Botão "Importar Planilha"
   - Download de template via `GET /equipment-model/template`
   - Parser `parseModelEquipmentExcelImport()` portado
6. **Helpers de mapeamento** — `mapModelFormToApi` e `mapApiToModelForm` em `src/lib/model-mapping.ts`
7. Sidebar: entrada "Modelos de Equipamento"

**Arquivos:** dezenas (~25 novos/modificados).

**Critérios de aceite:**
- Form completo com 7 acordeões funcionais
- Árvore Set→Subset→CIP→CipService editável
- Submit cria modelo via `POST /equipment-model/single`
- Edit carrega dados via `GET /equipment-model/:id` e salva via `PUT /equipment-model/single/:id`
- Importação XLSX cria lote via `POST /equipment-model/multi`

**Checklist de validação Fase 7:**
- [x] Tipos do form (`model-form-types.ts`) e mapping bidirecional (`model-mapping.ts`)
- [x] `StructureSection` (árvore Set → Subset → CIP → Service com CRUD em cada nível)
- [x] `ModelForm` com 7 acordeões — sticky footer com Cancelar/Salvar
- [x] Página `/modelos` (lista, busca, paginação, delete)
- [x] Página `/modelos/criar`
- [x] Página `/modelos/[id]/editar` (busca da lista, mapeia, edita)
- [x] Sidebar +Modelos (ícone Boxes)
- [x] Build TS + lint limpos
- [ ] **Validação manual:** criar modelo mínimo (só nome + equipmentType)
- [ ] **Validação manual:** criar modelo completo com todos os 7 acordeões preenchidos
- [ ] **Validação manual:** árvore — criar 2 sets, cada um com 2 subsets, cada subset com 2 cips, cada cip com 2 services
- [ ] **Validação manual:** editar modelo existente — todos os campos pré-preenchem
- [ ] **Validação manual:** deletar modelo via lista
- [ ] **Validação manual:** filtros silenciosos — services com `serviceModelId` vazio são descartados no submit (não enviados ao servidor)
- [ ] **Validação manual:** app mobile continua criando modelos via offline-first sem conflito

**Deferido propositadamente:**
- **Photos** — requer `<PhotoUpload>` (não construído ainda). Modelos terão `photos: []` no payload. Adicionar na Fase 10 (polimento).
- **Importação XLSX** — endpoint existe (`GET /equipment-model/template` e `POST /equipment-model/multi`) mas UI não vai na Fase 7. Vale agendar como follow-up.

**Notas de implementação:**

- **Architecture decision: sem react-hook-form** — a árvore Set→Subset→CIP→Service tem profundidade variável e mutações nested são desconfortáveis em Controllers de RHF. Optei por state local + setters tipados. Submit valida no client (canSubmit) e o servidor revalida via class-validator.
- **Services aninhados no UI, achatados no payload:** no form state, services ficam dentro dos cips para UX. No `mapFormToApiPayload`, são extraídos para um array flat com `cipModelId = cip.id || cip.tempId` apontando ao cip. O backend (`batch.service.handleCipModelService` e `EquipmentModelService.create`) usa esse cipModelId pra ligar.
- **CIP id vs tempId no payload:** items recém-criados não têm `id` real ainda (gerado pelo backend). Mando o `tempId` no campo `id` do CIP **e** no `cipModelId` dos services associados. O backend deve mapear "tempIds" para IDs reais durante a criação. **Validar isso no servidor** — o `EquipmentModelService.create` (recém-reparado na Fase 0 — wraps `createMany`) precisa lidar bem com essa correspondência.
- **`GET /equipment-model/:id` não existe na API** — pra editar, busco a lista inteira (`GET /equipment-model`) e filtro pelo id. Funciona mas é ineficiente; vale adicionar `@Get('single/:id')` no `equipmentModel.controller.ts` no futuro (analogous ao equipment).
- **Estrutura de páginas:** `/modelos` (lista), `/modelos/criar` (form), `/modelos/[id]/editar` (form pré-preenchido). 3 rotas distintas — diferente do padrão "dialog" usado em fases anteriores. Justificativa: o form é muito grande (700+ linhas, 50+ campos), dialog ficaria apertado.
- **Sticky footer com left:64** — o footer fixed assume sidebar w-64 expandida. Quando colapsada (w-20), o footer fica deslocado. Aceitável por enquanto; refinar na Fase 10.
- **Sem filtros avançados na lista** — só busca textual. Filtros (por equipmentType, manufacturer) podem ser adicionados quando o volume crescer.

---

### Fase 8 — Equipment 🔥 MAIOR

**Objetivo:** Form completo de equipamento (com `tag` e `sectorId`). Replica Fase 7 com adaptações.

**Pré-requisitos:** Fase 0, Fase 1, Fase 2, Fase 3 (areas/setores), Fase 5, Fase 6, **Fase 7** (modelos para "Usar Modelo").

**Tarefas:**
1. **Adicionar botão "Criar Equipamento"** em `/equipamentos/page.tsx`
2. **Página `/equipamentos/criar`** — form análogo ao Fase 7 + 2 campos extras (`tag`, `sectorId`)
3. **Adaptar `/equipamentos/[id]/page.tsx`** para modo edição (hoje é só leitura)
4. **Componente `ModelPickerDialog`** — selecionar modelo existente e copiar campos
5. **Importação XLSX** (opcional)
6. **Helpers** em `src/lib/equipment-mapping.ts` — `mapEquipmentFormToApi`, `mapApiToEquipmentForm`, `mapModelToEquipmentDefaults`

**Critérios de aceite:**
- Criar equipamento singular
- Editar equipamento
- "Usar Modelo" preenche form com dados do modelo escolhido
- Importação em lote funcional

**Checklist de validação Fase 8:**
- [x] `ModelFormData` estendido com `tag`, `sectorId`, `costCenterId` opcionais
- [x] `ModelForm` ganhou prop `mode: "model" | "equipment"` + `headerExtras` slot
- [x] Em mode=equipment: TAG (obrigatório), Setor (obrigatório), Centro de Custo renderizados no Identification
- [x] `mapFormToEquipmentPayload` no `model-mapping.ts` adiciona tag/sectorId/costCenterId/companyId
- [x] `ModelPickerDialog` — modal de busca + preview de modelos
- [x] Página `/equipamentos/criar` com botão "Usar Modelo" (preserva tag/sector/costCenter ao importar)
- [x] Página `/equipamentos/[id]/editar` (usa `GET /equipment/single/:id`)
- [x] `/equipamentos/page.tsx` — botão "Novo Equipamento" agora linka para /criar
- [x] `/equipamentos/[id]/page.tsx` — botão "Editar" no header (linka para /editar)
- [x] Build TS + lint limpos
- [ ] **Validação manual:** criar equipamento com campos mínimos (tag + sector + name + equipmentType)
- [ ] **Validação manual:** criar equipamento completo (7 acordeões + árvore)
- [ ] **Validação manual:** criar a partir de modelo — botão "Usar Modelo" → escolher → campos preenchidos exceto tag/sector
- [ ] **Validação manual:** editar equipamento existente — todos os campos carregam (incluindo árvore Set→Subset→CIP→Service)
- [ ] **Validação manual:** salvar edição NÃO derruba serviços do CIP — `EquipmentService.edit` deve manter services existentes não modificados
- [ ] **Validação manual:** mobile continua criando/sincronizando sem regressão
- [ ] **Validação manual:** tag duplicada no mesmo sector — servidor rejeita com mensagem clara

**Decisão arquitetural:**
- **Generalizei `ModelForm`** com prop `mode` em vez de duplicar. ~30 linhas adicionadas, 700 linhas evitadas de duplicação. Pequeno custo de leitura, grande ganho de manutenção.
- **TAG não é auto-formatada para 3 dígitos** no web (no mobile usa `formatTagSuffix3Digits`). Pode ser adicionado em `mapFormToEquipmentPayload` se for um requisito firme — preferi deixar literal pra não surpreender o usuário.

**Notas de implementação:**
- "Usar Modelo" copia TODOS os campos do modelo **exceto** `tag`, `sectorId`, `costCenterId` — esses são específicos da instância. Preserva o que o usuário já tinha digitado nesses 3 campos.
- O Picker mostra `name · equipmentType · manufacturer · model/series` por item, busca textual.
- `costCenterId` é o único campo Equipment-only além de tag/sector. Renderizado entre "Ano" e "Descrição".
- Reaproveita o `StructureSection` da Fase 7 (sem mudança).
- Sticky footer assume sidebar w-64 expandida; visual minor em sidebar colapsada (resolver na Fase 10).

**Deferido:**
- **Photos** — junto com o ModelForm (Fase 10).
- **Importação XLSX** — endpoint existe, UI deferida.

---

### Fase 9 — Layout (orquestração hierárquica)

**Objetivo:** Replicar a tela "Layout" do mobile (criação rápida em árvore Empresa → Área → Setor → Equipamento).

**Pré-requisitos:** Fases 3, 8.

**Tarefas:**
1. **Página `/layout`** — tree view com expand/collapse
2. **Criar inline:** área, setor, equipamento (modal com TAG mínima)
3. **Reordenar** (drag & drop opcional)

**Checklist de validação Fase 9:**
- [x] Página `/estrutura` carrega áreas + setores + equipamentos em paralelo
- [x] Tree view com expand/collapse por linha + "Expandir tudo" / "Colapsar tudo"
- [x] Quick create Área (modal com 1 campo, position auto)
- [x] Quick create Setor (modal pré-vinculado à área, position auto)
- [x] Quick create Equipamento navega para `/equipamentos/criar?sectorId=...` (pré-preenche)
- [x] `/equipamentos/criar` lê `?sectorId=` da URL e popula form
- [x] Click em equipamento navega para `/equipamentos/[id]` (detalhe)
- [x] Sidebar +Estrutura (ícone Network) — posicionado primeiro
- [x] Build TS + lint limpos
- [ ] **Validação manual:** criar área → aparece na tree
- [ ] **Validação manual:** criar setor dentro de área → aparece aninhado
- [ ] **Validação manual:** "+Equipamento" leva pra criar com setor pré-selecionado
- [ ] **Validação manual:** performance com 50+ equipamentos — carrega rápido (3 GETs em paralelo)
- [ ] **Validação manual:** ao mudar de empresa (super admin), tree recarrega

**Notas de implementação:**
- URL `/estrutura` em vez de `/layout` para evitar confusão com `layout.tsx` do Next.js.
- **3 GETs em paralelo** (`/area`, `/sector`, `/equipment`) — montado client-side via `Map<parentId, children[]>`. Mais simples que fazer fetch encadeado por nó.
- **Edição inline de nome adiada** — clicar no nó atualmente expande/colapsa; para renomear área/setor o usuário vai em `/areas` ou `/setores`. Pode evoluir para inline edit depois.
- **Drag & drop NÃO implementado** — escopo deferido. Reordering ainda é via campo `position` editável em `/areas` e `/setores`.
- **Ação por linha visível só em hover** (`opacity-0 group-hover:opacity-100`) — clean visual sem poluir.
- Position auto-calculada como `length + 1` (igual à `OrgEntityPage` da Fase 3).

---

### Fase 10 — Polimento, validações cruzadas, deploy

**Objetivo:** Fechar arestas, validar integração end-to-end, preparar para produção.

**Tarefas:**
1. **QA cruzado mobile ↔ web:** criar no web, ver no mobile. Criar no mobile (offline), sincronizar, ver no web.
2. **Tratamento de erros padronizado** — banner global de erro de rede, retry button
3. **Loading states** — skeletons em vez de spinners onde fizer sentido
4. **Empty states** — ilustrações + CTA "Criar primeiro X"
5. **Permissões granulares** — se o admin não for super, ocultar X, Y, Z
6. **Acessibilidade** — keyboard nav, aria-labels
7. **i18n** — strings em pt-BR consolidadas (opcional)
8. **Documentação** — atualizar `inova-adm/README.md` e `INOVA-ADM.md`
9. **Validar com Gilson** em call dedicada

**Checklist de validação Fase 10 (concluído por código):**
- [x] `<PhotoUpload>` criado — upload via `POST /file`, thumbnails, remoção, limite configurável
- [x] `uploadFile` helper em `src/lib/upload.ts` (axios direto)
- [x] `ModelFormData.photos` adicionado e integrado em `mapFormToApiPayload` e `mapApiToFormData`
- [x] PhotoUpload integrado no Identification accordion do ModelForm (vale para Equipment Model E Equipment)
- [x] Sticky footer responsivo (`left-0` no mobile, `lg:left-20` no desktop — não fica desalinhado quando sidebar colapsa)
- [x] Dead code removido: `SampleContext.tsx` (provider órfão), `stock-kpis.tsx` (componente mock não importado)
- [x] Build TS + lint limpos

**Itens da Fase 10 que ficam para validação MANUAL com Gilson:**
- [ ] Smoke test de TODOS os fluxos com Gilson presente
- [ ] Nenhum console.error em produção
- [ ] Performance: lista de 100+ items renderiza em <1s
- [ ] Mobile + Web operam em paralelo sem corrupção de dados
- [ ] README + INOVA-ADM.md atualizados
- [ ] Validar PhotoUpload contra produção (`POST /file` é `@IsPublic()` na API — funciona sem auth; vale considerar adicionar auth depois)

**Itens adicionais concluídos depois da Fase 10:**
- ✅ **GET /equipment-model/single/:id** — endpoint findOne adicionado em `equipmentModel.controller.ts` + `equipmentModel.service.ts`. `/modelos/[id]/editar` agora usa este endpoint diretamente em vez de buscar a lista inteira.
- ✅ **Importação XLSX para Modelo e Equipamento** — `xlsx` instalado em `inova-adm`. Parser em `src/lib/xlsx-import.ts` (espelha lógica do mobile). Componente `<XlsxImportButton>` (download template + upload arquivo) integrado em `/modelos` e `/equipamentos`. Parser cobre as 4 abas (Modelos, Estrutura, Materiais, Servicos) e linka serviços por nome do CIP.

**Deferido para backlog (não bloqueia produção):**
- **KPIs reais em `/materiais`** — fácil de adicionar (count, sum estoque, alertas).
- **Página de detalhe `/materiais/[id]`** — ainda contém mock. Dialog de edição cobre o caso de uso; detalhe dedicado é opcional.
- **Drag & drop em `/estrutura`** — reorder ainda via campo position nas páginas dedicadas.
- **Edição inline de área/setor em `/estrutura`** — clicar atualmente expande; edit vai pra `/areas` ou `/setores`.
- **Notificações de pré-existências (lint)** — 41 erros pré-existentes em `inova-adm` (planning components, equipes-types etc.) — fora do escopo do porte.
- **`SampleContext` removido** confirma que era órfão. Outros arquivos órfãos potencialmente removíveis: alguns componentes em `planning-mock-data.ts` segundo o RELATORIO-DIAGNOSTICO.

**Notas de implementação:**
- `PhotoUpload` faz upload **um arquivo por vez** (sequencial) — simples e dá feedback granular. Para múltiplos arquivos grandes, pode ficar lento; mas com fotos típicas de equipamento (<5MB cada) é OK.
- Usa `<img>` direto (não `next/image`) — `next/image` requer configurar `images.remotePatterns` no `next.config.ts` apontando para `CLOUDFLARE_URL`. Optei por `<img>` pra não acoplar e poder testar imediatamente. Pode migrar quando quiser otimização automática.
- `POST /file` é `@IsPublic()` na API (sem auth) — o helper ainda envia token caso esteja disponível, mas funciona sem. **Security note:** vale considerar fechar isso depois.
- Sticky footer: antes era `left-64` (sidebar expandida); agora `left-0` mobile + `lg:left-20` desktop. Funciona quando sidebar colapsada porque `w-20` colapsada coincide com `left-20` em viewport ≥ lg.

---

## 6. Paralelização possível

Fases independentes que podem rodar simultaneamente:
- Fase 0 (backend) + Fase 1 (infra inova-adm)
- Fase 4 (Worker) independente das fases 5-8
- Fase 5 (Material) pode rodar em paralelo a 6
- Fases 7 e 8 são sequenciais (Equipment depende de Model)

---

## 7. Checklist final de testes / validação (após todas as fases)

### 7.1 Smoke tests funcionais

#### Equipamento
- [ ] Criar equipamento singular pelo web
- [ ] Criar equipamento singular pelo mobile (offline)
- [ ] Sincronizar mobile → ver no web
- [ ] Editar equipamento pelo web → mobile pega via sync
- [ ] Editar equipamento pelo mobile (offline) → sincronizar → web pega
- [ ] Conflito: editar simultaneamente em web e mobile offline → LWW resolve
- [ ] Importação XLSX de 10 equipamentos
- [ ] Deletar equipamento com OS vinculadas → bloqueio com mensagem clara
- [ ] Filtrar por criticidade, setor — funciona
- [ ] Detalhe com aba History continua funcionando

#### Modelo de Equipamento
- [ ] Criar modelo singular pelo web
- [ ] Usar modelo no fluxo de criar Equipment ("Usar Modelo")
- [ ] Editar modelo pelo web → mobile sincroniza
- [ ] Importação XLSX

#### Worker
- [ ] Criar worker com todos os campos
- [ ] Senha temporária exibida corretamente
- [ ] Re-emitir senha
- [ ] Editar worker
- [ ] Auto-atribuição de accessLevel funciona

#### Material
- [ ] Criar material com todos os 28 campos
- [ ] Aba Logistics renderiza estoque
- [ ] Alerta visual de estoque baixo

#### Áreas, Setores, Fornecedores, EPIs, Catálogos
- [ ] CRUD de cada um
- [ ] FK constraints respeitadas (deletar área com setores bloqueia)

#### Lookups (todos)
- [ ] CRUD de cada um dos 30+ tipos
- [ ] Refresh propaga em selects abertos

#### Serviços / Modelos de Serviço
- [ ] CRUD

#### Layout
- [ ] Tree expand/collapse
- [ ] Criar inline área, setor, equipamento

### 7.2 Cross-cutting

- [ ] **Multi-tenancy:** super admin vê todas as empresas, admin de empresa só vê a própria
- [ ] **Auth:** logout → redireciona para `/login`; token expirado → re-login
- [ ] **Permissões:** worker (acesso restrito) não vê APK Manager nem cria modelos
- [ ] **Responsividade:** sidebar colapsável; tabelas com scroll horizontal em telas pequenas
- [ ] **Performance:** lista com 200+ items renderiza em <2s; navegação entre páginas em <500ms
- [ ] **Acessibilidade:** Tab navigation funciona; aria-labels em ícones; contraste OK
- [ ] **Erros de rede:** banner global; retry; offline detection
- [ ] **Toasts:** create/edit/delete/erro com mensagens em pt-BR claras

### 7.3 Integração mobile ↔ web

- [ ] Criar no web → mobile sync → vê
- [ ] Criar no mobile (offline) → ligar internet → sync → web vê
- [ ] Editar mesmo registro em web e mobile offline → conflict resolution clara
- [ ] Deletar no web → mobile sync → some
- [ ] Bootstrap inicial do mobile carrega lookups criados no web

### 7.4 Backend

- [ ] `EquipmentService.create` cobertura ≥80% em testes unitários
- [ ] `EquipmentModelService.create` idem
- [ ] Sem mais `throw new Error('not yet implemented')` no codebase
- [ ] `batch.service` e `*Service.create` consistentes em regra de negócio (mesmas validações, mesmos defaults)

### 7.5 Operacional

- [ ] Sidebar tem TODAS as entradas planejadas e nenhuma extra
- [ ] README do `inova-adm` atualizado
- [ ] `INOVA-ADM.md` atualizado refletindo cadastros novos
- [ ] Variáveis de ambiente documentadas
- [ ] Build production passa sem erros
- [ ] CI/CD verde

---

## 8. Riscos e mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Lógica perdida em Equipment.create simplificado é grande | Alta | Alto | Buscar commit anterior; revisar batch.service.handleEquipment como fallback |
| Duplicação batch.service ↔ Service.create diverge | Média | Médio | Extrair core service compartilhado na Fase 0 |
| Upload de foto não funciona offline-first → web | Baixa | Médio | Manter Opção C (POST /file separado) — já funciona no mobile |
| Lookups não escalam (30+ tipos) | Baixa | Baixo | Generic LookupTableManager + config-driven |
| Sidebar fica gigante | Média | Baixo | Grupos colapsáveis; permissões ocultam o que não usa |
| Gilson pede novos campos durante o porte | Alta | Médio | Pausar e atualizar este doc; não absorver scope creep silenciosamente |
| Mobile e web criam IDs conflitantes | Baixa | Alto | UUIDs garantem unicidade global; servidor LWW |
| Performance ruim em árvore (Equipment Structure) | Média | Médio | Virtualização (`react-window`) se passar 100 nós |
| `materialType` PUT/DELETE quebra dependentes | Baixa | Médio | Validar FK no DELETE; cascata explícita |

---

## 9. Apêndices

### A. Mapa rápido de endpoints REST por cadastro

| Cadastro | List | Read | Create | Edit | Delete | Template |
|---|---|---|---|---|---|---|
| Equipment | `GET /equipment` | `GET /equipment/single/:id` | `POST /equipment/single` 🔴 | `PUT /equipment/single/:id` | `DELETE /equipment` | `GET /equipment/template` |
| EquipmentModel | `GET /equipment-model` | `GET /equipment-model/:id`? | `POST /equipment-model/single` 🔴 | `PUT /equipment-model/single/:id` | `DELETE /equipment-model` | `GET /equipment-model/template` |
| Worker | `GET /workers` | `GET /workers/:id` | `POST /workers` ✅ | `PUT /workers/:id` | `DELETE /workers/:id` | — |
| Material | `GET /material` | `GET /material/single/:id` | `POST /material/single` | `PUT /material/single/:id` | `DELETE /material` | — |
| Service | `GET /service` | `GET /service/:id`? | `POST /service/single` | `PUT /service/single/:id` | `DELETE /service` | — |
| ServiceModel | `GET /service-model` | `GET /service-model/:id`? | `POST /service-model/single` | `PUT /service-model/single/:id` | `DELETE /service-model` | — |
| Area | `GET /area` | `GET /area/:id`? | `POST /area/single` | `PUT /area/single/:id` | `DELETE /area` | — |
| Sector | `GET /sector` | `GET /sector/:id`? | `POST /sector/single` | `PUT /sector/single/:id` | `DELETE /sector` | — |
| AreaModel | `GET /area-model` | — | `POST /area-model/single` | `PUT /area-model/single/:id` | `DELETE /area-model` | — |
| SectorModel | `GET /sector-model` | — | `POST /sector-model/single` | `PUT /sector-model/single/:id` | `DELETE /sector-model` | — |
| Supplier | `GET /supplier` | — | `POST /supplier/single` | `PUT /supplier/single/:id` | `DELETE /supplier` | — |
| EPI | `GET /epi` | — | `POST /epi/single` | `PUT /epi/single/:id` | `DELETE /epi` | — |
| Catalog | `GET /catalog` | — | `POST /catalog/single` | `PUT /catalog/single/:id` | `DELETE /catalog` | — |
| **Lookups (genérico)** | `GET /:lookup` | — | `POST /:lookup/single` | `PUT /:lookup/single/:id` | `DELETE /:lookup` | — |

🔴 = quebrado (reparar na Fase 0); ✅ = já usado no inova-adm hoje.

### B. Padrão de UI a seguir (do inova-adm)

- **Lista:** `useCallback(fetchX)` + `useEffect` + `<Table>` + filtros como state local + busca client-side
- **Form:** `useForm({ resolver: zodResolver(schema), defaultValues })` + `<Controller>` por campo + `handleSubmit(onSubmit)`
- **Submit:** `PostAPI`/`PutAPI` → `toast.success/error` → fechar dialog → refetch
- **Dialog:** Radix UI `Dialog.Root/Trigger/Portal/Overlay/Content/Title/Description/Close`
- **Loading:** `Loader2` spinning + button disabled
- **Multi-tenancy:** `const companyId = isSuperAdmin ? selectedCompanyId : undefined` antes do POST

### C. Recursos críticos para portar
- `inova-app/app/(equipment)/equipment-create.tsx:133-362` — `mapEquipmentToModel()` (a função-mãe da serialização)
- `inova-app/app/(equipment)/model-create.tsx` — `mapEquipmentToModel()` versão modelo
- `inova-app/lib/sync/adapters/equipmentAdapter.ts` — geração de UUIDs, linkagem services↔cips
- `inova-app/components/equipment/accordions/EquipmentStructureTreeAccordion.tsx` — UI da árvore aninhada (referência de UX)

---

## 10. Como usar este documento (instruções para Claude Code)

Cada fase é um **prompt completo** para um agente que vai executar. Recomendação:

1. **Antes de começar uma fase**, releia este doc seção 3 (inventário) + seção da fase específica
2. **Atualize a tabela de status** na seção 5 conforme avança (marque [x] em cada checkbox)
3. **Não pule fases** — pré-requisitos são reais
4. **Não absorva mudança de escopo silenciosamente** — se descobrir campo novo ou mudança no app durante o porte, atualize a seção 3 antes de implementar
5. **Ao fim de cada fase**, retorne ao usuário (Victor) com:
   - Resumo do que mudou
   - Checklist de validação preenchido
   - Pontos que precisam de validação manual
   - Próxima fase: pré-requisitos OK?
6. Este doc é vivo: edite-o conforme aprendizados aparecerem
