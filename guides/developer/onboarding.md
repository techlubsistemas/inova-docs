# Onboarding do Desenvolvedor

Você acabou de entrar no time. Este guia é o seu mapa.

## Antes de qualquer código

1. Leia [`overview/architecture.md`](../../overview/architecture.md) — entenda
   os 7 sistemas e como se relacionam
2. Leia [`overview/personas.md`](../../overview/personas.md) — saiba quem usa o quê
3. Leia [`overview/data-model.md`](../../overview/data-model.md) — modelo de
   entidades centrais

## Setup local

Você não precisa rodar TODOS os 7 sistemas. Identifique no que vai mexer:

| Vai mexer em... | Você precisa rodar |
|---|---|
| Backend / API / Schema | `inova-api` |
| Painel administrativo | `inova-api` + `inova-adm` |
| App de cadastro em campo | `inova-api` + `inova-app` (via emulador ou device) |
| App do worker | `inova-api` + `inova-worker-app` |
| Relatórios PDF | `inova-api` + `inova-portal` |
| Site institucional | `inova-api` (módulos cms-*) + `inova-institutional` |
| CMS do site | `inova-api` (módulos cms-*) + `inova-admin` |

Cada sistema tem seu `README.md` com instruções de setup específicas. Comece
sempre pelo `inova-api` rodando antes de subir frontends.

## Banco de dados local

Use Docker pra subir um PostgreSQL local:

```bash
docker run --name inova-pg -e POSTGRES_USER=inova \
  -e POSTGRES_PASSWORD=inova -e POSTGRES_DB=inova \
  -p 5432:5432 -d postgres:16
```

Configure `DATABASE_URL` no `.env` do `inova-api`:
```
DATABASE_URL="postgresql://inova:inova@localhost:5432/inova"
```

Aplicar migrations + seed:
```bash
cd inova-api
npx prisma migrate dev
npx prisma db seed   # cria empresas Alpha/Beta e admins de teste
```

## Credenciais de teste após seed

| Email | Senha | Papel |
|---|---|---|
| `admin@inova.com` | (pessoal) | Super Admin (vê todas empresas) |
| `admin@alpha.com` | `Senha@123` | Admin da empresa Alpha |
| `admin@beta.com` | `Senha@123` | Admin da empresa Beta |
| `cms@inova.com` | `inova123` | Admin do CMS institucional |

## Convenções de código

### Commits

[Conventional Commits](https://www.conventionalcommits.org/) com escopo
restrito por `commitlint`:

- `feat(feature):` — nova funcionalidade
- `fix(feature):` — correção de bug
- `refactor(feature):` — refatoração sem mudar comportamento
- `chore(other):` — manutenção (deps, config)
- `docs(docs):` — atualização de documentação
- `test(test):` — testes
- `build(build):`, `ci(ci):` — infra

**Escopos válidos:** `setup, config, deps, feature, bug, docs, style, refactor, test, build, ci, release, other`

### Branches

- `main` — branch estável, deploy automático
- `dev` ou `dev3` — branch de integração (varia por repo)
- Feature branches: `feat/<descrição-curta>`

### Pull Requests

- Título com Conventional Commit format
- Descrição explica **o porquê** mais que o **o quê** (diff já mostra o quê)
- Checklist: testes passando, docs atualizadas se aplicável, sem console.log de credencial

## Linguagens e tipos

- **Backend:** TypeScript strict, NestJS conventions, Prisma como fonte de tipos
- **Frontend web:** TypeScript strict, React 19, Server Components onde possível
- **Mobile:** TypeScript strict (com tolerância — há ~10 erros pré-existentes
  no inova-app)
- **i18n:** UI em PT-BR; logs e códigos em inglês

## Onde pedir ajuda

- Erro de setup de DB → ver `inova-api/README.md`
- Erro no Playwright → ver `inova-adm/e2e/` (config + helpers)
- Erro no sync mobile → ver [decisions/005-offline-first.md](../../decisions/005-offline-first.md)
- Decisão de arquitetura → procurar em [decisions/](../../decisions/) ou
  [overview/architecture.md](../../overview/architecture.md)
- Algo não documentado → abra um PR melhorando este onboarding!

## Próximos passos

Quando estiver com tudo rodando:
1. Rode os smoke tests pra confirmar que a API está saudável:
   `EMAIL=admin@alpha.com PASSWORD='Senha@123' bash inova-api/scripts/smoke-test.sh`
2. Rode os E2E do `inova-adm`:
   `cd inova-adm && E2E_EMAIL=admin@alpha.com E2E_PASSWORD='Senha@123' npm run test:e2e`
3. Abra o painel em `http://localhost:3000` e explore.
