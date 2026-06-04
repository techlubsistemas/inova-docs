# Deploy

Guia para fazer deploy das 7 aplicações do Inova em produção.

## Visão geral

| App | Tipo | Plataforma recomendada |
|---|---|---|
| inova-api | NestJS server | Railway, Render, Fly.io, AWS ECS |
| inova-adm | Next.js | Vercel |
| inova-portal | Next.js | Vercel |
| inova-institutional | Astro | Vercel ou Netlify |
| inova-admin | Next.js | Vercel |
| inova-app | React Native | EAS Build (Expo) → Play Store / App Store |
| inova-worker-app | React Native | EAS Build (Expo) → Play Store / App Store |

## inova-api

### Variáveis de ambiente (production)

Todas obrigatórias:

```bash
DATABASE_URL=postgresql://...
JWT_SECRET=<random 64 chars>
JWT_EXPIRES_IN=7d
CLOUDFLARE_ACCOUNT_ID=...
CLOUDFLARE_R2_ACCESS_KEY=...
CLOUDFLARE_R2_SECRET_KEY=...
CLOUDFLARE_R2_BUCKET=inova-prod
CLOUDFLARE_URL=https://cdn.inova.com.br
PORT=3333
NODE_ENV=production
```

### Passos

1. Garanta backup do banco antes do deploy
2. Apply migrations: `npx prisma migrate deploy`
3. Build: `npm run build`
4. Start: `npm run start:prod`

### Dados iniciais (seed de produção)

O seed padrão (`npx prisma db seed`) cria **dados de teste** (empresas Alpha/Beta,
admins e workers fictícios) e **não deve** rodar em produção.

- `npx prisma migrate reset` **dropa o banco, re-aplica as migrations e roda o
  seed automaticamente** — use `--skip-seed` se a intenção for um banco limpo
  sem dados de teste.
- Para semear apenas os dados reais iniciais (super admin + empresas reais +
  módulos contratados), use `prisma/seed-production.ts` (script enxuto, sem
  dados fake, idempotente). A senha do super admin é passada por variável de
  ambiente; o script recusa rodar com senha placeholder:

  ```bash
  SEED_SUPER_ADMIN_EMAIL=... SEED_SUPER_ADMIN_PASSWORD=... npx ts-node prisma/seed-production.ts
  ```

Os módulos contratados de cada empresa também podem ser definidos depois pela
tela **Empresas** do painel (super admin). Conceito:
[overview/modulos-contratados.md](../../overview/modulos-contratados.md).

### Health check

`GET /health` ou similar (a confirmar implementação).

### Monitoring

- Logs estruturados (a configurar) — recomendado Logtail/Datadog
- Alertas em erro 5xx e tempo de resposta > 2s
- Backup automatizado do DB (diário mínimo)

## inova-adm

### Vercel

1. Conectar repo no dashboard Vercel
2. Definir env vars:
   - `NEXT_PUBLIC_API_URL=https://api.inova.com.br`
3. Build command: `npm run build` (padrão Next.js)
4. Deploy

### Auth

- Cookie de auth em produção: garantir `Secure` + `HttpOnly` + `SameSite=Strict`
  - **Verificar** se o atual config faz isso (próxima sessão de hardening)

## inova-app (mobile)

### Configurações pré-deploy

**Em `app.json`:**
- `name` — TBD (atualmente `inova-app-04` — renomear)
- `slug` — alinhar com nome
- `version` — incrementar a cada release
- `android.package` — TBD (atualmente `com.gabrielmfernandes.inovaapp04` — renomear)
- `ios.bundleIdentifier` — alinhar

**Em `eas.json`** (build profiles):
```json
{
  "build": {
    "production": {
      "env": {
        "EXPO_PUBLIC_API_URL": "https://api.inova.com.br"
      }
    }
  }
}
```

### Build

```bash
cd inova-app
eas build --platform android --profile production
eas build --platform ios --profile production
```

### Submit

```bash
eas submit --platform android
eas submit --platform ios
```

## inova-worker-app

Mesma estratégia do inova-app. **Particularidade crítica:**

- `EXPO_PUBLIC_API_URL` **deve estar definido** — o app faz `throw` em
  produção se ausente (fix de segurança). Não vai falhar silenciosamente
  apontando pra localhost.

## inova-institutional

### Vercel

1. Conectar repo
2. Build command: `npm run build` (padrão Astro)
3. Output directory: `dist`
4. Env vars: `PUBLIC_API_URL=https://api.inova.com.br`

### CDN / SEO

- Habilite cache no Vercel (default já está bom para Astro)
- Configure domínio customizado e SSL

## inova-admin (CMS)

Mesma config do inova-adm em Vercel. Env vars apontam para os mesmos
endpoints `/cms-*` do inova-api.

## Pós-deploy: validação

Após cada deploy:

1. Smoke test do backend:
   ```bash
   EMAIL=... PASSWORD=... API_URL=https://api.inova.com.br bash smoke-test.sh
   ```
2. Smoke manual no admin: login + carregar /equipamentos
3. Smoke no worker-app: login + ver OS
4. Pelo menos um round-trip mobile↔backend (criar offline + sync)

## Rollback

- **API:** Vercel/Railway permitem rollback ao deploy anterior pela UI
- **Mobile:** força publicar nova versão (Play Store/App Store demoram 24-48h pra propagar) — considere feature flags pra emergências
- **DB migration:** **nunca reverte migration em produção sem backup**

## Itens pendentes de hardening

- Rotacionar chave SSH (`inova.pem`) que ficou versionada no histórico
- Rate limit em `POST /file`
- Quota de storage por companyId no R2
- Antivirus scan dos uploads
- Headers de segurança (CSP, HSTS, etc.) no front
