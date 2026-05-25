# Convenções de Código e Processos

## Linguagem

- **Código:** inglês (nomes de variáveis, funções, comentários técnicos)
- **UI (textos):** PT-BR
- **Mensagens de erro de validação:** PT-BR (visíveis ao usuário)
- **Logs e mensagens de exception técnica:** podem ser em inglês

## TypeScript

### Configuração

- `strict: true` em todos os projetos
- `noImplicitAny: true`
- `strictNullChecks: true`
- Exceto **inova-app** (mobile) que tem ~10 erros legados aceitos
  enquanto não há fix dedicado

### Patterns

- Prefira **inferência** sobre anotações explícitas exceto em assinaturas públicas
- Use **`interface`** para shapes de dados, **`type`** para unions/aliases
- Evite **`any`** — use `unknown` quando o tipo realmente é desconhecido
- **Não use `as any`** sem comentário explicando o porquê

### Index signature em backend DTOs

DTOs do NestJS usam `class-validator`. Padrão:

```typescript
export class CreateEquipmentDto {
  @ApiProperty({ example: 'BOM-001' })
  @IsString()
  @IsNotEmpty()
  tag!: string;

  @ApiProperty({ required: false })
  @IsOptional()
  @IsString()
  description?: string;
}
```

**IDs em URLs (PUT /single/:id):** não exigir o ID no body — é redundante e
quebra clientes que mandam só os campos a editar. Use `@IsOptional()` para
campos como `equipmentId` que existem por compatibilidade legacy.

## NestJS

### Estrutura de módulo

```
src/modules/<feature>/
├── controllers/
│   ├── <feature>.controller.ts
│   └── dto/
│       └── <feature>.dto.ts
├── services/
│   └── <feature>.service.ts
└── <feature>.module.ts
```

### Padrão de controller para CRUD genérico

```typescript
@Controller('entity')
export class EntityController {
  @Post('single')
  async create(@CurrentCompanyId() jwt: string, @Body() body: CreateEntityDto) {
    const companyId = jwt === 'admin' ? body.companyId : jwt;
    if (!companyId || companyId === 'admin') {
      throw new BadRequestException('companyId obrigatório');
    }
    await this.service.create({ ...body, companyId });
  }

  @Post('multi')
  async createMany(@CurrentCompanyId() jwt: string, @Body() body: CreateManyDto) {
    // mesma resolução de companyId
  }

  @Get()
  async fetch(@CurrentCompanyId() jwt: string, @Query('companyId') query?: string) {
    const finalCompanyId = jwt === 'admin' ? query : jwt;
    return await this.service.fetch(finalCompanyId);
  }

  @Get('single/:id')
  async findOne(@Param('id') id: string) {
    return await this.service.findOne(id);
  }

  @Put('single/:id')
  async edit(@Param('id') id: string, @Body() body: EditEntityDto) {
    await this.service.edit(id, body);
  }

  @Put('multi')
  async editMany(@Body() body: EditManyDto) {
    await this.service.editMany(body);
  }

  @Delete()
  async delete(@Query() query: DeleteManyDto) {
    await this.service.deleteMany(query.entities.split(','));
  }
}
```

## React (web e mobile)

### Hooks

- Custom hooks começam com `use*`
- Mantenha hooks no topo do componente (não dentro de condicionais)
- Use `useCallback` para handlers passados a children
- Use `useMemo` apenas quando o cálculo é caro ou pra estabilizar referências

### State management

Hierarquia preferida:
1. **Local state** com `useState` — primeira escolha
2. **Lifted state** (passar via props) — quando 2-3 components compartilham
3. **Context** — quando muitos components em uma sub-árvore precisam
4. **Library externa** — só quando context não basta (raro neste projeto)

### Contexts no inova-adm

Padrão estabelecido: contexts em `src/context/` providem dados/funções
amplamente usadas (auth, lookups, company, api). Cada context tem:

- `XContext` (createContext)
- `XProvider` (componente que injeta o value)
- `useX()` (hook que consome + throw se fora do provider)

## Forms

### Web (inova-adm)

Forms simples (poucos campos): `react-hook-form` + `Zod` schema:

```typescript
const schema = z.object({
  name: z.string().min(1, 'Nome obrigatório'),
});

const { control, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
  defaultValues: { name: '' },
});
```

Forms grandes (Material, Equipment, EquipmentModel): state local com
`useState({ ... })` e setters tipados. Razão: árvore aninhada complica
`Controller` do react-hook-form.

### Mobile (inova-app)

Mesma divisão. Forms grandes usam state local + adapters em
`lib/sync/adapters/`.

## Lint e formatação

### Backend
- ESLint config padrão do NestJS
- Prettier integrado
- `npm run lint` antes de commitar

### Frontend web
- ESLint config Next.js
- 41 erros pré-existentes aceitos em `inova-adm` (não bloqueante)
- Prettier integrado

### Mobile
- ESLint expo config
- Prettier integrado

## Testes

| Sistema | Framework | Cobertura atual |
|---|---|---|
| inova-api | Vitest + smoke-test.sh (curl) | 27 endpoints críticos |
| inova-adm | Playwright | 22 testes E2E |
| inova-app | – | 0 (precisa estabelecer baseline) |
| inova-worker-app | – | 0 |

### Estratégia

- **Backend:** smoke test cobre endpoints (curl). Sem teste unitário formal nos services ainda.
- **Frontend web:** E2E cobre fluxos críticos. Sem testes unitários de components ainda.
- **Mobile:** validação manual + smoke test do backend valida o consumidor.

## Commits e PRs

Ver [onboarding.md — Convenções de commits](./onboarding.md#commits).

## Segurança

### Coisas que NUNCA podem aparecer em código

- `console.log` com senha, token, CPF — wrap em `if (__DEV__)` no mínimo
- Chave SSH (`*.pem`), API keys, secrets em geral — usar `.env` + `.gitignore`
- Endpoints destrutivos públicos (`/scripts/drop-database`) — devem ter `@CurrentCompanyId()` + ser super admin only

### Vars de ambiente

- `.env` sempre no `.gitignore`
- `.env.example` no repo com placeholder values
- Produção: vars via plataforma (Vercel/EAS/Railway), nunca commitadas
