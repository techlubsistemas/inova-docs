# Relatório de QA — 2026-05-15

> Tipo de QA: **estático (Camada 1)** — código foi lido linha a linha; sistema ainda não foi iniciado pelo usuário, então Camadas 2 (servidor de pé) e 3 (jornada usuário) precisam ser executadas por você seguindo `COMO-VALIDAR-FASE-1.md`.

---

## 1. Resumo executivo

A **Fase 1 está consistente com o plano**. Nenhum bug crítico identificado no código estático. Esperam-se 2 frições normais na primeira execução (peer-deps do React 19 RC e ordem do `migrate` antes do `seed`) — ambas com workaround documentado abaixo. As Fases 2 a 6 ainda não foram codadas (esperado).

**Status geral:** ✅ pronto para você rodar e validar.
**Próximo passo recomendado:** seguir `COMO-VALIDAR-FASE-1.md` ponto a ponto.

---

## 2. Matriz de cobertura

| Funcionalidade | Status | Onde está | Testável agora? |
|---|---|---|---|
| Schema Postgres (13 tabelas) | ✅ Pronto | `inova-api/prisma/schema.prisma` | sim (após `migrate`) |
| Seed pré-popula conteúdo atual | ✅ Pronto | `inova-api/prisma/seed.ts` + `seed-data/` | sim (após `db:seed`) |
| Login admin (API + UI) | ✅ Pronto | `inova-api/src/modules/auth/` + `inova-admin/src/app/login/` | sim |
| Proteção `/dashboard` | ✅ Pronto | `inova-admin/src/middleware.ts` | sim |
| Dashboard placeholder | ✅ Pronto | `inova-admin/src/app/dashboard/page.tsx` | sim |
| Logout | ✅ Pronto | `inova-admin/src/components/topbar.tsx` | sim |
| CRUD coleções (cases, articles…) | ⏭️ Fase 2 | — | Prisma Studio apenas |
| CMS seções fixas (Hero, Footer) | ⏭️ Fase 3 | dado já no DB | Prisma Studio apenas |
| Upload imagens/PDFs | ⏭️ Fase 3-4 | — | não |
| Captura de lead + admin de leads | ⏭️ Fase 4 | — | não |
| Editor calculadora (multipliers) | ⏭️ Fase 4 | dado já no DB | Prisma Studio apenas |
| Analytics tracker + dashboards | ⏭️ Fase 5 | — | não |
| Cookie banner LGPD | ⏭️ Fase 6 | — | não |
| Email transacional (Resend) | ⏭️ Fase 6 | — | não |
| Deploy produção | ⏭️ Fase 6 | — | não |
| i18n EN ativo | ⏭️ Fase 7 (estrutura `{pt,en}` pronta) | — | não |

Tudo ⏭️ é trabalho planejado de fases futuras — **não é bug**.

---

## 3. Resultados por bloco (Camada 1 — estática)

### 🔐 Autenticação e Admin

| Item | Status | Observação |
|---|---|---|
| Endpoint login implementado | ✅ | `auth.routes.ts` linha 9 — valida com Zod, busca user, compara bcrypt, gera JWT 7d |
| Erro genérico em credenciais erradas | ✅ | retorna `"Credenciais inválidas"` em ambos (user inexistente OU senha errada) — não vaza info |
| Middleware redireciona | ✅ | `inova-admin/src/middleware.ts` cobre `/dashboard/:path*` |
| Token persistente | ✅ | cookie `inova_admin_token` com `max-age=7d` |
| Logout limpa estado | ✅ | `clearToken()` + `router.replace('/login')` |
| Reset senha por email | ⏭️ | Fase 6 — depende de Resend configurado |
| Change-password endpoint | ✅ | implementado mas UI da Fase 6 |
| Rate limiting login | ⚠️ | **não implementado** — risco baixo em dev, mas adicionar antes de prod (Fase 6) |
| Validação JWT inválido | ✅ | `@fastify/jwt.jwtVerify()` rejeita com 401 |

### 📝 CMS — Conteúdo de seções fixas

| Item | Status | Observação |
|---|---|---|
| Dados das seções no DB | ✅ | Seed insere 10 keys em `site_settings` (hero, authority, results, projects_highlight, cta_cards, testimonials, team_partners, footer, legal_privacy, legal_terms) |
| UI para editar no admin | ⏭️ | Fase 3 |
| Site público consumindo do DB | ⏭️ | Fase 2 — hoje continua lendo `src/content/*.ts` |
| Caracteres especiais | ✅ | Postgres + JSON `utf8` — testado pela presença de acentos no seed |

### 🖼️ Upload de imagens / 📄 Upload de PDFs

⏭️ Não implementado (Fase 3-4). Tabela `Material` existe vazia. Driver de storage planejado: local em dev, R2 em prod.

### 🔁 Itens repetíveis (cases, articles, glossário, setores)

| Item | Status | Observação |
|---|---|---|
| Schema com `displayOrder` + `published` | ✅ | `Case`, `Article`, `Sector` têm ambos |
| Dados pré-populados via seed | ✅ | 3 cases, 16 artigos, 13 termos, 6 setores |
| CRUD admin | ⏭️ | Fase 2 |
| Reordenação (drag-drop) | ⏭️ | Fase 2 |

### 🧮 Calculadora e captura de lead

| Item | Status | Observação |
|---|---|---|
| Multipliers/defaults no DB | ✅ | `CalculatorConfig` populada (mineração, papel-celulose, cimento, alimentos, siderurgia, energia) |
| Gate atual no site | ⚠️ | Site institucional ainda usa o gate antigo (Empresa obrigatória, Tel opcional). **Trocar para Nome+Tel+Email obrigatórios é trabalho da Fase 4.** |
| Endpoint `POST /leads` | ⏭️ | Fase 4 |
| Tabela `CalculatorLead` | ✅ | schema pronto, vazia |
| LGPD: `ipHash` + `consentLgpd` | ✅ | colunas existem |

### 📊 Analytics e tracking

⏭️ Não implementado (Fase 5). Tabelas `PageView`, `TrackEvent`, `ConsentLog` existem vazias.

### 🌐 Integração Admin ↔ API ↔ Site

| Item | Status | Observação |
|---|---|---|
| API CORS aberto para 3000 e 3001 | ✅ | `inova-api/.env` define `CORS_ORIGINS=http://localhost:3000,http://localhost:3001` |
| Admin chama API com base URL configurável | ✅ | `NEXT_PUBLIC_API_URL` no `.env.local` |
| Site público consumindo API | ⏭️ | Fase 2 |
| Cache ISR planejado | ⏭️ | Fase 2 (`revalidate: 60`) |

### 🛡️ Segurança básica

| Item | Status | Observação |
|---|---|---|
| `.env` no `.gitignore` | ✅ | nas 2 pastas |
| `.env.example` atualizado | ✅ | nas 2 pastas |
| Senhas com bcrypt | ✅ | cost 10 |
| Validação Zod server-side | ✅ | em `auth.schemas.ts` (será replicada em cada módulo da Fase 2+) |
| JWT secret fora do código | ✅ | em `.env` |
| Segredos hardcoded de dev | ⚠️ | `JWT_SECRET`, `COOKIE_SECRET`, `IP_HASH_SALT` no `.env` são placeholders óbvios — **trocar antes de deploy** (lembrete no README) |
| MIME-check em upload | ⏭️ | Fase 3-4 |
| SQL injection | ✅ | Prisma usa prepared statements — proteção automática |

### 📱 UX do admin

| Item | Status | Observação |
|---|---|---|
| Loading state no login | ✅ | botão muda para "Entrando..." |
| Loading state no carregamento do dashboard | ✅ | "Carregando..." enquanto valida JWT |
| Mensagem de erro no login | ✅ | exibe `ApiError.message` (ex: "Credenciais inválidas") |
| Toasts globais | ⏭️ | Fase 2 (vamos adicionar `sonner` ou similar) |

### ⚡ Performance básica

| Item | Status | Observação |
|---|---|---|
| Site público com imagens otimizadas | ⚠️ | imagens originais em `/public` são pesadas (`heroBg02.png` 5.8MB). Não bloqueia, mas mira otimizar na Fase 6 |
| API sem N+1 evidentes | ✅ | endpoints simples na Fase 1 |
| `prisma generate` rápido | ✅ | esperado <5s |

---

## 4. Bugs encontrados

Nenhum bug **🔴 crítico** ou **🟠 alto** identificado no código estático.

### 🟡 Médio

**B-001 — `npm install` no admin pode reclamar de peer-deps**
- **O que está errado**: O admin usa `react@19.0.0-rc-...` (RC do React 19), e algumas libs (`@radix-ui/*`, `tailwindcss-animate`) declaram peer-dep de `react ^16 || ^17 || ^18`. O npm pode abortar com `ERESOLVE`.
- **Como reproduzir**: rodar `npm install` na pasta `inova-admin`.
- **Impacto**: você fica sem conseguir rodar o admin.
- **Workaround**: rodar `npm install --legacy-peer-deps`. Isso é o que o site institucional já usa hoje implicitamente (mesma versão de React, e funciona lá).
- **Sugestão**: documentei isso no `COMO-VALIDAR-FASE-1.md`.

**B-002 — Gate atual da calculadora não bate com o plano**
- **O que está errado**: o componente da calculadora (`inova-institutional/src/app/calculadora/Calculator.tsx`) exige hoje Nome+Email+**Empresa obrigatórios**, e Telefone+Cargo opcionais. O plano define que deve ser **Nome+Tel+Email obrigatórios + Empresa opcional**.
- **Como reproduzir**: abrir `/calculadora` no site e ir até a etapa 7.
- **Impacto**: nenhum **hoje** (formulário não submete pra lugar nenhum). Vai ser ajustado na **Fase 4** junto com o endpoint `POST /leads`.
- **Sugestão**: não mexer agora. Já está no plano da Fase 4.

### 🟢 Baixo

**B-003 — Segredos do `.env` da API são placeholders óbvios**
- `JWT_SECRET="dev-secret-troque-em-prod-pelo-amor-de-deus-32chars"`
- Funciona em dev, mas **antes do deploy** trocar por 32+ chars aleatórios.
- Solução em prod: usar variáveis de ambiente do Vercel/Railway, nunca commitar.

**B-004 — API sobe mesmo sem DB acessível**
- Se o Postgres não estiver de pé, `npm run dev` sobe normalmente; só falha quando alguém chama um endpoint que toca o banco.
- Não é bug crítico (dev sempre tem Docker rodando junto), mas em prod vale ter um "ready check" antes de aceitar tráfego.
- Sugestão pra Fase 6: chamar `prisma.$queryRaw\`SELECT 1\`` no startup e falhar se não responder.

---

## 5. Melhorias recomendadas (não-bugs)

1. **Adicionar `pino` log estruturado** em produção (hoje só `pino-pretty` em dev). Fase 6.
2. **Toast lib** (`sonner` ou `react-hot-toast`) no admin para mensagens globais de sucesso/erro. Fase 2.
3. **TanStack Query** já está instalada mas não tem `QueryClientProvider` no layout. Adicionar quando começar a Fase 2 (CRUDs).
4. **Health check da API no startup do admin** — útil pra mostrar "API offline" antes do usuário tentar login.

---

## 6. Cobertura não testada (dinâmica — você roda)

As **Camadas 2 e 3** (servidor de pé + jornada do usuário) precisam ser executadas por você. Estão detalhadas em `COMO-VALIDAR-FASE-1.md`:

- [ ] Postgres sobe via Docker
- [ ] `prisma migrate dev` cria todas as 13 tabelas sem erro
- [ ] `npm run db:seed` finaliza com `✅ Seed finalizado com sucesso!`
- [ ] Prisma Studio mostra 3 cases, 16 artigos, 13 termos, 6 setores, 1 admin
- [ ] API responde em `:3333/health`
- [ ] Admin abre em `:3001`, redireciona para `/login`
- [ ] Login com `admin@inova.com / inova123` funciona
- [ ] Dashboard carrega com sidebar
- [ ] Logout limpa cookie e volta pra `/login`
- [ ] Token errado em `Authorization` → API responde 401

---

## 7. Próximos passos sugeridos (ordem)

1. **Validar Fase 1 (você)** — seguir `COMO-VALIDAR-FASE-1.md` e marcar cada checkbox.
2. **Avisar:** se algum item da Camada 2/3 falhar, descrever o erro exato.
3. **Iniciar Fase 2** — CRUDs admin + site público consumindo API.

Sem nada bloqueador. Pode rodar.
