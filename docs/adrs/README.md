# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). As ADRs seguem o formato MADR, com status e relações em inglês (`Accepted`, `Superseded`, `supersedes`, `amends`, `depends on`, `relates to`) e datas no formato AAAA-MM-DD. O que as fontes não respondem está marcado como **Needs Input**.

Para cada decisão, a data registrada é a de um commit ou de um rastro citado na própria ADR.

## Linha do tempo

| # | Data | ADR | Status |
|---|------|-----|--------|
| 001 | 2019-04-01 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted |
| 002 | 2019-04-02 | [Monólito Laravel com telas renderizadas no servidor em Blade](ADR-002-monolito-laravel-com-blade.md) | Accepted |
| 003 | 2019-04-02 | [Isolamento das clínicas por um schema PostgreSQL por clínica](ADR-003-isolamento-de-clinicas-por-schema.md) | Superseded |
| 004 | 2019-04-02 | [Hospedagem em uma VPS única](ADR-004-hospedagem-em-vps-unica.md) | Superseded |
| 005 | 2019-06-03 | [Envio síncrono de lembretes por comando agendado no cron](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md) | Superseded |
| 006 | 2020-02-12 | [Fila Redis com worker dedicado para os lembretes](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Accepted |
| 007 | 2020-03-10 | [Interface `CanalLembrete` para desacoplar o envio do canal](ADR-007-interface-canal-lembrete.md) | Accepted |
| 008 | 2020-03-10 | [SMS via Twilio como canal dos lembretes](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) | Accepted |
| 009 | 2021-02-17 | [API REST versionada na URL (`/api/v1`) dentro do monólito](ADR-009-api-rest-versionada-na-url.md) | Accepted |
| 010 | 2021-02-17 | [Autenticação da API com tokens opacos do Laravel Sanctum](ADR-010-autenticacao-da-api-com-sanctum.md) | Accepted |
| 011 | 2021-06-07 | [Migração da VPS para a AWS com serviços gerenciados](ADR-011-migracao-da-vps-para-aws.md) | Accepted |
| 012 | 2021-08-10 | [Anexos no S3 com download por URL pré-assinada](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Accepted |
| 013 | 2021-08-10 | [Sessões do painel no Redis](ADR-013-sessoes-no-redis.md) | Accepted |
| 014 | 2022-05-04 | [Criptografia em nível de campo para CPF e notas clínicas](ADR-014-criptografia-de-cpf-e-notas-clinicas.md) | Accepted |
| 015 | 2022-05-20 | [Schema único com `tenant_id` e escopo global na aplicação](ADR-015-schema-unico-com-tenant-id.md) | Accepted |
| 016 | 2023-09-12 | [WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS](ADR-016-whatsapp-cloud-api-como-canal-principal.md) | Accepted |

### Por período

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 PostgreSQL
         : ADR-002 Monólito Laravel + Blade
         : ADR-003 Schema por clínica
         : ADR-004 VPS única
         : ADR-005 Lembretes síncronos no cron
    2020 : ADR-006 Fila Redis + worker
         : ADR-007 Interface CanalLembrete
         : ADR-008 SMS via Twilio
    2021 : ADR-009 API REST /api/v1
         : ADR-010 Sanctum
         : ADR-011 Migração para AWS
         : ADR-012 Anexos no S3
         : ADR-013 Sessões no Redis
    2022 : ADR-014 Criptografia de campos
         : ADR-015 Schema único com tenant_id
    2023 : ADR-016 WhatsApp Cloud API + fallback SMS
```

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par). Nós em cinza são ADRs `Superseded`.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>PostgreSQL"]
    ADR002["ADR-002<br/>Monólito Laravel + Blade"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>VPS única"]
    ADR005["ADR-005<br/>Lembretes síncronos"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>Interface CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia de campos"]
    ADR015["ADR-015<br/>Schema único tenant_id"]
    ADR016["ADR-016<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR001
    ADR015 -->|supersedes| ADR003
    ADR015 -->|depends on| ADR014
    ADR011 -->|supersedes| ADR004
    ADR006 -->|supersedes| ADR005
    ADR008 -->|depends on| ADR007
    ADR016 -->|amends| ADR008
    ADR016 -->|depends on| ADR007
    ADR009 -->|depends on| ADR002
    ADR010 -->|depends on| ADR009
    ADR012 -->|depends on| ADR011
    ADR013 -->|depends on| ADR006
    ADR013 -.->|relates to| ADR012

    classDef superseded fill:#e5e5e5,stroke:#888,color:#555
    class ADR003,ADR004,ADR005 superseded
```

| Relação | Origem | Destino | Recíproca registrada |
|---------|--------|---------|----------------------|
| supersedes | ADR-015 | ADR-003 | ADR-003: superseded by ADR-015 |
| supersedes | ADR-011 | ADR-004 | ADR-004: superseded by ADR-011 |
| supersedes | ADR-006 | ADR-005 | ADR-005: superseded by ADR-006 |
| amends | ADR-016 | ADR-008 | ADR-008: amended by ADR-016 |
| depends on | ADR-003 | ADR-001 | — |
| depends on | ADR-015 | ADR-014 | — |
| depends on | ADR-008 | ADR-007 | — |
| depends on | ADR-016 | ADR-007 | — |
| depends on | ADR-009 | ADR-002 | — |
| depends on | ADR-010 | ADR-009 | — |
| depends on | ADR-012 | ADR-011 | — |
| depends on | ADR-013 | ADR-006 | — |
| relates to | ADR-013 | ADR-012 | — |

## Needs Input e divergências

- **Needs Input** (as fontes não respondem o porquê ou as alternativas): [ADR-001](ADR-001-postgresql-como-banco-de-dados.md) (motivo e alternativas do PostgreSQL), [ADR-004](ADR-004-hospedagem-em-vps-unica.md) (motivo e alternativas da VPS), [ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md) (alternativas em 2019), [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) (outros provedores de SMS), [ADR-009](ADR-009-api-rest-versionada-na-url.md) (abandono do GraphQL previsto em 2019), [ADR-011](ADR-011-migracao-da-vps-para-aws.md) (motivo, data e alternativas da ida para a AWS), [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessoes-no-redis.md) (alternativas não registradas).
- **Divergência registrada:** [ADR-015](ADR-015-schema-unico-com-tenant-id.md). A ata de 2022-05-20 diz que o motivo da unificação foi o deploy e que a economia no RDS "não foi motivo da escolha". O #geral de 2023-10-17 diz que a unificação "foi pra economizar no RDS". A ADR adota a ata e explica por quê.

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Para virar ADR, a decisão precisa ser **estrutural** (molda a arquitetura, é cara de reverter), **evidente** (aparece de fato no código, no histórico ou nos rastros como escolha) e **estável** (vale por um tempo relevante, não é um experimento ou um ajuste passageiro).

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Falha em **estável**: foi um teste de duas semanas ("ok, mas é teste. duas semanas e a gente decide", Rafael), revertido três semanas depois porque "não compensou". Nunca chegou a ser decisão de arquitetura: é uma POC descartada. A busca por nome continua no banco (`app/Http/Controllers/PacienteController.php`). |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Falha em **estrutural**: ferramenta de formatação de código, sem efeito sobre componentes, dados ou integrações. Pertence às convenções de desenvolvimento, não à arquitetura. |
| Upgrades de Laravel e PHP (6, 8, 9 e 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Falha em **estrutural**: manutenção da stack já decidida na [ADR-002](ADR-002-monolito-laravel-com-blade.md), sem escolha entre alternativas. A própria equipe registrou que a API "não mudou nada pra fora... só dependência". O mesmo vale para os upgrades de imagem do PostgreSQL e do Redis (`ea99585`, `3962b4f`, `c83bd4a`). |
| Ajuste de timeout, tries e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Falha em **estrutural**: é calibragem operacional de parâmetros dentro da fila já decidida na [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md). Corrige um efeito (jobs presos e SMS repetidos), sem mudar a arquitetura. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`; `ecca671` (padrão já era `sms` desde 2020); `16d93d2` (cadeia só com `whatsapp` e `sms`) | Falha em **evidente** como decisão nova: não há rastro de discussão, e o e-mail já tinha deixado de ser usado pelas decisões das [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) e [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal.md). O commit apaga uma classe que não era mais chamada: é limpeza de código morto, consequência de decisões já registradas. |
| Planos de 2019: app em React Native com API GraphQL e agenda em microsserviço | `docs/ARQUITETURA.md` ("Próximos passos", commit `dd800dc`) | Falha em **evidente** e **estável**: eram intenções que nunca foram implementadas. Nenhum commit introduz GraphQL ou separa a agenda; a API saiu REST no monólito ([ADR-009](ADR-009-api-rest-versionada-na-url.md)). Registrar como ADR seria registrar uma decisão que não aconteceu. |
| Correção dos lembretes adiantados (fuso horário) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Falha em **estrutural**: é correção de bug (comparação em UTC com horário gravado em Brasília). O risco de fuso está no HLD. |
| Evento de mudança de status do agendamento e listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | Falha em **evidente** como decisão arquitetural: é padrão de design interno do Laravel para log e lista de espera, sem discussão nem alternativas nas fontes, e de baixo custo de reversão. |
| Extração do serviço de disponibilidade | `e3b2252`, `8cd4f7d` | Falha em **estrutural**: refatoração interna, que move a regra de horários livres para `app/Agenda/Disponibilidade.php` sem mudar componentes, contratos ou dados. |
| Scheduler em contêiner próprio | `d93c79b` | Falha em **evidente** como decisão autônoma: entrou como parte da implantação na AWS, sem discussão própria, para substituir o crontab da VPS removido em `cad4e26`. Está registrado como consequência na [ADR-011](ADR-011-migracao-da-vps-para-aws.md). |
| Ações do postmortem de 2022: log de tempo por schema e deploy fora do horário comercial | `d2bbdab`; `docs/postmortems/2022-04-12-deploy-travado.md` ("Ações") | Falha em **estável** e **estrutural**: paliativos operacionais enquanto o modelo de tenancy era reavaliado, absorvidos depois pela [ADR-015](ADR-015-schema-unico-com-tenant-id.md). Janela de deploy é processo, não arquitetura. |
| Convenções de time: nomes de branch `feat/` e `fix/`, não fazer deploy na sexta, congelamento de fim de ano | `contexto/slack/arquitetura.md` (2020-02-14, 2021-07-14, 2022-12-15); `contexto/slack/geral.md` (2024-12-13) | Falha em **estrutural**: são práticas de processo e de engenharia, fora do escopo das ADRs. |
| Entrypoint de dev que aguarda o Postgres e roda migrations e seed | `eff7ee9`; `contexto/slack/arquitetura.md` (2025-03-11) | Falha em **estrutural**: conveniência do ambiente de desenvolvimento, sem efeito na arquitetura de produção. |

## Artefatos intermediários

- [`mapeamento.md`](mapeamento.md): inventário usado para chegar à lista acima, com cada candidato, as fontes cruzadas e o veredito.
