# Cadastros e fluxos do app (Inova)

Documento resumido com os cadastros do aplicativo, seus campos principais e fluxos. Não aborda planejamento.

---

## 1. Cadastro de empresas

**Onde:** Home → Cadastros → Empresas (CompanyRegistrationSideSheet).

**Campos:**
- CNPJ, Nome do Responsável, Cargo
- Razão Social
- CEP, Logradouro, Bairro, Município
- CNAE Principal, Data de Abertura
- Telefone, E-mail
- Dias de funcionamento (workDays), Horário de início/fim (businessHoursStart/End), Pausa para almoço (lunchBreakStart/End)
- Logo (opcional)

**Fluxo:** Formulário em side sheet; criação/edição via API; validação com máscaras (CNPJ, CEP, telefone, data).

---

## 2. Cadastros gerais (tabelas de domínio / lookup)

Usados no cadastro de **modelo de equipamento** e de **equipamento** (dropdowns e seleções). Gerenciados em **Home → Cadastros → Geral** (LookupTablesTable). Cada tabela costuma ter campo **nome** (e em alguns casos código, complemento, dias, minutos, symbol, etc.).

**Lista de cadastros gerais:**

| Cadastro | Rota API | Uso principal |
|----------|----------|----------------|
| Serviço (Service Model) | /service-model | Serviços em CIPs |
| Período | /period | Planejamento |
| Prioridade | /priority | Serviços |
| Equipe (Team) | /team | CIPs |
| Condição do Serviço | /service-condition | CIPs |
| Motivo do Serviço | /service-reason | CIPs |
| Procedimento | /service-procedure | CIPs |
| Medidor | /meter | CIPs |
| Sistema de Trabalho | /job-system | CIPs |
| Tempo de Execução | /execution-time | CIPs |
| Tipo de Conjunto | /set-type | Estrutura (Sets) |
| Tipo de Subconjunto | /subset-type | Estrutura (Subsets) |
| Tipo de CIP | /cip-type | Estrutura (CIPs) |
| Unidade de Volume | /unit | Materiais / equipamento |
| Família de Materiais | /material-family | Materiais |
| Tipo de Equipamento | /equipment-type | Modelo e equipamento |
| Fabricante (Manufacturer) | /manufacturer | Modelo e equipamento |
| Unidade de Potência | /power-unit | Modelo e equipamento |
| Componente Principal | /main-component | Modelo e equipamento |
| Sistema de Lubrificação | /lubrication-system | Modelo e equipamento |
| Catálogo | /catalog | Materiais |
| Filtro de Óleo | /filter-oil | Fluidos |
| Filtro de Pressão | /filter-pressure | Fluidos |
| Filtro de Sucção | /filter-suction | Fluidos |
| Filtro de Retorno | /filter-return | Fluidos |
| Condições de Segurança | /safety-condition | Localização / CIPs |

**Campos típicos por item:** na maioria, apenas **nome**; em alguns (ex.: Unidade) há **symbol**; em outros **code**, **complement**, **days**, **minutes**, **members**, etc., conforme o tipo.

**Fluxo:** Tela “Geral” lista as tabelas; ao abrir uma, o LookupTableModal permite incluir/editar itens (single ou em lote).

---

## 3. Cadastro de modelos de equipamento

**Onde:** Home → Cadastros → Modelos; e telas **(equipment) → model-create / model-edit**.

**Campos principais (resumo):**
- **Identificação:** nome, tipo de equipamento (obrig.), fabricante, modelo/série, ano, descrição, fotos
- **Localização:** setor (opcional), centro de custo, condição de segurança, criticidade, regime de operação, posição física, nível de contaminação, medidas de segurança
- **Especificações:** potência e unidade de potência, componente principal, sistema de lubrificação, temperatura de operação, RPM, diâmetros, rotação, DN, dimensões (ex.: bearingWidth), filtros (óleo, pressão, sucção, retorno)
- **Fluidos/óleo:** materiais vinculados, volume, unidade, nível de contaminação, parâmetros (viscosidade, PQI, partículas, ISO 4406, potencial de verniz, FTIR, oxidação, demulsibilidade, RPVOT, TAN, TBN, argila, etc.)
- **Dinâmicas:** conforme definição do modelo
- **Estrutura:** conjuntos (Sets), subconjuntos (Subsets), CIPs e serviços associados aos CIPs (período, prioridade, equipe, condição, motivo, procedimento, medidor, sistema de trabalho, tempo de execução, etc.)

**Fluxo:** Tela em etapas (accordions); pode criar modelo único ou vários a partir de planilha; criação/edição via API de modelo de equipamento.

---

## 4. Cadastro de materiais

**Onde:** Home → Cadastros → Materiais (ProductModal / ProductRegistrationSheet).

**Campos (resumo):**
- **Geral:** nome (obrig.), SKU, descrição, fabricante, fornecedor, tipo de material, família de materiais, catálogo, posição, unidade
- **Físicos / óleo:** viscosidade, índice de viscosidade, ponto de fulgor, ponto de ignição, fator DN, viscosidade óleo base, consistência da graxa, espessante da graxa
- **Estoque e logística:** localização, tipo e volume de embalagem, estoque atual, mínimo, máximo, ponto de ressuprimento, tempo de ressuprimento

Material é vinculado à empresa (companyId). Fornecedor e tipo de material vêm de outros cadastros (Supplier; MaterialType — quando existir na tela).

**Fluxo:** Modal de produto; novo/edição; API material (single/multi). Catálogo pode ser criado pelo modal de catálogo.

---

## 5. Cadastro de layout e equipamentos da empresa

### 5.1 Layout (áreas e setores)

**Onde:** Tela de Layout **(equipment) → layout.tsx** (árvore Área → Setor → Equipamentos) e **CreateLayoutSheet** (edição em lote). Criação rápida: **CreateAreaModal** e **CreateSectorModal**.

**Área:**
- Nome, posição (calculada), companyId

**Setor:**
- Nome, posição (calculada), areaId, companyId

**Fluxo:** Na árvore é possível criar área (modal só com nome) e setor (modal com nome + área escolhida). O sheet de layout permite adicionar/editar várias áreas e setores de uma vez (incluindo novos setores dentro de novas áreas).

### 5.2 Equipamentos (instância na empresa)

**Onde:** **(equipment) → equipment-create / equipment-edit**; acesso também pelo layout (por setor).

**Campos principais (resumo):**
- **Identificação:** nome, TAG (obrig.), tipo de equipamento, fabricante, modelo/série, ano, descrição, fotos
- **Localização:** setor (obrig.), centro de custo, condição de segurança, criticidade, regime de operação, posição física, nível de contaminação, medidas de segurança
- **Especificações:** potência e unidade, componente principal, sistema de lubrificação, temperatura, RPM, diâmetros, rotação, DN, filtros, etc.
- **Produtos/fluidos:** materiais, volume, unidade, nível de contaminação, filtros
- **Dinâmicas:** conforme tela
- **Estrutura:** conjuntos (Sets), subconjuntos (Subsets), CIPs e serviços (com cipId); tipos de conjunto/subconjunto/CIP vêm dos cadastros gerais

Equipamento pertence a uma **empresa** e a um **setor**; pode opcionalmente referenciar um **modelo de equipamento**.

**Fluxo:** Formulário em accordions; criação por tela ou importação por planilha; setor selecionado no contexto (layout) ou na rota (sectorId).

---

## 6. Cadastro de funcionários (colaboradores)

**Onde:** Área de **Worker** **(worker) → list**; modal **WorkerRegistrationSheet**.

**Campos:**
- Nome completo, telefone, RG, CPF
- Endereço, bairro, cidade, UF, CEP
- Ramal (opcional)
- Nível de acesso (accessLevelId) — opcional; se não informado, o app pode atribuir automaticamente (ex.: nível “técnico”/executor)
- companyId (opcional; admin)

**Fluxo:** Listagem de colaboradores da empresa; ao abrir o sheet, novo ou edição; envio para API de worker (create/update). Pode cadastrar vários colaboradores em sequência no mesmo formulário (array).

---

## Resumo dos fluxos por tela

| Cadastro | Tela / componente | API principal |
|----------|--------------------|----------------|
| Empresa | CompanyRegistrationSideSheet, Home → Empresas | company |
| Cadastros gerais | LookupTablesTable + LookupTableModal, Home → Geral | period, priority, team, equipment-type, manufacturer, unit, etc. |
| Modelo de equipamento | model-create, model-edit, Home → Modelos | equipment-model |
| Material | ProductModal, Home → Materiais | material |
| Fornecedor | CreateSupplierSheet (ex.: a partir de materiais) | supplier |
| Layout (área/setor) | CreateAreaModal, CreateSectorModal, CreateLayoutSheet, layout | area, sector |
| Equipamento | equipment-create, equipment-edit, layout | equipment (layout) |
| Funcionário | WorkerRegistrationSheet, (worker)/list | worker |

*Documento gerado a partir do código do inova-app e inova-api. Para detalhes de validação e regras de negócio, consultar schemas, DTOs e serviços.*
