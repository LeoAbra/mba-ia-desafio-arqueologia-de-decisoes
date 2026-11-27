# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Relações:**
  - amends [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)

## Contexto e problema

Desde 2020 o lembrete saía por SMS ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), e o WhatsApp tinha ficado para depois por ser burocrático (`contexto/slack/arquitetura.md`, 2020-03-10). Em julho e agosto de 2023 houve um piloto com WhatsApp em 40 clínicas, e as faltas caíram de 18% para 11% (`contexto/slack/geral.md`, 2023-09-12).

A questão era como passar a usar o WhatsApp nos lembretes de todas as clínicas sem perder quem não aceitou receber por WhatsApp nem as mensagens que falham.

## Fatores de decisão

- Redução de faltas no piloto: de 18% (SMS) para 11% (Rafael, 2023-09-12).
- O SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
- Envio de WhatsApp só para quem deu aceite (`aceita_whatsapp`).
- Evitar mais um intermediário guardando dado de paciente e cobrando por mensagem em cima da Meta (Juliana).
- Integração simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (Rafael).

## Opções consideradas

1. Continuar só no SMS (pergunta do Thiago).
2. WhatsApp por um BSP (Business Solution Provider); dois foram avaliados.
3. WhatsApp direto na Cloud API da Meta, com SMS de fallback (escolhida).

## Decisão

A partir de 2023-09-12 o WhatsApp é o canal principal dos lembretes em todas as clínicas, direto pela Cloud API da Meta. Ele só é usado para pacientes com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes. A implementação é mais um `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)) e uma cadeia com fallback (`CanalComFallback`) que tenta os canais na ordem `whatsapp`, `sms`. O aceite fica no cadastro do paciente no painel (`contexto/slack/geral.md`, 2023-09-12).

Esta decisão **altera** a [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md): o SMS continua no sistema, mas deixa de ser o canal único e vira fallback.

## Prós e contras das opções

### Só SMS

- Contra: faltas de 18% no piloto, custo por mensagem maior e leitura menor que o WhatsApp (Rafael).

### WhatsApp via BSP

- Contra: cobra por mensagem em cima do que a Meta já cobra (Juliana).
- Contra: seria mais um intermediário guardando dado de paciente (Juliana).

### Cloud API da Meta + fallback SMS

- Pró: sem intermediário; integração simples (Rafael).
- Pró: quem não aceitou WhatsApp, ou não recebeu, continua recebendo SMS.
- Contra: depende de template aprovado na Meta e de dois provedores externos.

## Consequências

### Positivas

- O job de lembrete quase não mudou (Marcos); "a interface de 2020 se pagou" (Juliana).
- Os números do piloto foram divulgados aos clientes como "nas clínicas do piloto" (2023-09-12 e 2023-09-13).

### Negativas

- Paciente sem telefone não recebe lembrete por nenhum canal. O canal de e-mail, que não estava mais na cadeia, foi removido do código em `5b4aca3` (2023-12-05).
- O aceite de WhatsApp no app do paciente ficou para uma versão seguinte do app (Beatriz, 2023-09-12); as fontes não confirmam se entrou.

## Evidências

- Commits: `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12 e 2023-09-13); `contexto/slack/arquitetura.md` (2020-03-10).
