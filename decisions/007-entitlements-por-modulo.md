# ADR 007 — Controle de Acesso por Módulo Contratado (Entitlements)

**Status:** Aceita

## Contexto

O sistema é comercializado por módulos: cada empresa cliente contrata um
subconjunto de funcionalidades (cadastros, planejamento, ordens de serviço,
treinamentos, análise de óleo, etc.). É necessário que uma empresa tenha acesso
**apenas** ao que contratou — e que esse limite seja confiável, não apenas
estético.

A infraestrutura de dados já existia (`CompanyEntitlement`, `EntitlementService`,
o decorator `@RequiresModule` e o `EntitlementGuard`), mas a aplicação era
parcial: apenas dois controllers (treinamentos e análise de óleo) eram travados
no servidor, e o restante do controle vivia só no menu do painel web. Acesso por
URL direta ou chamada de API contornava o limite.

## Decisão

Tratar o **backend como fonte de verdade** do controle de acesso por módulo, com
o frontend apenas refletindo o estado para fins de experiência de uso.

1. Registrar o `EntitlementGuard` como **guard global** (`APP_GUARD`), executado
   após o `AuthGuard` (que popula `request.companyId` para admin e worker). O
   guard é no-op onde não há `@RequiresModule`.
2. Aplicar `@RequiresModule(CompanyModule.X)` em todos os controllers que
   pertencem a um módulo (cadastros, planejamento, ordens de serviço, dashboard,
   treinamentos e análise de óleo — incluindo as rotas consumidas pelo app do
   worker).
3. Incluir os `modules` habilitados na resposta de login do worker, para o app
   decidir o que exibir sem uma chamada adicional.
4. No frontend, esconder o que não está contratado e tolerar `403`:
   - **inova-adm:** menu lateral filtrado + `ModuleRouteGuard` para acesso por
     URL direta.
   - **inova-worker-app** e **inova-app:** atalhos/telas condicionados a
     `hasModule(...)`.

## Itens deliberadamente fora do gate

- **Lookups / parâmetros** (priority, manufacturer, worker-role, etc.) — dados
  de referência transversais, usados por vários módulos. Travá-los criaria
  dependências quebradas; o painel já não os exibe sem `CADASTROS`.
- **Infraestrutura** — autenticação, empresas, usuários, `/file`, `/sync`, APK
  e CMS.
- **Leituras de referência do worker** (`work-instruction/worker/me`,
  `service-problem-reason/worker/me`) — read-only durante a execução.
- **`ANOMALIAS`** não tem controller dedicado no backend; o módulo é refletido
  apenas no frontend até existir uma API própria.

## Consequências

### Positivas

- Uma empresa só acessa, de fato, os módulos contratados — em qualquer canal
  (painel, app, chamada direta de API).
- O ponto de verdade é único (guard global + decorator declarativo por
  controller), fácil de auditar.
- O app do worker recebe os módulos no login, sem chamada extra.

### Negativas / limitações

- Mudanças de contrato só refletem nos apps no **próximo login** (os módulos são
  lidos no login). O backend, porém, aplica a mudança imediatamente.
- `ANOMALIAS` fica sem trava de servidor enquanto não houver controller próprio.
- O frontend repete o conhecimento de "qual rota pertence a qual módulo" (menu e
  `ModuleRouteGuard`), que precisa ser mantido junto com novas rotas.

## Regras de comportamento

- **Super admin** (`companyId === 'admin'`) ignora o gate.
- Empresa **sem registros** em `company_entitlements` é tratada como **todos os
  módulos habilitados** (retrocompatibilidade).

## Validação

- Verificação automatizada por cenário (admin e worker; empresa com módulos
  parciais vs. completos; super admin) confirmando `200` no contratado e `403`
  no não contratado.
- Verificação no painel web: o menu reflete os módulos contratados e o acesso
  por URL direta a módulo ausente é redirecionado.

## Referências

- Conceito e detalhes: [overview/modulos-contratados.md](../overview/modulos-contratados.md)
- API: [systems/api.md](../systems/api.md)
