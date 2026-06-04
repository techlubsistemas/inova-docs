# inova-worker-app

Aplicativo mobile (celular) do colaborador para executar ordens de serviço.

**Repo:** [github.com/techlubsistemas/inova-worker-app](https://github.com/techlubsistemas/inova-worker-app)

## Stack

- **Framework:** React Native 0.81 + Expo 54
- **Roteamento:** expo-router
- **Storage local:** expo-sqlite + SecureStore
- **HTTP:** axios via interceptors customizados
- **Auth:** JWT armazenado em SecureStore (chave `inova-worker-token`)
- **Sync:** offline-first com SQLite + outbox (mesmo padrão do inova-app)

## Fluxo de uso típico

```
Login (CPF + senha temporária)
  └─ first-access (trocar senha)
      └─ home (lista de OS atribuídas)
          └─ route/[routeId] (uma rota = N OS)
              └─ order/[orderId] (uma OS = N CipServices)
                  └─ order/[orderId]/service/[cipServiceId]
                      ├─ marcar como iniciado
                      ├─ anotar observações
                      ├─ tirar foto de execução (opcional)
                      └─ concluir OU reportar anomalia
                          └─ order/[orderId]/service/[cipServiceId]/report-issue
```

## Telas

| Rota | Tela |
|---|---|
| `app/index.tsx` | Splash + redirecionamento (login ou home) |
| `app/first-access.tsx` | Primeiro acesso (trocar senha temporária) |
| `app/home.tsx` | Dashboard com rotas atribuídas |
| `app/route/[routeId].tsx` | Detalhe de uma rota com lista de OS |
| `app/order/[orderId].tsx` | Detalhe de OS com lista de CipServices |
| `app/order/[orderId]/complete.tsx` | Finalização de OS |
| `app/order/[orderId]/service/[cipServiceId].tsx` | Execução de 1 service |
| `app/order/[orderId]/service/[cipServiceId]/report-issue.tsx` | Reportar anomalia |
| `app/loading.tsx` | Loader genérico durante navegação |
| `app/sync.tsx` | Status de sincronização |
| `app/profile/security.tsx` | Trocar senha |

## Authentication

```typescript
// Login: POST /auth/worker/login com { cpf, password }
// Retorna { access_token, worker } — worker inclui modules[] (módulos contratados)
// Token guardado em SecureStore + setado em axios.defaults

// First Access: POST /auth/worker/first-access com:
//   { cpf, tempPassword, newPassword, confirmNewPassword }
```

## Controle de acesso por módulo

O login traz os `modules` contratados da empresa, guardados junto com os dados
do worker no SecureStore. `useAuth().hasModule(m)` expõe a checagem e a home
condiciona o que aparece:

- atalho de **Treinamentos** → `TREINAMENTOS`;
- lista de **Ordens de Serviço** → `ORDENS_SERVICO`;
- botão **Coletar amostra de óleo** (na execução) → `ANALISE_OLEO`.

Sessões antigas, sem `modules` salvos, liberam tudo no app — o backend continua
sendo a trava (`403`). Mudanças de contrato refletem no próximo login. Detalhes:
[overview/modulos-contratados.md](../overview/modulos-contratados.md).

**Importante:** `EXPO_PUBLIC_API_URL` **é obrigatório** em builds de produção
(throw em prod se não definido). Em dev usa fallback `http://localhost:3333`
com warning.

## Sync e Offline-First

Igual ao inova-app. Detalhes em
[decisions/005-offline-first.md](../decisions/005-offline-first.md).

**Particularidade:** worker-app não cria entidades novas, só **atualiza**
work orders e cipServices (status, observações, fotos). O outbox é mais
simples comparado ao inova-app.

## Estado dos dados em cache

`WorkOrdersContext` mantém:
- `workOrders[]` — todas as OS do worker
- Métodos: `refetch()`, `refetchIfStale()`, `updateLocal(orderId, patch)`

`updateLocal` é usado para feedback otimista — UI mostra OS como concluída
antes da sync confirmar.

## Configuração crítica

| Variável | Onde | Valor |
|---|---|---|
| `EXPO_PUBLIC_API_URL` | `.env` / `eas.json` | URL completa da API (ex.: `https://api.techlub.com`) |

**`app.json`:** o nome atual `inova-app-04` e o package Android
`com.gabrielmfernandes.inovaapp04` precisam ser renomeados antes do próximo
deploy oficial na Play Store.

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-worker-app
cd inova-worker-app
npm install
# Crie .env com EXPO_PUBLIC_API_URL
npx expo start
```

## Decisões arquiteturais relevantes

- [005 — Offline-first mobile](../decisions/005-offline-first.md)
- [003 — Segurança: remover console.log de credenciais](../decisions/003-fechar-endpoints-publicos.md)
