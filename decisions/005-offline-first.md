# ADR 005 — Offline-First nos Apps Mobile

**Status:** Aceita (implementada em V2)
**Origem:** Documento `OFFLINE-FIRST-PLANO-V2.md` no `inova-app/docs/`

## Contexto

`inova-app` (cadastro em campo) e `inova-worker-app` (execução de OS) precisam
funcionar **sem rede**. Plantas industriais frequentemente têm wi-fi
intermitente, áreas externas sem cobertura celular, ou cliente quer evitar
data plan dos dispositivos.

## Decisão

Implementar **offline-first** com:

1. **SQLite local** como espelho da API (com schema próprio em
   `lib/db/migrations/`)
2. **Outbox queue** (tabela `outbox` no SQLite) — fila de operações pendentes
3. **SyncEngine** que drena outbox via `POST /sync/batch` (1 endpoint
   genérico que aceita tipos diferentes de operações)
4. **PendingUploads queue** para fotos (`POST /file` para R2)
5. **UUIDs gerados no device** (via `expo-crypto`) — garantem unicidade
   pré-sync
6. **Last Write Wins** (LWW) para resolução de conflitos baseada em
   `updatedAt`

## Implementação

### Tabelas SQLite extras (além do mirror)

| Tabela | Propósito |
|---|---|
| `outbox` | Fila de ops pendentes (`{ entity, op, payload, baseUpdatedAt, status }`) |
| `pending_uploads` | Fila de fotos para upload no R2 |
| `_meta` | Metadados (lastSync, schemaVersion, etc.) |

### Fluxo de create

```
User clica "Salvar"
  → repo.create(data) — escreve em SQLite local
    → outbox.enqueue({ entity, op: 'create', payload }) — fila
      → triggerSync() (se online) drena outbox
        → POST /sync/batch [{ ... }, { ... }] — N ops por chamada
          → resposta: { results: [{ clientOpId, ok, conflict?, error? }] }
```

### Endpoint server-side

`POST /sync/batch` em `inova-api/src/modules/sync/controllers/batch.controller.ts`:

```typescript
{
  operations: [{
    clientOpId: string,    // ID único da op (para dedupe se replay)
    op: 'create' | 'update' | 'delete',
    entity: 'equipment' | 'area' | ... (~24 entities),
    id: string,            // UUID gerado no device
    payload?: object,
    baseUpdatedAt?: string // para LWW
  }]
}
```

Service `batch.service.handleEquipment()` (e outros 23 handlers) processam
cada operação independentemente.

### Adapters

Forms do mobile usam tipo `Equipment` (com seções). Antes de gravar em SQLite,
passam por adapters em `lib/sync/adapters/` que normalizam:
- Gera UUIDs reais (descarta tempIds)
- Linkagem de services → CIPs pela posição na árvore
- Conversão de enums (`"Operando"` → `"Contínuo"`, `"Leve"` → `"low"`)

## Consequências

### Positivas

- Apps funcionam totalmente offline (com janela de N dias dependendo do
  storage local)
- Multi-device sem servidor centralizado (cada device sincroniza ao reconectar)
- Performance — UI responde imediato sem esperar rede
- Resiliência a quedas de rede

### Negativas

- Código duplicado: lógica de create existe tanto em `*Service.create`
  (REST) quanto em `batch.service.handleEntity()` (offline sync)
  - Mitigação: ADR-008 (extrair Core service compartilhado) — pendente
- Conflitos LWW podem perder dados se 2 devices editam simultaneamente
- Schema do SQLite precisa migrar em sync com schema do Prisma
- Photos não fazem LWW — replace direto

## Trade-offs aceitos

- **Não usamos OT (Operational Transform) nem CRDTs** — overkill para o domínio
- **Não há "draft mode" cliente** — toda mudança vai pra outbox imediatamente
- **Sem garantia de ordem cross-device** — admin de empresa pode ver order
  de creates diferente do que aconteceu na realidade

## Validação

- Teste manual no field (multi-day offline scenarios documentados em V2)
- Smoke test do backend valida `POST /sync/batch` funciona
- Pendente: testes E2E do sync flow (não temos ainda)
