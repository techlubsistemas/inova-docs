# inova-adm

Painel desktop de cadastro, planejamento e relatórios.

**Repo:** [github.com/techlubsistemas/inova-adm](https://github.com/techlubsistemas/inova-adm)

## Stack

- **Framework:** Next.js 16 (App Router) + React 19
- **Linguagem:** TypeScript 5
- **UI:** Tailwind CSS 4 + Radix UI + lucide-react
- **Forms:** react-hook-form 7 + Zod 3
- **HTTP:** Axios via `ApiContext`
- **State:** Context API (LookupContext, CompanyContext, AuthContext)
- **Auth:** JWT via cookie (`next-client-cookies`)
- **XLSX:** lib `xlsx` (parsing client-side)
- **E2E:** Playwright

## Rotas principais

### Operação

| Rota | O que faz |
|---|---|
| `/` | Dashboard (KPIs ainda mock) |
| `/estrutura` | Tree view Empresa → Área → Setor → Equipamento com quick create |
| `/equipamentos` | Lista + filtros + busca |
| `/equipamentos/criar` | Form de criação com 7 acordeões + árvore Set→Subset→CIP→Service + "Usar Modelo" + XLSX import |
| `/equipamentos/[id]` | Detalhe com abas (Visão Geral, Estrutura, Parâmetros, Histórico) + botão Editar |
| `/equipamentos/[id]/editar` | Form de edição (mesmo da criação) |
| `/modelos` | Lista de modelos de equipamento + XLSX import |
| `/modelos/criar`, `/modelos/[id]/editar` | Form com 7 acordeões + árvore |
| `/areas`, `/setores` | CRUD organizacional com auto-position |
| `/areas-modelo`, `/setores-modelo` | Templates globais (acessíveis via URL, não no sidebar) |
| `/materiais` | Lista + dialog de create/edit com 27 campos em 4 seções |
| `/servicos`, `/servicos-modelo` | CRUD com toggle `periodCountFromLastExecution` (modelos) |

### Planejamento

| Rota | O que faz |
|---|---|
| `/planejamento` | Calendário avançado (dia/semana/mês/ano) + rotas |
| `/programacao` | Visualização de OS programadas |
| `/ordens-servico` | Lista de OS |
| `/anomalias` | Solicitações de serviço com fluxo de status |

### Admin

| Rota | O que faz |
|---|---|
| `/usuarios` | Workers + Administradores (cria + reissue temp password) |
| `/parametros` | CRUD genérico de 30 lookups (priority, manufacturer, etc.) |
| `/empresas` | Gestão de empresas e **módulos contratados** por empresa (super admin only) |
| `/treinamentos` | Treinamentos operacionais obrigatórios por função |
| `/academia` | Catálogo, conteúdo, público e analytics da Academia Inova |
| `/analise-oleo/s360` | Resultados laboratoriais e mapeamento obra → empresa |
| `/configuracoes` | UI estática (sem handlers reais) |
| `/apk-manager` | Upload de APK (super admin only) |

O menu lateral e o acesso às rotas refletem os **módulos contratados** da empresa
(ver "Controle de acesso por módulo" abaixo).

## Arquitetura de contexts

```
AuthProvider
  ApiContextProvider
    CompanyProvider
      EntitlementProvider
        LookupProvider
          {children}
```

| Context | Responsabilidade |
|---|---|
| `AuthContext` | Token + signIn/signOut |
| `ApiContext` | `GetAPI`, `PostAPI`, `PutAPI`, `PatchAPI`, `DeleteAPI` (axios wrappers) |
| `CompanyContext` | Multi-tenancy. `selectedCompanyId`, `isSuperAdmin`, `effectiveCompanyId` |
| `EntitlementContext` | Módulos contratados. Busca `GET /entitlement/me` e expõe `hasModule(m)` |
| `LookupContext` | Registry central de 34 lookups com lazy fetch + cache por (key, companyId). Expõe `useLookup(key)` |

## Controle de acesso por módulo

O painel reflete os **módulos contratados** da empresa (ver
[overview/modulos-contratados.md](../overview/modulos-contratados.md)):

- O **menu lateral** oculta itens cujo módulo não está contratado.
- O **`ModuleRouteGuard`** (no layout do dashboard) bloqueia o acesso por URL
  direta a uma rota de módulo não contratado e redireciona para a primeira rota
  disponível.
- O item **Dashboard** está associado ao módulo `DASHBOARD`.

A trava efetiva é do backend (`403`); aqui é experiência de uso.

## Componentes-chave

- **`<EntitySelect>`** — Select que consome LookupContext, suporta criação inline (POST `/:lookup/single`)
- **`<AccordionSection>`** — bloco colapsável para forms grandes
- **`<ModelForm>`** — form genérico para Equipment Model E Equipment (via prop `mode`)
- **`<StructureSection>`** — árvore aninhada Set→Subset→CIP→Service com CRUD em cada nível
- **`<PhotoUpload>`** — múltiplas imagens via POST `/file`
- **`<MaterialFormDialog>`** — 27 campos em 4 seções
- **`<XlsxImportButton>`** — download template + upload + parse cliente + POST `/multi`

## Padrões de código

### Fetch padrão (lista)

```typescript
const fetchX = useCallback(async () => {
  const url = isSuperAdmin && selectedCompanyId
    ? `/equipment?companyId=${selectedCompanyId}`
    : "/equipment";
  const res = await GetAPI(url, true);
  if (res.status === 200) {
    setX(res.body?.equipments ?? []);
  }
}, [GetAPI, isSuperAdmin, selectedCompanyId]);

useEffect(() => { fetchX(); }, [fetchX]);
```

### Form padrão (Zod + react-hook-form)

```typescript
const schema = z.object({ name: z.string().min(1) });
const { control, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema)
});
```

Forms grandes (Equipment, Material) usam state local em vez de
react-hook-form porque a árvore aninhada complica `Controller`.

## Como subir local

```bash
git clone https://github.com/techlubsistemas/inova-adm
cd inova-adm
npm install
cp .env.example .env.local  # NEXT_PUBLIC_API_URL=http://localhost:3333
npm run dev   # :3000
```

## Testes E2E (Playwright)

22 testes em `e2e/`:

```bash
E2E_EMAIL=admin@alpha.com E2E_PASSWORD='Senha@123' npm run test:e2e
```

Cobertura:
- Smoke das 15 rotas autenticadas
- CRUD lookup (`/parametros`)
- Worker create (com auto-attribution de accessLevel)
- Material create
- Modelo: criar mínimo + interação de estrutura
- Equipment: criar com TAG + Setor + Tipo
- Estrutura: quick create de Área

## Decisões arquiteturais relevantes

- [002 — Portar cadastros do mobile para o web](../decisions/002-portar-cadastros-para-web.md)
