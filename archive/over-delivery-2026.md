# Plano de Over-Delivery — Ecossistema Inova

> Data: 2026-05-15
> Escopo: sugestões estratégicas de produto/UX que **não alteram** o escopo central aprovado, aproveitam estruturas existentes (`inova-api`, `inova-adm`, `inova-app`, `inova-worker-app`, `inova-portal`) e geram surpresa positiva num cliente com histórico de desgaste.
> Base: `RELATORIO-DIAGNOSTICO-INOVA.md` (11/05/2026).

---

## 1. Melhorias rápidas de alto impacto

### 1.1 Banner inteligente de "última sincronização" com diagnóstico
- **O que é:** o banner de dados antigos do inova-app (3 níveis) ganha um clique que abre um mini-modal: última pull, quantas mutações pendentes no outbox, qual foi a última empresa sincronizada, botão "Forçar sync agora".
- **Benefício:** sensação de **controle total** sobre o offline. Hoje o usuário não sabe *por que* o banner aparece.
- **Complexidade:** Baixa.
- **Aproveita:** `lib/sync/` (Fase 6 fechada), banner já existente, outbox SQLite.

### 1.2 "Reabrir onde parou" no inova-adm e no worker-app
- **O que é:** persistir em localStorage/SecureStore a última tela útil (planejamento na data X, OS aberta, filtros aplicados) e oferecer um toast "Continuar de onde parou?" no próximo login.
- **Benefício:** percepção de software que "lembra" do usuário.
- **Complexidade:** Baixa.
- **Aproveita:** SecureStore já em uso no worker-app, contexts já existentes (`PlanningCalendarContainer`, `WorkOrdersContext`).

### 1.3 Atalhos de teclado no inova-adm
- **O que é:** `G + P` ir para planejamento, `G + O` para ordens, `N` novo, `/` foca busca, `?` mostra a lista. Indicador visual ao pressionar.
- **Benefício:** sensação **premium**, parecido com Linear/Notion. Admins power-users adoram.
- **Complexidade:** Baixa (`react-hotkeys-hook`).
- **Aproveita:** sidebar e rotas já definidas.

### 1.4 Empty states com call-to-action contextual
- **O que é:** substituir "Nenhum registro" por ilustração leve + frase curta + botão direto ("Criar primeira rota", "Importar do Excel"). Em `category-dashboard.tsx` (que tem 4 abas vazias hoje), virar empty state intencional.
- **Benefício:** transforma tela quebrada em tela cuidada — resolve a percepção de "incompleto".
- **Complexidade:** Baixa.
- **Aproveita:** já existe import Excel pronto.

### 1.5 Toasts inteligentes pós-ação
- **O que é:** depois de criar uma OS, toast com link "Ver no calendário" / "Atribuir worker agora". Depois de cadastrar equipamento, "Criar modelo igual" / "Cadastrar similar".
- **Benefício:** sensação de fluxo guiado, não tela isolada.
- **Complexidade:** Baixa.
- **Aproveita:** toaster da stack atual + rotas existentes.

### 1.6 Indicador "ao vivo" no worker-app
- **O que é:** ícone discreto no header mostrando estado: 🟢 online / 🟡 offline com fila / 🔴 token expirando em <24h. Tap mostra detalhes.
- **Benefício:** confiança operacional em fábrica.
- **Complexidade:** Baixa.
- **Aproveita:** `AuthContext`, `WorkOrdersContext`.

### 1.7 Busca global (Cmd+K) no inova-adm
- **O que é:** modal de busca rápida atravessando equipamentos, OS, workers, rotas, anomalias.
- **Benefício:** **maior efeito wow por linha de código** em CRMs — todo mundo reconhece.
- **Complexidade:** Média (precisa endpoint `/search?q=`, ou consolidar client-side se volume permitir).
- **Aproveita:** controllers REST já cobrem tudo.

---

## 2. Módulos complementares estratégicos

### 2.1 Centro de Notificações in-app
- **Objetivo:** consolidar avisos: nova anomalia aberta, OS atrasada, worker sem atribuição, sync com falha persistente.
- **Como funciona:** um ícone de sino no header do inova-adm com badge. Backend já tem `ServiceRequest` (criado automaticamente em cancelamentos). Adicionar tabela `Notification` simples (userId, type, payload, readAt).
- **Valor percebido:** sistema "vivo".
- **Risco:** Baixo (isolado).
- **Impacto comercial:** torna o adm um hub operacional, não apenas planilha visual.

### 2.2 Exportação para Excel/PDF em qualquer listagem
- **Objetivo:** todo grid (equipamentos, OS, anomalias, workers) ganha botão "Exportar".
- **Como funciona:** lib client-side (`xlsx`, `jspdf`) consumindo a query já carregada — sem backend novo.
- **Valor percebido:** **enorme** para usuários que vivem de relatório no Excel. Cliente industrial **ama** isso.
- **Risco:** Baixíssimo.
- **Impacto comercial:** sensação de "produto maduro pronto para auditoria".

### 2.3 Linha do tempo do equipamento
- **Objetivo:** na aba História do equipamento, somar OS, anomalias, trocas de peça, fotos de execução (quando 4.3 entrar) num único feed cronológico.
- **Como funciona:** agregar endpoints existentes (`/work-order/equipment/:id`, `/service-request?equipmentId=`).
- **Valor percebido:** "prontuário" do ativo. Diferencial forte na venda.
- **Risco:** Baixo (read-only).
- **Impacto comercial:** justifica preço premium.

### 2.4 Modo "Apresentação" no calendário
- **Objetivo:** botão fullscreen que oculta chrome e roda o calendário em loop — para TV de chão de fábrica.
- **Como funciona:** rota `/planejamento?presentation=1` com auto-refresh a cada 5min.
- **Valor percebido:** transforma o sistema em **artefato físico visível** no galpão.
- **Risco:** Baixíssimo.
- **Impacto comercial:** Gilson pode mostrar isso em qualquer reunião com diretor industrial.

### 2.5 Reaproveitar QuizSubmission dormente como "Pesquisa de satisfação interna"
- **Objetivo:** já que a infra existe no backend, oferecer ao admin enviar mini-pesquisas para workers (1 a 3 perguntas) ao concluir OS.
- **Como funciona:** reusa `QuizSubmission` + `quiz` controller. UI simples no worker-app pós-conclusão.
- **Valor percebido:** **alto** — vira métrica de gestão.
- **Risco:** Médio (revisar se há dados de produção antes).
- **Impacto comercial:** transforma código "dormente" em feature paga.

---

## 3. Ideias de efeito "wow"

- **Auto-save com indicador "Salvo às 14:32"** em formulários longos (cadastro de equipamento, modelo) — usando o outbox que já existe.
- **Geração automática de nome** quando o usuário pula o campo (ex: "Bomba Centrífuga #047" baseado em modelo + contagem). Reduz fricção brutal.
- **Drag-and-drop de foto** direto no card do equipamento (sem entrar na edição).
- **Mini-resumo automático no topo do `/planejamento`:** "Esta semana: 47 OS, 12 atrasadas, 3 workers sem atribuição". Tudo derivado dos endpoints já existentes.
- **Highlight do worker que está com OS aberta no momento** no `/usuarios` — ponto verde "executando agora".
- **Confetes na conclusão da 100ª OS de um worker** (ou marco arbitrário). Custa 20 linhas e é folclore positivo.
- **Detecção de "OS ociosa"**: se uma OS está "Em Andamento" há mais que 2× a duração estimada, ela ganha um chip "⏰ acima do esperado" e dispara alerta. Reusa `time-entries` já existentes.
- **Sugestão de modelo similar** ao cadastrar equipamento: "Você quis dizer este modelo já existente?" — comparação por nome/marca via Levenshtein.
- **Skeleton screens** em vez de spinners — sensação imediata de performance.
- **Modo escuro no inova-adm** (Tailwind já permite — provavelmente 1 dia de trabalho).
- **Avatar gerado automaticamente** para workers sem foto (iniciais coloridas determinísticas).
- **Indicador de "novo desde sua última visita"** com pulse discreto em listagens (anomalias, OS).

---

## 4. Oportunidades escondidas

### 4.1 Aproveitar o módulo de **WorkInstruction** como diferencial real
A infraestrutura de vídeo/PDF no Cloudflare R2 está pronta mas é subutilizada. **Sugestão:** transformar em "Biblioteca de Procedimentos" navegável no inova-adm com tags, busca e versionamento. Custo baixo, percepção altíssima.

### 4.2 "Universidade TechLub" mencionada no portal mas inexistente
O cliente vai notar isso. Sugiro **não construir** uma universidade — mas criar um **mini-feed de dicas no worker-app** ("Sabia que pode pausar uma OS?") que ocupa o lugar do placeholder `aiBanner` e cumpre a promessa do PDF. 1 tabela, 5 cards.

### 4.3 Endpoint de **foto de execução** (item 19 do diagnóstico) virou over-delivery se feito antes de pedirem
O cliente provavelmente vai pedir isso. Entregar **antes** transforma pendência em surpresa. Já que o PhotoAttach cobre 6 entidades, adicionar a 7ª (`workOrderCipService`) é replicação de padrão.

### 4.4 Dashboard agregado do inova-adm (item 20)
A tela `/` está 100% mock. Em vez de implementar dashboard tradicional, propor **"Painel do Dia"**: 4 cards (OS de hoje, anomalias abertas, workers em campo agora, sync saudável). Reusa endpoints existentes; ataca o mock e entrega valor real.

### 4.5 Reaproveitar o **CRM já modelado** (QuizLeadStatus, assignedTo, UTM)
Mesmo sem o quiz, Gilson **certamente** tem leads chegando. Oferecer um mini-CRM interno (entrada manual de leads via inova-adm Super Admin) usando a infra dormente é praticamente grátis e pode virar **gancho comercial novo**.

### 4.6 Health-check público bonito
Página `/status` (ou subdomínio) mostrando uptime dos 4 sistemas + última sync bem-sucedida. Tipo `statuspage.io` simplificado. Cliente desgastado adora ver "tudo verde".

### 4.7 Logs de auditoria leves no inova-adm
Quem cancelou OS, quem reatribuiu, quando. Tabela `AuditLog` com 5 campos. Cliente industrial sempre pede isso em algum momento — entregar antes é **inversão da relação** ("não foi você que pediu, fui eu que cuidei").

### 4.8 Onboarding visual no inova-app
Primeira vez que abrir após login, mostrar 3 slides: "Cadastros offline funcionam sem internet", "Banner amarelo significa X", "Toque aqui para sincronizar". Combate o desgaste reduzindo dúvidas.

---

## 5. Priorização estratégica

### Maior impacto × menor esforço (FAZER PRIMEIRO)
1. **Exportação Excel/PDF em todas as listagens** — cliente industrial vai usar diário, esforço de 1 sprint
2. **Busca global Cmd+K** no inova-adm — wow imediato
3. **"Painel do Dia"** substituindo o mock — resolve dívida + entrega valor
4. **Banner de sync com diagnóstico clicável** — combate desgaste sobre offline-first
5. **Modo Apresentação do calendário** — vira artefato visível, baixíssimo custo
6. **Foto de execução em WO** — entregar antes do pedido

### Mais percepção de valor (vender como evolução)
- Linha do tempo do equipamento (prontuário do ativo)
- Centro de Notificações
- Biblioteca de Procedimentos reaproveitando WorkInstruction
- Logs de auditoria

### Reforço de relacionamento (foco no desgaste)
- "Reabrir onde parou"
- Auto-save com timestamp visível
- Onboarding de 3 slides no inova-app
- Página de status pública
- Detecção de OS ociosa (mostra que o sistema "cuida")

### Parece caro, é barato
- Atalhos de teclado (1 dia)
- Modo escuro (Tailwind facilita)
- Skeleton screens (substituir spinners)
- Confetes/marcos do worker (folclore)
- Avatar gerado por iniciais
- Sugestão de modelo similar (Levenshtein client-side)

---

## 6. Recomendação de empacotamento

Escolher **3 itens da primeira lista** + **2 itens da última** ("parece caro, é barato") e empacotar como **"pacote de refinamento"** numa única entrega comunicada ao cliente. Isso concentra a percepção de cuidado num único momento — muito mais efetivo contra desgaste do que pingar melhorias soltas.

**Sugestão de pacote inicial:**
- Exportação Excel/PDF nas listagens
- Busca global Cmd+K
- "Painel do Dia" (substitui o `/` mock)
- Modo escuro
- Atalhos de teclado

Cinco itens, alta visibilidade, baixo a médio esforço, sem tocar em arquitetura.

---

*Documento gerado em 2026-05-15. Base de contexto: `RELATORIO-DIAGNOSTICO-INOVA.md`.*
