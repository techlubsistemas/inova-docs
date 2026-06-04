# Arquitetura do Ecossistema Inova

## Visão de alto nível

O Inova é um sistema de **gestão de manutenção industrial** distribuído em 7
aplicações que se comunicam via uma única API REST. A entidade central é o
**equipamento** — todo o sistema gira em torno de cadastrar, classificar,
planejar manutenção e executar ordens de serviço sobre equipamentos.

```mermaid
graph TB
  subgraph "Cliente Final"
    A[inova-app<br/>tablet — cadastro em campo]
    W[inova-worker-app<br/>celular — execução de OS]
    P[inova-portal<br/>web — relatórios PDF]
  end

  subgraph "Operação / Admin"
    AD[inova-adm<br/>web — cadastro/planejamento/relatórios]
  end

  subgraph "Marketing / CMS"
    I[inova-institutional<br/>web — landing page + blog]
    AC[inova-admin<br/>web — CMS da LP]
  end

  subgraph "Backend"
    API[inova-api<br/>NestJS + Prisma + PostgreSQL + R2]
  end

  A -->|REST + sync offline| API
  W -->|REST + sync offline| API
  P -->|REST| API
  AD -->|REST| API
  I -->|REST CMS| API
  AC -->|REST CMS| API
```

## Responsabilidades por sistema

| Sistema | Stack | Responsabilidade |
|---|---|---|
| **inova-api** | NestJS, Prisma, PostgreSQL, Cloudflare R2 | Fonte única de verdade. Todos os outros sistemas consomem dados via REST. |
| **inova-adm** | Next.js 16, React 19, Tailwind 4, Radix UI | Painel desktop para cadastro de parâmetros, planejamento e visualização de relatórios. |
| **inova-app** | React Native + Expo, SQLite local | Tablet para uso em campo — cadastro de equipamentos com sync offline-first. |
| **inova-worker-app** | React Native + Expo, SQLite local | Celular do colaborador para executar ordens de serviço. |
| **inova-portal** | Next.js | Geração de relatórios PDF (lubrificação, planejamento, anomalias). |
| **inova-institutional** | Astro + CMS interno | Landing page comercial e blog técnico. |
| **inova-admin** | Next.js | Admin do CMS da LP (separado do inova-adm operacional). |

## Modelo de dados — entidades principais

```mermaid
erDiagram
  COMPANY ||--o{ AREA : possui
  AREA ||--o{ SECTOR : possui
  SECTOR ||--o{ EQUIPMENT : possui
  EQUIPMENT ||--o{ SET : possui
  SET ||--o{ SUBSET : possui
  SUBSET ||--o{ CIP : possui
  CIP ||--o{ CIP_SERVICE : "tem serviços"
  CIP_SERVICE }o--|| SERVICE_MODEL : "referencia"
  EQUIPMENT }o--|| EQUIPMENT_MODEL : "criado a partir de"
  EQUIPMENT ||--o{ MATERIAL_EQUIPMENT : "consome"
  WORK_ORDER ||--o{ WORK_ORDER_CIP_SERVICE : agrupa
  WORK_ORDER_CIP_SERVICE }o--|| CIP_SERVICE : "executa"
  ROUTE ||--o{ ROUTE_CIP_SERVICE : agenda
  COMPANY ||--o{ WORKER : "tem colaboradores"
  WORKER }o--|| ACCESS_LEVEL : "tem nível"
```

### Glossário de entidades

| Entidade | Descrição |
|---|---|
| **Company** | Empresa cliente (multi-tenant). Admins de empresa só veem dados da própria empresa. Super admin vê todas. |
| **Area / Sector** | Hierarquia organizacional dentro da empresa (ex.: Área "Linha 1" → Setor "Máquinas Pesadas"). |
| **Equipment** | Equipamento físico (ex.: bomba, motor, compressor) com TAG única dentro do setor. |
| **EquipmentModel** | Template reutilizável que pré-preenche os campos de equipamento (não tem relação FK direta). |
| **Set / Subset / CIP** | Hierarquia estrutural dentro de um equipamento (3 níveis). CIP = "Componente Industrial Padronizado". |
| **CipService** | Serviço de manutenção associado a um CIP (ex.: "Troca de óleo a cada 30 dias"). |
| **ServiceModel** | Catálogo de tipos de serviço (ex.: "Troca de Óleo", "Lubrificação Manual"). |
| **WorkOrder** | Ordem de serviço gerada para executar 1+ CipServices em uma data. |
| **Route** | Rota de manutenção agrupando vários CipServices a serem executados em sequência. |
| **Worker** | Colaborador que executa as OS. Tem AccessLevel (permissões) e WorkerRoles (funções). |
| **Material** | Insumo de manutenção (óleo, graxa, etc.) com controle de estoque. |

## Multi-tenancy

Toda entidade company-scoped tem `companyId` em FK. A API resolve o `companyId`
da seguinte forma:

- **Admin de empresa:** `companyId` vem do JWT (não pode ser sobrescrito via body/query)
- **Super admin** (`companyId === 'admin'` no JWT): `companyId` é enviado pelo cliente no body/query

Endpoints company-scoped que aceitam `companyId` no body/query: `area`, `sector`,
`equipment`, `material`, `worker`, `service`, `team`, `toolkit`, `cost-center`.

## Módulos contratados (entitlements)

O sistema é comercializado por módulos. Cada empresa contrata um subconjunto de
funcionalidades (`CADASTROS`, `PLANEJAMENTO`, `ORDENS_SERVICO`, `ANOMALIAS`,
`DASHBOARD`, `TREINAMENTOS`, `ANALISE_OLEO`) e o sistema libera apenas o que foi
contratado — em toda a stack.

O backend é a trava efetiva: um `EntitlementGuard` global combinado com o
decorator `@RequiresModule` bloqueia (`403`) o acesso a controllers de módulos
não contratados. O frontend (painel e apps) esconde o que não está contratado e
tolera o `403`. O super admin enxerga tudo.

Detalhes, modelo de dados e mapa módulo→controller:
[modulos-contratados.md](./modulos-contratados.md).

## Sincronização Offline-First (apps mobile)

Os apps `inova-app` e `inova-worker-app` operam sem rede. Mecanismo:

1. **SQLite local** mirror de subset da API
2. **Outbox queue** — operações offline ficam pendentes em fila local
3. **Sync engine** drena a fila ao detectar rede via `POST /sync/batch` (1 endpoint genérico)
4. **Last Write Wins** (LWW) resolve conflitos por `updatedAt`
5. **UUIDs gerados no device** garantem unicidade pré-sync

Detalhes: [decisions/005-offline-first.md](../decisions/005-offline-first.md)

## Storage

- **PostgreSQL** — entidades transacionais (via Prisma)
- **Cloudflare R2** — arquivos (fotos de equipamentos, PDFs de catálogos, instruções de trabalho)
- **SQLite local** — cache offline nos dispositivos mobile

## Autenticação

- **Admin** (web + mobile-app de campo): JWT via `POST /admin/signin`
- **Worker** (worker-app): JWT via `POST /auth/worker/login` (CPF + senha)
- **CMS** (institutional): JWT via `POST /cms-auth/signin`
- Token armazenado em cookie HTTP (web) ou SecureStore (mobile)

## Comunicação externa

- **Email transacional** — TBD (não confirmado em código revisado)
- **Push notifications** — não implementado
- **Webhooks** — não há
