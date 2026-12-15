# CLAUDE.md

Regras deste projeto para o Claude Code. Ajustes específicos do projeto ficam na seção "Projeto", no fim do arquivo.

## Fluxo da fábrica
O ciclo da issue roda pela Fábrica nativa do Claude Code (plugin `fabrica-cc`, repositório `fabrica-claude-code`). O ciclo completo tem duas aprovações humanas, a spec antes de qualquer código e o PR antes do merge; a trilha leve, para issue clara e não sensível, tem só a do PR. `/fabrica-cc:status <nº>` mostra em que ponto a issue está, e `/fabrica-cc:avancar <nº>` roda as etapas até o próximo portão.

1. Issue com a label `agente` → `/fabrica-cc:triagem <nº>`. Se faltar informação: perguntas na issue + `precisa-info`. Numa issue `P` ou `M` clara e não sensível, a triagem publica uma spec curta e aplica `trilha-leve`, e o fluxo segue direto para o passo 4.
2. `/fabrica-cc:spec <nº>`: a spec, com critérios de aceite, vai num comentário da issue que começa com `<!-- fabrica-cc:spec -->` → `spec-pronta`.
3. O usuário aplica `spec-aprovada`. Sem essa label, aplicada pelo usuário depois da última versão da spec, não escreva código para a issue. A exceção é a trilha leve: com `trilha-leve` aplicada pela triagem, a spec curta libera a implementação sem `spec-aprovada` (ADR 0018 da Fábrica).
4. `/fabrica-cc:implementar <nº>`: o subagente `implementador` trabalha numa worktree própria, escreve o teste de cada critério e roda `make lint` e os testes que o sandbox permite. Testes que precisam de Docker ficam com o CI do PR. Falhou duas vezes → pare e reporte na issue com `escalonado`.
5. `/fabrica-cc:revisar <nº>`: um revisor novo a cada rodada, contra a spec (na trilha leve, sem revisor) → PR com `Fixes #<nº>` e evidência por critério → CI verde → `pronto-revisao`.
6. O usuário revisa e aprova o merge.

O agente fala com o GitHub pela identidade do GitHub App da Fábrica: `fabrica-cc-gh` no lugar de `gh` e `fabrica-cc-git` para `push`, `fetch` e `pull`. Mudança em `.github/workflows/` é enviada pelo usuário (ADR 0021 da Fábrica). A Fábrica anterior (plugin `fabrica`, skills `/fabrica:*`) está aposentada: não a use neste repositório, porque as duas gerações usam as mesmas labels.

Documentos: `docs/prd.md` (produto) e `docs/adr/` (decisões de arquitetura). As specs ficam nos comentários das issues.

## Idioma
- Código em **inglês**: nomes de variáveis, funções, classes, arquivos e pastas.
- Em **português**: comentários, documentação, issues, specs, PRs e descrições de commit.

## Git e GitHub
- A `main` nunca recebe commit ou push direto; toda mudança entra por PR a partir de uma branch da `main` atualizada.
- Branches: `<tipo>/<nº-da-issue>-<descricao-curta>`, em minúsculas e com hífens (ex.: `feat/12-tela-login`). Sem issue, omita o número.
- Todo `feat` e `fix` começa por uma issue. `chore`, `docs` e `style` pequenos podem ir sem issue.
- Commits no padrão Conventional Commits, prefixo em inglês e descrição em português, no imperativo, minúsculas e sem ponto final: `feat: adiciona tela de login`.
- Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `build`, `ci`, `perf`.
- O título do PR segue o mesmo padrão (vira a mensagem do squash). Merge com squash, apagando a branch, só depois da confirmação do usuário.

## Segredos
- Nunca commitar credenciais, tokens ou `.env`. Versione um `.env.example` sem valores reais.
- `.env`, `.env.local`, `.env.development` e `.env.test` só têm valores de dev ou de homologação: o agente os lê. Os segredos de produção ficam no provedor (os secrets do deploy), nunca na máquina.
- Os hosts e os literais de produção (prefixos de chave, nomes de variáveis) ficam listados em `.fabrica/producao.txt`. As etapas de agente não rodam comando que os cite.
- Antes de cada commit, revise o que está em stage (`git diff --staged`).

## Versões e dependências
- Projeto novo nasce na **LTS mais recente** do runtime (ex.: Node) e na versão estável atual de cada dependência principal. Confira na hora, pela fonte oficial (ex.: `https://nodejs.org/dist/index.json`) ou pelo Context7; nunca use a versão de memória do modelo.
- Fixe a versão do runtime num lugar só, lido pelo CI e pelo Docker (ex.: `.nvmrc`), e repita a faixa em `engines` do `package.json`.
- Quando sair uma LTS nova, a atualização entra por um PR `chore` com lint, testes e build verdes.

## Projeto
<!-- Stack, comandos (make test, make lint, make e2e), arquitetura e convenções deste projeto. -->
Projeto em definição: ainda sem stack, comandos ou PRD. A pesquisa, os requisitos já combinados e as decisões em aberto estão em [`docs/contexto.md`](docs/contexto.md), que é o ponto de partida do PRD e do backlog.
