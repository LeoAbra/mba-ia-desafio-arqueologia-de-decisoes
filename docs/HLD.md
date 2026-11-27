# HLD: Horalis no estado atual

- **Referência:** HEAD da `main` (último commit de código: `989d7cc`, 2025-11-18).
- **Base:** conferido no código (`app/`, `config/`, `routes/`, `database/migrations/`, `docker-compose.yml`, `docker/`). O que só se sabe pelos rastros, como a infraestrutura de produção, que não está versionada no repositório, está indicado como tal.
- **Decisões:** cada escolha com ADR vigente aponta para ela. Índice em [docs/adrs/README.md](adrs/README.md).

> `docs/ARQUITETURA.md` (2019) descreve um sistema que não existe mais: schema por clínica, `tenants:migrate`, VPS, envio síncrono de e-mail, anexos em disco local e sessão em arquivo. Ele fica no repositório como rastro histórico; o retrato atual é este documento.

## 1. Objetivo técnico

A Horalis é um SaaS multi-tenant de agendamento para clínicas (cerca de 900 clínicas ativas em 2025-02, segundo `contexto/slack/geral.md`). O sistema precisa:

- dar à equipe da clínica (admin, recepção, profissional) um painel web para agenda, pacientes, anexos de exames e lista de espera;
- oferecer ao app do paciente uma API estável para ver horários livres, marcar, reagendar, listar e cancelar consultas, sem quebrar versões antigas do app;
- enviar lembretes automáticos de consulta com 24 horas de antecedência, por WhatsApp ou SMS, para reduzir faltas;
- manter os dados de cada clínica isolados e proteger dados sensíveis de saúde e o CPF (LGPD);
- permitir deploys com uma única migration, independentemente do número de clínicas.

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-002](adrs/ADR-002-monolito-laravel-com-blade.md)), empacotado numa única imagem (`docker/Dockerfile`) que roda em três papéis:

- **app**: PHP-FPM atrás do nginx, servindo o painel Blade e a API `/api/v1`;
- **worker**: `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`;
- **scheduler**: `php artisan schedule:work`, que dispara `lembretes:enfileirar` a cada 10 minutos.

Dados e estado ficam fora das instâncias da aplicação, que são stateless:

- **PostgreSQL** ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)), com schema único e `tenant_id` em todas as tabelas da clínica ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md));
- **Redis**: fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)), cache, travas e sessões ([ADR-013](adrs/ADR-013-sessoes-no-redis.md));
- **S3**: anexos, com download por URL pré-assinada ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

Integrações externas: WhatsApp Cloud API da Meta e Twilio (SMS) para lembretes ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal.md), [ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), e Sentry para erros.

```
Equipe da clínica ──HTTPS──▶ nginx ──FastCGI──▶ app (Laravel: painel Blade + API /api/v1)
App do paciente ───HTTPS/JSON──▶ ┘                 │        │        │
                                                   │        │        └──S3 API──▶ S3 (anexos)
                                              SQL ─┘        └─ Redis ─▶ Redis (fila, cache, sessões)
                                                ▼
                                            PostgreSQL
scheduler ──(a cada 10 min)── lembretes:enfileirar ──▶ Redis (fila notificacoes)
worker ◀── Redis ── EnviarLembreteAgendamento ──HTTPS──▶ WhatsApp Cloud API │ fallback ▶ Twilio SMS
app / worker / scheduler ──HTTPS──▶ Sentry
```

**Ambientes.**

- **Desenvolvimento** (`docker-compose.yml`): `nginx`, `app`, `worker`, `scheduler`, `postgres` (16), `redis` (7.2) e `s3` (S3Mock, simulando o bucket `horalis-anexos`). Os canais de lembrete usam o driver `log` (`LEMBRETES_WHATSAPP_DRIVER=log`, `LEMBRETES_SMS_DRIVER=log`), e na primeira subida o contêiner `app` roda migrations e seed (`docker/entrypoint.sh`).
- **Produção** (segundo os rastros, sem IaC no repositório): AWS ([ADR-011](adrs/ADR-011-migracao-da-vps-para-aws.md)), com RDS PostgreSQL, ElastiCache Redis, bucket S3 privado com criptografia, duas instâncias da aplicação atrás de balanceador e um contêiner de worker (`contexto/slack/arquitetura.md`, 2021-06-07 e 2021-08-10; `docs/postmortems/2022-04-12-deploy-travado.md`). O deploy é feito por pipeline.

## 3. Componentes

Componentes do container de aplicação (detalhados no [C3](c4/horalis-c3.puml)):

| Componente | Responsabilidade | Onde |
|------------|------------------|------|
| Painel web | Login da equipe, agenda do dia, novo agendamento, mudança de status, pacientes (cadastro, busca por nome e por CPF, ficha), profissionais, lista de espera, upload e download de anexos | `routes/web.php`, `app/Http/Controllers/*Controller.php`, `resources/views/` |
| API v1 do paciente | Token, horários livres, agendamentos (listar, criar ou reagendar, cancelar) | `routes/api.php`, `app/Http/Controllers/Api/V1/` ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)) |
| Autenticação | Sessão (guard `web`) para a equipe; tokens Sanctum Bearer para pacientes | `config/auth.php`, `app/Http/Controllers/Auth/LoginController.php`, `app/Http/Controllers/Api/V1/AuthController.php` ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)) |
| Tenancy | Middleware `tenant` (`IdentificarTenant`) define o tenant pelo usuário ou paciente autenticado; `TenantContext` guarda o tenant da requisição; trait `BelongsToTenant` com `TenantScope` filtra e preenche `tenant_id` | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)) |
| Agenda / disponibilidade | Cálculo de horários livres (faixas, bloqueios, feriados, conflitos) usado pelo painel e pela API | `app/Agenda/Disponibilidade.php`, `config/feriados.php` |
| Modelos de domínio | Eloquent: `Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera` | `app/Models/` |
| Criptografia | Cast `encrypted` em `cpf` e `notas_clinicas`; `HashCpf` (HMAC-SHA256) para busca e unicidade | `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php` ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md)) |
| Armazenamento de anexos | Grava em `tenants/{id}/agendamentos/{id}/{uuid}.{ext}` no disco `s3` e gera URL temporária de 10 minutos | `app/Anexos/ArmazenamentoAnexos.php` ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Enfileirador de lembretes | Comando `lembretes:enfileirar`: por clínica, calcula "agora" no fuso da clínica, seleciona agendamentos `agendado` ou `confirmado` nas próximas 24 h sem lembrete e despacha um job por agendamento, com trava de 1 h no cache | `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php` ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)) |
| Job de lembrete | `EnviarLembreteAgendamento` na fila `notificacoes` (`$tries=3`, `$timeout=30`, `$backoff=[30,120,300]`); monta a mensagem e grava `lembrete_enviado_em` | `app/Jobs/EnviarLembreteAgendamento.php` |
| Canais de lembrete | Interface `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-canal-lembrete.md)); `FabricaDeCanais` monta `CanalComFallback` com `whatsapp` e depois `sms`; `WhatsAppCloud`, `SmsTwilio`; `LogCanal` quando o driver é `log` | `app/Lembretes/`, `config/lembretes.php` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal.md), [ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md)) |
| Eventos de agendamento | `AgendamentoStatusAlterado`, com os listeners `RegistrarMudancaDeStatus` (log) e `AvisarListaEspera` (marca `avisado_em` nas entradas da lista de espera do dia e registra em log) | `app/Events/`, `app/Listeners/`, `app/Providers/EventServiceProvider.php` |
| Relatórios | Comando `relatorios:faltas {clinica} --mes=` (taxa de faltas por profissional) | `app/Console/Commands/RelatorioFaltas.php` |
| Health check | `GET /health` retorna `{"status":"ok"}` | `routes/web.php` |

## 4. Fluxo de requisição

### 4.1 Painel: criar agendamento

1. O navegador envia `POST /agendamentos` ao nginx, que repassa ao PHP-FPM (`docker/nginx/default.conf`).
2. Grupo `web`: cookies criptografados, sessão no Redis ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e CSRF.
3. `auth` valida o usuário da sessão; `tenant` carrega o `Tenant` do `tenant_id` do usuário e o grava no `TenantContext` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).
4. O controller valida os dados; as consultas Eloquent recebem o filtro `where tenant_id = ?` do `TenantScope`, e a criação preenche `tenant_id` automaticamente.
5. `Disponibilidade` verifica conflito e horários livres; o agendamento é gravado no PostgreSQL.
6. Mudanças de status disparam `AgendamentoStatusAlterado` (log e lista de espera).

### 4.2 API: marcar consulta pelo app

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`: o tenant é localizado pelo slug, o paciente é autenticado (senha com hash) e um token Sanctum é emitido ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)).
2. `GET /api/v1/horarios?profissional_id&servico_id&data` com `Authorization: Bearer <token>`: `auth:sanctum` resolve o paciente dono do token, e `tenant` define o tenant pelo `tenant_id` do paciente.
3. `POST /api/v1/agendamentos`: dentro de transação, com `lockForUpdate` no profissional, verifica conflito (409 se ocupado) e se o horário está na agenda (422). Com `reagendar_de`, cancela o agendamento anterior. Retorna 201 com `AgendamentoResource`.
4. `DELETE /api/v1/agendamentos/{id}` cancela só agendamentos do próprio paciente (404 para os de outro, `c982411`).

### 4.3 Lembretes (assíncrono)

1. O `scheduler` executa `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping`.
2. Para cada clínica, o comando calcula a janela `[agora, agora+24h]` no fuso da clínica (`Tenant::agora()`, correção de `81c9949`) e despacha `EnviarLembreteAgendamento` para a fila `notificacoes` no Redis, com a trava `lembretes:enfileirado:{id}` (1 h).
3. O `worker` consome o job, recarrega o agendamento e ignora cancelados ou já lembrados. O `CanalComFallback` tenta o WhatsApp (só se `aceita_whatsapp` e houver telefone) e, se não for possível ou falhar, o SMS (Twilio). Se todos falharem, lança `FalhaNoEnvioDoLembrete`, e o job é tentado de novo com backoff; esgotadas as tentativas, vai para `failed_jobs`.
4. Em caso de sucesso, grava `lembrete_enviado_em`.

### 4.4 Anexos

Upload em `POST /agendamentos/{id}/anexos` (pdf, jpg, png ou txt até 10 MB) para o S3. O download em `GET /anexos/{id}` redireciona para uma URL pré-assinada de 10 minutos; o arquivo não passa pela aplicação nem fica público ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

## 5. Modelo de dados

Schema único no PostgreSQL ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)). Todas as tabelas de clínica têm `tenant_id` (FK para `tenants`, indexada).

| Tabela | Campos principais | Observações |
|--------|-------------------|-------------|
| `tenants` | `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`) | A clínica. A coluna `schema` foi removida em 2022 |
| `users` | `tenant_id`, `name`, `email`, `password`, `papel` (`admin`, `recepcao`, `profissional`) | Equipe da clínica |
| `profissionais`, `servicos` | `tenant_id`, nome, `ativo`; serviço com `duracao_minutos` | |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | Faixas semanais |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica toda), `data`, `data_fim` | Férias e folgas; feriados vêm de `config/feriados.php` |
| `pacientes` | `tenant_id`, `nome`, `cpf` (criptografado), `cpf_hash` (HMAC), `telefone`, `email` (único por tenant), `data_nascimento`, `senha` (hash, para o app), `aceita_whatsapp` | [ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md) |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `link_teleconsulta`, `convenio`, `notas_clinicas` (criptografado), `lembrete_enviado_em` | |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | O conteúdo fica no S3 |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | tokens Sanctum (polimórfico para `Paciente`), `expires_at` | |
| `failed_jobs`, `password_resets` | padrão do Laravel | |

Relacionamentos principais: `tenants 1─N users | pacientes | profissionais | servicos | agendamentos`; `agendamentos N─1 pacientes | profissionais | servicos`; `agendamentos 1─N anexos`; `profissionais 1─N disponibilidades | bloqueios`.

Fora do PostgreSQL: arquivos de anexos (S3); fila, cache, travas e sessões (Redis).

## 6. Interfaces públicas

### 6.1 Entrada

| Interface | Consumidor | Autenticação |
|-----------|------------|--------------|
| Painel web (HTML, `routes/web.php`): `/login`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera` | Equipe da clínica, pelo navegador | Sessão + CSRF |
| `POST /api/v1/auth/token` | App do paciente | e-mail, senha e slug da clínica |
| `GET /api/v1/horarios`, `GET /api/v1/agendamentos`, `POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}` | App do paciente | Bearer (Sanctum); throttle `api` |
| `GET /health` | Balanceador e monitoramento | nenhuma |
| Comandos Artisan: `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` (conversão de dados legados) | Scheduler e operação | acesso ao contêiner |

Contrato da API: versionado na URL; mudanças incompatíveis viram `/api/v2`, mantendo a v1 ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). O app 3.0 ainda usa a v1.

### 6.2 Saída

| Sistema | Protocolo | Uso |
|---------|-----------|-----|
| WhatsApp Cloud API (Meta), `graph.facebook.com/{versao}/{phone_number_id}/messages` | HTTPS/JSON, Bearer token | Lembrete por template `lembrete_consulta` (pt_BR) |
| Twilio, `api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` | HTTPS, form, Basic Auth | Lembrete por SMS (fallback) |
| Amazon S3 | API S3 (HTTPS) | Anexos; URLs pré-assinadas entregues ao navegador |
| Sentry | HTTPS (SDK `sentry-laravel` 4) | Erros e exceções |

Não há envio de e-mail no HEAD: o canal de e-mail foi removido (`5b4aca3`), o mailhog saiu do compose (`9ca4b39`) e `MAIL_MAILER=log`.

## 7. Escalabilidade

- **Aplicação horizontal:** sem estado local (sessão no Redis, arquivos no S3), por isso várias instâncias rodam atrás do balanceador ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)). Em produção são duas instâncias, segundo os rastros. `TrustProxies` está configurado para rodar atrás do balanceador (`69b2887`).
- **Processamento assíncrono:** o envio de lembretes fica fora do caminho da requisição e do scheduler; o enfileiramento leva segundos, e o worker pode ser replicado. A trava por agendamento e a verificação de `lembrete_enviado_em` evitam duplicidade.
- **Migrations:** uma única execução de `php artisan migrate`, independentemente do número de clínicas; acabou o crescimento linear com 380 ou mais schemas que travou o deploy de 2022 ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).
- **Banco:** uma única instância PostgreSQL (RDS) concentra todas as clínicas; as tabelas de clínica têm índice em `tenant_id`, e `lista_espera` tem índice em `(tenant_id, data_desejada)`. Há uma maior clínica com cerca de 30 mil pacientes, e a busca por nome com `ilike` foi considerada suficiente para esse volume em 2023 (`contexto/slack/geral.md`, 2023-06-06).
- **Scheduler:** processo único com `withoutOverlapping`; o enfileiramento itera clínica por clínica.

## 8. Segurança

- **Isolamento entre clínicas:** `tenant_id` + escopo global Eloquent + middleware `tenant` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)), coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` e `tests/Feature/Tenancy/IdentificarTenantTest.php`. Na API, o tenant vem do dono do token, não de um header enviado pelo cliente (`9356b12`).
- **Dados sensíveis (LGPD):** `cpf` e `notas_clinicas` criptografados pela aplicação (cast `encrypted`, chave `APP_KEY`); `cpf_hash` com HMAC-SHA256 e chave própria `CPF_HASH_KEY`, para busca exata e unicidade sem guardar o CPF em claro; `cpf`, `cpf_hash` e `senha` ficam ocultos na serialização ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md)). Em produção, o RDS também tem criptografia de disco (e-mail da DPO).
- **Autenticação:** equipe por sessão (senha com hash, cookies criptografados, CSRF); pacientes por token opaco Sanctum, um por dispositivo e revogável ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)); throttle no grupo `api`.
- **Anexos:** bucket privado, URL pré-assinada de 10 minutos, validação de tipo e tamanho no upload, objetos separados por tenant no caminho ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).
- **Autorização na API:** o paciente só enxerga e altera os próprios agendamentos (`$request->user()->agendamentos()`).
- **Consentimento:** WhatsApp só para pacientes com `aceita_whatsapp` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal.md)).
- **Segredos:** credenciais de Twilio, Meta, AWS e chaves por variáveis de ambiente; o `.env` não é versionado (`.gitignore`).

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4, `app/Exceptions/Handler.php`, `config/sentry.php`; DSN por `SENTRY_LARAVEL_DSN`). Desde o postmortem de 2022 há um alerta para mais de 500 eventos iguais em 5 minutos (ação registrada em `docs/postmortems/2022-04-12-deploy-travado.md`; a configuração fica no Sentry, fora do repositório).
- **Logs:** canal `stderr` (`LOG_CHANNEL=stderr`, `config/logging.php`), coletado pela plataforma de contêineres. Eventos de domínio registrados: mudança de status de agendamento (`RegistrarMudancaDeStatus`), aviso à lista de espera, falha de canal de lembrete (`Log::warning` no `CanalComFallback`) e envios simulados pelo `LogCanal` em desenvolvimento.
- **Health check:** `GET /health` (`tests/Feature/HealthTest.php`); no compose, o `app` só fica saudável depois de migrations e seed (`/tmp/horalis-pronto`).
- **Jobs:** falhas esgotadas vão para `failed_jobs` e podem ser reprocessadas com `queue:retry`; o comando de enfileiramento informa quantos lembretes despachou.
- **Ausências:** não há métricas de aplicação, tracing (`SENTRY_TRACES_SAMPLE_RATE=0`) nem painel de fila no repositório.

## 10. Riscos

Riscos e problemas observados no HEAD e nos rastros. Não são decisões; ficam aqui para quem for evoluir o sistema.

| # | Risco | Evidência | Impacto |
|---|-------|-----------|---------|
| R1 | **Isolamento depende da disciplina no código.** O `TenantScope` só filtra quando há tenant no `TenantContext`; fora de requisição (comandos, jobs) o escopo fica inativo, e consultas com `DB::table`, SQL cru ou `withoutGlobalScopes` ignoram o filtro. `relatorios:faltas` e `lembretes:enfileirar` filtram `tenant_id` manualmente. | `app/Tenancy/TenantScope.php`; ata de 2022-05-20 ("Riscos discutidos") | Vazamento de dados entre clínicas se um novo comando, job ou consulta esquecer o filtro |
| R2 | **`TenantContext` singleton em processos longos.** No worker, o contexto não é definido nem limpo por job; hoje o job busca por id, mas novos jobs que dependam do escopo podem ler sem filtro ou com o tenant de outro job. | `app/Providers/AppServiceProvider.php`, `app/Jobs/EnviarLembreteAgendamento.php` | Mesmo do R1, em processamento assíncrono |
| R3 | **Horários sem fuso.** `inicio` e `fim` ficam em horário local da clínica, sem fuso, e o "agora" é calculado em PHP no fuso de cada clínica. Qualquer comparação com `now()` do banco (UTC) volta a errar. | incidente de 2022-11-08 (`contexto/slack/geral.md`), `81c9949`, `app/Models/Tenant.php` | Lembretes e horários livres errados |
| R4 | **Chaves de criptografia.** `APP_KEY` cifra `cpf` e `notas_clinicas`, e `CPF_HASH_KEY` gera o hash. Rotação ou perda sem recriptografar torna os dados ilegíveis ou a busca por CPF inútil. O `.env.example` traz valores fixos de desenvolvimento. | `app/Models/Paciente.php`, `app/Criptografia/HashCpf.php`, `.env.example` | Perda de dados sensíveis ou exposição se a chave de dev for usada fora |
| R5 | **Tokens da API não expiram.** `config/sanctum.php` tem `expiration => null`; a revogação depende de apagar o token. | `config/sanctum.php`, `40d1dc9` | Token de celular perdido continua válido até ser revogado |
| R6 | **Redis como ponto único.** Fila, cache, travas de deduplicação, `withoutOverlapping` e sessões usam o mesmo Redis. | `.env.example`, `config/session.php`, `config/queue.php` | Falha no Redis derruba login e lembretes ao mesmo tempo |
| R7 | **Banco único para todas as clínicas.** Uma instância de RDS, sem réplica de leitura no repositório; migrations pesadas afetam todas as clínicas ao mesmo tempo. | postmortem de 2022; ata de 2022-05-20 | Indisponibilidade global em incidente de banco |
| R8 | **Dependência de provedores de mensagem.** Instabilidade do Twilio já prendeu jobs e repetiu SMS (2024-03-11). Paciente sem telefone não recebe lembrete (não há mais e-mail). O template do WhatsApp depende de aprovação na Meta. | `contexto/slack/arquitetura.md` (2024-03-12), `app/Lembretes/` | Faltas e custo |
| R9 | **Possível SMS duplicado.** O job envia e só depois grava `lembrete_enviado_em`; se o processo cair entre os dois passos, a nova tentativa reenvia. | `app/Jobs/EnviarLembreteAgendamento.php` | Lembrete repetido |
| R10 | **Aviso à lista de espera não envia mensagem.** `AvisarListaEspera` só marca `avisado_em` e grava log; não há canal que avise o paciente. | `app/Listeners/AvisarListaEspera.php` | Funcionalidade percebida como entregue sem efeito para o paciente |
| R11 | **Infraestrutura de produção fora do repositório.** RDS, ElastiCache, S3, balanceador, pipeline e alertas só são conhecidos pelos rastros. | ausência de IaC; [ADR-011](adrs/ADR-011-migracao-da-vps-para-aws.md) (Needs Input) | Conhecimento concentrado em pessoas |
| R12 | **Documentação legada enganosa.** `docs/ARQUITETURA.md` descreve o sistema de 2019 como se fosse atual, e o contrato da API vive num workspace do Postman fora do repositório. | `docs/ARQUITETURA.md`; `contexto/slack/arquitetura.md` (2022-01-19) | Agentes de IA e pessoas novas tratam como vigente o que já mudou |
| R13 | **Pendências da DPO sem confirmação nas fontes:** atualização do RIPD e restrição de acesso direto ao banco de produção. | `contexto/emails/2022-05-03-dpo-criptografia.md`; ata de 2022-05-20 | Conformidade LGPD |
| R14 | **Papéis sem autorização visível nas rotas.** `User` tem `papel` (`admin`, `recepcao`, `profissional`), mas as rotas do painel só exigem `auth` e `tenant`. | `routes/web.php`, `app/Models/User.php` | Profissional pode acessar o que seria só da recepção ou do admin |
