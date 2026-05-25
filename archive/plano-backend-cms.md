# Plano de Backend + CMS + Analytics — Inova Institutional

> **Versão 2** — sem Supabase, com API própria portável. Plano definitivo para começar a codar.
> **Público:** João (frontend/produto, iniciante absoluto em backend).
> **Princípio-guia:** o caminho mais simples que entrega tudo sem prejudicar o futuro.

---

## 1. Resumo executivo

Vamos construir **três peças independentes** que conversam entre si:

1. **`inova-api`** — backend de verdade, em **Fastify + Prisma + Postgres**, com auth próprio, upload de arquivos e endpoints REST. Roda local em Docker no início; depois sobe pra **Railway** ou outro PaaS quando quiser (é portável, não dá lock-in).
2. **`inova-admin`** — painel administrativo em Next.js, separado do site. É onde você edita tudo: textos, imagens, PDFs, cases, artigos, calculadora, leads, analytics.
3. **`inova-institutional`** (já existe) — o site público. Vai passar a buscar conteúdo da API em vez de ler de arquivos `.ts`.

Tudo já vai vir **pré-populado com o conteúdo atual** (cases, artigos, glossário, setores que estão hoje em `src/content/`). Os arquivos atuais ficam preservados como backup commitado, deletamos só depois que estiver tudo funcionando.

Custo inicial: **R$ 0/mês**. Você não precisa decidir email, domínio nem deploy agora — fazemos local primeiro e subimos quando você quiser.

---

## 2. Inventário consolidado do site atual

### 2.1 Rotas existentes

| Rota | Descrição |
|---|---|
| `/` | Home (Hero, Team, Authority, Results, Projects, CTA, Testimonials, Footer) |
| `/calculadora` | Calculadora de perdas (8 etapas + gate de lead + resultado) |
| `/cases` e `/cases/[slug]` | Cases com filtros (setor/equipamento/problema) |
| `/blog` e `/blog/[slug]` | Artigos (16 hoje, filtro por categoria) |
| `/glossario` e `/glossario/[slug]` | 15+ termos com busca + navegação A-Z |
| `/industrias` e `/industrias/[slug]` | 6 setores fixos |
| `/politica-de-privacidade`, `/termos-de-uso` | Páginas legais |

### 2.2 Conteúdo editável (todo vai pro CMS)

| Bloco | Tipo | Repetível? | Mídia? | Origem hoje |
|---|---|---|---|---|
| Home — Hero | Título, subtítulo, 2 CTAs, 4 stats, imagem fundo | Não | Sim | Componente |
| Home — Partners wall | Logos de clientes | Sim | Sim | PNG composto |
| Home — Authority | 6 pilares (ícone+label+descrição) | Sim (6) | Não | Componente |
| Home — Results/Soluções | 3 cards (ícone, título, desc, bullets, CTA, imagem) | Sim (3) | Sim | Componente |
| Home — Projects (case destaque) | Card + 3 KPIs + imagem + 2 CTAs | Não | Sim | Componente |
| Home — CTA (2 caminhos) | 2 cards (eyebrow, ícone, título, desc, bullets, CTA, imagem) | Sim (2) | Sim | Componente |
| Home — Testimonials/Milestones | 3 marcos (ano, título, desc, imagem) | Sim (3) | Sim | Componente |
| Footer | Logo, 3 colunas links, contato, redes, copyright | Sim | Logo | Componente |
| Cases | Coleção rica (KPIs, desafio, diagnóstico, solução, depoimento) | Sim | Sim | `src/content/cases/` |
| Articles | 16 artigos com sections estruturadas | Sim | Sim | `src/content/articles/` |
| Glossário | 15+ termos (sigla, categoria, definições, relacionados) | Sim | Não | `src/content/glossario/` |
| Setores | 6 fixos (equipamentos, problemas, regulamentação, FAQs) | Sim (6) | Sim | `src/content/setores/` |
| Calculadora — copy | Textos das etapas, labels, mensagens | — | Não | Componente |
| Calculadora — multipliers/defaults | Tabelas técnicas por setor | Sim | Não | `src/lib/calculator.ts` |
| Materiais/PDFs | 🆕 seção nova (`/materiais`) | Sim | Sim (PDF) | Não existe |
| SEO metadata por página | title, description, OG image | Sim (por rota) | OG image | Parcial |
| Páginas legais | Texto longo | Não | Não | Componente |
| 404 / not-found | Página de erro | Não | Não | Não existe |

### 2.3 Estado da calculadora

- 8 etapas, formulário no client com `localStorage`.
- **Gate hoje:** Nome + Email obrigatórios + **Empresa obrigatória** + Cargo/Telefone opcionais.
- **Gate alvo:** Nome + Telefone + Email **obrigatórios** + Empresa opcional. ✅
- Cálculo em `lib/calculator.ts` com `SETOR_MULTIPLIERS`, `SETOR_DEFAULTS`, `CONTAMINATION_MULTIPLIERS` — tudo migra pra DB e fica editável.
- Hoje **nenhum lead** é enviado a lugar nenhum. Vamos resolver na Fase 4.

### 2.4 O que NÃO existe (vamos construir)

Backend, banco, auth, painel admin, captura real de leads, analytics próprio, `robots.txt`/`sitemap.xml` dinâmicos, página 404, cookie banner LGPD, seção Materiais, OG images por página.

---

## 3. Stack recomendada

### 3.1 Visão geral

| Camada | Ferramenta | Justificativa |
|---|---|---|
| **Backend API** | **Fastify** (Node.js + TypeScript) | Servidor HTTP rápido, leve, com tipagem ótima. Concorrente do Express mas moderno. Você consegue ler o código sem se assustar. |
| **ORM** | **Prisma** | Esquema declarativo (`schema.prisma`), migrations geradas automaticamente, e **Prisma Studio** — uma interface visual web para ver/editar dados sem SQL. Documentação fenomenal pra iniciante. |
| **Banco de dados** | **PostgreSQL 16** | Padrão da indústria. Roda local via **Docker Compose** com 1 comando. Quando subir, qualquer provedor (Railway, Render, Neon) hospeda. |
| **Auth** | **JWT + bcrypt + cookies HTTP-only** | Padrão simples e seguro. Senha hash com bcrypt, sessão via JWT em cookie. Sem dependência de serviço externo. |
| **Validação** | **Zod** | Schemas reutilizáveis no backend e no admin. Mensagens de erro claras. |
| **Storage de arquivos** | **Cloudflare R2** (quando subir produção) / **disco local** (em dev) | R2 é S3-compatível, **10GB grátis** sem cobrança de egress. Em desenvolvimento, salva em pasta local mesmo. A API abstrai isso — troca de driver não muda nada no admin. |
| **Email transacional** | **Resend** (depois — não é bloqueador) | 3.000 emails/mês grátis. Configurar quando você quiser receber email de "novo lead". Antes disso, leads ficam no DB e você vê pelo admin. |
| **Frontend Admin** | **Next.js 15** + **shadcn/ui** + **TanStack Table** + **TanStack Query** | shadcn/ui = componentes prontos lindos e acessíveis. Query = cache automático de chamadas à API. Table = tabelas com filtro/ordenação/paginação. |
| **Editor de texto rico** | **TipTap** | WYSIWYG (você vê o resultado enquanto digita, tipo Word/Notion). Não exige saber Markdown. Salva conteúdo como JSON estruturado. Render no site usa renderer oficial — **zero risco de quebrar CSS**, pois os blocos viram HTML semântico que sua Tailwind estiliza normal. |
| **Forms admin** | **react-hook-form** + Zod resolver | Padrão de mercado, validação automática. |
| **Site público** | **Next.js 15** (existente) | Continua igual. Só troca a fonte de dados (em vez de import de `.ts`, faz fetch da API com cache ISR). |
| **Analytics** | Tabelas próprias no DB + dashboards no admin | Sem ferramenta externa. Tracker JS leve injetado no site dispara eventos pra API. |
| **Containerização (dev)** | **Docker Compose** | 1 comando sobe Postgres + API local. Reprodutível em qualquer máquina. |
| **Deploy futuro** | **Vercel** (web + admin) + **Railway** ou **Render** (API + DB) | Tudo free tier no começo. Sem lock-in. |

### 3.2 Alternativas que descartei

| Alternativa | Por que não |
|---|---|
| Supabase | Você não quer (decisão sua). |
| Express | Funciona, mas Fastify é mais moderno, mais rápido e com melhor tipagem. |
| NestJS | Excelente, mas excesso de abstração pro tamanho do projeto. Fastify simples é melhor pra começar. |
| Drizzle | Bom, mas Prisma tem Studio visual e melhor experiência pra iniciante. |
| TypeORM | Mais antigo, sintaxe pior. Sem motivo pra escolher hoje. |
| MongoDB | Postgres é melhor pro nosso caso (dados relacionais, queries complexas, agregações de analytics). |
| Markdown puro pra artigos | Exige você aprender sintaxe. TipTap WYSIWYG é mais amigável e gera o mesmo HTML semântico no final. |
| Strapi / Payload / Sanity (CMS de terceiros) | Adiciona lock-in, painel não é nosso, customização da calculadora vira hack. |
| NextAuth | Bom, mas vamos ter API separada — auth fica no backend, não no Next. |
| GraphQL | Excesso. REST simples basta pro nosso volume. |
| Docker Swarm / Kubernetes | Você é iniciante. Docker Compose chega. |

### 3.3 Custos

| Item | Free tier | Quando paga |
|---|---|---|
| Vercel (web + admin) | 100GB bandwidth/mês, deploy ilimitado | Acima disso ou uso comercial sério (~$20/mês) |
| Railway (API + Postgres) | $5 grátis/mês de uso | Quando passar disso ($5–10/mês esperado) |
| Cloudflare R2 (storage) | 10GB grátis, sem egress | Acima de 10GB |
| Resend (email) | 3.000/mês | Acima |
| Domínio | — | ~R$ 40/ano (já comprou) |
| **Total inicial (modo dev local)** | **R$ 0** | — |
| **Total quando subir produção** | **R$ 0–R$ 30/mês** | — |

---

## 4. Arquitetura — 3 projetos irmãos (sem monorepo)

A pasta atual `📲 G14 · INOVA APP (LEGADO)/` vai ter **3 subpastas** independentes. Decidi não fazer monorepo (pnpm workspaces) por simplicidade — cada projeto é uma pasta autocontida, mais fácil de entender, mais fácil de deployar separado, e podemos consolidar depois se fizer sentido.

```
📲 G14 · INOVA APP (LEGADO)/
├── inova-institutional/    # ✅ JÁ EXISTE — site público Next.js
├── inova-api/              # 🆕 backend Fastify + Prisma + Postgres
└── inova-admin/            # 🆕 painel admin Next.js
```

### 4.1 Estrutura do `inova-api`

```
inova-api/
├── prisma/
│   ├── schema.prisma           # modelo do banco (todas as tabelas)
│   ├── migrations/             # migrations versionadas (gitadas)
│   └── seed.ts                 # script que importa src/content do site
├── src/
│   ├── server.ts               # bootstrap Fastify
│   ├── env.ts                  # validação de variáveis de ambiente
│   ├── plugins/                # plugins Fastify (cors, jwt, multipart, etc.)
│   ├── modules/                # cada domínio é um módulo
│   │   ├── auth/               # login, logout, refresh, change-password
│   │   ├── site-settings/      # hero, footer, etc.
│   │   ├── cases/
│   │   ├── articles/
│   │   ├── glossary/
│   │   ├── sectors/
│   │   ├── materials/
│   │   ├── calculator/         # config + leads
│   │   ├── analytics/          # ingestão + agregações
│   │   ├── consent/            # LGPD
│   │   ├── seo/                # page_metadata
│   │   └── uploads/            # upload imagens/PDFs
│   ├── lib/
│   │   ├── prisma.ts
│   │   ├── hash.ts             # bcrypt
│   │   ├── jwt.ts
│   │   ├── i18n.ts             # helpers de tradução { pt, en }
│   │   └── storage/            # driver de storage (local dev / R2 prod)
│   └── schemas/                # schemas Zod compartilhados (auth, leads, etc.)
├── uploads/                    # 🚫 gitignorado — arquivos em dev local
├── docker-compose.yml          # postgres + adminer (UI db)
├── .env.example                # template de env
├── package.json
└── tsconfig.json
```

### 4.2 Estrutura do `inova-admin`

```
inova-admin/
├── src/
│   ├── app/
│   │   ├── login/page.tsx
│   │   ├── (dashboard)/        # rotas protegidas
│   │   │   ├── layout.tsx      # sidebar + topbar + guard
│   │   │   ├── page.tsx        # dashboard inicial
│   │   │   ├── conteudo/
│   │   │   │   ├── home/
│   │   │   │   ├── footer/
│   │   │   │   ├── seo/
│   │   │   │   └── legal/
│   │   │   ├── cases/
│   │   │   ├── articles/
│   │   │   ├── glossario/
│   │   │   ├── setores/
│   │   │   ├── materiais/
│   │   │   ├── calculadora/
│   │   │   ├── leads/
│   │   │   ├── analytics/
│   │   │   └── conta/
│   │   └── middleware.ts       # guard de auth
│   ├── components/
│   │   ├── ui/                 # shadcn/ui (button, input, dialog, table, etc.)
│   │   ├── editor/             # TipTap configurado
│   │   ├── uploader/           # drag-drop de imagens/PDFs
│   │   └── data-table/         # tabela com filtros
│   ├── lib/
│   │   ├── api.ts              # cliente HTTP (axios/ky) com JWT
│   │   ├── auth.ts             # context de auth
│   │   ├── queries/            # TanStack Query hooks
│   │   └── schemas/            # mesmos Zod schemas do API (copiados)
│   └── styles/
├── package.json
└── next.config.ts
```

### 4.3 Comunicação entre as peças

```
[Visitante] ─────► inova-institutional (Next.js / Vercel)
                          │
                          ▼ fetch ISR
                   inova-api (Fastify / Railway)
                          │
                          ▼
                   Postgres (Railway) + R2 (Cloudflare)
                          ▲
                          │ fetch + JWT
[Admin] ─────────► inova-admin (Next.js / Vercel)
```

- **Site público** chama API por **fetch com `revalidate: 60`** (ISR — gera HTML estático, revalida em background). Rapidíssimo, e admin vê mudança em até 1 minuto.
- **Admin** chama API com JWT no header. TanStack Query cuida do cache local.
- **API** é a única que toca o banco e o storage.

---

## 5. Modelo de dados (schema Prisma)

> **Estratégia de i18n** — todo campo traduzível é `Json` com forma `{ pt: "...", en: "..." | null }`. Hoje preenchemos só `pt`. EN fica nulo, e o site nunca pula linha — quando a rota for `/en/...` e o campo for null, cai em `pt` como fallback. Sem migration nenhuma quando você decidir traduzir.

### 5.1 Auth

```prisma
model AdminUser {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String
  name         String
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}
```

### 5.2 Conteúdo de seções fixas (key-value flexível)

```prisma
model SiteSetting {
  key       String   @id   // "hero", "footer", "authority", "results", "cta_cards", "testimonials", "partners", "legal_privacy", "legal_terms"
  value     Json     // estrutura específica por key, com campos { pt, en } onde aplicável
  updatedAt DateTime @updatedAt
  updatedBy String?  // id do admin que mexeu por último
}
```

### 5.3 SEO por página

```prisma
model PageMetadata {
  route       String   @id  // "/", "/calculadora", "/cases", etc.
  title       Json     // { pt, en }
  description Json     // { pt, en }
  ogImageUrl  String?
  updatedAt   DateTime @updatedAt
}
```

### 5.4 Coleções

```prisma
model Case {
  id              String   @id @default(uuid())
  slug            String   @unique
  clienteAnonimo  Json     // { pt, en }
  setorSlug       String
  equipamentoSlug String
  problemaSlug    String
  ano             String
  duracao         Json     // { pt, en }
  resumo          Json     // { pt, en }
  heroImageUrl    String?
  heroImageAlt    Json?    // { pt, en }
  desafio         Json     // { pt: string[], en: string[] }
  diagnostico     Json
  solucao         Json
  kpis            Json     // [{ label: {pt,en}, before, after, delta, tone }]
  depoimento      Json?    // { quote: {pt,en}, autor, cargo: {pt,en} }
  tagsExtras      Json?
  seoTitle        Json?
  seoDescription  Json?
  ogImageUrl      String?
  published       Boolean  @default(true)
  displayOrder    Int      @default(0)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  @@index([setorSlug])
  @@index([published, displayOrder])
}

model Article {
  id              String   @id @default(uuid())
  slug            String   @unique
  title           Json
  excerpt         Json
  categoriaSlug   String
  tags            Json     // string[]
  autorNome       String
  autorCargo      Json
  publicadoEm     DateTime
  tempoLeituraMin Int
  heroImageUrl    String?
  heroImageAlt    Json?
  destaque        Boolean  @default(false)
  content         Json     // { pt: TipTapJSON, en: TipTapJSON | null }
  ctaContextual   Json?
  seoTitle        Json?
  seoDescription  Json?
  ogImageUrl      String?
  published       Boolean  @default(true)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  @@index([categoriaSlug])
  @@index([destaque, publicadoEm])
}

model GlossaryTerm {
  id                 String   @id @default(uuid())
  slug               String   @unique
  termo              Json
  sigla              String?
  categoriaSlug      String
  definicaoCurta     Json
  definicaoLonga     Json     // { pt: string[], en: string[] }
  termosRelacionados Json?    // string[] de slugs
  published          Boolean  @default(true)
  createdAt          DateTime @default(now())
  updatedAt          DateTime @updatedAt
}

model Sector {
  id                   String   @id @default(uuid())
  slug                 String   @unique
  nome                 Json
  tagline              Json
  descricao            Json
  heroImageUrl         String?
  equipamentosTipicos  Json
  problemasComuns      Json
  regulamentacao       Json
  faqs                 Json?
  seoTitle             Json?
  seoDescription       Json?
  ogImageUrl           String?
  published            Boolean  @default(true)
  displayOrder         Int      @default(0)
  updatedAt            DateTime @updatedAt
}
```

### 5.5 Materiais (PDFs)

```prisma
model Material {
  id            String   @id @default(uuid())
  slug          String   @unique
  title         Json
  description   Json
  fileUrl       String
  fileSizeBytes Int
  thumbnailUrl  String?
  categoria     String
  requiresEmail Boolean  @default(false)
  downloadCount Int      @default(0)
  published     Boolean  @default(true)
  displayOrder  Int      @default(0)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
}

model MaterialDownload {  // se requiresEmail = true, registra quem baixou
  id          String   @id @default(uuid())
  materialId  String
  email       String
  nome        String
  empresa     String?
  createdAt   DateTime @default(now())
  @@index([materialId])
}
```

### 5.6 Calculadora

```prisma
model CalculatorConfig {
  id                       String   @id @default("default")  // só 1 linha
  multipliers              Json     // { mineracao: { lossFactor, mtbfTarget }, ... }
  defaults                 Json     // { mineracao: { ativosCriticos, horasAno, mtbfMeses, custoParadaHora, consumoLubrificanteAno, nivelContaminacao }, ... }
  contaminationMultipliers Json     // { baixa, media, alta, critica }
  copy                     Json     // { pt: { steps, labels, messages }, en: ... } — textos da UI
  updatedAt                DateTime @updatedAt
}

model CalculatorLead {
  id              String   @id @default(uuid())
  createdAt       DateTime @default(now())
  nome            String
  email           String
  telefone        String
  empresa         String?
  cargo           String?
  inputs          Json     // setor, ativosCriticos, horasAno, mtbfMeses, custoParadaHora, consumoLubrificanteAno, nivelContaminacao
  outputs         Json     // perdaAnual, paradas, desperdicio, potencialEconomia, mtbfAtual, mtbfPotencial
  locale          String   @default("pt")
  referrer        String?
  utmSource       String?
  utmMedium       String?
  utmCampaign     String?
  utmContent      String?
  userAgent       String?
  ipHash          String?  // SHA-256 com salt — não armazenamos IP cru (LGPD)
  pais            String?
  cidade          String?
  status          String   @default("novo")  // novo, contatado, qualificado, descartado
  notasAdmin      String?
  consentLgpd     Boolean  @default(false)
  @@index([createdAt])
  @@index([status])
}
```

### 5.7 Analytics

```prisma
model PageView {
  id          String   @id @default(uuid())
  createdAt   DateTime @default(now())
  sessionId   String
  path        String
  referrer    String?
  utmSource   String?
  utmMedium   String?
  utmCampaign String?
  userAgent   String?
  deviceType  String?  // desktop, mobile, tablet
  pais        String?
  cidade      String?
  locale      String?
  @@index([createdAt])
  @@index([sessionId])
  @@index([path])
}

model TrackEvent {
  id         String   @id @default(uuid())
  createdAt  DateTime @default(now())
  sessionId  String
  eventName  String   // cta_click, pdf_download, calc_start, calc_step, calc_complete, external_link
  elementId  String?  // hero-cta-primary, footer-instagram, etc.
  path       String
  properties Json?    // metadata livre
  @@index([createdAt])
  @@index([eventName])
  @@index([elementId])
}

model ConsentLog {
  id                String   @id @default(uuid())
  createdAt         DateTime @default(now())
  sessionId         String
  consentAnalytics  Boolean
  consentMarketing  Boolean
  ipHash            String?
  userAgent         String?
}
```

---

## 6. Mapa de rotas

### 6.1 Endpoints da API (`inova-api`)

#### Auth
```
POST   /auth/login              { email, password } → { token, user }
POST   /auth/logout             → 204
POST   /auth/refresh            (cookie) → { token }
POST   /auth/change-password    { currentPassword, newPassword }
POST   /auth/forgot-password    { email }                       (Fase 6, depende de email)
POST   /auth/reset-password     { token, newPassword }          (Fase 6)
```

#### Conteúdo (público — leitura sem auth — usado pelo site)
```
GET    /public/settings/:key                    → conteúdo da seção
GET    /public/seo/:route                       → metadata da rota
GET    /public/cases?setor=&equipamento=&problema=&search=
GET    /public/cases/:slug
GET    /public/articles?categoria=&search=
GET    /public/articles/:slug
GET    /public/glossary?search=
GET    /public/glossary/:slug
GET    /public/sectors
GET    /public/sectors/:slug
GET    /public/materials
GET    /public/materials/:slug
GET    /public/calculator/config                → multipliers + defaults + copy
GET    /public/sitemap                          → estrutura pro sitemap.xml
```

#### Captura (público — escrita do site)
```
POST   /leads                   { nome, email, telefone, empresa?, cargo?, inputs, outputs, locale, consentLgpd, referrer, utm* }
POST   /materials/:slug/lead    (se requiresEmail)
POST   /track/pageview          { sessionId, path, referrer, utm*, locale, deviceType }
POST   /track/event             { sessionId, eventName, elementId?, path, properties? }
POST   /consent                 { sessionId, consentAnalytics, consentMarketing }
```

#### Admin (protegido por JWT)
```
GET    /admin/me

PUT    /admin/settings/:key
PUT    /admin/seo/:route

GET    /admin/cases             ?published=&search=&page=
POST   /admin/cases
GET    /admin/cases/:id
PUT    /admin/cases/:id
DELETE /admin/cases/:id
PATCH  /admin/cases/reorder     { ids: string[] }

(mesmo padrão CRUD pra articles, glossary, sectors, materials)

GET    /admin/calculator/config
PUT    /admin/calculator/config

GET    /admin/leads             ?status=&from=&to=&search=&page=
GET    /admin/leads/export      → CSV download
PATCH  /admin/leads/:id         { status?, notasAdmin? }

GET    /admin/analytics/overview          ?from=&to=
GET    /admin/analytics/pages             ?from=&to=
GET    /admin/analytics/events            ?from=&to=&eventName=
GET    /admin/analytics/funnel/calculator ?from=&to=
GET    /admin/analytics/referrers         ?from=&to=

POST   /admin/uploads/image     (multipart)  → { url, sizeBytes, width, height }
POST   /admin/uploads/pdf       (multipart)  → { url, sizeBytes, pages }
```

### 6.2 Rotas do site público (`inova-institutional`)

Mantém todas as rotas atuais (`/`, `/calculadora`, `/cases`, etc.). Mudança interna: cada `page.tsx` passa a usar `fetch('http://api...', { next: { revalidate: 60 } })` em vez de `import` dos `.ts`. ISR cuida do cache.

Acrescenta: `/materiais`, `/materiais/[slug]/download`, `app/sitemap.ts`, `app/robots.ts`, `app/not-found.tsx`.

### 6.3 Rotas do admin (`inova-admin`)

```
/login
/                    → dashboard (cards: leads novos, visitas hoje, top 5 páginas)
/conteudo/home       → editor visual das seções da home (forms em accordion por seção)
/conteudo/footer     → editor do footer
/conteudo/seo        → tabela de metadata por página
/conteudo/legal      → editor das páginas legais
/cases               → lista
/cases/novo
/cases/[id]
/articles            → lista (com filtro categoria, busca)
/articles/novo
/articles/[id]       → editor TipTap
/glossario           → tabela + edição inline
/setores             → lista (6 fixos, edit-only)
/setores/[id]
/materiais           → grid + upload PDF
/materiais/[id]
/calculadora         → editor de multipliers/defaults/copy + preview da calculadora ao lado
/leads               → tabela com filtros + export CSV + drawer de detalhe
/analytics           → dashboards (gráficos com Recharts)
/conta               → mudar senha, ver email, logout
```

---

## 7. Fluxos principais

### 7.1 Visitante carrega uma página

```mermaid
flowchart LR
    A[Browser] -->|GET /| B[inova-institutional Next.js]
    B -->|fetch ISR| C[inova-api Fastify]
    C -->|prisma| D[(Postgres)]
    D --> C --> B
    B -->|HTML| A
    A -->|tracker.js| E[POST /track/pageview]
    E --> C --> D
```

### 7.2 Visitante usa a calculadora

```mermaid
flowchart TD
    A[/calculadora] -->|GET /public/calculator/config| API
    A --> B[Etapas 1-5 - estado localStorage]
    B -->|cada step| T[POST /track/event calc_step]
    B --> C[Etapa 6 - preview]
    C --> D[Etapa 7 - gate Nome+Tel+Email + consent LGPD]
    D -->|POST /leads| API
    API --> DB[(calculator_leads)]
    API --> R[Resend - email pro admin Fase 4 sem, Fase 6 com]
    API -->|200| E[Etapa 8 - resultado completo]
    E --> F[Admin vê em /leads]
```

### 7.3 Admin edita conteúdo

```mermaid
flowchart LR
    A[Admin no /conteudo/home] --> B[Form react-hook-form]
    B -->|submit| C[PUT /admin/settings/hero]
    C -->|JWT ok + zod ok| D[(UPDATE SiteSetting)]
    D --> E[Próximo fetch ISR no site puxa novo conteúdo]
    E --> F[Visitante vê mudança em até 60s]
```

### 7.4 Admin sobe PDF

```mermaid
flowchart LR
    A[Admin /materiais] --> B[Drag-drop PDF]
    B -->|POST /admin/uploads/pdf multipart| C[API valida tipo+tamanho]
    C -->|driver storage| D[Disco local em dev / R2 em prod]
    D -->|URL| C
    C -->|URL retornada| A
    A -->|POST /admin/materials| API
    API --> DB[(materials)]
```

### 7.5 Visitante clica em CTA rastreado

```mermaid
flowchart LR
    A[Botão data-track-id='hero-cta-primary'] -->|click| B[tracker.ts]
    B -->|POST /track/event| C[API]
    C --> D[(track_events)]
    E[Admin /analytics] -->|GET /admin/analytics/events| C
```

---

## 8. Plano de implementação por fases

### Fase 0 — Setup local (sem nada a decidir agora) — **1 sessão**

**Entregáveis:**
- Criar pasta `inova-api/` com Fastify + Prisma + TypeScript
- Criar pasta `inova-admin/` com Next.js + shadcn/ui base
- Docker Compose com Postgres + Adminer (UI web simples pra ver o DB sem instalar nada)
- `.env.example` em cada projeto
- `README.md` em cada projeto com comandos pra rodar
- Backup do conteúdo atual: `inova-institutional/src/content/_backup/` (cópia commitada) + manter os arquivos originais até a Fase 5

**Critério de pronto:** você roda `docker compose up` na API, `pnpm dev` no admin, e abre `localhost:3001` (admin) e `localhost:3333` (API health check) sem erro.

---

### Fase 1 — Schema completo + Auth + Seed com dados atuais — **1 sessão**

**Entregáveis:**
- `schema.prisma` com **todas** as tabelas da Seção 5
- Migration inicial aplicada
- `prisma/seed.ts` que:
  - Importa todos os cases, articles, glossary, sectors atuais de `inova-institutional/src/content/`
  - Popula `SiteSetting` (hero, footer, authority, etc.) lendo dos componentes atuais
  - Popula `CalculatorConfig` com `SETOR_MULTIPLIERS`, `SETOR_DEFAULTS`, `CONTAMINATION_MULTIPLIERS` atuais
  - Popula `PageMetadata` com title/description atuais
  - Cria um `AdminUser` inicial (email/senha que você me passar)
- Endpoint `POST /auth/login` + `GET /admin/me` funcionando
- Tela `/login` no admin funcional
- Layout do admin com sidebar + topbar + logout
- Dashboard inicial com placeholder

**Critério de pronto:** você loga em `localhost:3001`, vê seu nome no topo, navega pela sidebar, e abre o Prisma Studio (`pnpm prisma studio`) pra ver **todos os dados atuais já lá**.

---

### Fase 2 — CMS das coleções (cases, articles, glossario, setores) — **2 sessões**

**Entregáveis:**
- CRUD completo de cases, articles, glossário, sectors no admin
- Editor TipTap nos artigos (h2, h3, parágrafos, listas, quote, callout, table — mapeando estruturas atuais)
- Upload de imagem inline no editor + nos campos hero
- Filtros e busca espelhando os do site público
- Reordenação por drag-drop
- Toggle publicar/despublicar
- Endpoints `GET /public/*` consumindo do DB
- **Site público começa a ler da API** (cases, articles, glossário, sectors)
- Imports de `src/content/*` deletados do site

**Critério de pronto:** você cria/edita um case e um artigo pelo admin, vê no site público após reload. Os 16 artigos atuais e todos os cases continuam funcionando idênticos.

---

### Fase 3 — CMS das seções fixas + SEO + páginas legais — **1 sessão**

**Entregáveis:**
- Editor de cada seção da home (Hero, Authority, Results, Projects, CTA, Testimonials, Partners) com preview ao lado
- Editor do Footer
- Editor da tabela `PageMetadata`
- Editor das páginas legais
- Componentes do site passam a ler `SiteSetting` via API
- Upload de imagens funcionando (driver local em dev)
- `app/sitemap.ts` e `app/robots.ts` no site
- `app/not-found.tsx` no site
- OG images de fallback

**Critério de pronto:** você muda o título do Hero pelo admin, salva, faz refresh do site, vê a mudança. SEO de cada página editável.

---

### Fase 4 — Seção Materiais + Calculadora (gate + multipliers editáveis + leads) — **1-2 sessões**

**Entregáveis:**
- Tabela `Material` populada (provavelmente vazia — você sobe PDFs depois)
- Tela `/materiais` no site (lista + download)
- Admin: CRUD de materiais com upload de PDF (max 10MB, validação de tipo)
- Refatoração do gate: **Nome + Telefone + Email obrigatórios + Empresa opcional + checkbox LGPD obrigatório**
- `POST /leads` com validação Zod + insert
- Calculadora puxa `CalculatorConfig` da API via ISR
- Admin: editor de multipliers/defaults/copy com **preview ao vivo** (mostra cálculo de exemplo enquanto edita)
- Admin: `/leads` com tabela, filtros (status, data, setor), busca, drawer com detalhe completo (inputs+outputs do cálculo)
- Botão "marcar status" (novo/contatado/qualificado/descartado) + campo notas
- Export CSV
- (Sem envio de email ainda — Fase 6)

**Critério de pronto:** você usa a calculadora como visitante anônimo, completa o gate, vê o resultado. Abre o admin, vê o lead novo com tudo (incluindo cálculos e UTMs). Marca como "contatado". Exporta CSV.

---

### Fase 5 — Analytics próprio + dashboards — **1-2 sessões**

**Entregáveis:**
- `tracker.ts` injetado no site (respeitando consentimento LGPD)
- `data-track-id` em todos os elementos rastreáveis (CTAs da home, downloads, social, links externos, etapas da calculadora)
- Endpoints `/track/pageview` e `/track/event` populando o DB
- Cookie de sessão (`session_id`, expira em 30min sem atividade)
- Geo via headers do Vercel (`x-vercel-ip-country`, `x-vercel-ip-city`)
- Dashboards no admin (Recharts):
  - **Overview**: visitas/dia (line chart), visitantes únicos, top 5 páginas, conversão calculadora
  - **Páginas**: tabela com path, views, unique sessions, avg time
  - **Eventos**: tabela com event_name, element_id, count, gráfico por dia
  - **Funil calculadora**: abriu → step 2 → step 3 → ... → completou → virou lead (números absolutos + %)
  - **Origens**: top referrers + top UTMs
  - Filtro de período (hoje, 7d, 30d, 90d, custom)
- Backup do `src/content/` confirmado, deletar agora

**Critério de pronto:** após 24h de tráfego real, você abre `/analytics` e vê números reais com filtros funcionando.

---

### Fase 6 — Polimento + LGPD + deploy + email — **1-2 sessões**

**Entregáveis:**
- Cookie banner LGPD funcional (aceita / só essenciais / personalizar)
- `consent_log` registrando
- Tracker respeita consentimento (nada dispara sem opt-in)
- IP hash com salt
- Otimização de imagens pesadas (next/image + variantes)
- Setup de Resend (você cria conta + me dá API key)
- Email pro admin quando chega lead novo
- Reset de senha por email
- Deploy:
  - API + Postgres → Railway (free trial $5)
  - Storage → Cloudflare R2 (10GB free)
  - Admin + site → Vercel (free)
  - DNS apontando seu domínio
- Variáveis de ambiente prod configuradas

**Critério de pronto:** seu domínio aponta pro site em produção, admin acessível em `admin.seudominio.com`, leads chegam por email, tudo no ar.

---

### Fase 7 (futuro, opcional, sem urgência)

- i18n EN ligado (quando você quiser preencher os campos EN)
- Webhooks para CRM
- Notificação WhatsApp
- Versionamento de conteúdo (histórico de edições)
- Multi-admin com papéis
- Testes automatizados
- Sentry / observabilidade

---

## 9. LGPD — o mínimo legal

1. **Cookie banner** no primeiro acesso: aceitar / só essenciais / personalizar
2. **Tracker só dispara após consentimento** (analítico opt-in)
3. **IP nunca armazenado cru** — só hash SHA-256 com salt
4. **Gate da calculadora** com checkbox obrigatório "Concordo com a Política de Privacidade"
5. **Política de Privacidade** editável com email de contato para solicitação de exclusão
6. **Exclusão de dados** — quando alguém pedir, deletar manualmente do admin (botão "deletar lead" no `/leads`)
7. **Servidor em região segura** — Railway tem datacenters nos EUA com cláusulas adequadas. Se quiser SP estritamente, depois migramos pra outro provedor.

---

## 10. Glossário para iniciante

| Termo | O que é, em uma frase |
|---|---|
| **Backend / API** | Servidor que recebe pedidos por URL e responde com dados (JSON). É o "cérebro" que vive entre o site e o banco. |
| **Fastify** | Framework Node.js pra criar APIs HTTP rápidas. Versão moderna do Express. |
| **Prisma** | "Tradutor" entre seu TypeScript e o Postgres. Você escreve `prisma.case.findMany()` em vez de SQL. |
| **Prisma Studio** | Interface web que abre com `pnpm prisma studio` e mostra todas as tabelas do banco em formato planilha — você edita dados clicando. |
| **Postgres** | Banco de dados relacional, o mais usado do mundo. Guarda os dados em tabelas. |
| **Docker / Docker Compose** | Forma de rodar serviços (banco, API) em "containers" isolados no seu Mac. Com `docker compose up`, sobe tudo. |
| **Migration** | Arquivo SQL versionado que descreve uma mudança no schema (criar tabela, adicionar coluna). Garante que dev e prod fiquem iguais. |
| **Seed** | Script que popula o banco com dados iniciais. No nosso caso, importa o que tem em `src/content/`. |
| **JWT** | Crachá digital que o admin recebe ao logar. Vai em cada requisição seguinte pra provar quem ele é. |
| **Bcrypt** | Algoritmo que transforma senha em hash irreversível. O banco só guarda o hash, nunca a senha. |
| **Zod** | Lib que valida dados em runtime e gera tipos TypeScript automaticamente. Diz "esse formulário precisa ter email válido". |
| **Cookie HTTP-only** | Cookie que só o servidor consegue ler/escrever. Mais seguro que localStorage pra guardar JWT. |
| **ISR (Incremental Static Regeneration)** | Truque do Next.js: gera HTML estático rápido, mas atualiza em background quando mudou. Tudo cacheado e fresco. |
| **shadcn/ui** | Coleção de componentes React (botão, tabela, modal, etc.) que você instala como código no seu projeto (não como pacote). Bonitos, acessíveis, customizáveis. |
| **TanStack Query** | Lib que cuida de chamadas ao backend no client: cache, refetch automático, estado de loading/erro. |
| **TipTap** | Editor de texto rico tipo Notion. Você digita e formata; ele salva como JSON. Renderiza HTML semântico no site. |
| **R2 / S3** | "Pastas na nuvem" pra arquivos (imagens, PDFs). R2 é da Cloudflare, S3 é da AWS — ambos compatíveis. |
| **Railway / Render / Fly** | Plataformas pra rodar API e banco na nuvem com 1 clique. Substituem servidor próprio. |
| **Resend** | Serviço pra enviar emails transacionais (boas-vindas, reset de senha, "novo lead"). |
| **UTM** | Parâmetros na URL (`?utm_source=instagram`) que dizem de onde a pessoa veio. |
| **Sessão (analytics)** | Conjunto de páginas que uma pessoa vê numa visita única. Definida por cookie de 30min. |
| **CDN** | Rede que entrega arquivos do servidor mais próximo do usuário. Vercel e Cloudflare R2 são CDN. |
| **CORS** | Configuração no backend dizendo "esse front pode me chamar". Sem isso, o site não consegue conversar com a API. |
| **Middleware** | Código que roda antes de cada rota. Usamos pra proteger rotas do admin: "se não tem JWT válido, redireciona pro login". |

---

## 11. O que NÃO está nesta fase

- Versionamento de conteúdo (histórico de edições)
- Rascunho/publicação com workflow de aprovação
- Multi-tenant
- Multi-admin com papéis diferentes
- A/B testing
- Editor de tema (cores/fontes ficam em `tailwind.config.ts`)
- Sentry / logs avançados
- Testes automatizados (vamos validar manualmente; adicionamos depois se necessário)
- i18n EN ativo (estrutura pronta, ativação na Fase 7 quando você quiser)

---

## 12. Decisões que ficam pra depois (e qual será o default enquanto isso)

| Decisão | Default agora | Quando decidir |
|---|---|---|
| Email de envio (Resend "from") | sem email; leads ficam no DB | Fase 6 |
| Email do admin que recebe notificação | nenhum | Fase 6 |
| Domínio apontado | `localhost` | Fase 6 |
| Provedor de deploy da API | local + Docker | Fase 6 (recomendo Railway) |
| GitHub repo | rodando local sem repo | Quando você quiser organizar |
| Tradução EN | estrutura pronta, campos vazios | Fase 7 (preencher quando quiser) |
| Multi-admin | só você | Fase 7+ |

---

## 13. Único bloqueador pra começar a Fase 1

Pra eu rodar o seed (Fase 1), preciso só de **uma coisa de você**:

> **Email + senha que você quer usar pra logar no admin local.**
> Pode ser temporário (`joao@inova.local` + `inova123`); a gente troca depois pelo email real quando tiver Resend configurado.

Tudo o mais eu decido por você seguindo este plano. Quando você me passar essa credencial, eu começo a Fase 0 (criar `inova-api/` e `inova-admin/`) e a Fase 1 (schema + auth + seed com seu conteúdo atual já dentro do admin) em sequência.
