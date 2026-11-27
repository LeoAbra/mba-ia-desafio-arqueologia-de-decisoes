# ADR-005: Envio síncrono de lembretes por comando agendado no cron

- **Status:** Superseded
- **Date:** 2019-06-03
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1). A ata já previa "Lembretes: comando agendado no cron (detalhes com a Juliana)" e "Envio de e-mail: SMTP do provedor da VPS por enquanto" (seção 2).

Em 2019-06-03, Juliana anunciou o lembrete pronto: comando `lembretes:enviar` no cron a cada 10 minutos, pegando quem tem atendimento nas próximas 24 horas. Rafael respondeu: "por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md`).

## Fatores de decisão

- Volume pequeno: três clínicas (`contexto/slack/arquitetura.md`, 2019-06-03).
- Prazo do MVP e time de duas pessoas (ata, seção 1).
- **Needs Input:** as fontes não dizem se uma fila foi cogitada em 2019; o "por enquanto" indica que a solução era vista como provisória, mas não há registro de alternativa avaliada.

## Opções consideradas

1. Comando agendado no cron que envia os e-mails de forma síncrona, um a um (escolhida).
2. **Needs Input:** nenhuma alternativa registrada para 2019.

## Decisão

O comando `php artisan lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos (o cron do servidor chama `schedule:run` a cada minuto), passa por todas as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP e grava `lembrete_enviado_em` (`docs/ARQUITETURA.md`, "Lembretes"; commit `2187466`).

## Prós e contras das opções

### Envio síncrono no comando agendado

- Pró: nada novo para operar além do cron que já existia na VPS.
- Contra: o tempo do comando cresce com o número de lembretes e depende da velocidade do SMTP.

## Consequências

### Positivas

- Lembretes no ar para as três parceiras no lançamento do MVP.

### Negativas

- Em 2020-02-10 o comando levou 14 minutos. Como o cron chama a cada 10 minutos, a execução seguinte começava antes da anterior acabar e as duas pegavam os mesmos agendamentos: pacientes receberam o lembrete duas ou três vezes. O envio síncrono, com uma conexão SMTP por e-mail e o SMTP da VPS lento à tarde, era a causa (`contexto/slack/arquitetura.md`, 2020-02-11).
- Foi substituída pela fila Redis com worker dedicado ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)); `lembretes:enviar` virou `lembretes:enfileirar` no commit `d79772d`.

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail), `4115d91` (não manda lembrete para agendamento cancelado), `136dc02` (testes do comando de lembrete), `d79772d` (o comando é substituído).
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2); `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `docs/ARQUITETURA.md` ("Lembretes").
