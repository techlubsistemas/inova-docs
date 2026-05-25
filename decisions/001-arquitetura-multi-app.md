# ADR 001 — Arquitetura Multi-Aplicação

**Status:** Aceita (já implementada)
**Data da decisão:** Histórica (anterior ao registro de ADRs)

## Contexto

O Inova precisa atender múltiplas personas com fluxos de trabalho muito
distintos: gestores administrativos, operadores de cadastro em campo, workers
de execução, clientes finais consumindo relatórios.

## Decisão

Dividir o sistema em **7 aplicações independentes**, todas consumindo a mesma
API backend, em vez de fazer um único monolito com múltiplas views.

| App | Persona |
|---|---|
| inova-api | (backend — sem UI) |
| inova-adm | Admin de empresa |
| inova-app | Operador em campo (tablet) |
| inova-worker-app | Worker (celular) |
| inova-portal | Cliente final |
| inova-institutional | Visitante do site |
| inova-admin | Editor de conteúdo |

## Consequências

### Positivas

- Cada app pode evoluir com seu próprio ritmo
- Stack mais adequada por contexto (RN para mobile, Next.js para web, Astro para SEO)
- UX dedicada por persona (sem compromissos)
- Deploy independente por app
- Falha de um app não derruba os outros

### Negativas

- 7 repos pra manter, atualizar deps, vigiar segurança
- Documentação cruzada complexa (anti-pattern de cópias detectado e corrigido em ADR-007)
- Mais infraestrutura (CDN, hosting, builds)
- Mais auth tokens diferentes (admin, worker, cms)

## Alternativas consideradas

- **Monolito Next.js com múltiplas rotas por persona** — descartada porque RN para mobile não cabia
- **Two apps (admin + worker)** — não acomodaria casos como o portal de relatórios
