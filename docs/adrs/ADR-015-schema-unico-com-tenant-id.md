# ADR-015: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Date:** 2022-05-20
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto e problema

Em 2022-04-12 o deploy da release 2.14 precisou de uma coluna nova em `agendamentos` em todos os schemas de clínica ([ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md)). O `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas ainda não migradas ficaram com erro 500 no painel, na API e nos lembretes. Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy" (`docs/postmortems/2022-04-12-deploy-travado.md`).

A reunião de 2022-05-20 tratou dessa ação. Rafael apresentou os dois problemas que qualquer opção precisava resolver: (1) o tempo de migration cresce com o número de clínicas (380, com previsão de mais de 600 até o fim de 2023); (2) durante o deploy existe um estado misto entre clínicas (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Fatores de decisão

- Migration que roda uma vez só, independentemente do número de clínicas.
- Fim do estado misto durante o deploy.
- Não depender de uma técnica que o time não domina nem arriscar vazamento por conexões reaproveitadas.
- Manter a proteção dos dados sensíveis após perder a separação física: condição da DPO ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)).

## Opções consideradas

1. (a) Manter um schema por clínica, com migrations em paralelo por schema.
2. (b) Um banco por clínica.
3. (c) Schema único com Row Level Security (RLS) do PostgreSQL.
4. (d) Schema único com coluna `tenant_id` e escopo global na aplicação (escolhida).

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id` num schema único. A trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual da requisição; os jobs carregam o tenant; `tenants:migrate` deixa de existir e volta a ser `php artisan migrate`. A unificação só começaria depois da criptografia de campos em produção ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)). A janela de migração em produção foi concluída num sábado, com contagens batendo em todas as tabelas (`contexto/slack/arquitetura.md`, 2022-06-27).

## Prós e contras das opções

### (a) Migrations em paralelo por schema

- Pró: protótipo da Juliana reduziria de 5h30 para cerca de 50 minutos com 8 processos.
- Contra: só reduz o tempo; continua crescendo com as clínicas, mantém o estado misto e o paralelismo é limitado pela carga do banco no horário de uso; índices em paralelo podem derrubar o desempenho (Thiago).

### (b) Um banco por clínica

- Contra: piora a migração (380 bancos) e complica o custo e a gestão de conexões; o limite de conexões do RDS já preocupava.

### (c) RLS do PostgreSQL

- Contra: conflita com o pool de conexões, porque uma requisição pode herdar a variável de sessão da anterior e enxergar outra clínica; o mesmo vale para os jobs.
- Contra: ninguém do time domina RLS. Rafael registrou que a ideia pode ser revisitada se o time ganhar experiência.

### (d) `tenant_id` + escopo global

- Pró: migration única e sem estado misto ("ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém").
- Contra: uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação: testes de isolamento e revisão obrigatória desses usos.
- Contra: a separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro. Mitigação: [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md).

## Divergência entre as fontes sobre o motivo

- **Ata de 2022-05-20:** o motivo é o deploy (tempo de migration e estado misto). A ata registra que a provável redução da instância do RDS, citada por Thiago, foi um "efeito colateral bem-vindo" e "**Não foi motivo da escolha**"; Rafael pediu para não vender a mudança internamente como economia, "porque o motivo é o deploy".
- **#geral, 2023-10-17:** Helena, montando a apresentação para o conselho, escreveu que "a unificação do banco foi pra economizar no RDS", e Thiago respondeu "sim, a conta caiu bastante depois disso" (`contexto/slack/geral.md`).

**Fonte adotada:** a ata. Ela é o registro escrito da própria reunião que tomou a decisão, feito no dia, com os cinco participantes técnicos, e trata a questão da economia de forma explícita para descartá-la como motivo. A mensagem de 2023 foi escrita 17 meses depois, de memória (o `contexto/LEIA-ME.md` alerta que chat "nem sempre é preciso"), por alguém que não estava na reunião. A resposta do Thiago confirma o efeito (a conta caiu), não o motivo. A redução de custo fica registrada como consequência, não como motivação.

## Consequências

### Positivas

- `php artisan migrate` normal, uma vez só por deploy; nenhum `tenants:migrate` no HEAD.
- Testes de isolamento entre clínicas na suíte (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, commit `f61f605`).
- Menos conexões e metadados; a conta da AWS caiu depois da migração (`contexto/slack/geral.md`, 2023-10-17), um efeito que não motivou a escolha.

### Negativas

- O isolamento passa a depender da disciplina no código: o escopo global só filtra quando há tenant no contexto (`app/Tenancy/TenantScope.php`).
- A reescrita do `lembretes:enfileirar` na unificação introduziu a comparação de horário em UTC que fez os lembretes saírem 3 horas adiantados até o hotfix de 2022-11-08 (`contexto/slack/geral.md`; commit `81c9949`).
- A API precisou de ajuste para identificar o tenant pelo dono do token (`9356b12`).

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema `public` com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove schema por clínica).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27); `contexto/slack/geral.md` (2022-11-08, 2023-10-17).
