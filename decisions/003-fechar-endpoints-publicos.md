# ADR 003 — Fechar Endpoints Públicos Sensíveis

**Status:** Aceita (implementada em 2026-05)

## Contexto

Diagnóstico identificou endpoints públicos (`@IsPublic()` no NestJS) com
potencial destrutivo:

1. `POST /scripts/drop-database` — público, sem auth
2. `POST /scripts/cleanup-models` — público, sem auth
3. `POST /scripts/create-user` — criava admin com senha `123456`
4. `POST /file` — upload 200MB sem auth (storage abuse)

Outros riscos correlatos:
- `console.log(payload)` no `inova-worker-app/context/AuthContext.tsx`
  vazava senha em log do dispositivo
- `API_URL` default `localhost:3333` em produção do worker-app

## Decisão

1. **Remover** o módulo `scripts/` inteiro do `inova-api`
   - Se precisar de seed/cleanup, usar CLI (`npx prisma db seed`), não HTTP
2. **Fechar** `POST /file` removendo `@IsPublic()`
   - Auditoria confirmou que todos os 4 callers já enviam Bearer token
3. **Remover** `console.log` de credenciais no worker-app
4. **Throw** em produção se `EXPO_PUBLIC_API_URL` ausente (em vez de fallback localhost)

## Consequências

### Positivas

- Eliminação de vetores de ataque óbvios
- `POST /file` ganha trilha de auditoria (saber quem subiu o quê)
- Worker-app falha rápido em prod sem env var (em vez de tentar localhost)

### Negativas

- Devs que dependiam de `/scripts/*` para testes manuais perdem essa
  conveniência → usar `npx prisma db seed` ou scripts standalone

## Não fechado (deferido)

- **Rotacionar `inova.pem`** (chave SSH versionada no repo): operação que
  requer acesso AWS e reescrita de histórico git, pendente para sessão dedicada
- **Rate limit em `POST /file`** — vale adicionar futuramente para evitar
  abuso de storage por usuário autenticado mal-intencionado
- **Quota de storage por companyId** — feature para escala futura

## Mitigações operacionais

- Sweep de logs antigos do worker-app para garantir que credenciais expostas
  no histórico não estejam acessíveis externamente
- Auditoria periódica de admins com senha fraca (`123456`) que possam ter sido
  criados via `/scripts/create-user` antes da remoção
