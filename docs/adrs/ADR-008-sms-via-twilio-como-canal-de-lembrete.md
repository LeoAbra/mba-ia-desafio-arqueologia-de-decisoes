# ADR-008: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Date:** 2020-03-10
- **Relações:**
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal.md)

## Contexto e problema

Em março de 2020 Helena conversou com seis clínicas e todas disseram o mesmo: "paciente não lê e-mail". Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp (`contexto/slack/arquitetura.md`, 2020-03-10).

O problema era reduzir as faltas com um canal de lembrete que o paciente de fato lesse.

## Fatores de decisão

- Faltas altas atribuídas ao e-mail não lido (Helena, 2020-03-10).
- WhatsApp oficial "bem burocrático" na época; SMS "dá pra fazer rápido" (Juliana).
- Usar provedor externo, sem construir nada próprio (Rafael: "provedor externo, não vou inventar nada").
- Twilio: "API simples e tem número brasileiro" (Rafael).

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário (por exemplo 24 h antes e de novo 2 h antes) (Marcos).
2. WhatsApp.
3. SMS por um provedor externo, o Twilio (escolhida).

## Decisão

Enviar os lembretes por SMS pelo Twilio, implementado como um `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)). O canal é global, configurado no `.env`, e o padrão de `config/lembretes.php` passou de `email` para `sms` (`ecca671`). Entrou em produção primeiro nas três parceiras em 2020-03-16 e depois nas demais.

**Needs Input:** a conversa cita só o Twilio. As fontes não dizem se outros provedores de SMS foram comparados (preço, cobertura, entregabilidade) nem qual foi o critério de custo; a planilha de custos citada por Marcos em 2020-03-11 não foi exportada.

## Prós e contras das opções

### Só e-mail, com texto e horário melhores

- Contra: "o paciente não abre o e-mail, não é questão de horário" (Helena); "ficar só no e-mail não resolve as faltas" (Rafael).

### WhatsApp

- Contra: processo oficial burocrático em 2020 (Juliana). Ficou para depois.

### SMS via Twilio

- Pró: entrega rápida e API simples, com número brasileiro.
- Contra: custo por mensagem ("uns centavos", Marcos, 2020-03-11).

## Consequências

### Positivas

- Lembretes chegando por um canal que o paciente lê mais do que e-mail.

### Negativas

- Custo por mensagem. Em 2023, Rafael disse que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp", e a taxa de faltas no piloto com SMS era de 18% (`contexto/slack/geral.md`, 2023-09-12).
- Dependência de provedor externo: em 2024-03-11 a instabilidade do Twilio prendeu jobs e repetiu SMS (`contexto/slack/arquitetura.md`, 2024-03-12).
- Telefones sem DDD precisaram de tratamento (`13eb367`).
- Em 2023 o SMS deixou de ser o canal único e virou fallback do WhatsApp ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal.md)).

## Evidências

- Commits: `8aad430` (canal de SMS Twilio), `ecca671` (canal padrão `sms` no env), `13eb367` (telefone sem DDD no SMS), `16d93d2` (SMS passa a fallback).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16; 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
