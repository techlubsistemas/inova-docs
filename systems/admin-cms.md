# inova-admin

Painel administrativo do CMS do site institucional. Separado do
`inova-adm` (que é operacional).

**Repo:** [github.com/techlubsistemas/inova-admin](https://github.com/techlubsistemas/inova-admin)

## Stack

- **Framework:** Next.js
- **API consumida:** módulos `cms-*` do inova-api

## Por que está separado do inova-adm

| Aspecto | inova-adm | inova-admin |
|---|---|---|
| Auditoria | Admin de manutenção industrial | Editor de marketing/conteúdo |
| Auth | `POST /admin/signin` | `POST /cms-auth/signin` |
| Tabelas | Equipment, Worker, OS, etc. | Articles, Cases, Leads, etc. |
| Tom da UI | Operacional, focado em produtividade | Editorial, focado em conteúdo |

São produtos diferentes que **acidentalmente compartilham nomes parecidos**.

## Áreas do CMS

| Área | O que faz |
|---|---|
| Articles | CRUD de artigos do blog |
| Cases | CRUD de casos de sucesso |
| Glossary | CRUD de termos técnicos |
| Sectors | CRUD de setores atendidos pela TechLub |
| Leads | Visualizar leads capturados pelo site |
| Tracking / Analytics | Estatísticas de pageview, conversão |
| Content | Conteúdo geral (CTAs, banners) |
| Settings | SEO, redes sociais, integrações |

## Credenciais

Por default no seed (`inova-api/prisma/seed.ts`):
- `cms@inova.com` / `inova123`

Mas em produção esses valores **devem** ser sobrescritos via env:
- `SEED_CMS_ADMIN_EMAIL`
- `SEED_CMS_ADMIN_PASSWORD`

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-admin
cd inova-admin
npm install
npm run dev
```

## Estado da documentação

⚠️ Esta página está em construção. Quando o desenvolvimento do CMS evoluir,
expandir com:

- Lista completa de páginas do admin
- Workflows editoriais (rascunho → revisão → publicação)
- Como personalizar templates dos artigos
- Integrações com analytics externos (se houver)
