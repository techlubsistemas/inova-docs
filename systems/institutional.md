# inova-institutional

Site institucional (landing page + blog técnico) da TechLub.

**Repo:** [github.com/techlubsistemas/inova-institutional](https://github.com/techlubsistemas/inova-institutional)

## Stack

- **Framework:** Astro
- **Conteúdo:** CMS interno via API (`inova-api/src/modules/cms-*`)
- **Estilo:** Tailwind CSS

## Estrutura do conteúdo

| Seção | Origem |
|---|---|
| Páginas estáticas (Home, Serviços, Sobre) | Astro components |
| Blog (artigos técnicos) | CMS via `/cms-articles` |
| Casos de sucesso | CMS via `/cms-cases` |
| Glossário técnico | CMS via `/cms-glossary` |
| Setores atendidos | CMS via `/cms-sectors` |
| Formulário de contato (leads) | POST `/cms-leads-public` |
| Tracking de eventos | POST `/cms-tracking` |
| Configurações de site (SEO, redes sociais) | CMS via `/cms-settings` |

## SEO

Plano detalhado de SEO em [decisions/006-seo-plan.md](../decisions/006-seo-plan.md)
(movido do `SEO-PLAN.md` original).

## Fluxo de lead

```
Visitante preenche formulário
  → POST /cms-leads-public (público, sem auth)
    → Lead persistido em DB com tracking_id (UTM, source)
      → Editor de marketing vê em inova-admin
```

## Endpoints CMS consumidos

| Endpoint | Acesso |
|---|---|
| `GET /cms-public/articles` | Público (lista de artigos publicados) |
| `GET /cms-public/cases` | Público |
| `GET /cms-public/glossary` | Público |
| `GET /cms-public/sectors` | Público |
| `POST /cms-leads-public` | Público (captura de lead) |
| `POST /cms-tracking` | Público (UTM, pageview) |

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-institutional
cd inova-institutional
npm install
# Configure NEXT_PUBLIC_API_URL (ou variável Astro equivalente)
npm run dev
```

## Estado da documentação

A documentação dos módulos CMS no backend (`cms-articles`, `cms-cases`, etc.)
está concentrada aqui em vez de em `systems/api.md` porque é específica ao
fluxo do site institucional.

Documentação histórica preservada:
- [archive/qa-relatorio-2026-05-15.md](../archive/qa-relatorio-2026-05-15.md) — QA snapshot
- [archive/plano-backend-cms.md](../archive/plano-backend-cms.md) — plano de implementação do backend CMS
