# ADR-003: Isolamento das clínicas por um schema PostgreSQL por clínica

- **Status:** Superseded
- **Date:** 2019-04-02
- **Relações:**
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id.md)

## Contexto e problema

A Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. No kickoff técnico, Helena Duarte (CEO) trouxe a orientação do advogado da empresa: os dados de cada clínica deviam ficar isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3).

O problema era como separar os dados de várias clínicas num sistema multi-tenant.

## Fatores de decisão

- Orientação jurídica de isolamento forte por causa dos dados sensíveis (ata, seção 3; `docs/ARQUITETURA.md`, "Banco de dados e clínicas").
- Evitar que uma consulta sem filtro mostre dados de outra clínica (ata, seção 3).
- O banco escolhido, PostgreSQL ([ADR-001](ADR-001-postgresql-como-banco-de-dados.md)), suporta vários schemas no mesmo banco.

## Opções consideradas

1. Um schema por clínica (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas (escolhida).
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando nas consultas.

## Decisão

Cada clínica ganha um schema próprio `clinica_<slug>` com as tabelas do dia a dia. O schema `public` guarda só `tenants` e `users`. Um middleware identifica a clínica do usuário logado e troca o `search_path` da conexão a cada requisição. As migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`; clínicas novas são criadas com `tenants:criar`.

## Prós e contras das opções

### Um schema por clínica

- Pró: uma consulta esquecida não enxerga outra clínica (ata, seção 3).
- Contra: Rafael já previa que seria preciso um jeito de migrar todos os schemas e de criar o schema de cada clínica nova (ata, seção 3).

### Coluna `clinica_id` em banco único

- Contra: "basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata, seção 3). Descartada pelo risco de vazamento.

## Consequências

### Positivas

- Isolamento físico entre clínicas durante 2019–2022, sem incidente de vazamento registrado nas fontes.

### Negativas

- O tempo de migration cresceu com o número de clínicas: em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos; em 2022-04-12, com 380 schemas, o `tenants:migrate` levou cerca de 5h30. Clínicas não migradas ficaram com erro 500 no painel, na API e nos lembretes (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Estado misto durante o deploy, com parte das clínicas no schema novo e parte no antigo (postmortem, "Causa raiz").
- Toda tabela nova da clínica precisava ir para `database/migrations/tenant`; se fosse para a pasta normal, a tela quebrava (`docs/ARQUITETURA.md`).
- Foi substituída pelo schema único com `tenant_id` em 2022 ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)). O código de schemas foi removido em `827b1b7`.

Observação de fonte: em 2022, a DPO escreveu que unificar os dados "não é proibido" pela LGPD, mas muda o nível de proteção que vinha "de graça" pela separação (`contexto/emails/2022-05-03-dpo-criptografia.md`). Isso não contradiz o motivo de 2019 (orientação do advogado de buscar o isolamento mais forte viável); só mostra que a separação por schema não era exigência legal.

## Evidências

- Commits: `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção do schema por clínica).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Tenancy/GerenciadorSchemas.php`, `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `docs/ARQUITETURA.md`; `contexto/slack/arquitetura.md` (2019-05-14); `docs/postmortems/2022-04-12-deploy-travado.md`.
