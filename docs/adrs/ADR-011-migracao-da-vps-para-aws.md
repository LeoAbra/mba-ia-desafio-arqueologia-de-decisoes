# ADR-011: Migração da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Date:** 2021-06-07
- **Relações:**
  - supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)

## Contexto e problema

Desde 2019 a produção rodava numa VPS única ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)). Em 2020 já havia sinais de limite: Postgres "apertado na VPS de tarde", SMTP lento e disco a 85% (`contexto/slack/arquitetura.md`, 2020-02-12 e 2020-05-06). Em fevereiro de 2020 Rafael disse que não abriria conta na AWS só para ter fila, "se um dia a gente for pra lá a gente revê".

Em 2021-06-07 Rafael registrou no canal: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

**Needs Input:** as fontes não registram por que a empresa decidiu ir para a AWS, quando isso foi decidido, nem quais alternativas (outra VPS maior, outro provedor de nuvem) foram avaliadas. A discussão, se houve, não está no Slack exportado; o `contexto/LEIA-ME.md` avisa que muita conversa aconteceu em call ou DM. Os sinais de limite da VPS em 2020 são contexto, não motivo registrado.

## Fatores de decisão

- **Needs Input:** motivo da migração (capacidade, disponibilidade, custo, segurança ou outro).
- Os sinais de limite da VPS em 2020 aparecem nas fontes, sem ligação explícita com a decisão.

## Opções consideradas

1. AWS com banco PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache) e aplicação e worker em contêineres (escolhida).
2. **Needs Input:** nenhuma alternativa registrada.

## Decisão

Mover a produção para a AWS: PostgreSQL no RDS, Redis no ElastiCache, aplicação e worker rodando lá e desligamento da VPS em 2021-06-30. Na mesma época a aplicação foi preparada para rodar atrás de balanceador (`69b2887`), o script de deploy da VPS foi removido (`cad4e26`) e o scheduler ganhou contêiner próprio no lugar do crontab do servidor (`d93c79b`).

## Prós e contras das opções

### AWS com serviços gerenciados

- Pró: banco e Redis gerenciados, com criptografia de disco no RDS (citada pela DPO em `contexto/emails/2022-05-03-dpo-criptografia.md`).
- Pró: permitiu escalar a aplicação para mais de uma instância atrás de balanceador (2021-08, [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-no-redis.md)).
- Contra: **Needs Input** (custo e contras não registrados).

## Consequências

### Positivas

- Em 2022 a produção tinha duas instâncias da aplicação atrás de balanceador, um contêiner de worker, RDS, ElastiCache e Sentry (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura").
- Os anexos foram para o S3 em 2021 ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).
- Deploy pela pipeline, no lugar de `scripts/deploy.sh` (postmortem de 2022).

### Negativas

- A segunda instância expôs que anexos e sessões ficavam no disco local: em 2021-08-10 anexos deram 404 e usuários foram deslogados, e foi preciso voltar para uma instância até resolver (`contexto/slack/arquitetura.md`).
- O limite de conexões do RDS virou preocupação em 2022 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b).
- A infraestrutura de produção não está versionada neste repositório; só o ambiente de desenvolvimento (`docker-compose.yml`) está.

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio), `3f8c39d` (rota de health check).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2020-05-06, 2021-06-07, 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md`.
