# inova-portal — Academia Inova

Portal web de aprendizagem da Academia Inova. O portal de materiais de apoio
anterior continua disponível em `/materiais`, `/modulos` e `/downloads`.

**Repo:** [github.com/techlubsistemas/inova-portal](https://github.com/techlubsistemas/inova-portal)

## Stack

- Vite 7 + React 19
- React Router 7
- Framer Motion
- Login compartilhado com o `inova-api` (colaborador ou administrador)

## Rotas

| Rota | Uso |
|---|---|
| `/` | Catálogo da Academia em formato streaming |
| `/trilhas/:trackId` | Player, módulos, aulas e progresso |
| `/materiais` | Portal legado de materiais operacionais |
| `/modulos`, `/downloads`, `/buscar` | Conteúdo de apoio legado |

## Regras de aprendizagem

- Vídeo enviado ou YouTube: concluído quando chega a 80%.
- Documento: download é registrado e conclui a aula.
- Imagem/leitura: conclusão explícita pelo aluno.
- O player envia progresso periódico e retoma a aula não concluída.
- Só aparecem trilhas publicadas e liberadas para a empresa ou para o usuário.

## Configuração

```env
VITE_API_URL=http://localhost:3333
```

```bash
npm install
npm run dev
```

O módulo `ACADEMIA` precisa estar habilitado para a empresa no `inova-adm`.
