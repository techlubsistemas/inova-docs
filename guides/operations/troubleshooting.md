# Troubleshooting Operacional

Soluções para problemas comuns em produção e desenvolvimento.

## Backend (inova-api)

### "companyId inválido: admin"

**Causa:** super admin tentou criar/editar entidade company-scoped sem
selecionar empresa.

**Solução cliente:** no painel admin, escolher empresa no dropdown do header.

**Solução servidor:** o controller deve seguir o pattern:
```typescript
const finalCompanyId = jwtCompanyId === 'admin' ? bodyCompanyId : jwtCompanyId;
if (!finalCompanyId || finalCompanyId === 'admin') {
  throw new BadRequestException('Empresa obrigatória.');
}
```

### Worker create retorna 500

**Causa mais comum:** CPF duplicado (UNIQUE constraint).

**Validação:**
```sql
SELECT cpf, COUNT(*) FROM workers GROUP BY cpf HAVING COUNT(*) > 1;
```

**Solução:** apagar o duplicado ou usar CPF único.

### Migrations não aplicam

**Causa:** divergência entre `schema.prisma` e estado do banco.

**Solução:**
```bash
# Em produção:
npx prisma migrate deploy

# Em DEV se travou:
npx prisma migrate dev --create-only
# revisar SQL gerado, depois:
npx prisma migrate dev
```

Nunca usar `--force` em produção sem backup.

### Timeout em queries

**Causa:** queries com `include` de árvore profunda (equipment → sets →
subsets → cips → services).

**Solução temporária:** paginação. Lista completa de equipamentos pode ter
1000+ itens, cada um com árvore.

**Solução estrutural:** considerar GraphQL para lazy load por nível, ou
endpoints específicos retornando subset dos campos.

### Erro 401 sem motivo aparente

**Causa:** JWT expirou. Token tem validade de `JWT_EXPIRES_IN` (default 7d).

**Solução cliente:** logout e relogin. Interceptors no axios já fazem isso
automaticamente.

## Frontend Web (inova-adm)

### Página em branco após login

**Causa:** Provider quebrou (provavelmente erro no LookupContext, AuthContext
ou CompanyContext).

**Diagnóstico:** abrir DevTools → Console — procurar React error.

**Mitigação rápida:** limpar cookies + localStorage do browser, refazer login.

### EntitySelect sempre vazio

**Causa:** lookup não foi carregado ou companyId ausente.

**Diagnóstico:**
1. Network tab — buscar `GET /<lookup>` — retornou 200 com array?
2. Se sim mas o select está vazio, verifique `listKey` em `LookupContext.tsx`
3. Se array vazio, é DB que está vazio — popular via `/parametros`

### Form de equipamento não salva

**Possíveis causas:**

1. **Validação client falha** silenciosamente — abrir DevTools e ver erro
2. **DTO server rejeita** — Network → ver response do POST → ler `message`
3. **Super admin sem empresa** — selecione empresa no dropdown

### "Erro inesperado" sem stack trace

**Solução:** `Sentry` ou similar **não está configurado ainda**. Capturar com:
```javascript
window.addEventListener('error', console.error);
```
em DevTools temporariamente.

## Frontend Mobile (inova-app, inova-worker-app)

### "Sem resposta do servidor"

**Causa 1:** sem internet — comportamento esperado, dados ficam em outbox

**Causa 2:** `EXPO_PUBLIC_API_URL` aponta para localhost mas app está no
device — usar IP da máquina na rede em DEV

**Causa 3:** API caiu — testar `curl https://api.inova.com.br/health`

### Sync não está acontecendo

**Diagnóstico no app:**
1. Menu → Sync — quantos itens pendentes?
2. Botão **Forçar Sync** ainda dá erro?
3. Olhar logs do device:
   ```bash
   # Android com cabo USB:
   adb logcat | grep -i "sync\|outbox"
   ```

**Causas comuns:**
- Token expirado (JWT) — interceptor deveria fazer logout, mas pode ter falhado
- Erro 500 do servidor em alguma op específica — o batch para no item ruim
- Quota de storage R2 esgotada → uploads de foto falham

### Crash ao abrir app

**Causas:**
1. **`EXPO_PUBLIC_API_URL` ausente em build de produção** — comportamento
   intencional (fix de segurança). Verificar `eas.json`.
2. SQLite corrupt — reinstalar app (perde dados não sincronizados)
3. Atualização incompatível de schema SQLite — verificar migrations em `lib/db/migrations/`

## Performance

### Lista de 100+ equipamentos lenta

- Filtros e busca rodam **client-side** atualmente
- Solução: server-side pagination + search (não implementado ainda)

### Tree view `/estrutura` lenta com muitos setores

- Faz 3 GETs paralelos (areas, sectors, equipments)
- Constrói tree no cliente via Map
- Para >500 equipamentos, considerar virtualização (react-window)

### Upload de foto demora

- Limite atual: 200MB por arquivo
- R2 ingress é rápido, mas processamento do JPG/HEIC no servidor pode demorar
- Mitigação cliente: redimensionar fotos antes de upload (não implementado)

## Banco de Dados

### Backups

A confirmar (depende do provider escolhido):
- Railway: snapshot diário automático (default)
- AWS RDS: `automated backups enabled`
- Self-hosted: cronjob com `pg_dump` + upload pra S3/R2

### Migrations falhando

Se migration falha no meio:
1. **NÃO** rodar `prisma migrate resolve` sem entender
2. Investigar último estado válido do `_prisma_migrations`
3. Em emergência: restore do backup + re-aplicar pendente

### Conexões esgotadas

`PrismaClient` em NestJS é singleton. Se aparecer "too many connections":
- Verificar se não há outro processo do app rodando (PM2 com cluster?)
- Ajustar `connection_limit` no DATABASE_URL: `?connection_limit=10`

## Storage (R2)

### Foto não aparece

1. URL do response veio com `fullUrl`?
2. `fullUrl` é acessível diretamente? `curl -I <url>`
3. R2 está com objeto público? (pode ter sido marcado privado)

### Quota cheia

R2 não tem quota soft, mas cobra por GB armazenado + egress. Se conta
estoura:
- Auditar arquivos antigos (catálogos, fotos de equipamentos deletados)
- Implementar TTL/lifecycle policy no R2

## Quando pedir ajuda

Antes de pedir ajuda, colete:
1. Mensagem de erro exata
2. URL/endpoint afetado
3. Payload enviado (sem dados sensíveis)
4. Resposta recebida (status + body)
5. Logs do servidor para o request específico (timestamp ajuda)
6. Está em DEV ou PROD?
7. É reproduzível ou intermitente?

Com esses dados, debugar é muito mais rápido.
