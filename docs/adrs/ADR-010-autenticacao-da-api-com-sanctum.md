# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Date:** 2021-02-17
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url.md)

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes. Até então só a equipe da clínica fazia login, por sessão no painel. Um requisito apareceu na discussão: se o paciente perde o celular ou a clínica bloqueia o paciente, o acesso precisa ser derrubado (`contexto/slack/arquitetura.md`, 2021-02-17).

## Fatores de decisão

- Revogação simples de acesso (Juliana: "jwt stateless é chato de revogar... como derruba o token?").
- Não "reinventar sessão em cima de jwt" com blacklist ou refresh (Rafael).
- Pacote oficial do Laravel, "menos uma dependência de terceiro" (Beatriz).

## Opções consideradas

1. JWT com o pacote tymon/jwt-auth, que Beatriz usava no emprego anterior.
2. JWT com blacklist no cache ou token curto com refresh (resposta de Beatriz ao problema de revogação).
3. Laravel Sanctum com token opaco guardado no banco (escolhida).

## Decisão

Laravel Sanctum, com token opaco guardado no banco e um token por dispositivo; revogar é apagar a linha (Rafael: "fechado: REST, /api/v1, Sanctum com um token por dispositivo").

## Prós e contras das opções

### JWT (pacote tymon/jwt-auth)

- Pró: experiência prévia da Beatriz.
- Contra: stateless, difícil de revogar (Juliana).
- Contra: dependência de terceiro (Beatriz).

### JWT com blacklist ou refresh

- Contra: reinventa sessão em cima de JWT (Rafael).

### Sanctum

- Pró: revogação imediata apagando o token (Rafael).
- Pró: oficial do Laravel (Beatriz).
- Contra: consulta ao banco a cada requisição autenticada. Isso é característica do token opaco e não foi discutido nas fontes.

## Consequências

### Positivas

- O paciente se autentica em `POST /api/v1/auth/token` com e-mail, senha e slug da clínica, e recebe um token Bearer nomeado pelo dispositivo (`app/Http/Controllers/Api/V1/AuthController.php`).
- A recepção define a senha do app na ficha do paciente (`7e10085`).

### Negativas

- Com um schema por clínica, a tabela `personal_access_tokens` ficava no schema da clínica, e o app precisava mandar o slug no login e no header `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (2021-02-18). Depois da unificação ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)), o tenant passou a ser identificado pelo dono do token, e o middleware de cabeçalho foi removido (`9356b12`).
- A coluna `expires_at` existe desde `40d1dc9`, mas `config/sanctum.php` mantém `expiration` nulo: os tokens não expiram sozinhos. O risco está no HLD.

## Evidências

- Commits: `4381c6b` (instala Sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
