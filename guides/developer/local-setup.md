# Setup Local Detalhado

Guia passo a passo para rodar o ecossistema localmente.

## Pré-requisitos

| Ferramenta | Versão mínima | Como instalar |
|---|---|---|
| Node.js | 20.x LTS | [nodejs.org](https://nodejs.org) ou `nvm` |
| Docker | 24+ | [docker.com](https://docker.com) |
| Git | 2.x | [git-scm.com](https://git-scm.com) |
| Expo CLI | latest | `npm install -g eas-cli` |
| Android Studio (opcional) | latest | Para emulador Android dos apps mobile |

## Passo 1 — Banco de dados

```bash
docker run --name inova-pg \
  -e POSTGRES_USER=inova \
  -e POSTGRES_PASSWORD=inova \
  -e POSTGRES_DB=inova \
  -p 5432:5432 \
  -d postgres:16
```

## Passo 2 — Clonar os repos

```bash
mkdir inova && cd inova
git clone https://github.com/techlubsistemas/inova-api
git clone https://github.com/techlubsistemas/inova-adm
git clone https://github.com/techlubsistemas/inova-app
git clone https://github.com/techlubsistemas/inova-worker-app
git clone https://github.com/techlubsistemas/inova-portal
git clone https://github.com/techlubsistemas/inova-institutional
git clone https://github.com/techlubsistemas/inova-admin
git clone https://github.com/techlubsistemas/inova-docs    # esta doc
```

## Passo 3 — Backend (inova-api)

```bash
cd inova-api
npm install
cp .env.example .env
# Edite .env: defina DATABASE_URL, JWT_SECRET, CLOUDFLARE_* (R2 pode usar dummy localmente se não testar uploads)
npx prisma migrate dev
npx prisma db seed
npm run start:dev   # roda em :3333
```

## Passo 4 — Admin Web (inova-adm)

Em outro terminal:

```bash
cd inova-adm
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:3333" > .env.local
npm run dev   # roda em :3000
```

Acesse `http://localhost:3000` → login com `admin@alpha.com` / `Senha@123`.

## Passo 5 — App Mobile (inova-app)

```bash
cd inova-app
npm install
cat > .env << EOF
EXPO_PUBLIC_API_URL=http://<SEU_IP_LOCAL>:3333
EOF
npx expo start
```

**Importante:** mobile **não** acessa `localhost` (que seria o próprio device).
Use o IP da sua máquina na rede (ex.: `192.168.1.10`). Veja no terminal do
`npm run start:dev` da API a linha `Network: http://192.168.x.x:3333`.

Abra com Expo Go (Android/iOS) ou emulador.

## Passo 6 — Worker App (inova-worker-app)

```bash
cd inova-worker-app
npm install
cat > .env << EOF
EXPO_PUBLIC_API_URL=http://<SEU_IP_LOCAL>:3333
EOF
npx expo start
```

Mesma observação sobre IP.

## Passo 7 — Validação

Rode o smoke do backend:

```bash
cd inova-api
EMAIL=admin@alpha.com PASSWORD='Senha@123' bash scripts/smoke-test.sh
```

Esperado: 27/27 PASS.

Rode os E2E do admin web:

```bash
cd inova-adm
E2E_EMAIL=admin@alpha.com E2E_PASSWORD='Senha@123' npm run test:e2e
```

Esperado: 22/22 PASS.

## Problemas comuns

### "Login falhou — HTTP 000" no smoke test
- API não está rodando. Confirme `http://localhost:3333` acessível.

### "Sem resposta do servidor" no app mobile
- Você usou `localhost` em vez do IP da rede.
- Ou: API está em uma rede diferente do device.

### "EXPO_PUBLIC_API_URL ausente" no worker app
- Crie o `.env` antes de `npx expo start`.
- O worker-app **falha imediatamente em produção** sem essa variável (fix de segurança).

### Lookup vazio em `/parametros` ou EntitySelect
- Faltam seeds no DB. Rode `npx prisma db seed` na pasta `inova-api`.

### Worker create com erro 500
- CPF duplicado. O DB tem constraint UNIQUE em `workers.cpf`. Verifique se
  o CPF não foi criado em teste anterior.

### Conflito de porta
- API usa `:3333`, admin usa `:3000`, mobile Expo usa `:8081`.
- Altere `PORT` no `.env` da API se 3333 estiver ocupada.
