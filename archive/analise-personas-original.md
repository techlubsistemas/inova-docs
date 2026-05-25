# Análise do ecossistema Inova e persona do diagnóstico

Documento breve para alinhar os sistemas operacionais, o papel do diagnóstico na prospecção e a persona do usuário final interessado no questionário de maturidade.

> Relacionado: [RELACIONAMENTO-SISTEMAS-INOVA.md](RELACIONAMENTO-SISTEMAS-INOVA.md), [INOVA-DIAGNOSIS.md](INOVA-DIAGNOSIS.md).

---

## 1. Visão geral do ecossistema

O **núcleo operacional** segue o fluxo **cadastro → planejamento → execução**, com a **inova-api** como fonte única de verdade (dados e regras).

| Sistema | Papel | Usuário típico |
|--------|--------|----------------|
| **inova-app** | Cadastro e parametrização: empresa, estrutura, equipamentos, serviços CIP, materiais, **rotas**, **workers** | Gestor / cadastrante (Inova ou cliente) |
| **inova-adm** | Administrativo, **planejamento e programação** de manutenções (calendário, ordens, equipes, etc.) | Admin Inova |
| **inova-worker-app** | Campo: rotas/ordens, **execução** de serviços, status e problemas | Operador / técnico |
| **inova-diagnosis** | Diagnóstico de maturidade em lubrificação (questionário); hoje **sem integração** com a API | Público / leads / clientes |
| **inova-institutional** | Site institucional | Visitante |

Os três apps operacionais **não se comunicam entre si**: apenas com a **inova-api**.

---

## 2. Papel de cada sistema no fluxo de valor

1. **inova-app** — *Prepara o terreno*: dados mestres e organização (rotas, pessoas). Sem cadastro consistente, planejamento e campo ficam fracos.

2. **inova-adm** — *Organiza o trabalho*: programação das ordens e visão administrativa sobre o que foi cadastrado.

3. **inova-worker-app** — *Executa*: recebe e realiza as ordens de serviço em campo.

**Em uma frase:** o app de cadastro **alimenta** o modelo; o admin **planeja**; o worker **executa**.

---

## 3. Diagnóstico e prospecção

O **inova-diagnosis** é complementar ao núcleo operacional: **qualifica leads** e apoia conversa de **pré-venda / consultoria**, sem substituir cadastro, planejamento ou execução.

**Função desejada na jornada:** mapear gaps e maturidade para **facilitar a implantação** do ecossistema na empresa do cliente (no futuro, pode gerar checklist ou prioridades alinhadas ao que o inova-app exige).

---

## 4. Persona principal — diagnóstico

### Carlos Mendes — gestor que quer profissionalizar a lubrificação

| Dimensão | Descrição |
|----------|-----------|
| **Perfil** | 35–55 anos; indústria (metalurgia, papel, alimentos, mineração, química, etc.) |
| **Cargo** | Coordenador ou gerente de **Manutenção**, **Confiabilidade** ou **Engenharia de manutenção**; às vezes gerência industrial com manutenção na alçada |
| **Conhecimento** | Forte em operação e custos; nem sempre especialista exclusivo em lubrificação, mas percebe impacto em **paradas, retrabalho e custo** |
| **Dia a dia** | Reativo a falhas, pressão de produção e auditorias; pouco tempo para projetos longos |
| **Tentativas anteriores** | Planilhas, papel, terceirização parcial, treinos pontuais — sem padrão único nem rastreio |
| **Dores** | Falta de visibilidade do que acontece em campo; dificuldade de provar ROI; receio de investir em sistema “pesado” sem antes entender maturidade |
| **Objetivo com o diagnóstico** | Saber **em que estágio** a planta está, **o que falta** para evoluir e como uma solução **cadastro + planejamento + execução** se encaixa sem susto |
| **Comportamento digital** | Celular e e-mail no trabalho; aceita formulário médio se houver **resultado claro** (score, relatório ou próximos passos) |
| **O que convence** | Linguagem técnica e prática; resultado acionável; sensação de parceiro que entende **chão de fábrica** |

**Frase-resumo:** *“Quero saber se estamos atrasados em lubrificação, o que melhorar primeiro e se vale estruturar isso com processo + app — sem um compromisso enorme no primeiro dia.”*

---

## 5. Personas secundárias (referência)

- **Especialista em lubrificação (Inova ou parceiro)** — interpreta o diagnóstico e converte em plano de implantação (cadastro, rotas, treinamento no worker app).
- **Técnico de campo** — impactado pelo resultado (usuário do worker app); o questionário pode ser respondido pelo gestor **em nome da operação** ou existir versão resumida no futuro.

---

## 6. Próximos passos sugeridos (produto diagnóstico)

1. **Job-to-be-done:** avaliar maturidade e reduzir incerteza **antes** de implantar o ecossistema Inova.
2. **Saída desejável:** além do score, um **mapa de gaps** alinhado às áreas do inova-app (estrutura, equipamentos, rotas, pessoas).
3. **Tom de comunicação:** direcionado ao perfil **Carlos** (gestor com dor operacional), não só ao entusiasta de lubrificação.
