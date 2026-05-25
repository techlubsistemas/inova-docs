# Bem-vindo ao Inova

O Inova é um sistema completo de gestão de manutenção industrial. Este guia
apresenta as 3 aplicações principais que você e sua equipe vão usar.

## As 3 aplicações

### 1. Painel Administrativo (acessado pelo navegador)

URL: `https://adm.techlub.com.br` *(URL final a confirmar com sua equipe)*

**Quem usa:** gestores, engenheiros, equipe administrativa.

**Para que serve:**
- Cadastrar equipamentos, áreas, setores
- Cadastrar materiais, fornecedores, fabricantes
- Planejar manutenções (rotas, calendário)
- Gerar ordens de serviço
- Acompanhar anomalias e indicadores

[Manual completo →](./admin-manual.md)

### 2. App do Cadastrador (tablet)

Disponível na Play Store / App Store: **TechLub Inova**

**Quem usa:** técnico que faz cadastro inicial em campo.

**Para que serve:**
- Cadastrar equipamentos in loco com fotos
- Construir a estrutura interna (conjuntos, subconjuntos, CIPs)
- Mesmo cadastro do painel admin, mas otimizado para uso com câmera
- **Funciona sem internet** — sincroniza quando reconecta

[Manual completo →](./mobile-manual.md)

### 3. App do Worker (celular)

Disponível na Play Store / App Store: **TechLub Worker**

**Quem usa:** mecânicos, lubrificadores, eletricistas.

**Para que serve:**
- Ver lista de ordens de serviço atribuídas
- Executar serviços e marcar conclusão
- Reportar anomalias com foto
- **Funciona sem internet** — sincroniza quando reconecta

[Manual completo →](./worker-manual.md)

## Fluxo típico de uso

```mermaid
graph LR
  A[Engenheiro cadastra equipamentos<br/>via Painel ou Tablet] --> B[Engenheiro define rotas<br/>e periodicidades]
  B --> C[Sistema gera<br/>Ordens de Serviço]
  C --> D[Worker recebe OS no celular]
  D --> E[Worker executa<br/>e marca conclusão]
  E --> F[Engenheiro acompanha<br/>no Painel]
```

## Conceitos importantes

### Hierarquia da planta

```
Empresa
└── Área (ex.: Linha de Produção 1)
    └── Setor (ex.: Máquinas Pesadas)
        └── Equipamento (ex.: Bomba BOM-001)
            └── Conjunto (Set)
                └── Subconjunto
                    └── CIP (Componente Industrial Padronizado)
                        └── Serviço (ex.: Troca de óleo a cada 30 dias)
```

### Ordens de Serviço (OS)

Uma OS agrupa N serviços que devem ser executados em uma data específica
pelo mesmo worker (ou equipe). É a unidade de trabalho do worker.

### Rotas

Uma rota é uma sequência otimizada de serviços a serem executados em
sequência (ex.: percorrer 10 equipamentos da Linha 1 trocando óleo).

## Primeiros passos

1. **Você (gestor)** recebe credenciais de Admin de Empresa
2. **Acesse** `https://adm.techlub.com.br` e faça login
3. **Cadastre** áreas e setores da sua planta
4. **Cadastre** seus primeiros equipamentos (ou importe via XLSX)
5. **Cadastre** seus workers (`Usuários → Novo Colaborador`)
6. **Defina** rotas e periodicidades de manutenção
7. **Distribua** credenciais aos workers (eles baixam o app no celular)

Para detalhes em cada etapa, consulte o [Manual do Painel Admin](./admin-manual.md).

## Suporte

Em caso de dúvida ou problema técnico:
- E-mail: suporte@techlub.com.br
- WhatsApp: TBD
