# ADR-007: Interface `CanalLembrete` para desacoplar o envio do canal

- **Status:** Accepted
- **Date:** 2020-03-10
- **Relações:** nenhuma declarada (é base de [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) e [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal.md), que dependem desta)

## Contexto e problema

Em 2020-03-10 a empresa decidiu adicionar SMS aos lembretes ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). Na mesma conversa, Helena pediu: "um dia vai ter WhatsApp, deixa preparado" (`contexto/slack/arquitetura.md`, 2020-03-10).

Até ali, o job de lembrete enviava e-mail diretamente por uma classe `Mailable` (`app/Mail/LembreteConsulta.php`). A questão era como colocar um segundo canal, e no futuro um terceiro, sem amarrar o job a um provedor.

## Fatores de decisão

- Haveria mais canais: SMS na hora e WhatsApp no futuro (Helena, 2020-03-10).
- O job não deveria chamar o provedor de SMS diretamente (Rafael, 2020-03-10).
- Simplicidade no começo: "por enquanto simples: um canal pra todo mundo, configurado no .env" (Rafael, 2020-03-10).

## Opções consideradas

1. O job chama o provedor de SMS diretamente.
2. Interface `CanalLembrete` com `enviar($paciente, $mensagem)`, com o e-mail e o SMS como implementações (escolhida).
3. Canal escolhido por clínica nas configurações (pergunta da Juliana), adiado em favor de um canal global no `.env`.

## Decisão

Criar a interface `CanalLembrete`; o e-mail vira "só uma implementação dela" e o SMS outra; "quando vier whatsapp é só mais uma". O canal ativo é um só para todas as clínicas, configurado por variável de ambiente (Rafael, 2020-03-10; commits `850b301` e `ecca671`).

## Prós e contras das opções

### Chamada direta ao provedor no job

- Contra: acopla o job ao provedor e obriga mexer no job a cada canal novo (Rafael: "o job não chama o Twilio direto").

### Interface `CanalLembrete`

- Pró: canal novo entra como mais uma implementação, sem mexer no job.
- Contra: uma camada a mais de abstração para um único canal ativo na época.

### Canal por clínica

- Contra: mais complexo; adiado ("por enquanto simples").

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (Marcos); Juliana: "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12; [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal.md)).
- Permitiu um canal de log para desenvolvimento (`8e6ba6a`), hoje o `LogCanal` que envolve os canais reais quando o driver é `log`.

### Negativas

- A seleção de canal continua global (lista fixa em `config/lembretes.php`), sem escolha por clínica.

## Evidências

- Commits: `850b301` (interface de canal para os lembretes), `ecca671` (configuração do canal no env), `8e6ba6a` (canal log em dev), `4c4d6a8` (testes dos canais), `16d93d2` (cadeia com fallback sobre a mesma interface).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
