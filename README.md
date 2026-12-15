# mnemo

Memória de longo prazo compartilhada entre os projetos em `~/projetos` e entre as CLIs de agente (Claude Code, OpenCode e Antigravity CLI), em arquivos markdown versionados com git, sem servidor e sem aplicativo de terceiros.

O nome vem do grego *mnēmē*, memória, na mesma linha editorial do `kairo`.

## Estado

Projeto em definição. Ainda não há código nem PRD. A pesquisa, os requisitos já combinados e as decisões em aberto estão em [`docs/contexto.md`](docs/contexto.md).

## Próximos passos

O projeto é implementado pela [Fábrica nativa do Claude Code](https://github.com/ftenorio99/fabrica-claude-code), com o fluxo descrito no [`CLAUDE.md`](CLAUDE.md):

1. `cd ~/projetos/mnemo` e `/fabrica-cc:setup` (labels, ruleset e arquivos do projeto).
2. O PRD em `docs/prd.md`, escrito a partir do `docs/contexto.md`; a conversa decide D1 a D7.
3. `/fabrica-cc:backlog` e o ciclo de cada issue (triagem, spec, implementação, revisão e PR).

## Como rodar

Ainda não há nada para rodar. Esta seção será preenchida quando existir o instalador.
