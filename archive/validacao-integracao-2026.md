# Checklist de validação — integração inova-admin-api → inova-api

> Validação end-to-end após a unificação do backend e cutover dos frontends.
> Marque `[x]` ao validar cada item. Use o campo **Notas** para registrar problemas.

---

## 0. Pré-flight

- [x] Postgres rodando em `localhost:5433` (container Docker)
- [x] `inova-api` rodando em `http://localhost:3333` (`npm run start:dev`)
- [x] `inova-admin` rodando em `http://localhost:3001` (`npm run dev`)
- [x] `inova-institutional` rodando em `http://localhost:3000` (`npm run dev`)
- [x] Nenhum erro vermelho nos terminais ao subir os 3 serviços
- [x] Seed rodado pelo menos uma vez (`npx ts-node prisma/seed.ts` no `inova-api`) — sem erros

**Notas:**

---

## 1. Health do backend

- [x] `GET http://localhost:3333/cms/health` → 200, retorna `{ ok: true, service, timestamp }`
- [x] `GET http://localhost:3333/cms/health/db` → 200, retorna `{ ok: true, db: "up" }`

**Notas:**

---

## 2. Login do admin

- [x] Acessar `http://localhost:3001` — deve redirecionar para a tela de login
- [x] Login com `cms@inova.com` / `inova123` (credenciais do seed)
- [x] Após login, redireciona para `/dashboard`
- [x] Topbar mostra "CMS Admin" e o email correto
- [x] DevTools → Application → Cookies: cookie `inova_admin_token` presente
- [x] Botão "Sair" funciona e remove o cookie

**Notas:**

---

## 3. Home do dashboard (`/dashboard`)

- [x] Os 4 cards exibem números reais (não placeholder `—` em todos)
- [x] "Cases publicados" e "Artigos publicados" batem com a quantidade real no banco
- [x] Clicar nos cards leva para a listagem correspondente (`/dashboard/leads`, `/dashboard/analytics`, etc.)
- [x] Painel "Últimos leads" mostra 5 leads OU mensagem "Nenhum lead ainda"
- [x] Painel "Cases editados recentemente" mostra 5 cases mais recentes
- [x] Clicar em um case do painel abre a tela de edição
- [x] Painel antigo "Próximas fases" **NÃO** aparece mais

**Notas:**

---

## 4. CRUD — Cases

- [x] `/dashboard/cases` lista os cases (mínimo 3 do seed)
- [x] Criar novo case via `/dashboard/cases/novo` — salva e aparece na listagem
- [x] Editar um case existente — alterações persistem após refresh
- [x] Excluir um case — some da listagem
- [ ] Filtro/ordenação (se houver) funciona

**Notas:**

---

## 5. CRUD — Artigos

- [x] `/dashboard/articles` lista os artigos (mínimo 16 do seed)
- [x] Filtro por categoria funciona
- [x] Criar novo artigo — salva e aparece na listagem
- [x] Editar artigo existente — persistência OK
- [x] Excluir artigo — some

**Notas:**

---

## 6. CRUD — Glossário

- [x] `/dashboard/glossario` lista os termos (mínimo 12 do seed)
- [x] Criar novo termo — salva e aparece
- [x] Editar termo — persistência OK
- [x] Excluir termo — some

**Notas:**

---

## 7. CRUD — Setores (Indústrias)

- [x] `/dashboard/setores` lista os setores (mínimo 6 do seed)
- [x] Criar novo setor — salva e aparece
- [x] Editar setor — persistência OK
- [x] Excluir setor — some

**Notas:**

---

## 8. Materiais

- [?] `/dashboard/materiais` carrega sem erro (pode estar vazia, é OK)
- [?] Se houver materiais, listagem funciona

**Notas:**

*Anotações:* "Biblioteca de PDFs disponíveis para download no site público. Upload na Fase 4.", "Na Fase 4 você vai subir PDFs aqui e eles vão aparecer em /materiais no site.", "Upload de PDF (max 10MB), gestão de categorias, opção de exigir email para download (lead capture).". Não sei se foi feito mas não foi atualizado aqui; mas pelo o que eu vi, a página "/materiais" não existe na LP, então talvez faça sentido apenas remover? Verifique no histórico de commits se em algum momento isso existiu de fato ou não.

---

## 9. Conteúdo da home (`/dashboard/conteudo/home`)

- [x] Página carrega com 7 cards de seção: hero, authority, results, projects_highlight, cta_cards, testimonials, team_partners
- [x] Cada card mostra o JSON formatado no textarea
- [x] Editar o JSON de qualquer seção e clicar "Salvar" → mensagem verde "Salvo. As mudanças aparecem no site..."
- [x] Clicar "Reverter" desfaz alterações não salvas
- [x] Inserir JSON inválido (faltar uma chave): mensagem vermelha "JSON inválido"

**Notas:**

---

## 10. Footer (`/dashboard/conteudo/footer`)

- [?] Página NÃO mostra mais "ComingSoon"
- [?] Aparece editor de JSON (textarea) com o conteúdo atual
- [?] Edição salva sem erro
- [?] Texto descritivo lista os campos esperados (`brand`, `columns`, `contact`, `socials`)

**Notas:**

*Anotações:* "Fase 3
Editor do footer com forms para email/telefone/endereço, gerenciar colunas de links e redes sociais." Ainda não é possível editar o conteúdo dos campos.

---

## 11. SEO por página (`/dashboard/conteudo/seo`)

- [x] Página lista metadados por rota (mínimo 9 do seed)
- [?] Editar title/description de uma rota — persiste

**Notas:**

*Anotações:* A edição persistiu, mas não foi aplicada à LP.

---

## 12. Leads (`/dashboard/leads`)

- [x] Página carrega (pode estar vazia inicialmente)
- [x] Após submeter um lead pela LP (item 17 abaixo), o lead aparece aqui
- [x] Mudar status de um lead (`novo` → `contatado` etc.) persiste após refresh

**Notas:**

---

## 13. Analytics (`/dashboard/analytics`)

- [x] Página carrega sem erro
- [x] Mostra contadores (pageViews, events, leads)
- [x] Contadores incrementam após navegar na LP (item 16) e clicar em cards (itens 19-20)

**Notas:**

---

## 14. Calculadora (config) (`/dashboard/calculadora`)

- [x] Página carrega o config do banco (multiplicadores, defaults, etc.)
- [x] Visualização não dá erro

**Notas:**

*Anotações:* "Fase 4
Editar multiplicadores/defaults por setor, textos das etapas (copy), preview ao vivo do cálculo enquanto edita, e migrar o gate para Nome+Tel+Email obrigatórios." Não é possível editar nenhum dado.

---

## 15. Minha conta (`/dashboard/conta`)

- [x] Página carrega
- [x] Trocar senha (senha atual: `inova123`, nova senha qualquer ≥ 6 chars)
- [x] Logout e relogin com a nova senha funciona
- [x] **REVERTER:** trocar de volta para `inova123` (ou anotar a nova) antes de continuar

**Notas (nova senha se aplicável):**

---

## 16. Home da LP institucional (`http://localhost:3000`)

- [x] Página renderiza sem console errors graves
- [x] **Hero**: título, subtítulo, CTAs e stats refletem o que está no banco (key `hero`). Tente alterar via admin e refresh.
- [x] **Authority**: 6 pilares + eyebrow/title vêm do banco. Tente editar e ver refletir.
- [x] **Results**: cards de soluções carregam
- [x] **Projects**: case em destaque + KPI flutuante (vem do primeiro item de `kpis`)
- [x] **CTA**: 2 cards de caminho carregam
- [x] **Testimonials**: milestones carregam
- [x] **Team**: logo wall carrega
- [x] **Footer**: links, contato e socials (se houver no JSON) renderizam
- [x] Nenhum bloco caiu em fallback indevido (texto chumbado "Engenharia técnica de campo, não consultoria de slide", etc. quando o banco tem outro valor)

**Notas:**

---

## 17. Calculadora pública (`http://localhost:3000/calculadora`)

- [x] Steps avançam preenchendo os campos
- [x] Gate (nome/email/telefone) bloqueia avanço se algum estiver vazio/inválido
- [x] Após preencher o gate, ao avançar: lead é criado no banco
- [x] Verificar no `/dashboard/leads` (item 12) que o lead apareceu com os dados corretos
- [x] DevTools → Network: chamada `POST /cms/public/leads` retornou 201

**Notas:**

---

## 18. Listagens públicas da LP

- [x] `/blog` lista 16 artigos (vindos do seed do institutional)
- [x] Filtros de categoria do blog funcionam
- [x] `/cases` lista os cases
- [x] `/industrias` lista os 6 setores
- [x] `/glossario` lista os 12 termos
- [x] Clicar em um artigo abre detalhe sem erro
- [x] Clicar em um case abre detalhe sem erro
- [x] Clicar em um setor abre detalhe (com cases relacionados)
- [x] Clicar em um termo do glossário abre detalhe

**Notas:**

---

## 19. Tracking — pageview

- [x] DevTools → Network do navegador, navegando entre páginas da LP: cada navegação dispara `POST /cms/tracking/pageview`
- [x] Resposta 201 (ou 204)
- [x] No admin, `/dashboard/analytics` (item 13), contador `pageViews` aumenta após navegar

**Notas:**

---

## 20. Tracking — events (NOVO)

- [x] Clicar num card de **artigo** na `/blog` → DevTools mostra `POST /cms/tracking/event` com `eventName: "article_open"`
- [x] Clicar num card de **case** na `/cases` → idem com `eventName: "case_open"`
- [x] Concluir o gate da **calculadora** (item 17) → idem com `eventName: "lead_submit"`
- [x] Contador `events` no `/dashboard/analytics` aumenta

**Notas:**

---

## 21. Integração CMS → LP (fluxo end-to-end)

Fluxo crítico: editor edita no admin, visitante vê na LP.

- [x] Editar texto do hero no admin (`/dashboard/conteudo/home`)
- [x] Salvar
- [x] Refresh em `http://localhost:3000` (dev, cache 0) — texto novo aparece imediatamente
- [x] Mesma coisa com authority/footer
- [x] Criar um novo case no admin
- [x] Acessar `/cases` na LP — case novo aparece na listagem
- [x] Criar um novo artigo no admin
- [x] Acessar `/blog` — artigo novo aparece

**Notas:**

---

## 22. Erros de auth (negativos)

- [ ] Logout no admin
- [ ] Tentar acessar `/dashboard/cases` diretamente — deve redirecionar para login (ou mostrar erro de auth)
- [ ] Login com senha errada — mensagem de erro clara, não loga
- [ ] Login com email inexistente — mesma coisa

**Notas:**

---

## 23. Robustez do backend

- [ ] Derrubar a API (`Ctrl+C` no terminal do `inova-api`)
- [ ] No admin, tentar carregar `/dashboard/cases` — deve mostrar erro de rede (sem crash da UI)
- [ ] Na LP, refresh em `/` — deve renderizar com **fallbacks** dos componentes (porque `getFlatSetting` retorna `null` em erro)
- [ ] Subir a API novamente
- [ ] Tudo volta a funcionar sem precisar reiniciar admin/LP

**Notas:**

---

## 24. Limpeza / paridade com o admin-api antigo

- [ ] Subir o `inova-admin-api` antigo (porta 3344) NÃO é mais necessário — nenhum frontend depende dele
- [ ] Variáveis de ambiente:
  - [ ] `inova-admin/.env`: `NEXT_PUBLIC_API_URL=http://localhost:3333`
  - [ ] `inova-institutional/.env`: `NEXT_PUBLIC_INOVA_API_URL=http://localhost:3333`

**Notas:**

---

## ✅ Conclusão

- [ ] Todos os itens acima passaram (ou falhas foram anotadas e corrigidas)
- [ ] Sistema pronto para deploy em homolog/produção
- [ ] OK para arquivar o repositório `inova-admin-api` (Etapa 7)

**Resumo final:**
