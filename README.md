# Horalis: arqueologia de decisões com IA

Entrega do desafio **"Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA"** (MBA Full Cycle, módulo Design Docs com IA). O enunciado original está em [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes#readme).

O objetivo foi reconstruir, a partir do código, do histórico do git (163 commits, de 2019-04 a 2025-11) e dos rastros incompletos (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`), as decisões arquiteturais da Horalis e o retrato da arquitetura de hoje, **sem inventar nada**. O que as fontes não respondem ficou marcado como **Needs Input**.

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[docs/adrs/README.md](docs/adrs/README.md)**: índice das decisões, com a linha do tempo, o gráfico Mermaid das relações, os casos de Needs Input e de divergência, e os 13 candidatos avaliados que **não** viraram ADR, com a justificativa pela regra dos 3 Es.
2. **[docs/adrs/ADR-001 … ADR-016](docs/adrs/)**: 16 ADRs no formato MADR, de 2019 a 2023, cada uma com status, data, relações, contexto, opções, decisão, consequências positivas e negativas, e evidências (commits, arquivos e rastros).
3. **[docs/HLD.md](docs/HLD.md)**: o sistema como está no HEAD (objetivo técnico, arquitetura geral, componentes, fluxos de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e 14 riscos), com links para as ADRs vigentes.
4. **[docs/c4/](docs/c4/)**: diagramas C4-PlantUML do estado atual, em [horalis-c1.puml](docs/c4/horalis-c1.puml) (contexto), [horalis-c2.puml](docs/c4/horalis-c2.puml) (containers, com a tecnologia de cada relação) e [horalis-c3.puml](docs/c4/horalis-c3.puml) (componentes da aplicação Laravel).
5. [docs/adrs/mapeamento.md](docs/adrs/mapeamento.md): artefato intermediário com o inventário de candidatos que deu origem às ADRs.

```
.
├── README.md                 ← este arquivo (processo)
└── docs/
    ├── adrs/
    │   ├── README.md          ← índice, linha do tempo, relações, descartados
    │   ├── mapeamento.md      ← inventário intermediário
    │   └── ADR-001 … ADR-016
    ├── HLD.md
    └── c4/
        ├── horalis-c1.puml
        ├── horalis-c2.puml
        └── horalis-c3.puml
```

Nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md` foi alterado. O histórico do repositório base está intacto, e os commits desta entrega entram por cima do `683762f`.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (app desktop, modelo Claude Opus 5.5) | Agente principal. Leu os rastros, rodou `git log`, `git show` e `git log --diff-filter=D` no terminal, cruzou commit, rastro e código, redigiu ADRs, índice, HLD e C4, e escreveu os scripts de verificação. Teve acesso direto ao terminal, então não foi preciso colar o `git log` na ferramenta. |
| **Plugins do professor** ([devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)): `adrs-management` (`adr-identify`, `adr-generator`, `adr-linker`) e `diagrams-generator` (`c4-diagram-generator`) | Não foram instalados; foram lidos (`gh api .../contents/...`) e **adaptados como prompt**. Do `adr-generator` veio a estrutura MADR em 7 seções e o limite de opções e marcações por ADR. A adaptação foi necessária porque, em português, o gerador traduz status e Needs Input, usa data DD-MM-AAAA e não cita commits, tudo fora do formato pedido. O `c4-diagram-generator` parte de um FDD que este repositório não tem; no lugar dele, a entrada do C4 foi o próprio HLD. |
| **PlantUML** (imagem Docker `plantuml/plantuml`, versão 1.2026.10) | Compilação com o mesmo `-checkonly` do avaliador, rodado logo depois do primeiro nível, e renderização em PNG para revisão visual. Não havia Java na máquina; o Docker substituiu o `plantuml.jar`. |
| **mermaid-cli** (imagem Docker `minlag/mermaid-cli`) | Renderizar os dois diagramas Mermaid do índice antes de publicar, para garantir que não quebram no GitHub. |

Nenhuma API paga foi usada, e nenhuma validação foi simulada: todas as checagens descritas abaixo rodaram de fato.

## Como o trabalho foi organizado

O método foi Research → Plan → Implement, com verificação contínua contra as fontes. O repositório não trazia metodologia própria; a referência foram os plugins do professor.

1. **Requisitos primeiro.** Leitura do enunciado no `README.md` original e montagem de um checklist dos critérios de aceite (detalhado mais abaixo). O texto colado na conversa era uma tradução automática com diferenças importantes; o README do repositório foi tratado como fonte da verdade.
2. **Rastros, em ordem.** `contexto/LEIA-ME.md` primeiro, como pede o enunciado, depois a ata de 2019-04-02, `docs/ARQUITETURA.md`, `#arquitetura` (2019–2025), o postmortem de 2022-04-12, o e-mail da DPO de 2022-05-03, a ata de 2022-05-20 e `#geral` (2022–2025).
3. **Histórico do git.** `git log --reverse` completo, com autor e data; corpos de commit (só os reverts do Meilisearch têm corpo); `git log --diff-filter=D --name-only` para saber o que deixou de existir; `git show --stat` dos commits-chave; e os diffs de `config/lembretes.php`, onde o padrão do canal mudou de `email` para `sms` em 2020.
4. **Código do HEAD.** `docker-compose.yml`, `docker/`, `routes/`, `app/Tenancy`, `app/Lembretes`, `app/Jobs`, `app/Anexos`, models, migrations e `config/`, para saber o que vale hoje.
5. **Mapeamento.** Uma tabela por tema: primeiro registro, commits que implementam, se ainda vale no HEAD, se as fontes dizem o porquê, e o veredito pela regra dos 3 Es ([mapeamento.md](docs/adrs/mapeamento.md)).
6. **ADRs, em ordem cronológica**, com data escolhida dentro da janela da decisão (do primeiro registro ao último commit que a implementa) e coincidindo com um commit ou rastro citado.
7. **Índice**, depois o **HLD** (escrito contra o HEAD, não contra o `ARQUITETURA.md` de 2019) e por fim o **C4**, derivado do HLD. O C1 foi compilado assim que ficou pronto.
8. **Verificação automática** (detalhes abaixo) e só então o commit.

### Checklist dos critérios de aceite (verificado antes do commit)

- [x] 16 arquivos `ADR-NNN-*.md` (faixa de 8 a 16), de 001 a 016 sem buracos, e datas em ordem não decrescente.
- [x] Cada ADR com `Status` (Accepted ou Superseded) e `Date` em AAAA-MM-DD, e com as seções de contexto, opções consideradas, decisão e consequências positivas e negativas.
- [x] Todo hash citado passa em `git cat-file -e`; todo caminho citado existe no HEAD ou no histórico da `main`.
- [x] Relações nos metadados iguais às setas do Mermaid (13 pares, comparados por script); supersede e amend nos dois lados; as ADRs substituídas estão com status `Superseded`.
- [x] Needs Input em 8 ADRs onde as fontes não dão motivo ou alternativas; divergência registrada na ADR-015, com a fonte adotada e o porquê.
- [x] Índice com tabela completa, Mermaid renderizado pelo mermaid-cli e 13 candidatos descartados, com evidência e regra dos 3 Es.
- [x] HLD com as 10 seções e sem nada que deixou de existir apresentado como atual (schema por clínica, `tenants:migrate`, VPS, e-mail, disco local, sessão em arquivo, header `X-Clinica`).
- [x] `plantuml -checkonly "docs/c4/*.puml"` com código 0 (e, como prova de que o teste funciona, código 200 num arquivo propositalmente quebrado).
- [x] `git merge-base --is-ancestor 683762f main` com código 0, e `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` sem saída.

## Prompts escritos ou adaptados

**1. Prompt de condução** (escrito por mim para abrir a sessão no Claude Code; trecho):

```text
Este é um trabalho da FullCycle, da minha pós; você tem total liberdade neste repositório.
Leia o enunciado no detalhe e faça um checklist minucioso dos critérios de aceite.
Você tem que entregar exatamente o que o trabalho pede.
Verifique se precisa usar RPI (Research, Plan, Implement) para resolver o exercício
ou se o repositório já traz a metodologia. Se o repositório for vago, procure nos
repositórios públicos da Full Cycle dicas da aula e use-os como guia.
```

**2. Prompt de geração de ADR**, adaptado do agente `adr-generator` do plugin `adrs-management` para o formato do desafio:

```text
Gere UMA ADR em MADR, em português, para a decisão <tema>, usando SOMENTE as fontes abaixo
(trechos de rastros, saída de git log/git show e arquivos do HEAD).

Formato obrigatório:
- Nome: ADR-NNN-titulo-em-kebab-case.md; título "# ADR-NNN: ...".
- Metadados: **Status:** em inglês (Proposed|Accepted|Rejected|Deprecated|Superseded);
  **Date:** AAAA-MM-DD, igual à data de um commit ou rastro citado e dentro da janela
  [primeiro registro da decisão, último commit que a implementa].
- Relações só com os termos supersedes, superseded by, amends, amended by, depends on,
  relates to, sempre com link relativo. Supersede/amend precisam aparecer nas duas ADRs.
- Seções: Contexto e problema; Fatores de decisão; Opções consideradas; Decisão;
  Prós e contras das opções; Consequências (### Positivas / ### Negativas); Evidências.
- Evidências: pelo menos um hash de commit e um caminho de arquivo que existam na main,
  e os rastros de onde saiu o porquê.

Regras:
- Cada motivo, alternativa e consequência cita a fonte (quem disse, onde, quando).
- Se a fonte não diz o porquê ou as alternativas, escreva "Needs Input:" e diga o que
  falta saber. NÃO preencha com o que parece razoável. Não traduza "Needs Input".
- Se duas fontes divergem sobre o motivo, registre as duas versões, diga qual fonte foi
  adotada e por quê (data, proximidade da decisão, quem estava presente).
- Não registre decisões novas nem opinião. Riscos que você enxergar vão para o HLD.
```

**3. Prompt de triagem pela regra dos 3 Es**, adaptado do `adr-identify`:

```text
Para cada candidato do mapeamento, responda em uma linha cada:
Estrutural? (molda componentes, dados ou integrações e é caro de reverter)
Evidente? (aparece como escolha no código, no histórico ou nos rastros, não só como plano)
Estável? (vigorou por tempo relevante; não é POC revertida nem ajuste fino)
Se falhar em qualquer um: vai para "Candidatos avaliados que não viraram ADR", com o
hash ou rastro e o E que falhou. Desconfie de: experimentos revertidos, upgrades de
versão, ferramentas de lint/format, ajustes de timeout, bug fixes, refatorações
internas, planos de documento nunca implementados e remoção de código morto.
```

**4. Prompt de C4 sem FDD** (substituto da entrada do `c4-diagram-generator`):

```text
Não existe FDD. Use docs/HLD.md + docker-compose.yml + app/ como única fonte.
Gere C1, C2 e C3 em C4-PlantUML com !include <C4/...>, um arquivo por nível.
C2: um container para cada processo ou serviço que existe hoje (inclusive worker e
scheduler, que usam a mesma imagem); toda Rel com tecnologia/protocolo.
Proibido desenhar o que saiu: schemas por clínica, VPS, SMTP/e-mail, mailhog,
disco local de anexos, sessão em arquivo, Meilisearch.
Rode `plantuml -checkonly` depois de cada nível.
```

## Onde a IA errou e como percebi

Erros reais desta sessão, cada um pego por uma verificação contra as fontes:

1. **"Remoção do canal de e-mail" proposta como ADR com Needs Input.** No primeiro mapeamento, o commit `5b4aca3` (2023-12-05, "remove canal de e-mail dos lembretes", sem nenhum rastro de discussão) entrou como decisão de 2023 sem motivo conhecido. *Evidência que denunciou:* o `git show` mostra que o commit só apaga `EmailCanal.php`, e o histórico de `config/lembretes.php` mostra que o padrão já tinha mudado de `email` para `sms` em `ecca671` (2020) e que a cadeia montada em `16d93d2` só tem `whatsapp` e `sms`. A classe não era chamada havia anos. *Correção:* virou candidato descartado (falha em "evidente" como decisão nova; é limpeza de código morto), e a mudança de canal ficou nas ADR-008 e ADR-016.

2. **Data e numeração da ADR do PostgreSQL.** A primeira versão datava a decisão pela ata (2019-04-02) e a colocava depois do monólito. *Evidência que denunciou:* a ata diz "Postgres (o Rafael **já deixou configurado**)", e o `.env.example` do commit `c5c258b` já tem `DB_CONNECTION=pgsql` em 2019-04-01. Se o único commit que implementa a escolha é de 04-01, a janela da decisão pode terminar em 04-01, e a data 04-02 cairia fora. *Correção:* data 2019-04-01, ancorada no `c5c258b`, e a ADR passou a ser a 001, mantendo a numeração em ordem de data.

3. **Caminhos que não existem no git.** O texto das ADRs citava `storage/app/anexos` (diretório de runtime mencionado no `ARQUITETURA.md`) e `tymon/jwt-auth` (nome de pacote) entre crases, como caminhos. *Evidência que denunciou:* o script de verificação, que compara cada caminho entre crases com `git log main --name-only` e com o HEAD, marcou os dois como inexistentes, o que reprovaria o critério de evidências. *Correção:* os dois deixaram de ser escritos como caminho (sem crases, e o diretório identificado como "de runtime, não versionado").

4. **S3 em dois lugares diferentes no C4.** O primeiro C1 desenhava o Amazon S3 como sistema externo, enquanto o C2 o tratava como container de dados dentro da fronteira da Horalis (é o bucket da própria empresa, como o RDS). *Evidência que denunciou:* a comparação do C1 com o C2 e com o HLD, que lista o S3 junto de PostgreSQL e Redis como armazenamento da plataforma. *Correção:* o S3 saiu do C1 e ficou só como container no C2 e no C3.

5. **Nome de comando inventado no HLD.** O primeiro rascunho das interfaces públicas chamou o comando de conversão de "`pacientes`/criptografia". *Evidência que denunciou:* `grep signature app/Console/Commands/*.php` mostra `pacientes:criptografar`. *Correção:* nome corrigido no HLD.

6. **Motivo plausível × motivo registrado (unificação do banco).** A explicação que soa natural para a unificação de 2022 é "reduzir custo de RDS", e é isso que o `#geral` de 2023-10-17 afirma. *Evidência:* a ata de 2022-05-20 diz explicitamente que a economia "**Não foi motivo da escolha**" e que "o motivo é o deploy". *Correção:* a ADR-015 registra a divergência, adota a ata e justifica a escolha (registro contemporâneo da reunião decisória contra memória de chat 17 meses depois, de quem não estava na reunião).

## Verificações reproduzíveis

```bash
# restrições
git merge-base --is-ancestor 683762f main && echo ancestral-ok
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'

# hashes citados nas ADRs
grep -ohE '`[0-9a-f]{7,40}`' docs/adrs/ADR-*.md | tr -d '`' | sort -u | \
  while read h; do git cat-file -e "$h^{commit}" || echo "FALTA $h"; done

# C4 (com Java)
java -jar plantuml.jar -checkonly "docs/c4/*.puml"; echo $?
# ou com Docker
docker run --rm -v "$PWD/docs/c4:/data" plantuml/plantuml -checkonly "/data/*.puml"; echo $?
```

## Ambiente da aplicação

Rodar a aplicação não é obrigatório, e nenhuma conclusão desta entrega depende disso. Para subir:

```bash
cp .env.example .env
docker compose up -d --build
```

O painel abre em http://localhost:8080 com `recepcao@bem-estar.test` / `password`. O `.env` é ignorado pelo git (`.gitignore`).
