# Mapeamento de decisões (artefato intermediário)

Inventário usado para montar as ADRs. Não é ADR: não segue o padrão de nome `ADR-NNN-*.md`. Fica aqui como rastro do processo.

## Como foi feito

1. `contexto/LEIA-ME.md`, depois todos os rastros em ordem cronológica: ata de 2019, `docs/ARQUITETURA.md`, #arquitetura, postmortem de 2022, e-mail da DPO, ata de 2022, #geral.
2. `git log --reverse --format='%h %ad %an | %s' --date=short` completo (163 commits) e `git log --diff-filter=D --name-only` para saber o que deixou de existir.
3. Para cada tema, cruzamento entre o rastro (porquê), o commit (quando e o quê) e o arquivo no HEAD (se ainda vale).
4. Filtro pela regra dos 3 Es; o que passou virou ADR, o resto foi para a lista de descartados no [README](README.md).

## Inventário

| Tema | Primeiro registro | Commits que implementam | Ainda vale no HEAD? | Porquê nas fontes? | Veredito |
|------|-------------------|-------------------------|---------------------|---------------------|----------|
| PostgreSQL | `c5c258b` 2019-04-01 | `c5c258b` | sim (Postgres 16) | não ("já deixou configurado") | ADR-001, Needs Input |
| Monólito Laravel + Blade | `92b00f0` 2019-04-01 / ata 2019-04-02 | `c5c258b`, `92b00f0`, `5a498bb` | sim | sim (ata) | ADR-002 |
| Schema por clínica | ata 2019-04-02 | `3b304c1`, `7a4da6a`, `797ec44`, `47031f4` | não (removido em `827b1b7`) | sim (ata, ARQUITETURA) | ADR-003, Superseded |
| VPS única | ata 2019-04-02 | `48fa4b5` | não (removido em `cad4e26`) | não | ADR-004, Superseded, Needs Input |
| Lembrete síncrono no cron | ata 2019-04-02 / Slack 2019-06-03 | `2187466` | não (`d79772d`) | parcial ("por enquanto síncrono") | ADR-005, Superseded |
| Anexos em disco local | `33e9bfb` 2019-06-07 | `33e9bfb` | não | não | contexto da ADR-012 (default do framework, sem decisão registrada) |
| Sessão em arquivo | `c5c258b` | — | não | não | contexto da ADR-013 (default do Laravel) |
| Sentry | `2bc64ae` 2019-09-10 | `2bc64ae`, `4e03756` | sim | não | citado no HLD (observabilidade); sem rastro de escolha |
| Fila Redis + worker | Slack 2020-02-11 | `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75` | sim | sim | ADR-006 |
| Interface CanalLembrete | Slack 2020-03-10 | `850b301`, `ecca671` | sim | sim | ADR-007 |
| SMS via Twilio | Slack 2020-03-10 | `8aad430`, `ecca671` | sim (fallback) | sim | ADR-008 |
| API REST /api/v1 | Slack 2021-02-17 | `e75f608` … `4f09b9c` | sim | sim | ADR-009 |
| Sanctum | Slack 2021-02-17 | `4381c6b`, `e75f608` | sim | sim | ADR-010 |
| AWS | `69b2887` 2021-05-11 / Slack 2021-06-07 | `69b2887`, `cad4e26`, `d93c79b` | sim (segundo rastros) | não | ADR-011, Needs Input |
| Anexos S3 | Slack 2021-08-10 | `72295a3`, `1eec607`, `220dd2e` | sim | sim | ADR-012 |
| Sessões Redis | Slack 2021-08-10 | `4e96d46` | sim | sim | ADR-013 |
| Criptografia de campos | e-mail 2022-05-03 | `1be1d22`, `98ff77d`, `1896d92` | sim | sim | ADR-014 |
| Schema único tenant_id | postmortem 2022-04-14 / ata 2022-05-20 | `396964c` … `827b1b7` | sim | sim, com divergência | ADR-015 |
| WhatsApp + fallback | Slack 2020-03-10 (pedido) / 2023-09-12 | `174d1ba`, `e1dc55f`, `16d93d2` | sim | sim | ADR-016 |
| Meilisearch (POC) | #geral 2023-05-09 | `a08461f`, `0494bd3`, `8629f57` (revertidos) | não | sim | descartado (não estável) |
| Pint | #geral 2023-01-10 | `d179407`, `97ab0bf` | sim | sim | descartado (não estrutural) |
| Upgrades de framework | vários | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | sim | sim | descartado (manutenção) |
| Timeout/backoff de jobs | #arquitetura 2024-03-12 | `83763e2` | sim | sim | descartado (calibragem) |
| Remoção do canal de e-mail | — | `5b4aca3` | — | não | descartado (limpeza de código morto) |
| GraphQL / microsserviço | ARQUITETURA 2019 | nenhum | nunca existiu | — | descartado (não aconteceu) |
