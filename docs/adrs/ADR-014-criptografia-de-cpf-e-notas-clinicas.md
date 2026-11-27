# ADR-014: Criptografia em nível de campo para CPF e notas clínicas, com hash do CPF para busca

- **Status:** Accepted
- **Date:** 2022-05-04
- **Relações:** nenhuma declarada (é pré-condição de [ADR-015](ADR-015-schema-unico-com-tenant-id.md), que depende desta)

## Contexto e problema

Depois do incidente de 2022-04-12 (`docs/postmortems/2022-04-12-deploy-travado.md`), a equipe passou a avaliar a unificação dos dados das clínicas num schema único. Rafael e Helena consultaram a DPO, Paula Mendes. Na resposta de 2022-05-03, ela explicou que unificar não é proibido pela LGPD, mas tira a proteção que vinha "de graça" pela separação, e que a criptografia de disco do banco na AWS não protege contra acesso pela aplicação nem contra consultas mal escritas que tragam registros de outra clínica (`contexto/emails/2022-05-03-dpo-criptografia.md`).

O problema era proteger dados sensíveis (notas clínicas) e o CPF caso a separação física deixasse de existir, sem perder a busca por CPF, que a recepção usa o tempo todo.

## Fatores de decisão

- Orientação da DPO: notas clínicas e CPF gravados já criptografados pela aplicação, campo a campo (item 1 do e-mail).
- A criptografia em repouso do RDS não basta para o risco de consulta entre clínicas (item 2).
- A busca por CPF precisa continuar funcionando (item 3).
- Unificar só depois da criptografia em produção e dos dados existentes convertidos (item 4).

## Opções consideradas

1. Confiar só na criptografia de disco do banco gerenciado (descartada pela DPO, item 2).
2. Criptografar CPF e notas clínicas campo a campo, com um hash com chave do CPF para a busca (escolhida).

## Decisão

Rafael respondeu em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (`contexto/emails/2022-05-03-dpo-criptografia.md`). `cpf` (em `pacientes`) e `notas_clinicas` (em `agendamentos`) usam o cast `encrypted` do Laravel; a coluna `cpf_hash` guarda um HMAC-SHA256 do CPF com chave própria (`CPF_HASH_KEY`), separada do banco; um comando converteu os dados existentes em todos os schemas.

## Prós e contras das opções

### Só criptografia de disco

- Pró: já existia, sem custo de implementação.
- Contra: não protege contra acesso pela aplicação, consultas ou rotinas com acesso ao banco (DPO, item 2).

### Criptografia de campo + hash do CPF

- Pró: quem olha a tabela vê texto embaralhado; só a aplicação, com a chave, lê (DPO, item 1).
- Pró: busca exata por CPF preservada pelo hash, que não permite voltar ao número (DPO, item 3).
- Contra: deixa de ser possível buscar CPF por trecho; só busca exata pelo hash.

## Consequências

### Positivas

- Os casts e o `cpf_hash` estavam em produção em 2022-05-17, cumprindo a condição da unificação (`contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração").
- A unicidade de CPF no cadastro passou a ser verificada pelo hash (`app/Http/Controllers/PacienteController.php`).

### Negativas

- Os dados ficam dependentes das chaves da aplicação (`APP_KEY` para o cast `encrypted` e `CPF_HASH_KEY` para o hash); perda ou troca dessas chaves sem recriptografar deixa os dados ilegíveis (o risco está no HLD).
- A DPO também recomendou registrar a mudança no RIPD e restringir o acesso direto ao banco de produção; as fontes não confirmam se isso foi feito.

## Evidências

- Commits: `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes de criptografia e busca por CPF).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md` ("Condição para a migração").
