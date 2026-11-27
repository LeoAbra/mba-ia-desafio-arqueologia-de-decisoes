# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Date:** 2021-08-10
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel era a padrão do Laravel, em arquivo, em `storage/framework/sessions` (`docs/ARQUITETURA.md`, "Autenticação"; `SESSION_DRIVER=file` no `.env.example` do commit `c5c258b`).

Quando a segunda instância da aplicação entrou no balanceador, em 2021-08-09, apareceu "gente sendo deslogada do nada". Juliana explicou: "sessão também tá em arquivo... trocou de instância, perdeu a sessão" (`contexto/slack/arquitetura.md`, 2021-08-10). Foi o mesmo incidente dos anexos ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

## Fatores de decisão

- Sessão válida em qualquer instância atrás do balanceador (2021-08-10).
- Reaproveitar o Redis que já existia para a fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)), no ElastiCache: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael).

## Opções consideradas

1. Manter sessão em arquivo e uma instância só.
2. Sessão no Redis (escolhida).

**Needs Input:** as fontes não registram se outras opções foram consideradas, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

"No mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (Rafael, 2021-08-10). O driver de sessão e o de cache passaram para Redis (`4e96d46`).

## Prós e contras das opções

### Sessão em arquivo

- Contra: sessão presa à instância; usuários deslogados ao trocar de instância.

### Sessão no Redis

- Pró: compartilhada entre instâncias, sem serviço novo para operar.
- Contra: o Redis passa a ser dependência do login no painel, além da fila.

## Consequências

### Positivas

- Duas instâncias de volta ao balanceador em 2021-08-18, sem perda de sessão (`contexto/slack/arquitetura.md`).
- No HEAD, `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis` (`.env.example`), e `config/session.php` usa Redis como padrão.

### Negativas

- Fila, cache, travas de deduplicação de lembretes e sessões dependem do mesmo Redis. Uma falha nele afeta login e lembretes ao mesmo tempo (o risco está no HLD).

## Evidências

- Commits: `4e96d46` (sessões no Redis), `c5c258b` (sessão em arquivo no projeto inicial).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-18); `docs/ARQUITETURA.md` ("Autenticação", estado anterior); `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
