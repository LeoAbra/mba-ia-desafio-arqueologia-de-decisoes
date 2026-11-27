# ADR-002: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Date:** 2019-04-02
- **Relações:** nenhuma declarada (é base de [ADR-009](ADR-009-api-rest-versionada-na-url.md), que depende desta)

## Contexto e problema

Em abril de 2019 a Horalis precisava colocar um MVP de agendamento em produção para três clínicas parceiras em três meses; o prazo era "inegociável" porque a primeira mensalidade começava em julho (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1). O escopo eram formulários e listagens: agenda, cadastro de pacientes, marcação e relatório simples. O time eram duas pessoas: Rafael Lima (CTO) e Juliana Prado.

A pergunta era como construir o sistema: um único projeto com telas no servidor ou back-end e front-end separados.

## Fatores de decisão

- Rafael e Juliana dominam PHP e Laravel e já tinham entregado projetos assim (ata, seção 2).
- O prazo de três meses não dava para aprender uma stack nova nem manter dois projetos, API e front (ata, seção 2).
- As telas do MVP são formulários e listagens, sem interface muito dinâmica (ata, seção 2).

## Opções consideradas

1. Monólito em PHP com Laravel e telas em Blade, sem front-end separado (escolhida).
2. Back-end em Node com uma SPA em React.

## Decisão

Construir a Horalis como um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado nem build de JavaScript. No mesmo dia do projeto inicial, o commit `92b00f0` removeu o front-end do skeleton (Vue, Sass, webpack) com a mensagem "vamos de blade puro".

## Prós e contras das opções

### Monólito Laravel + Blade

- Pró: usa o conhecimento que o time já tem, o que cabe no prazo do MVP.
- Pró: um só projeto para manter.
- Contra: Rafael comentou que pode fazer sentido rever "se houver app ou front mais rico" (ata, seção 2).

### Node + SPA em React

- Contra: ninguém do time tinha experiência real com essa combinação, e o prazo não comportava a curva de aprendizado (ata, seção 2).
- Contra: dois projetos para manter (API + front).

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01 (`contexto/slack/arquitetura.md`).
- Quando veio o app do paciente, em 2021, a API foi construída dentro do mesmo monólito, em `routes/api.php` ([ADR-009](ADR-009-api-rest-versionada-na-url.md)). O painel continua em Blade no HEAD (`resources/views/`).
- O framework foi atualizado ao longo dos anos sem trocar de stack: Laravel 5.8 → 6 → 8 → 9 → 10 (commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).

### Negativas

- Todas as responsabilidades (painel, API, lembretes, comandos) ficam no mesmo código e na mesma imagem de contêiner, separadas só pelo processo que roda (PHP-FPM, worker, scheduler).
- O microsserviço de agenda previsto em `docs/ARQUITETURA.md` ("Próximos passos") nunca aconteceu; o documento ficou desatualizado nesse ponto.

## Evidências

- Commits: `c5c258b` (projeto inicial Laravel 5.8), `92b00f0` (remove front-end do skeleton), `5a498bb` (layout base do painel em Blade), `40d1dc9` (Laravel 10 e PHP 8.2).
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `docs/ARQUITETURA.md` (seção "Visão geral").
