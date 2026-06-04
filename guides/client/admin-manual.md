# Manual — Painel Administrativo (inova-adm)

Este manual cobre o uso do painel desktop para gestão completa da manutenção.

## Acessando o sistema

1. Abra `https://adm.techlub.com.br` *(URL a confirmar)*
2. Login com email e senha fornecidos
3. Primeira vez: troque sua senha pelo menu superior

## Menu lateral

| Item | O que faz |
|---|---|
| **Estrutura** | Visão hierárquica Área → Setor → Equipamento com criação rápida |
| **Equipamentos** | Lista completa, busca, filtros, cadastro/edição |
| **Modelos** | Templates de equipamento (acelera cadastro de equipamentos similares) |
| **Áreas / Setores** | Cadastro organizacional |
| **Serviços** | Catálogo de serviços que sua empresa executa |
| **Planejamento** | Calendário de manutenções (rotas + agendamentos) |
| **Programação** | OS programadas com visão de calendário |
| **Ordens de Serviço** | Lista de OS com status |
| **Anomalias** | Solicitações de serviço com fluxo de status |
| **Usuários** | Cadastro de Workers e Administradores |
| **Parâmetros** | Configurações de lookups (tipos, prioridades, etc.) |

> O menu mostra apenas os itens dos **módulos contratados** pela empresa. Se um
> módulo não foi contratado, o item correspondente não aparece.

## Cadastrando um equipamento (passo a passo)

### Opção A — Cadastro manual completo

1. Menu lateral → **Equipamentos** → **Novo Equipamento**
2. Preencha **Identificação:**
   - **TAG** (obrigatório, único por setor — ex.: `BOM-001`)
   - **Setor** (obrigatório — selecione na lista)
   - **Nome** (obrigatório — ex.: "Bomba de Óleo Principal")
   - **Tipo de Equipamento** (obrigatório — selecione ou crie inline)
   - Fabricante, Modelo, Ano, Centro de Custo (opcionais)
3. Preencha as demais seções (todas opcionais):
   - **Especificações Técnicas:** potência, RPM, temperatura, etc.
   - **Dinâmica / Rolamentos:** diâmetros, rotações, DN
   - **Produtos / Materiais:** materiais usados (com filtros associados)
   - **Parâmetros de Fluido:** análises requeridas (TAN, TBN, etc.)
   - **Localização e Operação:** posição física, criticidade, regime
   - **Estrutura:** árvore Conjunto → Subconjunto → CIP → Serviço
4. **Adicionar fotos** (até 10)
5. **Criar Equipamento**

### Opção B — Usar Modelo

Se você já tem um modelo cadastrado:

1. Em **Novo Equipamento**, clique **Usar Modelo**
2. Selecione o modelo na lista
3. Os campos são pré-preenchidos (exceto TAG, Setor, Centro de Custo)
4. Ajuste o que precisar e **Criar Equipamento**

### Opção C — Importação XLSX (cadastro em massa)

1. Em **Equipamentos**, clique **Baixar Template**
2. Abra o arquivo XLSX gerado (4 abas: Modelos, Estrutura, Materiais, Servicos)
3. Preencha — observe que campos com FK têm dropdown que mostra `Nome [ID: uuid]`
4. Salve o arquivo
5. Volte ao painel, clique **Importar Planilha** e selecione o arquivo
6. Confirme o resumo (X equipamentos importados, eventuais warnings)

## Cadastrando um modelo

Mesmo formulário do equipamento, mas **sem** TAG/Setor/Centro de Custo. O
modelo é um template reutilizável.

Acesso: **Modelos** → **Novo Modelo**.

## Cadastrando um material

1. **Materiais** *(acesse via URL direto: `/materiais` — não está no menu por padrão)*
2. **Novo Material**
3. Preencha em 4 seções:
   - Identificação (Nome obrigatório, SKU, descrição, posição)
   - Classificação (fabricante, fornecedor, tipo, família, unidade)
   - Propriedades Técnicas (viscosidade, ponto de fulgor, etc.)
   - Estoque (atual, mínimo, máximo, ponto de ressuprimento)
4. **Criar**

Lista mostra badge de status do estoque: **Abaixo do mínimo / OK / Acima do máximo**.

## Cadastrando workers (colaboradores)

1. **Usuários** → tab **Colaboradores** → **Novo Colaborador**
2. Preencha dados pessoais e endereço
3. Selecione **Nível de Acesso** (Colaborador, Supervisor, etc.)
   - Se deixar em branco, o sistema atribui o nível mais apropriado automaticamente
4. Selecione **Funções/Cargos** (multi-select — ex.: Mecânico + Eletricista)
5. **Criar**
6. **Anote a senha temporária** exibida — repasse ao worker (ele troca no primeiro acesso)

## Planejamento de manutenção

### Definir rota

1. **Planejamento** → tab **Rotas**
2. Selecione equipamentos/serviços
3. Defina periodicidade
4. Atribua a uma equipe

### Visualizar calendário

1. **Planejamento** → tab **Planejamento**
2. Toggle entre **Modo Planejamento** (edita) e **Modo Programação** (visualiza)
3. Filtros por equipamento, equipe, prioridade

## Anomalias

1. **Anomalias** mostra solicitações de serviço (geradas por workers em campo)
2. Cada anomalia tem status: Pendente → Em Andamento → Concluído / Cancelado
3. Clique em uma para detalhar e atualizar status + resolução

## Parâmetros (lookups)

Configurações globais que aparecem em selects em outras telas:

- **Parâmetros** → escolha categoria na sidebar
- Categorias: Estrutura, Materiais e Fluidos, Serviço, Pessoas e Operação
- CRUD básico (nome + alguns campos extras para tipos como Período/Família)

## Estrutura (visão hierárquica)

1. **Estrutura** abre tree view da planta
2. Expandir/colapsar áreas e setores
3. Hover numa área → botão **+ Setor** para criar inline
4. Hover num setor → botão **+ Equipamento** abre o form de cadastro com setor pré-selecionado
5. Click num equipamento → vai para detalhe

## Dicas

- **Sempre cadastre os lookups primeiro** (`Parâmetros`) antes de cadastrar
  equipamentos. Eles aparecem em vários selects.
- **Use modelos** para cadastrar séries de equipamentos similares — economiza
  muito tempo.
- **XLSX é mais rápido** que digitação para >10 equipamentos.
- **Super admins** veem dropdown de empresa no topo direito. Trocar de empresa
  atualiza todas as listas filtradas.

## Empresas e módulos contratados (super admin)

O sistema é organizado em **módulos** (Cadastros, Planejamento, Ordens de
Serviço, Anomalias, Dashboard, Treinamentos, Análise de Óleo). Cada empresa
acessa apenas os módulos que contratou.

1. **Empresas** (menu visível só para super admin)
2. Selecione a empresa
3. Marque/desmarque os módulos contratados e salve

O efeito é imediato: o que não está contratado some do menu e fica bloqueado
para a empresa, no painel e nos apps. (Usuários já logados passam a ver a
mudança no próximo login.)

## Problemas comuns

| Problema | Solução |
|---|---|
| "companyId obrigatório" | Você é super admin e não selecionou empresa. Escolha no dropdown do header. |
| Item sumiu do menu / "Módulo não contratado" | A empresa não contratou esse módulo. Ajuste em **Empresas** (super admin). |
| "CPF já cadastrado" | Outro worker já tem esse CPF (constraint UNIQUE no banco). |
| Material não aparece em equipamento | Verifique se foi criado na empresa correta (material é company-scoped). |
| Lookup `Tipo de Equipamento` vazio | Cadastre em Parâmetros → Estrutura → Tipo de Equipamento. |
