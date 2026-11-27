# ADR-009: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Date:** 2021-02-17
- **Relações:**
  - depends on [ADR-002](ADR-002-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021, Rafael e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade, e o app precisava de uma API (`contexto/slack/arquitetura.md`, 2021-02-17).

App de loja não permite forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz). A API precisava evoluir sem quebrar versões antigas do app.

## Fatores de decisão

- Não quebrar contrato com versões antigas do app instaladas (Beatriz).
- Versão fácil de enxergar no log e de rotear (Beatriz).
- Simplicidade no app: a versão fica na base URL (Beatriz).
- A API mora no mesmo monólito, em `routes/api.php` (Rafael).

## Opções consideradas

1. REST com a versão na URL, `/api/v1/...` (escolhida).
2. REST com a versão no header (Marcos).

**Needs Input:** `docs/ARQUITETURA.md` (2019) previa "App do paciente em React Native, consumindo uma API GraphQL". A conversa de 2021 não menciona GraphQL; as fontes não dizem se ele foi reavaliado ou por que foi abandonado.

## Decisão

API REST no próprio monólito, com a versão na URL (`/api/v1`). Mudanças grandes viram `/api/v2`, e a v1 continua viva até o pessoal atualizar (Beatriz; Rafael: "vai de URL. simples"). A v1 entrou em produção em 2021-03-24.

## Prós e contras das opções

### Versão na URL

- Pró: visível no log, simples de rotear, base URL no app (Beatriz).
- Contra: considerada menos "correta" que header (Marcos), sem outro contra registrado.

### Versão no header

- Pró: "até seria" mais correto (Beatriz, respondendo ao Marcos).
- Contra: mais difícil de enxergar no log e de rotear.

## Consequências

### Positivas

- O upgrade para Laravel 10 não mudou nada para fora da API (2023-07-05), e o app 3.0 continuou usando `/api/v1` sem precisar de v2 (2023-08-01) (`contexto/slack/arquitetura.md`).
- No HEAD, a API tem `POST /api/v1/auth/token`, `GET /api/v1/horarios`, `GET|POST /api/v1/agendamentos` e `DELETE /api/v1/agendamentos/{id}` (`routes/api.php`); o reagendamento entrou como parâmetro do `POST` (`09c6423`), sem quebrar contrato.

### Negativas

- Painel e API compartilham código e implantação; um deploy problemático derruba os dois (no incidente de 2022-04-12, painel e `GET /api/v1/agendamentos` deram erro 500 juntos, `docs/postmortems/2022-04-12-deploy-travado.md`).
- O contrato da API ficava documentado em um workspace do Postman fora do repositório, e o link quebrou em 2022 (`contexto/slack/arquitetura.md`, 2021-02-22 e 2022-01-19).

## Evidências

- Commits: `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24; 2023-07-05; 2023-08-01); `docs/ARQUITETURA.md` ("Próximos passos").
