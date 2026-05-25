# Refatoração Team + WorkerRole (sem WorkerTeam)

## 1. Estrutura das entidades

### WorkerRole
- **Tabela:** `worker_roles`
- **Campos:** `id` (UUID), `name` (string), `createdAt`
- **Uso:** Catálogo de funções/cargos (ex: "Supervisor", "Técnico"). Criado no app; usado em Team e Worker.

### Team
- **Removido:** `members` (String[]), `membersCount` (Int?), e a relação com **WorkerTeam**.
- **Relação:** Team tem muitos WorkerRole via `team_worker_roles` (array `workerRoleIds`). Uma equipe define **quais funções/cargos** a compõem (ex.: 1 Supervisor, 2 Técnicos).

### Worker
- **Nova relação:** Worker tem muitos WorkerRole via `worker_worker_roles` (array `workerRoleIds`). No cadastro de colaborador no app é possível atribuir uma ou mais funções/cargos.

### Removido: WorkerTeam
- A entidade **WorkerTeam** (vínculo Worker ↔ Team) foi removida. O fluxo passou a ser:
  - **WorkerRole** = funções/cargos (ex.: Supervisor, Técnico).
  - **Team** = conjunto de **workerRoles** (quais e quantos cargos a equipe tem).
  - **Worker** = pessoa com um ou mais **workerRoles**. A “afinidade” com equipes fica implícita pelos cargos em comum.

---

## 2. Fluxo no app

1. **Criar WorkerRoles:** Na tabela de referência “Função / Cargo” no app, criar os cargos (Supervisor, Técnico, etc.).
2. **Cadastro de Team:** Ao criar/editar equipe, informar nome e selecionar quais **workerRoles** fazem parte da equipe (lista de checkboxes).
3. **Cadastro de Worker:** Ao criar/editar colaborador, informar dados pessoais e selecionar uma ou mais **workerRoles** do colaborador.

---

## 3. API

### WorkerRole
- `GET /worker-role` — lista todos (`workerRoles`).
- `POST /worker-role/single` — cria (body: `{ name }`).
- `PUT /worker-role/single/:workerRoleId` — edita (body: `{ name? }`).
- `DELETE /worker-role?ids=id1,id2` — remove.

### Team
- Create/Edit: body `{ name, workerRoleIds?: string[] }`.
- GET: cada time retorna `workerRoleIds` e `workerRoles` (id + name).

### Worker
- Create/Edit: body pode incluir `workerRoleIds?: string[]`.
- GET: cada worker retorna `workerRoleIds` e `workerRoles` (id + name).

---

## 4. Migrações

- **20260304000000_team_worker_role_refactor:** Cria `worker_roles`, `team_worker_roles` e remove `members`/`membersCount` de `teams`.
- **20260304100000_remove_worker_team_add_worker_worker_role:** Remove tabela `worker_teams` e cria `worker_worker_roles`.

Se existiam dados em `teams.members`, pode-se migrá-los para WorkerRole + TeamWorkerRole antes de dropar as colunas (script opcional).
