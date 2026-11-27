# ADR-012: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Date:** 2021-08-10
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-vps-para-aws.md)

## Contexto e problema

Desde 2019 os exames e documentos enviados pela recepção ficavam no disco local do servidor, no diretório storage/app/anexos (de runtime, não versionado), e o download passava pelo Laravel (`docs/ARQUITETURA.md`, "Anexos"; commit `33e9bfb`).

Em 2021-08-09, já na AWS ([ADR-011](ADR-011-migracao-da-vps-para-aws.md)), Thiago subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento relatou que "o anexo sumiu": o upload caía numa instância e o download na outra, e o arquivo dava 404 uma vez sim, outra não. A segunda instância foi retirada até resolver (`contexto/slack/arquitetura.md`, 2021-08-10).

## Fatores de decisão

- Rodar mais de uma instância da aplicação sem perder arquivos (2021-08-10).
- O arquivo "nunca fica público" (Rafael), porque os anexos são exames de pacientes.
- Acesso mínimo: bucket com bloqueio de acesso público e criptografia, e uma role da aplicação só com put/get nele (Thiago).

## Opções consideradas

1. Manter o disco local e voltar a uma instância só (estado durante o incidente).
2. Object storage S3 com download por URL pré-assinada e curta (escolhida).

**Needs Input:** as fontes não registram outras alternativas avaliadas, como disco compartilhado entre instâncias ou balanceador com afinidade de sessão.

## Decisão

Anexos vão para o S3, com download por URL pré-assinada (`temporaryUrl`) que expira em poucos minutos; o arquivo nunca fica público (Rafael, 2021-08-10). No HEAD a validade é de 10 minutos (`app/Anexos/ArmazenamentoAnexos.php`). Em desenvolvimento, um serviço S3 local substitui o bucket. Os cerca de 41 mil arquivos existentes foram copiados por um comando próprio e apagados do disco local depois de conferidas as contagens (2021-08-18 e 2021-08-19).

## Prós e contras das opções

### Disco local e uma instância

- Contra: impede escalar horizontalmente (o incidente de 2021-08-10).

### S3 com URL pré-assinada

- Pró: qualquer instância lê e grava os mesmos arquivos.
- Pró: download direto do S3, sem expor o arquivo publicamente.
- Contra: dependência de um serviço externo e de credenciais AWS na aplicação.

## Consequências

### Positivas

- Duas instâncias voltaram ao balanceador em 2021-08-18; upload e download funcionando alternando instância (`contexto/slack/arquitetura.md`).
- Caminho dos objetos separado por clínica e agendamento (`tenants/{id}/agendamentos/{id}/...`, `app/Anexos/ArmazenamentoAnexos.php`).

### Negativas

- Ajustes posteriores: content-type dos anexos (`6ac7756`) e Flysystem 3 no upgrade para Laravel 9 (`d83fcc2`).
- Quem tiver a URL consegue baixar o arquivo durante a validade dela.

## Evidências

- Commits: `72295a3` (disco S3 e S3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (content-type dos anexos).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19); `docs/ARQUITETURA.md` ("Anexos", estado anterior).
