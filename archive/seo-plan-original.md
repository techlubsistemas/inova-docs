# Plano de SEO — Inova Lubrificantes

Documento de referência para o time de marketing/conteúdo da Inova. Define estratégia de SEO técnico, de conteúdo e operacional para que o site se torne autoridade indexável no nicho de engenharia de lubrificação industrial no Brasil.

**Última atualização:** 2026-05-15
**Stack:** Next.js 15 (App Router) · Hospedagem Vercel · Conteúdo via TypeScript data files

---

## 1. Posicionamento estratégico

### 1.1 Quem é o público-alvo de busca

O Inova compete por atenção de **3 personas-chave** com intenções de busca distintas:

| Persona | Estágio de funil | Tipo de busca | Exemplo de query |
|---------|-----------------|---------------|------------------|
| Engenheiro de manutenção | Topo (pesquisa técnica) | Informacional | "como interpretar ISO 4406" |
| Gerente de manutenção | Meio (validação) | Comparativa | "manutenção preditiva ROI" |
| Diretor industrial | Fundo (decisão) | Solucionista | "consultoria engenharia de lubrificação São Paulo" |

**Implicação:** o conteúdo precisa cobrir os 3 estágios. Tentar otimizar só para a busca de fundo ("quero contratar") perde 95% do tráfego de qualidade.

### 1.2 Diferencial competitivo no SEO

A lacuna explorável no nicho brasileiro de engenharia de lubrificação é:
- Sites de fabricantes (SKF, Klüber, Mobil) tratam SEO como secundário
- Sites de consultorias industriais brasileiras têm conteúdo institucional fraco
- Praticamente ninguém escreve conteúdo técnico em português aprofundado

**Posicionamento:** virar a referência indexável em português para engenharia de lubrificação industrial. Volume de tráfego potencial: 50K-150K visitas/mês orgânicas em 24-36 meses se executado bem.

---

## 2. SEO Técnico — Checklist contínuo

### 2.1 Core Web Vitals (já implementado parcialmente)

| Métrica | Meta | Status atual |
|---------|------|--------------|
| LCP (Largest Contentful Paint) | < 2.5s | ✓ Imagens otimizadas via next/image |
| INP (Interaction to Next Paint) | < 200ms | ✓ Bundle JS pequeno (100kb shared) |
| CLS (Cumulative Layout Shift) | < 0.1 | ✓ Aspectos definidos em todas as imagens |

**Próximas ações:**
- [ ] Monitorar no Vercel Analytics + Search Console
- [ ] Implementar `next/font` com `display: swap` (já feito)
- [ ] Avaliar Edge Caching da Vercel para todas as páginas estáticas
- [ ] Adicionar `loading="lazy"` em imagens abaixo da dobra

### 2.2 Sitemap dinâmico

**Status:** ❌ Não implementado.

Criar `src/app/sitemap.ts`:

```typescript
import { MetadataRoute } from 'next';
import { articles } from '@/content/articles';
import { cases } from '@/content/cases';
import { termos } from '@/content/glossario';
import { setores } from '@/content/setores';

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl = 'https://inova.com.br';
  // mapear todas as rotas...
}
```

Deve incluir: páginas institucionais, cases, blog, glossário, setores, calculadora.

### 2.3 robots.txt

**Status:** ❌ Não implementado.

Criar `src/app/robots.ts` permitindo crawl de tudo, exceto:
- /api/ (quando existir)
- /admin/ (quando existir)
- Páginas de preview

### 2.4 Schema.org JSON-LD (parcialmente implementado)

| Tipo | Onde aplicar | Status |
|------|--------------|--------|
| Organization | Layout root | ❌ Adicionar |
| LocalBusiness | Footer ou /contato | ❌ Adicionar |
| Article | /blog/[slug] | ✓ Implementado |
| CaseStudy | /cases/[slug] | ⚠️ Usando Article — migrar para CaseStudy |
| DefinedTerm | /glossario/[slug] | ✓ Implementado |
| Service | Páginas de solução | ❌ Criar |
| FAQPage | Onde houver FAQ | ❌ Adicionar |
| BreadcrumbList | Todas as páginas internas | ❌ Adicionar |

**Prioridade alta:** Organization + LocalBusiness no layout (aparece em 100% das páginas).

### 2.5 Open Graph e Twitter Cards

**Status:** ⚠️ Parcial.

Para cada página dinâmica, garantir geração de imagens OG via `app/[...]/opengraph-image.tsx`. Pode usar `@vercel/og` para gerar dinamicamente com título e identidade visual.

### 2.6 Internacionalização e geolocalização

- [ ] Atributo `lang="pt-BR"` no `<html>` ✓ (já implementado)
- [ ] Schema LocalBusiness com endereço, cidade e CEP
- [ ] Cadastro no Google Business Profile (vital para "consultoria lubrificação + cidade")
- [ ] Citações em diretórios industriais brasileiros (ABRAMAN, ABENDI, etc.)

### 2.7 Performance e infraestrutura

- [ ] Vercel Edge Network ativo (default na Vercel)
- [ ] Compressão Brotli ativada (default)
- [ ] HTTP/2 + HTTPS (default)
- [ ] Headers de segurança (CSP, HSTS, X-Frame-Options)
- [ ] Monitoramento de uptime (UptimeRobot ou Better Uptime)

---

## 3. Estratégia de palavras-chave

### 3.1 Modelo de cluster temático (Pillar + Cluster)

Em vez de competir por keywords isoladas, organizar conteúdo em **clusters temáticos** com uma página-pilar e múltiplos artigos-suporte interligados.

**5 clusters propostos:**

#### Cluster 1 — Análise de óleo industrial
- **Pillar:** página `/solucoes/analise-de-condicao` (criar)
- **Artigos cluster:** ISO 4406 explicada · Como interpretar ferrografia · RPVOT · Karl Fischer · MPC varnish

#### Cluster 2 — Manutenção preditiva industrial
- **Pillar:** página `/solucoes/inov-ia` (criar)
- **Artigos cluster:** ROI manutenção preditiva · Roadmap 18 meses · OEE · 7 KPIs · Indústria 4.0

#### Cluster 3 — Programa de lubrificação
- **Pillar:** página `/solucoes/diagnostico-programa` (criar)
- **Artigos cluster:** Auditoria · Consumo 30% maior · Padronização SKUs · POPs · Treinamento MLT

#### Cluster 4 — Estratégia industrial e custos
- **Pillar:** página `/recursos/business-case` (criar)
- **Artigos cluster:** Custo real de parada · TCO ativos · Make vs Buy · Seguros · NR-13

#### Cluster 5 — Indústrias específicas
- **Pillar:** `/industrias` ✓
- **Artigos cluster:** páginas por setor + cases reais por setor (já implementado parcialmente)

### 3.2 Palavras-chave prioritárias (Brasil/PT)

**Tier 1 — Alta intenção, médio volume (1.000-5.000 buscas/mês):**

| Keyword | Volume estimado | Dificuldade | Status |
|---------|----------------|-------------|--------|
| análise de óleo industrial | 2.400/mês | Média | A criar página dedicada |
| manutenção preditiva | 8.100/mês | Alta | Cluster 2 |
| ISO 4406 | 1.300/mês | Baixa | ✓ Artigo publicado |
| ferrografia | 720/mês | Baixa | ✓ Artigo publicado |
| ROI manutenção industrial | 590/mês | Média | ✓ Artigo publicado |

**Tier 2 — Cauda longa (50-500 buscas/mês):**

| Keyword | Volume estimado | Status |
|---------|----------------|--------|
| viscosidade ISO VG vs ASTM | 320/mês | ✓ Artigo publicado |
| custo hora parada industrial | 260/mês | ✓ Artigo publicado |
| MLT certificação Brasil | 110/mês | A criar |
| NR-13 lubrificantes | 90/mês | ✓ Artigo publicado |
| TCO equipamentos rotativos | 70/mês | ✓ Artigo publicado |

**Tier 3 — Solucionista (baixo volume, alta conversão):**

| Keyword | Volume estimado | Status |
|---------|----------------|--------|
| consultoria engenharia de lubrificação | 70/mês | Criar landing |
| empresa análise de óleo industrial SP | 50/mês | Criar landing |
| auditoria de lubrificação industrial | 40/mês | ✓ Artigo publicado |

### 3.3 Como pesquisar novas keywords

Ferramentas recomendadas (em ordem de custo-benefício):
1. **Google Search Console** (gratuito) — queries que já trazem cliques
2. **Google Trends** (gratuito) — tendência temporal
3. **AnswerThePublic** (gratuito limitado) — perguntas que pessoas fazem
4. **Ubersuggest** (R$ 120/mês) — volumes e dificuldade
5. **Ahrefs / SEMrush** (USD 99-199/mês) — pesquisa profunda, análise de concorrente

---

## 4. Estratégia de conteúdo

### 4.1 Frequência e cadência editorial

**Recomendação mínima viável:**
- 1 artigo novo/semana — sustenta crescimento orgânico
- 4 artigos/mês = 48 artigos/ano
- Em 18 meses: ~70 artigos publicados → autoridade temática consolidada

**Calendário sugerido por trimestre:**

| Semana | Tipo de conteúdo | Cluster prioritário |
|--------|-----------------|---------------------|
| 1 | Artigo técnico aprofundado (10-12 min) | Rotaciona entre 1-5 |
| 2 | Artigo executivo (7-9 min) | Cluster 4 (decisão) |
| 3 | Caso/estudo aplicado | Cluster 5 (setor) |
| 4 | Conteúdo de cauda longa (6-8 min) | Cluster atual em construção |

### 4.2 Estrutura de artigo SEO-otimizado

Toda nova publicação deve seguir esta estrutura (já implementada no `ArticleRenderer`):

1. **H1 com keyword principal** — Único na página
2. **Excerpt/lead com keyword + contexto** — 150-200 caracteres
3. **TOC navegável** (sticky em desktop) — melhora dwell time
4. **3-7 H2** com keywords secundárias
5. **H3 para subtópicos dentro de H2**
6. **Mínimo 1.500 palavras** para tópicos técnicos
7. **Mínimo 2 elementos visuais diferentes** (callout, tabela, lista, citação)
8. **CTA contextual no final** ligado à oferta principal
9. **3 artigos relacionados** ao final
10. **Schema.org Article** com autor, data, organização

### 4.3 Princípios editoriais (não-negociáveis)

- **Especificidade > generalidade.** "73% de aumento de desempenho" > "muita economia"
- **Números reais > marketing.** Se citar valor, fundamentar
- **Linguagem de campo > academismo.** Como engenheiro de manutenção fala, não como tese
- **Conteúdo > densidade visual.** Texto é o ativo SEO; design é embalagem
- **Honestidade técnica > posicionamento competitivo.** Reconhecer limitações constrói credibilidade

### 4.4 Atualização de conteúdo existente

Google premia conteúdo atualizado. Toda peça publicada deve ter revisão a cada 12 meses:
- Verificar precisão de números e referências normativas
- Adicionar novos cases/dados
- Atualizar campo `publicadoEm` no frontmatter
- Adicionar bloco "Atualizado em [data]" no início

---

## 5. Linkagem interna

### 5.1 Princípios

A linkagem interna é o multiplicador de SEO mais subestimado. Regras:

- **Toda página deve ter 3-8 links internos contextuais** para conteúdo relacionado
- **Anchor text descritivo** (não usar "clique aqui")
- **Linkar termos do glossário no corpo dos artigos** — quando "ISO 4406" aparece em um artigo, deve linkar para `/glossario/iso-4406`
- **Cases linkam para artigos relacionados** e vice-versa
- **Setores linkam para cases do setor** ✓ (já implementado)

### 5.2 Estrutura recomendada de internal linking

```
PILLAR (página de solução)
  ↓ ↑
ARTIGOS CLUSTER
  ↓ ↑
TERMOS DO GLOSSÁRIO
  ↓ ↑
CASES RELACIONADOS
```

Cada artigo deve ter links saindo para:
1. Página-pilar do cluster (1-2 links)
2. Termos do glossário citados (3-6 links)
3. Outros artigos do mesmo cluster (2-3 links)
4. Calculadora (1 link de CTA contextual)
5. 1 case real quando aplicável

### 5.3 Para implementar nos próximos artigos

Adicionar suporte a links inline no `ArticleRenderer`:

```typescript
{ kind: "p", text: "...", links?: { from: string; to: string }[] }
```

Ou alternativamente, fazer com markdown inline parseado pelo renderer.

---

## 6. Aquisição de backlinks

Backlinks são o segundo fator de ranking mais importante (depois de relevância semântica do conteúdo). No nicho industrial brasileiro:

### 6.1 Fontes de backlinks de alta autoridade

1. **Associações técnicas:**
   - ABRAMAN (Associação Brasileira de Manutenção)
   - ABENDI (Associação Brasileira de Ensaios Não Destrutivos)
   - SBEng (Sociedade Brasileira de Engenheiros)

2. **Mídia técnica especializada:**
   - Revista Manutenção (manutenção.net)
   - Revista Industrial
   - Portal Manutenção Industrial

3. **Universidades e centros de pesquisa:**
   - Citações em trabalhos acadêmicos (TCC, mestrados)
   - Parcerias com IPT, Senai

4. **Fornecedores e parceiros técnicos:**
   - Co-publicação com fabricantes de óleo
   - Cases publicados em sites de laboratórios

### 6.2 Estratégias de aquisição

- **Guest posting técnico** em portais industriais (1-2/mês)
- **Pesquisas próprias publicadas** (relatório anual de "Estado da Lubrificação Industrial no Brasil")
- **Webinars e eventos técnicos** com gravação publicada
- **Tools e calculadoras** linkáveis (a calculadora atual é um asset linkável)
- **Comentários técnicos qualificados** em fóruns como Reddit r/Manufacturing, LinkedIn

### 6.3 Métricas de monitoramento

Acompanhar mensalmente (via Ahrefs, SEMrush ou Google Search Console):
- DA (Domain Authority): meta 30+ em 12 meses, 40+ em 24 meses
- Total de domínios referindo: meta 50+ em 12 meses
- Backlinks de domínios .edu, .gov ou de associações

---

## 7. Schema.org — Implementações prioritárias

### 7.1 Organization (no layout root)

```typescript
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Inova Engenharia de Lubrificação",
  "url": "https://inova.com.br",
  "logo": "https://inova.com.br/logoIcon.png",
  "description": "Consultoria especializada em engenharia de lubrificação industrial e plataforma de IA preditiva.",
  "sameAs": [
    "https://www.linkedin.com/company/inova-engenharia",
    "https://www.youtube.com/@inova"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+55-XX-XXXX-XXXX",
    "contactType": "sales",
    "areaServed": "BR",
    "availableLanguage": "Portuguese"
  }
}
```

### 7.2 Service (para cada solução)

```typescript
{
  "@context": "https://schema.org",
  "@type": "Service",
  "serviceType": "Análise de condição de lubrificantes industriais",
  "provider": { "@type": "Organization", "name": "Inova" },
  "areaServed": "BR",
  "hasOfferCatalog": { ... }
}
```

### 7.3 FAQPage

Adicionar nas páginas de setor (já existe estrutura `faqs` no schema).

---

## 8. Mensuração e dashboards

### 8.1 Ferramentas obrigatórias

| Ferramenta | Custo | O que mede |
|------------|-------|------------|
| Google Search Console | Gratuito | Queries reais, impressões, CTR, problemas técnicos |
| Google Analytics 4 | Gratuito | Sessões, eventos, conversões |
| Vercel Analytics | Incluso | Core Web Vitals em produção |
| Microsoft Clarity | Gratuito | Heatmaps, gravação de sessão |

### 8.2 Ferramentas opcionais (alta utilidade)

| Ferramenta | Custo | Quando justifica |
|------------|-------|------------------|
| Ahrefs | USD 99-199/mês | A partir de 50 artigos publicados |
| SEMrush | USD 119-449/mês | Alternativa ao Ahrefs |
| HubSpot CMS Hub | USD 25-1.200/mês | Quando integrar com CRM completo |

### 8.3 KPIs do programa de SEO

**Mês 1-3 (fundação):**
- Páginas indexadas: 100% das publicadas
- Erros de cobertura: 0 críticos
- Core Web Vitals: 75% "Good"

**Mês 4-12 (crescimento):**
- Tráfego orgânico mensal: 5K → 25K visitas/mês
- Queries únicas trazendo cliques: 50 → 400
- Conversões de busca orgânica (calculadora + contato): 30/mês

**Mês 13-24 (autoridade):**
- Tráfego orgânico mensal: 50K → 100K visitas/mês
- DA: 30+
- Backlinks de qualidade: 50+ domínios
- Conversões orgânicas: 80-150/mês

---

## 9. Erros a evitar (lições aprendidas no nicho)

1. **Keyword stuffing.** Não repita keyword artificialmente. Google penaliza.
2. **Conteúdo gerado por IA sem revisão técnica.** Detectável e cada vez mais penalizado.
3. **Cópia de conteúdo de concorrente.** Plágio puro tem detecção automática.
4. **Backlinks comprados de baixa qualidade.** PBNs, links em rodapé de sites genéricos — penalizado.
5. **Otimização excessiva sem valor.** SEO sem boa UX não converte e perde no ranking de comportamento.
6. **Ignorar mobile.** 60-70% do tráfego industrial brasileiro chega de mobile (apesar do contexto B2B).
7. **Esquecer de monitorar canibalização.** Múltiplas páginas competindo pela mesma keyword se canibalizam.

---

## 10. Roadmap de implementação SEO — 90 dias

### Mês 1 — Fundação técnica
- [ ] Criar `sitemap.ts` dinâmico
- [ ] Criar `robots.ts`
- [ ] Adicionar Schema Organization no layout
- [ ] Configurar Google Search Console
- [ ] Configurar Google Analytics 4
- [ ] Validar Core Web Vitals em todas as páginas
- [ ] Submeter sitemap ao Google e Bing
- [ ] Cadastrar Google Business Profile

### Mês 2 — Conteúdo e linkagem
- [ ] Publicar 4 artigos novos (1/semana)
- [ ] Adicionar BreadcrumbList nas páginas internas
- [ ] Implementar links inline no ArticleRenderer
- [ ] Revisar todos os artigos existentes adicionando links internos
- [ ] Criar páginas-pilar dos 5 clusters

### Mês 3 — Aquisição e amplificação
- [ ] 2 guest posts em portais industriais
- [ ] 1 webinar técnico publicado
- [ ] Newsletter mensal lançada (HubSpot ou Substack)
- [ ] LinkedIn da Inova com 2 posts/semana de conteúdo do blog
- [ ] Primeira campanha Google Ads com keywords de fundo de funil (alta intenção)

---

## 11. Recursos e referências

### Documentação oficial
- [Google Search Central](https://developers.google.com/search)
- [Schema.org](https://schema.org/docs/full.html)
- [Next.js SEO docs](https://nextjs.org/learn/seo/introduction-to-seo)

### Conteúdo de referência no nicho
- Noria Corporation (https://www.noria.com)
- Machinery Lubrication magazine
- ICML Body of Knowledge

### Comunidades para construir autoridade
- Reddit r/Manufacturing
- LinkedIn groups: Reliability Engineering, Machinery Lubrication
- Fóruns ABRAMAN

---

**Maintainer:** time de marketing/conteúdo da Inova
**Revisão recomendada:** trimestral
