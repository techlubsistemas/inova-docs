# inova-portal

Portal web para geração e visualização de relatórios PDF.

**Repo:** [github.com/techlubsistemas/inova-portal](https://github.com/techlubsistemas/inova-portal)

## Propósito

Disponibilizar para o **cliente final** (gestor industrial) relatórios em PDF
com informações consolidadas sobre o sistema de manutenção da sua empresa.

## Stack

- **Framework:** Next.js + React (versão a confirmar)
- **Geração de PDF:** TBD (provavelmente `@react-pdf/renderer`, `puppeteer` ou similar)

## Tipos de relatórios esperados

> Esta seção precisa ser validada com o estado atual do código. Para validação,
> ver os componentes em `inova-portal/src/`.

| Relatório | Descrição |
|---|---|
| Plano de Lubrificação | Por equipamento — periodicidade, materiais, procedimento |
| Histórico de Manutenções | Lista de OS executadas em período definido |
| Anomalias do Período | Solicitações de serviço com diagnóstico |
| Indicadores | MTBF, MTTR, disponibilidade (quando dados disponíveis) |

## Autenticação

> A confirmar: o portal usa o mesmo fluxo de admin (JWT via `/admin/signin`)
> ou tem fluxo próprio?

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-portal
cd inova-portal
npm install
# Configurar NEXT_PUBLIC_API_URL
npm run dev
```

## Estado da documentação

⚠️ **Esta página está mínima propositalmente** — o `inova-portal` foi marcado
no diagnóstico inicial como "sem itens significativos" pendentes. Quando o
desenvolvimento do portal evoluir, esta página deve ser expandida com:

- Lista completa de relatórios disponíveis
- Endpoints da API que ele consome
- Templates de PDF e como customizar
- Modelo de permissão (qual persona vê o quê)
