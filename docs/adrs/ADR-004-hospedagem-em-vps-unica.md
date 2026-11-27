# ADR-004: Hospedagem em uma VPS única

- **Status:** Superseded
- **Date:** 2019-04-02
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-vps-para-aws.md)

## Contexto e problema

O MVP precisava de um lugar para rodar em produção a partir de julho de 2019. No kickoff técnico ficou registrado: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" e "Envio de e-mail: SMTP do provedor da VPS por enquanto" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2).

**Needs Input:** a ata não registra por que uma VPS foi escolhida, nem se outras opções (nuvem gerenciada, PaaS) foram avaliadas. Quem decidiu (Rafael Lima) já saiu da empresa.

## Fatores de decisão

- Prazo de três meses e time de duas pessoas (ata, seções 1 e 4).
- O CTO assumiu servidor e backups (ata, seções 2 e 4).
- **Needs Input:** custo, experiência prévia ou outros critérios que pesaram na escolha.

## Opções consideradas

1. Uma VPS única com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (escolhida).
2. **Needs Input:** as fontes não registram alternativas.

## Decisão

Rodar a produção numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, backup diário do banco pelo provedor e deploy por `scripts/deploy.sh` (`docs/ARQUITETURA.md`, "Infraestrutura"; commit `48fa4b5`).

## Prós e contras das opções

### VPS única

- Pró: um só servidor para operar, sob responsabilidade do CTO (ata, seção 2).
- Contra: o banco e a aplicação dividem a mesma máquina. Em 2020 o Postgres "já fica apertado na VPS de tarde" e o SMTP da VPS ficava lento (`contexto/slack/arquitetura.md`, 2020-02-11 e 2020-02-12).
- Contra: disco compartilhado entre backups e aplicação chegou a 85% em 2020-05-06 (`contexto/slack/arquitetura.md`).

## Consequências

### Positivas

- Operação simples no período do MVP e do primeiro ano.

### Negativas

- Restrições de capacidade influenciaram decisões posteriores: a fila em banco foi descartada em 2020 porque pesaria no Postgres da VPS ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Arquivos (anexos) e sessões ficavam no disco local, o que depois impediu rodar mais de uma instância ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](ADR-013-sessoes-no-redis.md)).
- Foi substituída pela migração para a AWS em 2021 ([ADR-011](ADR-011-migracao-da-vps-para-aws.md)). O script de deploy da VPS, o crontab e a configuração do supervisor foram removidos em `cad4e26`.

## Evidências

- Commits: `48fa4b5` (script de deploy na VPS), `e4cf1d5` (configuração do supervisor do worker na VPS), `cad4e26` (remove script de deploy da VPS).
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `docs/ARQUITETURA.md` ("Infraestrutura"); `contexto/slack/arquitetura.md` (2020-02-12, 2020-05-06, 2021-06-07).
