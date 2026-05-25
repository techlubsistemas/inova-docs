# ADR 002 — Portar Cadastros do App Mobile para o Admin Web

**Status:** Aceita (implementada em 2026)
**Data da decisão:** 2026-05 (durante reunião com Gilson, cliente principal)

## Contexto

Originalmente, **todos os cadastros** (equipamentos, modelos, áreas, setores,
materiais, serviços, lookups) eram feitos apenas no `inova-app` (tablet).
Premissas iniciais:

- Operador caminha pela planta com tablet
- Cadastra equipamentos com câmera, in loco
- Sync offline-first cuida da falta de rede

Problema relatado: **cadastrar muitos parâmetros via teclado virtual é
doloroso**. O Gilson, gerente principal, prefere fazer o cadastro inicial e
configurações no desktop, e usar o tablet apenas para casos de campo.

## Decisão

Replicar **todos os fluxos de cadastro** do `inova-app` no `inova-adm`,
mantendo os dois sistemas operando em paralelo.

- **Não** desativar o `inova-app` — continua útil para casos em campo
- **Não** migrar offline-first para o web — web é sempre online
- **Adicionar** importação XLSX no web para cadastro em massa

## Consequências

### Positivas

- Conforto de cadastro em desktop
- Importação em massa via XLSX
- Web e mobile continuam sincronizados (mesma API)
- Validações no backend são unificadas (não duplica regra de negócio)

### Negativas

- Forms duplicados (web tem seu form, mobile tem o dele)
- Mais código pra manter (mas com testes E2E para regression)
- Validação de DTOs precisava ser cuidadosa (alguns campos optional vs required)

## Implementação

Realizado em **10 fases** ao longo de uma sprint, com plano vivo em
[archive/plano-porte-cadastros.md](../archive/plano-porte-cadastros.md):

| Fase | Entrega |
|---|---|
| 0 | Reparos no backend (4 services com placeholder + materialType PUT/DELETE) |
| 1 | Infra compartilhada no inova-adm (LookupContext, EntitySelect, helpers) |
| 2 | CRUD genérico de lookups em `/parametros` |
| 3 | Áreas, Setores, AreaModel, SectorModel |
| 4 | Worker estendido (accessLevel + workerRoles + edit) |
| 5 | Material real (substituiu mock) |
| 6 | Service + ServiceModel |
| 7 | Equipment Model (form com 7 acordeões + árvore) |
| 8 | Equipment (reuso da Fase 7 + tag/sector + "Usar Modelo") |
| 9 | Estrutura hierárquica (tree view + quick create) |
| 10 | Polimento (PhotoUpload + cleanup) |

### Bugs descobertos durante o porte e corrigidos

1. **DTOs `newPhotos`/`removedPhotos` obrigatórios** — não permitiam edit sem fotos
2. **Equipment.create singular com fix de super admin** — sobrescrevia body.companyId com "admin" do JWT
3. **EditEquipmentDto.equipmentId obrigatório** — redundante com o param da URL
4. **LookupContext disparava setState durante render** — refatorado para usar `useEffect`

### Testes

- 22 testes Playwright cobrindo os fluxos principais
- 27 testes curl smoke validando backend
- Mantidos verdes desde a entrega
