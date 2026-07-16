# Academia Inova e integração S360

## Separação de domínios

| Domínio | Produto | Regra principal |
|---|---|---|
| Treinamentos Operacionais | `inova-adm` + `inova-worker-app` | Obrigatórios por função do colaborador |
| Academia Inova | `inova-adm` + `inova-portal` | Produto comercial com trilhas e tracking |
| Amostras internas | `inova-adm` + `inova-worker-app` | Coleta e diagnóstico proprietário |
| Resultados S360 | `inova-adm` + `inova-api` | Consulta laboratorial externa por obra |

Os modelos da Academia não reutilizam `Training`. Isso evita misturar uma
obrigação operacional com um curso comercial.

## Academia

O entitlement `ACADEMIA` começa desabilitado. Empresas antigas mantêm todos os
módulos legados, mas não recebem a Academia até uma concessão explícita.

### Estrutura

```text
AcademyTrack
  └─ AcademyModule
       └─ AcademyLesson (vídeo, YouTube, documento ou imagem)
```

O público de uma trilha pode ser empresa inteira, colaborador ou administrador.
O progresso identifica o tipo do aluno e mantém integridade com a tabela de
origem. Eventos registram início, progresso, conclusão e download.

### Endpoints

- Aluno: `GET /academy/me`, `GET /academy/tracks/:id`
- Tracking: `PUT /academy/lessons/:id/progress`
- Download: `POST /academy/lessons/:id/download`
- Gestão: `/academy/admin/*`

### Uploads

Vídeos, documentos e imagens são armazenados no Cloudflare R2. O ADM solicita
uma URL temporária em `POST /file/presign` e envia o arquivo diretamente ao
bucket, evitando carregar vídeos grandes inteiros na memória da API. O bucket
deve permitir `PUT` via CORS a partir da origem do `inova-adm`, incluindo os
headers `Content-Type`, `Content-Disposition` e `Cache-Control`.

Se o CORS ainda não estiver configurado, arquivos de até 200 MB usam
automaticamente o endpoint autenticado `POST /file` como compatibilidade.
Vídeos enviados diretamente aceitam até 2 GB; os demais arquivos, até 200 MB.

## S360

As credenciais são globais da Inova e nunca chegam ao navegador. Como a conta
S360 agrupa clientes finais por obra/site, o isolamento usa
`S360SiteMapping(siteId → companyId)`.

Sem mapeamento ativo, a API devolve uma lista vazia. Detalhes e PDFs são
validados contra a obra liberada antes de serem entregues ao ADM.

### Variáveis do backend

```env
S360_API_URL=https://api.s360web.com
S360_USERNAME=
S360_PASSWORD=
```

### Endpoints internos

- `GET /s360/results`
- `GET /s360/results/:sampleNumber`
- `GET /s360/results/:sampleNumber/pdf`
- `GET /s360/sites` (superadmin)
- `PUT /s360/sites/:siteId/mapping` (superadmin)

Abrir o detalhe ou PDF pode marcar o resultado como lido na S360. O frontend
informa isso ao usuário.

## Ordem de implantação

1. Fazer backup do banco.
2. Publicar a migration `20260715190000_add_academy_and_s360_mapping`.
3. Configurar as três variáveis S360 no ambiente da API.
4. Publicar `inova-api`, depois `inova-adm` e `inova-portal`.
5. Habilitar `ACADEMIA` somente nas empresas contratantes.
6. Mapear cada obra S360 para a empresa correta no ADM.
7. Rodar o seed apenas no ambiente demonstrativo desejado.

Não publicar frontends antes da API/migration: eles dependem do novo enum e das
novas tabelas.
