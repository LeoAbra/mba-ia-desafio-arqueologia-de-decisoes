# ADR-006: Fila Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Date:** 2020-02-12
- **Relações:**
  - supersedes [ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md)

## Contexto e problema

Em fevereiro de 2020 a Clínica Movimento reclamou que pacientes recebiam o lembrete duas ou três vezes. O comando `lembretes:enviar` ([ADR-005](ADR-005-envio-sincrono-de-lembretes-por-comando-agendado.md)) tinha levado 14 minutos; como o cron o chama a cada 10, duas execuções se sobrepunham e pegavam os mesmos agendamentos. O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde (`contexto/slack/arquitetura.md`, 2020-02-11).

Usar só `withoutOverlapping` resolveria a duplicação, mas não o tempo: a execução seguinte pularia e os lembretes atrasariam. A decisão foi tirar o envio de dentro do comando, mantendo o `withoutOverlapping` junto (mesma conversa).

## Fatores de decisão

- Eliminar lembretes duplicados e atrasados (2020-02-11).
- Não aumentar a carga no Postgres, que "já fica apertado na VPS de tarde" (Rafael, 2020-02-12).
- Não abrir conta na AWS só para ter fila, já que a empresa não estava lá (2020-02-12).
- Solução leve de operar (Juliana: "redis eu topo, é leve").

## Opções consideradas

1. Fila no driver `database` (tabela `jobs` no Postgres).
2. Fila no Amazon SQS.
3. Fila no Redis, com worker em contêiner separado (escolhida).

## Decisão

Redis como backend de fila e um worker dedicado. O comando vira `lembretes:enfileirar`: só seleciona o que tem que sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` "porque vai ter outras coisas lá". Uma trava no cache por agendamento impede despachar o mesmo lembrete duas vezes se o worker atrasar (`contexto/slack/arquitetura.md`, 2020-02-12; commits `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`).

## Prós e contras das opções

### Driver `database`

- Pró: o mais fácil, sem nada novo para subir, só a tabela `jobs` (Marcos).
- Contra: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres da VPS (Rafael).
- Contra: dúvida sobre em qual schema a tabela ficaria, com um schema por clínica (Rafael).

### SQS

- Contra: "a gente nem tá na aws"; Rafael não queria abrir conta na AWS só para ter fila, "se um dia a gente for pra lá a gente revê".

### Redis + worker dedicado

- Pró: leve, sobe como contêiner na VPS.
- Pró: suporte nativo do Laravel.
- Contra: mais um serviço (Redis) e mais um processo (worker com supervisor) para operar.

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e as reclamações de duplicados pararam (2020-02-17 e 2020-02-18).
- Em 2022 os jobs falhos de lembrete ficaram no Redis e puderam ser reprocessados com `queue:retry` (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou").
- O Redis introduzido aqui passou a guardar também as sessões em 2021 ([ADR-013](ADR-013-sessoes-no-redis.md)).

### Negativas

- Timeout e tentativas do job e do worker precisaram ser alinhados depois: em 2024-03-11, com o Twilio instável, o worker (timeout padrão de 60 s) matava o job (timeout de 120 s), que voltava para a fila e às vezes repetia o SMS. Ajustado em `83763e2` (`contexto/slack/arquitetura.md`, 2024-03-12).
- Durante deploys com migration demorada, jobs falham para clínicas não migradas (postmortem de 2022).

## Evidências

- Commits: `e4cf1d5` (Redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (evita lembrete duplicado na fila), `6252025` (tabela de failed jobs).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18); `docs/postmortems/2022-04-12-deploy-travado.md`.
