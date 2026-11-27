# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Date:** 2019-04-01
- **Relações:** nenhuma declarada (é base de [ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md), que depende desta)

## Contexto e problema

A Horalis começou em abril de 2019 como um MVP de três meses para três clínicas parceiras. O projeto Laravel nasceu no commit `c5c258b` (2019-04-01) já configurado para PostgreSQL (`DB_CONNECTION=pgsql` no `.env.example` e serviço `postgres` no `docker-compose.yml`).

No kickoff técnico do dia seguinte a escolha aparece como fato consumado: "Banco: Postgres (o Rafael já deixou configurado)" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2). A ata registra os motivos da stack (time domina PHP/Laravel, prazo curto), mas não registra nenhum motivo específico para o banco.

**Needs Input:** por que PostgreSQL e não outro banco (por exemplo MySQL, mais comum com Laravel na época)? A ata não diz, e o `contexto/LEIA-ME.md` avisa que, para algumas coisas, a resposta do time atual foi "sempre foi assim". Quem decidiu (Rafael Lima) já saiu da empresa.

## Fatores de decisão

- Prazo de três meses para o MVP (ata do kickoff, seção 1).
- O CTO já tinha deixado o ambiente configurado antes do kickoff (ata, seção 2).
- **Needs Input:** critérios técnicos ou de experiência do time que levaram ao PostgreSQL.

## Opções consideradas

1. PostgreSQL (escolhida).
2. **Needs Input:** as fontes não registram alternativas avaliadas.

## Decisão

Usar PostgreSQL como banco relacional único da aplicação.

## Prós e contras das opções

### PostgreSQL

- Pró: suporte a múltiplos schemas no mesmo banco com `search_path`, recurso que viabilizou o isolamento por clínica decidido no mesmo kickoff ([ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md)). Isso é consequência observada no código (`app/Http/Middleware/DefinirSchemaTenant.php`, commit `7a4da6a`), não motivo registrado.
- Pró: suporte nativo no Laravel (driver `pgsql`).
- Contra: **Needs Input** (nenhum contra foi registrado nas fontes).

## Consequências

### Positivas

- O banco atravessou todas as fases do sistema: schema por clínica (2019–2022), schema único com `tenant_id` (desde 2022) e a ida para o RDS na AWS (2021). Hoje roda em PostgreSQL 16 (`docker-compose.yml`, commit `c83bd4a`).
- Recursos do PostgreSQL usados no código atual, como `ilike` na busca de pacientes por nome (`app/Http/Controllers/PacienteController.php`).

### Negativas

- O `now()` do PostgreSQL em UTC, combinado com horários gravados no fuso de Brasília, causou os lembretes adiantados de 2022-11-08 (`contexto/slack/geral.md`, commit `81c9949`). É um efeito de uso, não do banco em si.

## Evidências

- Commits: `c5c258b` (projeto inicial com `pgsql`), `ea99585` (postgres 13), `3962b4f` (postgres 15), `c83bd4a` (postgres 16).
- Arquivos: `.env.example`, `docker-compose.yml`, `config/database.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
