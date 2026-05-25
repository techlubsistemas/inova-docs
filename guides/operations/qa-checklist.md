# Checklist de Validação — Porte de Cadastros

> Roteiro de testes pós-implementação. Divide o que é automatizável via `curl`
> (backend / endpoints REST) do que precisa de navegador (UI / interações).
>
> **Pré-requisito:** API rodando em `http://localhost:3333` (porta configurada
> em `inova-api/src/main.ts:listen(3333)`) e DB local com seed mínimo
> (admin + ao menos 1 empresa + alguns lookups).

---

## 0. Setup inicial (uma vez)

### 0.1 Subir tudo

```bash
# Terminal 1 — API
cd inova-api
npm run start:dev

# Terminal 2 — Admin Web
cd inova-adm
npm run dev

# (Opcional) seed inicial se DB estiver vazio
cd inova-api && npx prisma db seed
```

### 0.2 Obter token e companyId

Salve essas variáveis em variáveis de ambiente do seu shell para reutilizar nos curls.

```bash
# Login → captura accessToken
export TOKEN=$(curl -s -X POST http://localhost:3333/admin/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"SEU_EMAIL","password":"SUA_SENHA"}' \
  | jq -r '.accessToken')
echo "TOKEN=$TOKEN"

# Listar empresas (apenas super admin)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/company/fetch | jq '.companies'

# Defina manualmente após escolher uma:
export COMPANY_ID="cole-aqui-o-uuid-da-empresa"
```

> No Windows sem `jq`: rode o curl, copie o token manualmente do JSON,
> e use `set TOKEN=...` no CMD ou `$env:TOKEN="..."` no PowerShell.

---

## A. Testes automatizáveis com `curl` (backend)

Esses cobrem **todos os endpoints novos/reparados** das Fases 0–10. Execute na ordem.

### A.1 Sanity check — Auth funciona

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/admin
# Esperado: 200
```

- [ ] Retornou `200`

---

### A.2 Fase 0 — `EquipmentService.create` (singular) reparado

Antes da Fase 0, isso retornava `500: not yet fully implemented`.

```bash
# Primeiro: pegue um sectorId e equipmentTypeId válidos
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:3333/sector?companyId=$COMPANY_ID" | jq '.sectors[0].id'
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment-type | jq '.equipmentTypes[0].id'

# Substitua os UUIDs abaixo e rode:
curl -s -X POST http://localhost:3333/equipment/single \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "tag":"TEST-001",
    "sectorId":"COLE_AQUI",
    "name":"Equipamento de Teste curl",
    "equipmentTypeId":"COLE_AQUI",
    "companyId":"'"$COMPANY_ID"'"
  }'
# Esperado: 201 ou 200 (sem body), NÃO 500
```

- [ ] Retornou 200/201 (não 500)
- [ ] Equipamento aparece em `GET /equipment?companyId=$COMPANY_ID`

---

### A.3 Fase 0 — `EquipmentService.editMany` reparado

```bash
# Pegue o ID do equipamento criado em A.2
EQ_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:3333/equipment?companyId=$COMPANY_ID" \
  | jq -r '.equipments[] | select(.tag=="TEST-001") | .id')
echo "EQ_ID=$EQ_ID"

curl -s -X PUT http://localhost:3333/equipment/multi \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "equipments":[
      {"equipmentId":"'"$EQ_ID"'","name":"Renomeado via editMany"}
    ]
  }'
# Esperado: 200, NÃO 500
```

- [ ] Retornou 200
- [ ] `name` do equipamento mudou no `GET /equipment/single/$EQ_ID`

---

### A.4 Fase 0 — `EquipmentModelService.create` reparado

```bash
# Pegue um equipmentTypeId
ET_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment-type | jq -r '.equipmentTypes[0].id')

curl -s -X POST http://localhost:3333/equipment-model/single \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name":"Modelo de Teste curl",
    "equipmentTypeId":"'"$ET_ID"'",
    "photos":[]
  }'
# Esperado: 200, NÃO 500
```

- [ ] Retornou 200
- [ ] Modelo aparece em `GET /equipment-model`

---

### A.5 Fase 0 — `EquipmentModelService.editMany` reparado

```bash
# Pegue o ID do modelo criado em A.4
MODEL_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment-model \
  | jq -r '.equipmentModels[] | select(.name=="Modelo de Teste curl") | .id')

curl -s -X PUT http://localhost:3333/equipment-model/multi \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "equipmentModels":[
      {"equipmentId":"'"$MODEL_ID"'","name":"Modelo Renomeado"}
    ]
  }'
# Esperado: 200, NÃO 500
```

- [ ] Retornou 200

---

### A.6 Fase 0 — `materialType` PUT e DELETE adicionados

```bash
# Criar um materialType
curl -s -X POST http://localhost:3333/material-type/single \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Tipo Teste"}'

# Pegar o id
MT_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/material-type \
  | jq -r '.materialTypes[] | select(.name=="Tipo Teste") | .id')

# PUT — antes não existia
curl -s -X PUT "http://localhost:3333/material-type/single/$MT_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Tipo Editado"}'
# Esperado: 200

# DELETE — antes não existia
curl -s -X DELETE "http://localhost:3333/material-type?materialTypes=$MT_ID" \
  -H "Authorization: Bearer $TOKEN"
# Esperado: 200
```

- [ ] PUT funciona
- [ ] DELETE funciona

---

### A.7 Novo endpoint — `GET /equipment-model/single/:id`

Antes inexistia; edit no admin carregava lista inteira.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:3333/equipment-model/single/$MODEL_ID" \
  | jq '.equipmentModel | {id, name, equipmentTypeId, sets, materials, photos}'
# Esperado: objeto completo com sets/subsets/cips/cipModelServices populados
```

- [ ] Retornou objeto com `equipmentModel.id`, `name`, e relacionamentos
- [ ] `404` ao chamar com UUID inválido

---

### A.8 Templates XLSX para download

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment-model/template -o template-modelo.xlsx
file template-modelo.xlsx
# Esperado: "Microsoft Excel 2007+" ou similar

curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment/template -o template-equipamento.xlsx
file template-equipamento.xlsx
```

- [ ] Arquivos baixados são XLSX válidos (abre no Excel/LibreOffice)
- [ ] Template tem 4 abas: Modelos, Estrutura, Materiais, Servicos
- [ ] Dropdowns funcionam (UUIDs aparecem como `Nome [ID: xxx]`)

---

### A.9 Criação completa com árvore (caminho mais complexo)

Validação do `EquipmentModelService.create` com sets/subsets/cips/services aninhados — replica o que o ModelForm faz no admin.

```bash
# Pegue os IDs necessários:
ET_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment-type | jq -r '.equipmentTypes[0].id')
SVC_MODEL_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/service-model | jq -r '.serviceModels[0].id')

curl -s -X POST http://localhost:3333/equipment-model/single \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "$(cat <<EOF
{
  "name":"Modelo Completo Curl",
  "equipmentTypeId":"$ET_ID",
  "photos":[],
  "sets":{
    "sets":[{
      "id":"tmp-set-1",
      "name":"Conjunto A",
      "code":"01",
      "position":"1",
      "subSets":[{
        "id":"tmp-sub-1",
        "name":"Subconjunto A1",
        "code":"01",
        "position":"1",
        "cips":[{
          "id":"tmp-cip-1",
          "name":"CIP A1.1",
          "code":"01",
          "position":"1"
        }]
      }]
    }]
  },
  "services":[
    {
      "cipModelId":"tmp-cip-1",
      "serviceModelId":"$SVC_MODEL_ID"
    }
  ]
}
EOF
)"
# Esperado: 200/201

# Verificar persistência:
LAST_ID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/equipment-model \
  | jq -r '.equipmentModels[] | select(.name=="Modelo Completo Curl") | .id')

curl -s -H "Authorization: Bearer $TOKEN" \
  "http://localhost:3333/equipment-model/single/$LAST_ID" \
  | jq '.equipmentModel | {sets: .sets|length, subsets: [.sets[].subsets|length], cips: [.sets[].subsets[].cips|length], services: [.sets[].subsets[].cips[].cipModelServices|length]}'
# Esperado: 1 set, 1 subset, 1 cip, 1 service (todos persistidos)
```

- [ ] Modelo criado com a árvore completa
- [ ] `cipModelServices` aparece dentro do cip correto (linkagem por tempId funcionou no servidor)

---

### A.10 CRUD de lookups básico (spot-check)

Teste 1 dos 30 lookups via `/parametros`. Se este funciona, padrão deve funcionar pros outros (mesmo controller pattern).

```bash
# Criar
curl -s -X POST http://localhost:3333/priority/single \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Prioridade Curl Test"}'

# Listar
PID=$(curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:3333/priority \
  | jq -r '.priorities[] | select(.name=="Prioridade Curl Test") | .id')

# Editar
curl -s -X PUT "http://localhost:3333/priority/single/$PID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Prioridade Editada"}'

# Deletar
curl -s -X DELETE "http://localhost:3333/priority?priorities=$PID" \
  -H "Authorization: Bearer $TOKEN"
```

- [ ] Cria, edita, deleta — todas retornam 200/201
- [ ] Após delete, registro some do GET

---

### A.11 Resumo: tabela do que pode ser automatizado

| Validação | Curl | Browser |
|---|---|---|
| Endpoints reparados (Fase 0) | ✅ A.2–A.6 | — |
| Novo endpoint findOne (Fase 7 fix) | ✅ A.7 | — |
| Template download | ✅ A.8 | — |
| Create com árvore aninhada | ✅ A.9 | — |
| CRUD lookups | ✅ A.10 | — |
| Validações de body (Zod/class-validator) | ✅ envie payloads ruins | — |
| Multi-tenancy (companyScoped) | ✅ A.2, A.3 | ✅ trocar empresa |
| Renderização de UI | — | ✅ |
| Acordeões, árvore expand/collapse | — | ✅ |
| PhotoUpload (multipart `/file`) | ⚠️ parcial | ✅ recomendado |
| Parser XLSX (acontece no cliente) | — | ✅ |
| Auto-atribuição de accessLevel | ⚠️ no payload | ✅ no form |
| EntitySelect "Criar novo" inline | — | ✅ |
| LookupContext refetch propagation | — | ✅ |
| Navegação (`/estrutura` → criar com setorId) | — | ✅ |

---

## B. Testes que precisam de navegador (UI)

Ordem sugerida: do mais simples ao mais complexo.

### B.1 Smoke test — todas as páginas carregam

Abra cada URL e confirme que carrega sem console.error:

- [ ] `/` (dashboard — mock, OK ter)
- [ ] `/parametros` — sidebar de 4 categorias visível
- [ ] `/areas` — lista
- [ ] `/setores` — lista
- [ ] `/areas-modelo`
- [ ] `/setores-modelo`
- [ ] `/usuarios` — workers + admins (super admin)
- [ ] `/materiais` — lista real (não mock)
- [ ] `/servicos`
- [ ] `/servicos-modelo`
- [ ] `/modelos`
- [ ] `/modelos/criar`
- [ ] `/equipamentos`
- [ ] `/equipamentos/criar`
- [ ] `/estrutura`

### B.2 LookupContext — comportamento esperado

Em `/parametros`:
- [ ] Ao clicar numa categoria pela 1ª vez, GET é disparado (verificar DevTools → Network)
- [ ] Ao clicar de novo na mesma categoria, **NÃO** dispara GET (cache)
- [ ] Trocar de empresa (super admin) **invalida** lookups company-scoped (`team`, `toolkit`, `cost-center`)

### B.3 EntitySelect — criação inline

Em `/materiais/criar`:
- [ ] Abrir dropdown "Fabricante" → digitar nome novo → "Criar novo fabricante" → cria via POST
- [ ] Após criar, novo fabricante aparece selecionado
- [ ] Voltar a abrir o dropdown → ver fabricante novo na lista

### B.4 Worker completo (Fase 4)

Em `/usuarios`:
- [ ] Criar worker com TODOS os campos (incluindo accessLevelId e workerRoleIds)
- [ ] Criar worker **sem** escolher accessLevelId → confirmar que API criou com auto-atribuição (consultar DB ou GET /workers)
- [ ] Editar worker existente → todos os campos pré-preenchem

### B.5 Materiais (Fase 5)

Em `/materiais`:
- [ ] Criar material só com `name`
- [ ] Criar material completo com 27 campos
- [ ] Coluna "Status" mostra: `Abaixo do mínimo` (current < min), `Acima do máximo` (current > max), `OK` (entre)

### B.6 Equipment Model — fluxo completo (Fase 7)

Em `/modelos/criar`:
- [ ] Submit com só nome + tipo de equipamento → cria
- [ ] Preencher 7 acordeões → submit → cria
- [ ] **Estrutura:** criar 2 conjuntos, cada um com 2 subconjuntos, cada subconjunto com 2 CIPs, cada CIP com 2 serviços
- [ ] Após criar, ir em `/modelos/[id]/editar` → tudo carregado (incluindo tree)
- [ ] **Network tab:** confirma `GET /equipment-model/single/{id}` (não mais GET na lista inteira)

### B.7 Equipment — fluxo completo (Fase 8)

Em `/equipamentos/criar`:
- [ ] TAG e Setor obrigatórios — botão "Criar" desabilitado sem eles
- [ ] "Usar Modelo" → seleciona modelo existente → campos pré-preenchidos exceto tag/sector/costCenter
- [ ] Editar equipamento existente: services dentro de CIPs preservados se não tocados

### B.8 Estrutura (Fase 9)

Em `/estrutura`:
- [ ] Tree carrega áreas + setores + equipamentos
- [ ] "Nova Área" → modal → cria → aparece na tree
- [ ] Hover numa área → botão "+Setor" aparece → cria → aparece aninhado
- [ ] "+Equipamento" num setor → navega para `/equipamentos/criar?sectorId=...`
- [ ] No form de criar, o Setor já vem selecionado
- [ ] "Expandir tudo" / "Colapsar tudo" funcionam

### B.9 PhotoUpload (Fase 10)

Em `/modelos/criar`:
- [ ] Clicar em "Adicionar foto" → file picker abre
- [ ] Selecionar 3 imagens → upload sequencial com loading
- [ ] Thumbnails aparecem
- [ ] Hover → botão X remove
- [ ] Toast confirma sucesso
- [ ] Network tab: 3 POSTs para `/file`, cada um retorna `{ url, fullUrl }`

### B.10 XLSX import (último adicionado)

Em `/modelos`:
- [ ] Clicar "Baixar Template" → arquivo `modelos_equipamento.xlsx` baixado
- [ ] Abrir no Excel/LibreOffice → preencher 2 modelos completos (com Estrutura, Materiais, Servicos)
- [ ] Clicar "Importar Planilha" → escolher o arquivo
- [ ] Toast confirma `2 modelo(s) importado(s)`
- [ ] Lista recarrega e mostra os 2 novos
- [ ] Abrir 1 deles em `/modelos/[id]/editar` → árvore correta

Mesmo fluxo em `/equipamentos` (deve usar template diferente).

### B.11 Cross-cutting

- [ ] Logout (avatar → Sair) → redireciona para `/login`
- [ ] Token expirado → re-login funciona
- [ ] Super admin: dropdown de empresa no topo → trocar empresa → todas as listas company-scoped recarregam
- [ ] Admin de empresa: não vê dropdown de empresa
- [ ] Sidebar colapsado: ícones com tooltip, sticky footer continua alinhado

### B.12 Integração mobile ↔ web (se possível testar)

- [ ] Criar equipamento no app mobile (offline) → ligar internet → sync → ver no web
- [ ] Criar modelo no web → app mobile sincroniza → ver no app
- [ ] Editar mesmo equipamento simultaneamente → LWW resolve sem corrupção

---

## C. Ordem sugerida de execução

**Hora 1 (curl, rápido):**
1. Setup (0.1, 0.2)
2. Todos os curls A.1–A.11

**Hora 2 (navegador, smoke + crítico):**
3. B.1 (smoke de todas as páginas)
4. B.4, B.5, B.6 (Worker, Material, Modelo — fluxos principais)
5. B.7 (Equipment, depende de modelos da B.6)

**Hora 3 (navegador, polimento):**
6. B.2, B.3 (LookupContext, EntitySelect)
7. B.8 (Estrutura)
8. B.9 (PhotoUpload)
9. B.10 (XLSX)

**Hora 4 (opcional):**
10. B.11 (Cross-cutting)
11. B.12 (Mobile↔web)

---

## D. O que fazer com bugs encontrados

1. **Anote o cenário exato** (URL, payload, output, console error)
2. **Categorize:**
   - Bug funcional (não funciona) → corrigir imediato
   - Bug visual (UI estranha) → backlog
   - Performance (lento) → backlog se >2s, imediato se trava
   - Faltando feature → discutir com Gilson se entra no escopo

3. **Voltar pra mim** com:
   - URL/endpoint testado
   - Payload enviado
   - Resposta recebida
   - O que era esperado

---

## E. Notas técnicas

- **`POST /file` é `@IsPublic()`** — funciona sem token (questão de segurança a fechar em produção).
- **API roda em :3333**, admin web em :3000 (Next padrão).
- **Sem CORS** configurado para domínios externos — se hospedar em domínios diferentes, configurar `nestjs/core` CORS.
- **Auto-atribuição de accessLevel** acontece **no cliente** (lógica em `create-worker-dialog.tsx`) — se o usuário escolher manualmente, vai aquele; se deixar vazio, o cliente escolhe baseado nos lookups carregados e envia.
- **XLSX é parseado no cliente** (sem chamada server-side de import) — vantagem: rapidez e validação visual; desvantagem: usuários sem boa máquina podem ter lentidão com planilhas grandes (>500 linhas).
