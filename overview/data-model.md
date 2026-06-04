# Modelo de Dados

Documentação das entidades principais e seus relacionamentos. Para schema
Prisma completo, ver `inova-api/prisma/schema.prisma`.

## Hierarquia organizacional

```
Company
└── Area
    └── Sector
        └── Equipment (TAG única por sector)
            └── Set
                └── Subset
                    └── CIP
                        └── CipService → ServiceModel
```

## Entidades

### Company

Empresa cliente do sistema. Toda entidade company-scoped tem FK para `companyId`.

| Campo | Tipo | Notas |
|---|---|---|
| id | uuid | PK |
| corporateName | string | Razão social |
| cnpj | string | CNPJ |
| city, state, postalCode, street, neighborhood | string | Endereço |
| workDays | json (`[1,2,3,4,5]`) | Dias úteis (0=domingo) |
| businessHoursStart, businessHoursEnd | string `HH:MM` | Horário comercial |
| lunchBreakStart, lunchBreakEnd | string `HH:MM` | Almoço |

### CompanyEntitlement

Módulos contratados por empresa (uma linha por par empresa+módulo).

| Campo | Tipo | Notas |
|---|---|---|
| companyId | uuid FK | parte da PK composta |
| module | enum `CompanyModule` | `CADASTROS`, `PLANEJAMENTO`, `ORDENS_SERVICO`, `ANOMALIAS`, `DASHBOARD`, `TREINAMENTOS`, `ANALISE_OLEO` |
| enabled | boolean | Se o módulo está contratado |

PK composta `(companyId, module)`. Empresa **sem nenhuma linha** = todos os
módulos habilitados (retrocompatível). Ver
[modulos-contratados.md](./modulos-contratados.md).

### Area, Sector

Hierarquia organizacional dentro de uma empresa.

| Campo | Tipo | Notas |
|---|---|---|
| id | uuid | PK |
| name | string | |
| position | string | Ordem de exibição (1, 2, 3...) — auto-calculada |
| companyId | uuid FK | |
| areaId | uuid FK | Só em Sector |

### Equipment

Equipamento físico real (instância) com TAG única por sector.

**Campos de identificação:** `tag` (obrigatório), `name`, `equipmentTypeId` (FK,
obrigatório), `manufacturerId`, `model` (série), `year`, `description`,
`sectorId` (obrigatório).

**Campos técnicos:** `power`, `powerUnitId`, `mainComponentId`,
`lubricationSystemId`, `operationTemperature`, `RPM`, `innerDiameter`,
`externalDiameter`, `bearingWidth`, `initialRotation`, `finalRotation`, `DN`,
`ftirRequired`, `oxidationRequired`, `demulsibilityRequired`.

**Campos de fluido:** `varnishPotentialRequired`, `varnishPotentialLevel`,
`pqiRequired`, `rpvotRequired`, `particleCountRequired`, `iso4406Required`,
`tanRequired`, `tbnRequired`, `clayContentRequired`,
`concentrationPercentage`, `phLevel`, `alkalinity`, `trampOilPercentage`.

**Campos de localização:** `physicalPosition`, `criticality` (A/B/C),
`operationRegime`, `safetyConditionId`, `position`, `contaminationLevel`.

**Equipment-only:** `costCenterId`, `lastExecutionAt`.

**Relacionamentos:**
- `photos[]` — fotos no R2 (`url` + `fullUrl`)
- `materials[]` — materiais consumidos (com filtros associados)
- `sets[]` → `subsets[]` → `cips[]` → `cipServices[]` (árvore estrutural)

### EquipmentModel

Template reutilizável. Mesmos campos que Equipment **exceto** `tag`, `sectorId`,
`costCenterId`. Não tem FK direta com Equipment — usado apenas para pré-preencher
o form.

### Set / Subset / CIP

3 níveis hierárquicos dentro do Equipment. Cada nível tem:
- `name`, `code` (2 dígitos: "01"-"99"), `position` (1-based)
- `equipmentId` / `setId` / `subsetId` (FK para o parent)
- Type opcional: `setTypeId` / `subsetTypeId` / `cipTypeId` (lookups)

### CipService

Serviço de manutenção atrelado a um CIP.

| Campo | Tipo | Notas |
|---|---|---|
| cipId | uuid FK | parent |
| serviceModelId | uuid FK | **obrigatório** — referência ao catálogo |
| periodId, priorityId, teamId, serviceConditionId | uuid FK opcionais | Classificações |
| serviceProcedureId, serviceReasonId, meterId | uuid FK opcionais | |
| jobSystemId, executionTimeId, toolkitId | uuid FK opcionais | |
| lastExecutionAt | datetime | Última vez que foi executado |

**Campos removidos por estarem em desuso:** `extraTeamId`,
`estimatedExtraTeamTimeId` (não estavam mais sendo renderizados em forms).

### WorkOrder

Ordem de serviço para executar 1+ CipServices.

| Campo | Tipo | Notas |
|---|---|---|
| code | int | sequencial |
| status | enum | `pending` / `in_progress` / `completed` / `cancelled` |
| scheduledAt | datetime | Quando deve ser executada |
| companyId | uuid FK | |
| `WorkOrderCipService[]` | relação | Lista de CipServices que compõem a OS |

### Worker

Colaborador que executa OS.

| Campo | Tipo |
|---|---|
| name, phone, cpf, rg, address, neighborhood, city, state, zipCode, extension | string |
| accessLevelId | uuid FK |
| workerRoleIds[] | many-to-many via WorkerWorkerRole |
| companyId | uuid FK |
| tempPasswordHash, mustChangePassword | senha temporária |

### Material

Insumo de manutenção com controle de estoque.

**~27 campos** divididos em:
- Identificação: `name`, `sku`, `description`, `catalog`, `position`, `location`
- Classificação: `manufacturerId`, `supplierId`, `materialTypeId`, `materialFamilyId`, `unit` (string livre)
- Propriedades técnicas: `viscosity`, `flashPoint`, `ignitionPoint`, `dnFactor`, `baseOilViscosity`, `greaseThickener`, `packagingType`, `packagingVolume`
- Estoque: `currentStock`, `minStock`, `maxStock`, `resupplyPoint`, `resupplyTime`

## Lookups (tabelas auxiliares)

Pequenas tabelas referenciadas por FK. Gerenciadas em `/parametros` no
inova-adm (~30 tipos). Lista completa:

**Estrutura:** equipment-type, set-type, subset-type, cip-type

**Materiais/Fluidos:** material-type, material-family, manufacturer, supplier,
unit, power-unit, main-component, lubrication-system, filter-oil, filter-pressure,
filter-suction, filter-return

**Serviço:** service-type, service-model, service-reason, service-problem-reason,
service-condition, service-procedure, execution-time, job-system, meter,
period, priority

**Pessoas/Operação:** access-level (read-only), worker-role, team, extra-team,
estimated-extra-team-time, toolkit, cost-center

## Storage de arquivos

Fotos, catálogos e instruções vão para Cloudflare R2 via `POST /file`.
Retorna `{ url, fullUrl }` — `url` é o path relativo, `fullUrl` é a URL pública
incluindo o CDN.
