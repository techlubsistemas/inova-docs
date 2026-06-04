# Documentação do Ecossistema Inova

Documentação oficial e única fonte de verdade do sistema Inova. Todo o conteúdo
aqui é mantido em paralelo ao código e atualizado a cada release significativa.

## Para quem é cada parte

| Você é... | Comece por |
|---|---|
| **Cliente / usuário final** | [`guides/client/`](./guides/client/) — manuais de uso por aplicação |
| **Desenvolvedor novo no time** | [`guides/developer/onboarding.md`](./guides/developer/onboarding.md) |
| **DevOps / responsável por deploy** | [`guides/operations/`](./guides/operations/) |
| **Arquiteto avaliando o sistema** | [`overview/architecture.md`](./overview/architecture.md) |
| **Entender os módulos contratados** | [`overview/modulos-contratados.md`](./overview/modulos-contratados.md) |
| **Quer integrar via API** | [`api-reference/`](./api-reference/) |

## Estrutura

```
inova-docs/
├── overview/         Visão geral do ecossistema (sistemas, modelo de dados, personas)
├── systems/          Documentação técnica de cada sistema individualmente
├── guides/           Manuais por persona (cliente, dev, ops)
├── api-reference/    Referência da API REST (gerada do Swagger)
├── decisions/        ADRs — registros de decisões arquiteturais
└── archive/          Documentos históricos preservados (planos executados)
```

## Sistemas do ecossistema

| Sistema | Repo | O que faz | Doc |
|---|---|---|---|
| **API** | [inova-api](https://github.com/techlubsistemas/inova-api) | Backend NestJS — fonte de verdade dos dados | [systems/api.md](./systems/api.md) |
| **Admin Web** | [inova-adm](https://github.com/techlubsistemas/inova-adm) | Painel de cadastro, planejamento e relatórios | [systems/admin-web.md](./systems/admin-web.md) |
| **App Mobile** | [inova-app](https://github.com/techlubsistemas/inova-app) | Cadastro em campo (tablet) com offline-first | [systems/mobile-app.md](./systems/mobile-app.md) |
| **App do Worker** | [inova-worker-app](https://github.com/techlubsistemas/inova-worker-app) | Execução de ordens de serviço pelo colaborador | [systems/worker-app.md](./systems/worker-app.md) |
| **Portal** | [inova-portal](https://github.com/techlubsistemas/inova-portal) | Geração de relatórios PDF | [systems/portal.md](./systems/portal.md) |
| **Site Institucional** | [inova-institutional](https://github.com/techlubsistemas/inova-institutional) | Landing page + blog (Astro + CMS) | [systems/institutional.md](./systems/institutional.md) |
| **CMS da LP** | [inova-admin](https://github.com/techlubsistemas/inova-admin) | Admin do conteúdo institucional | [systems/admin-cms.md](./systems/admin-cms.md) |

## Política de manutenção

- **Atualização:** sempre via PR (preferencialmente no mesmo PR da feature que mudou o comportamento)
- **Revisão:** docs em `decisions/` são imutáveis após aprovadas; apenas `systems/` e `guides/` recebem atualizações regulares
- **Histórico:** decisões anteriores não são reescritas; ADRs novas substituem ADRs antigas com referência cruzada
- **API reference:** gerada automaticamente do Swagger do NestJS (não editar manualmente em `api-reference/`)

## Convenções

- **Idioma:** PT-BR
- **Datas:** ISO 8601 (YYYY-MM-DD)
- **Links internos:** relativos (`./overview/architecture.md`)
- **Diagramas:** Mermaid embutido em Markdown sempre que possível
