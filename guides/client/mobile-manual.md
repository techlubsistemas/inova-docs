# Manual — App de Cadastro em Campo (inova-app)

Este manual é para o **técnico de cadastro** que usa o tablet em campo para
inventariar equipamentos da planta.

## Quando usar este app vs o painel admin

| Você está... | Use |
|---|---|
| No escritório, cadastrando vários equipamentos por vez | **Painel Admin** (mais rápido com teclado) |
| Em campo, fotografando equipamentos in loco | **App do Tablet** (este) |
| Sem internet em campo | **App do Tablet** (offline-first) |
| Importando planilha XLSX | **Painel Admin** |

Os dois sistemas são **sincronizados** — o que você cadastra num aparece no outro.

## Instalação

1. Baixe **TechLub Inova** na Play Store (Android) ou App Store (iOS)
2. Recomendado: tablet com câmera (não celular pequeno)

## Login

1. Use as **mesmas credenciais do painel admin** (não é uma conta separada)
2. Primeiro acesso: troque a senha temporária se fornecida

## Tela inicial

Você vê:
- **Categorias de cadastro:** Material, Equipamento, Serviço, Colaborador, Layout
- **Status de sincronização** no topo
- **Botão "Sync"** para ver detalhes da fila de sync

## Cadastrando um equipamento em campo

### Fluxo otimizado (recomendado)

1. **Layout** (ícone) — abre tree view Área → Setor → Equipamento
2. Navegue até o setor onde o equipamento está
3. Toque em **+ Novo Equipamento**
4. Digite a **TAG** (obrigatória, ex.: BOM-001)
5. Toque em **Criar** — o app salva e abre o formulário completo
6. **Tire fotos** do equipamento (até 10)
7. Preencha as seções:
   - **Identificação** (Nome, Tipo, Fabricante, Modelo, Ano)
   - **Especificações** (Potência, RPM, etc.)
   - **Dinâmica** (Diâmetros, Rotações)
   - **Produtos** (Materiais usados)
   - **Fluidos** (Análises requeridas)
   - **Localização** (Posição física, Criticidade, Regime)
   - **Estrutura** (Conjunto → Subconjunto → CIP → Serviço)
8. **Salvar Equipamento**

### Fluxo rápido (se quiser apenas TAG por enquanto)

1. **Layout** → setor → **+ Novo Equipamento**
2. Digite só a TAG
3. **Criar sem TAG** (ou Criar) — equipamento fica salvo só com TAG e setor
4. Mais tarde, no painel admin, complete os detalhes

## Cadastrando outras coisas

A tela **Cadastros** (categoria) tem botões para:

| Botão | O que cadastra |
|---|---|
| **Equipamento** | Vai para o fluxo de Layout (acima) |
| **Modelo** | Template reutilizável para acelerar cadastros futuros |
| **Material** | Insumo de manutenção (óleo, graxa, etc.) |
| **Serviço** | Catálogo de serviços executados |
| **Colaborador** | Worker que vai executar OS |

Cada um abre um formulário próprio.

## Importação por planilha

Se você tem uma planilha pronta com vários equipamentos:

1. **Equipamento → Importar Planilha**
2. Escolha o arquivo XLSX
3. Confirme os equipamentos detectados
4. **Confirmar Importação**

Eles vão direto pra fila de sync. Aparecem no painel admin assim que sincronizar.

## Sincronização

### Como funciona

Igual ao app do worker:
- Trabalha **offline** o tempo todo
- Sincroniza automaticamente quando há internet
- Ícone no topo indica status

### Fotos

- Fotos são pesadas — podem demorar pra sincronizar
- Tente sincronizar **com Wi-Fi** quando possível pra economizar dados

### Telas relevantes

- **Sync** no menu — mostra detalhes da fila (quantos itens pendentes, erros, fotos pendentes)
- Permite **forçar sync agora** se quiser

## Modelos

Modelos aceleram muito o cadastro quando você tem equipamentos similares:

1. Cadastre **um equipamento completo** com todos os dados
2. Use ele como modelo — no painel admin, marque como template, ou crie um Modelo separado
3. Quando cadastrar outro equipamento similar, use **"Usar Modelo"** para pré-preencher

## Boas práticas

- **Fotos:** ângulo amplo + close de placa de identificação. Iluminação boa.
- **TAG sempre primeiro** — você pode cadastrar TAG e completar depois
- **Sincronize antes de sair de áreas com Wi-Fi** — não confie no 4G da planta
- **Não delete equipamentos** pelo tablet (ainda) — faça pelo painel admin

## Solução de problemas

| Problema | Solução |
|---|---|
| Tela travou | Force fechar e abrir |
| Sync não anda | Verifique internet (Wi-Fi/4G); tente forçar sync |
| Foto não foi | Verifique tamanho (>20MB pode falhar); tente outra rede |
| Login falhou | Sua senha pode ter expirado; teste no painel admin |
| Equipamento sumiu | Outro usuário pode ter editado/deletado; verifique no painel admin |
