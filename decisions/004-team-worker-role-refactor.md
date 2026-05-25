# ADR 004 — Refactor Team → WorkerRole

**Status:** Aceita (implementada anteriormente — conteúdo histórico)
**Origem:** Documento `TEAM-WORKER-ROLE-REFACTOR.md` no `inova-api/docs/`

## Contexto

O conceito de "Team" e "WorkerRole" estava sobreposto no modelo de dados.
A documentação original explicava a separação entre os dois e o refactor
realizado para deixar a relação clara via tabela pivot `WorkerWorkerRole`.

## Decisão (histórica)

Separar:
- **Team** — equipe operacional (ex.: "Equipe A - Manhã", "Equipe B - Noite")
- **WorkerRole** — função/cargo de um worker (ex.: "Mecânico", "Eletricista", "Supervisor")

Relacionamentos:
- `Worker` tem N `WorkerRoles` (many-to-many via `WorkerWorkerRole`)
- `Team` tem N `WorkerRoles` (many-to-many via `TeamWorkerRole`)
- `CipService` referencia `Team` (qual equipe executa o serviço)

## Consequências

- Permite filtrar workers por função/cargo em telas de planejamento
- `team` ainda é global (não company-scoped) — confirmar se é intencional
  para uma futura sprint de produto
- `extraTeam` e `estimatedExtraTeamTime` em `CipService` foram **descontinuados**
  (não mais renderizados em forms; entrada foi mantida em filtros de planejamento)

## Arquivo original

Conteúdo original preservado em [archive/team-worker-role-refactor-original.md](../archive/team-worker-role-refactor-original.md)
para referência histórica completa.
