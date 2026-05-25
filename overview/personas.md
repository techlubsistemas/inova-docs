# Personas

Quem usa o Inova e em qual aplicação. Cada persona tem expectativas e fluxos
distintos — a documentação técnica e os manuais são organizados por essa
divisão.

## 1. Super Admin

**Quem é:** equipe técnica da TechLub (operação multi-empresa).

**Onde acessa:** `inova-adm` (web).

**O que faz:**
- Visão sobre TODAS as empresas cadastradas no sistema
- Troca empresa via dropdown no header (escopo `selectedCompanyId`)
- Cadastra e edita parâmetros (lookups), modelos de equipamento, áreas/setores
  em qualquer empresa selecionada
- Acessa APK Manager para subir novas versões dos apps mobile
- Cria contas de Admin de Empresa (`/usuarios` → tab "Administradores")

**Login:** `admin@inova.com` (companyId = 'admin' no JWT).

## 2. Admin de Empresa

**Quem é:** responsável de manutenção / engenharia de uma empresa cliente.

**Onde acessa:** `inova-adm` (web), `inova-app` (tablet — opcional).

**O que faz:**
- Vê APENAS dados da própria empresa (JWT define `companyId` fixo)
- Cadastra equipamentos, modelos, áreas, setores, serviços, materiais, EPIs
- Define rotas de manutenção
- Gera ordens de serviço e atribui a workers
- Acompanha execução via dashboard de OS, anomalias, planejamento
- Cria contas de Worker

**Login:** ex. `admin@alpha.com` (companyId = uuid da empresa Alpha no JWT).

## 3. Operador de Cadastro em Campo

**Quem é:** técnico que faz cadastro inicial de equipamentos andando pela planta.

**Onde acessa:** `inova-app` (tablet com câmera).

**O que faz:**
- Login com credenciais de Admin (mesma conta usada no inova-adm)
- Navega pelo "Layout" da empresa (Área → Setor → Equipamento)
- Cadastra novos equipamentos com fotos
- Cria estrutura interna (Set → Subset → CIP → Service)
- **Trabalha offline** — sync acontece quando reconecta
- Importa modelos via XLSX

## 4. Worker (Colaborador em Campo)

**Quem é:** mecânico/operador que executa as OS atribuídas.

**Onde acessa:** `inova-worker-app` (celular).

**O que faz:**
- Login com CPF + senha temporária (primeira vez troca a senha)
- Vê lista de rotas que precisa executar hoje
- Para cada CipService de uma OS:
  - Marca como iniciada
  - Anota observações
  - Tira foto de execução (se requerido)
  - Marca como concluída ou registra anomalia
- **Trabalha offline** — sync quando reconecta

## 5. Cliente Final (Stakeholder)

**Quem é:** dono da empresa cliente, gerente industrial.

**Onde acessa:** `inova-portal` (web — só visualização de relatórios).

**O que faz:**
- Login com credenciais especiais (TBD: confirmar fluxo de auth do portal)
- Baixa relatórios PDF de:
  - Plano de lubrificação por equipamento
  - Histórico de manutenções executadas
  - Anomalias detectadas no período
  - Indicadores de planejamento (MTBF, MTTR — quando disponíveis)

## 6. Visitante do Site Institucional

**Quem é:** prospect interessado em conhecer a TechLub e contratar.

**Onde acessa:** `inova-institutional` (site público).

**O que faz:**
- Lê páginas comerciais, artigos do blog, casos de sucesso
- Preenche formulário de contato (gera lead via API CMS)
- Lê materiais educativos sobre lubrificação industrial

## 7. Editor de Conteúdo da LP

**Quem é:** equipe de marketing da TechLub.

**Onde acessa:** `inova-admin` (CMS).

**O que faz:**
- Login com credenciais CMS (`cms@inova.com` ou similar)
- Cria/edita artigos do blog, casos, glossário
- Gerencia leads capturados pelo site institucional
- Visualiza analytics de tracking

## Matriz de acesso por aplicação

| Persona | inova-adm | inova-app | inova-worker-app | inova-portal | inova-institutional | inova-admin |
|---|---|---|---|---|---|---|
| Super Admin | ✅ todas empresas | ✅ qualquer | – | – | ✅ leitura | ✅ |
| Admin de Empresa | ✅ própria empresa | ✅ própria empresa | – | ✅ própria empresa | ✅ leitura | – |
| Operador de Cadastro | – | ✅ | – | – | – | – |
| Worker | – | – | ✅ | – | – | – |
| Cliente Final | – | – | – | ✅ | ✅ | – |
| Visitante | – | – | – | – | ✅ | – |
| Editor de Conteúdo | – | – | – | – | – | ✅ |
