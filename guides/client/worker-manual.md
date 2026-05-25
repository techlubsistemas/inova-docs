# Manual — App do Worker (inova-worker-app)

Este manual é para **mecânicos, lubrificadores, eletricistas** e demais
colaboradores que executam serviços de manutenção em campo.

## Instalação

1. Baixe **TechLub Worker** na Play Store (Android) ou App Store (iOS)
2. Abra o app

## Primeiro acesso

1. Seu gestor te entregou um **CPF** e uma **senha temporária**
2. Na tela de login, digite **CPF** + **senha temporária** → **Entrar**
3. O app pede que você defina uma **nova senha** — escolha algo que só você sabe
4. Confirme — pronto, você está logado

## Tela inicial

A tela inicial mostra:
- **Suas rotas do dia** — lista de manutenções a executar
- **Status de sincronização** (ícone no topo) — verde = sync OK, amarelo = offline
- **Ações rápidas** no rodapé

## Executando uma ordem de serviço

### Passo 1 — Abrir a rota

1. Toque em uma rota da lista
2. Você vê as **Ordens de Serviço (OS)** dessa rota — geralmente uma OS por equipamento

### Passo 2 — Abrir a OS

1. Toque numa OS
2. Você vê os **Serviços** que precisam ser executados (ex.: troca de óleo, verificação de vibração)
3. Cada serviço tem:
   - Procedimento (passo a passo)
   - Materiais necessários
   - Equipamento e CIP de referência

### Passo 3 — Executar um serviço

1. Toque no serviço
2. Toque em **Iniciar** quando começar
3. Faça o serviço fisicamente
4. **Tire foto** da execução (se requerido)
5. Adicione **observações** se algo digno de nota aconteceu
6. **Concluir** ou **Reportar Anomalia**

### Passo 4 — Reportar anomalia (se necessário)

Se você encontrar algo errado:

1. Toque em **Reportar Anomalia**
2. Descreva o problema (ex.: "Vazamento de óleo no rolamento")
3. Tire foto do problema
4. **Enviar**

O gestor recebe a anomalia no painel admin imediatamente após a próxima sync.

## Sincronização

### Como funciona

- O app salva tudo que você faz **localmente no celular** primeiro
- Quando você está com **internet** (Wi-Fi ou 4G), o app envia tudo para o servidor
- Não precisa "salvar" ou "enviar" — acontece automático em background

### Quando você está offline

- **Tudo continua funcionando** — você pode fazer todo o trabalho do dia sem sinal
- Os dados ficam guardados no celular até reconectar
- O ícone de sync no topo fica **amarelo** ou **vermelho** indicando que há coisas pendentes

### Quando você reconecta

- O ícone vai pra **verde**
- Os dados são enviados automaticamente
- Não precisa fazer nada

### Fotos

- Fotos são enviadas separadamente, podem demorar um pouco mais que o resto
- O ícone de sync indica se ainda há fotos pendentes

## Trocando sua senha

1. Menu (3 traços no canto superior) → **Perfil** → **Segurança**
2. Digite a senha atual + nova senha + confirmação
3. **Salvar**

Recomendação: troque a senha imediatamente se desconfiar que alguém viu.

## Solucionando problemas comuns

### "Sem resposta do servidor"

- Você está offline. Continue trabalhando — vai sincronizar depois.

### "Senha incorreta"

- Verifique se está digitando a senha que você definiu no primeiro acesso
- Se esqueceu, peça ao gestor para **reemitir a senha temporária** (ele faz no painel admin)

### "OS atribuída a outro worker"

- Sua lista de rotas é atualizada quando sincroniza. Se o gestor reatribuiu a OS, ela some da sua lista.

### App lento ou travando

- Force fechar e abrir de novo
- Se persistir, desinstale e reinstale (vai re-baixar suas OS após login)

## Boas práticas

- **Tire fotos com luz boa** — vai aparecer no histórico do equipamento
- **Anote observações úteis** — se você notou alguma coisa estranha mas não é uma anomalia ainda, anota nas observações da execução
- **Sincronize ao final do dia** — antes de deixar o equipamento, garanta que o ícone está verde
- **Reporte anomalias na hora** — não acumule problemas sem reportar

## Limites e expectativas

- O app **não substitui** seu treinamento de manutenção. Ele organiza o que fazer e registra o feito.
- **Não use** o celular pra navegar enquanto opera equipamento — risco de segurança.
- Se equipamento parecer **inseguro de operar**, **não execute o serviço** e reporte como anomalia.
