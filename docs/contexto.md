# Contexto: memória compartilhada entre projetos e CLIs

Documento de partida para o `/fabrica:prd`. Ele reúne a pesquisa, os requisitos já combinados e as decisões em aberto, cada uma com opções e uma recomendação. **Não é o PRD:** as decisões são tomadas na entrevista do `/fabrica:prd`, que escreve o `docs/prd.md`.

Escrito em 2026-11-16, a partir de uma análise feita numa sessão do Claude Code em `~/projetos`.

## 1. Objetivo

Ter uma memória de longo prazo **única**, que valha para todos os projetos em `~/projetos` (fabrica, kairo, ancora e os próximos) e para as três CLIs de agente em uso ou em avaliação: **Claude Code**, **OpenCode** e **Antigravity CLI** (`agy`).

A memória guarda o que não está no código nem no histórico do git: quem é o usuário e como ele prefere trabalhar, decisões e restrições de cada projeto, combinados sobre o fluxo e ponteiros para recursos externos.

## 2. Problema atual

A memória automática do Claude Code é separada por diretório de sessão, em `~/.claude/projects/<diretório-codificado>/memory/`. Em 2026-11-16 havia quatro pastas relevantes:

| Pasta de sessão | Arquivos |
|---|---|
| `~/projetos` | `MEMORY.md`, `fabrica-de-software.md` (34 linhas), `ancora-e-docker-sandboxes.md`, `idioma-portugues.md` |
| `~/projetos/fabrica` | `MEMORY.md`, `fabrica-de-software.md` (28 linhas), `gh-pr-edit-projects-classic.md`, `idioma-portugues.md` |
| `~/projetos/kairo` | `MEMORY.md`, `worktree-compartilhado.md`, `idioma-portugues.md` |
| `~/projetos/ancora` | vazia |

Além disso, há uma dúzia de pastas vazias criadas por sessões em diretórios temporários (`/tmp/...`).

Problemas observados:

- **Divergência.** O `fabrica-de-software.md` existe em duas pastas e já tem conteúdos diferentes (34 contra 28 linhas). Hoje a sincronização é manual: uma regra da própria memória diz "memória copiada entre elas; sincronizar quando mudar", e isso não acontece de forma confiável.
- **Duplicação.** O `idioma-portugues.md` está copiado em três pastas.
- **Presa a uma ferramenta.** Só o Claude Code lê essas pastas. OpenCode e Antigravity não enxergam nada disso.
- **Presa a uma máquina.** A pasta fica em `~/.claude`, que não entra na VM do `sbx` nem vai para outra máquina (como o runner previsto na Fase 1 da fábrica).

O formato atual é bom e deve ser aproveitado: um arquivo por fato, frontmatter com `name`, `description` e `metadata.type` (`user`, `feedback`, `project`, `reference`), links `[[nome]]` entre memórias e um índice `MEMORY.md` com uma linha por memória.

## 3. Requisitos já combinados

Combinados com o usuário em 2026-11-16, antes do PRD:

1. **Sem aplicativo de terceiros.** Nada de servidor, banco ou binário externo como fonte da verdade. O motivo é não ficar preso a um fornecedor (ver §5.1).
2. **Markdown em disco, versionado com git**, num repositório privado (`ftenorio99/memoria`). O git dá o histórico, a revisão e a sincronização entre máquinas.
3. **Memória curada, não capturada.** Só entra o que o agente ou o usuário decide registrar. Nunca a saída bruta de ferramentas, como o texto de uma issue lido com `gh`. Isso mantém a memória fora do canal que o [ADR 0008 da fábrica](https://github.com/ftenorio99/fabrica/blob/main/docs/adr/0008-texto-externo-fora-do-prompt.md) fechou (texto externo fora do prompt).
4. **Índice curto, leitura sob demanda.** O agente carrega só o índice no início da sessão e abre cada memória quando ela for relevante (ver §5.2).
5. **Funciona nas três CLIs** com o mesmo conteúdo e as mesmas instruções de uso.
6. **O instalador roda no host, pelo usuário.** O agente que implementa este projeto roda na VM do `sbx`, que não enxerga `~/.claude`, `~/.agents` nem `~/.gemini`. Por isso o agente desenvolve e testa o instalador com um `HOME` falso, e quem o aplica na máquina é o usuário. O instalador mostra o que vai mudar antes de mudar e é idempotente.
7. **Implementado pela própria fábrica:** `/fabrica:setup`, `/fabrica:prd`, `/fabrica:backlog` e o ciclo de cada issue.

## 4. O que cada CLI lê hoje

Versões instaladas na máquina em 2026-11-16: Claude Code (atual), OpenCode v2.3.0 e Antigravity CLI (`agy`) 1.5.9.

| | Claude Code | OpenCode v2 | Antigravity CLI |
|---|---|---|---|
| **Regras globais** | `~/.claude/CLAUDE.md`, com import `@caminho` | `~/.config/opencode/AGENTS.md`; na falta dele, `~/.claude/CLAUDE.md`; ou caminhos em `instructions` na config | `~/.gemini/config/` (o caminho exato do arquivo de regras global **ainda não foi verificado**) |
| **Regras do projeto** | `CLAUDE.md` | `AGENTS.md`; o `CLAUDE.md` só **se não houver `AGENTS.md`** | `AGENTS.md` ou `GEMINI.md`, e `.agents/rules/*.md` |
| **Skills globais** | `~/.claude/skills/<nome>/SKILL.md` | `~/.config/opencode/skills`, `~/.claude/skills` e `~/.agents/skills` | `~/.gemini/config/skills` (app e IDE) e `~/.gemini/antigravity-cli/skills` (CLI); **não** lê `~/.agents/skills` |
| **Skills do projeto** | `.claude/skills` | `.opencode/skills`, `.claude/skills` e `.agents/skills` | `.agents/skills` |
| **Memória própria** | auto memory em `~/.claude/projects/.../memory/`; a configuração `autoMemoryDirectory` existe, mas o comportamento dela **não foi verificado** | não tem | tem `brain/` e resumos de conversa próprios, em formato não documentado |

Fontes: documentação do OpenCode v2 (via Context7, páginas "Skills" e "Rules"), skills embutidas do `agy` em `~/.gemini/antigravity-cli/builtin/skills/` (`agy-customizations`, `plugin`) e a tabela de suporte do ai-memory, que integra as três CLIs.

Consequências:

- **Uma skill no formato Agent Skills (`SKILL.md`) serve às três CLIs.** Basta instalá-la, ou ligá-la por link simbólico, em `~/.claude/skills`, `~/.agents/skills` e `~/.gemini/antigravity-cli/skills`.
- **O `AGENTS.md` é o denominador comum das regras de projeto.** No kairo, o `AGENTS.md` só traz as regras do Next.js, então o OpenCode e o Antigravity não veriam as regras da fábrica que estão no `CLAUDE.md` (ver D3).

## 5. Alternativas avaliadas

### 5.1 ai-memory (descartado como dependência)

[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), v3.4.7 (lançada em 2026-11-15), licença MIT. É um servidor local em Rust, com um wiki markdown versionado em git e um índice SQLite derivado. Os hooks capturam prompts e chamadas de ferramenta, e cada sessão nova recebe um resumo e uma passagem de bastão. Suporta oficialmente as três CLIs.

Por que não usar como base:

- **Dependência de terceiro**, mantida por uma só pessoa, com um release a cada dois ou três dias. O `ai-memory setup` altera a configuração global de todas as CLIs.
- **A captura automática conflita com o ADR 0008.** A saída de ferramentas (inclusive o texto de issue) volta no resumo da próxima sessão. O `SECURITY.md` do projeto marca esse conteúdo como não confiável, mas admite que nenhum filtro impede injeção de prompt.
- **Fica difícil no `sbx`.** O binário e os hooks teriam que ir para dentro de cada VM, e o servidor no host precisaria aceitar conexões dela.
- **Sobrepõe o estado da fábrica**, que já vive no GitHub (labels, specs, lições).

O que vale aproveitar como ideia: o markdown como fonte da verdade, com qualquer índice sendo derivado e reconstruível; a memória por projeto mais um perfil do usuário que vale para todos; e o "envelhecimento" que nunca apaga de fato, porque o git guarda tudo.

### 5.2 Paper "Memorilla: Latent Semantic Memory for LLMs" (inspiração, não aplicável)

[arXiv 2610.21375v3](https://arxiv.org/html/2610.21375v3) (Stanford e outros, v3 de 2026-11-03). Transforma documentos em embeddings e treina um módulo de cerca de 194 milhões de parâmetros que injeta 16 "tokens de memória" antes do prompt de um modelo aberto congelado. Exige GPU, treino e acesso às camadas do modelo: **não funciona com Claude nem com modelos fechados por API**.

Princípios aproveitados:

- **Contexto completo é pior que contexto selecionado.** No paper, o contexto completo perde em quase todas as métricas. Daí o requisito 4: índice curto, leitura sob demanda.
- **Gravar uma vez e regravar só o que mudou.**
- **Separar por escopo** (projeto, usuário), para que remover uma memória seja simples.

O resumo do paper veio da leitura de cerca de 30% do texto original. As seções finais (limitações) só foram vistas resumidas e merecem conferência se forem usadas como argumento.

## 6. Esboço do desenho (para discutir no PRD)

```
memoria/                     ← este repositório (ferramenta)
  README.md
  AGENTS.md / CLAUDE.md      ← ver D3
  docs/                      ← prd, adr, este contexto
  skills/memory/SKILL.md     ← como ler, gravar, atualizar e podar memórias
  scripts/install.sh         ← liga a skill e o índice nas três CLIs (roda no host)
  scripts/test-*.sh          ← testes com HOME falso

<dados>                      ← onde ficam as notas (ver D1)
  MEMORY.md                  ← índice: uma linha por memória
  user/                      ← perfil e preferências (idioma etc.)
  projects/<projeto>/        ← decisões e restrições de cada projeto
  references/                ← ponteiros para recursos externos
```

- **Leitura:** cada CLI carrega o `MEMORY.md` pelas regras globais (import no `~/.claude/CLAUDE.md`, `instructions` no OpenCode, regra global no Antigravity). O agente abre os arquivos pelo índice quando precisa.
- **Escrita:** pela skill, que aplica o formato (um fato por arquivo, frontmatter compatível com o atual), confere se já existe memória sobre o assunto antes de criar outra, converte datas relativas em absolutas e atualiza o índice.
- **Busca:** o índice e o `grep` dão conta de dezenas ou centenas de arquivos. Um índice BM25 ou de embeddings local só entra se o volume pedir, sempre derivado dos arquivos.

Os nomes de pastas e arquivos ficam em inglês, pela regra de idioma do `CLAUDE.md`. O conteúdo das memórias fica em português.

## 7. Decisões em aberto

### D1. Onde ficam as notas, diante da proteção da `main`

Os hooks do git da fábrica são **globais** (`core.hooksPath`, instalados pelo `/fabrica:setup`) e recusam commit na `main`/`master` em todos os repositórios da máquina. Uma memória gravada várias vezes por dia esbarra nisso.

| Opção | Prós | Contras |
|---|---|---|
| **a. Separar ferramenta e dados (recomendada).** A ferramenta (skill, instalador, docs) fica aqui e passa pelo fluxo normal da fábrica. As notas ficam num repositório próprio (ex.: `memoria-dados`) cujo branch padrão não se chama `main`/`master` (ex.: `notes`), com commit direto. | Não mexe na proteção da fábrica; o fluxo de PR continua valendo para o código; o histórico das notas fica limpo e separado. | Dois repositórios; o "commit direto" depende de o hook só olhar o nome do branch, o que precisa ser confirmado e documentado. |
| b. Um repositório só, com exceção nos hooks para uma lista de repositórios | Um lugar só | Abre uma brecha na proteção da fábrica; exige um ADR no repositório `fabrica`. |
| c. Cada gravação por PR | Revisão de cada memória | Atrito alto no uso diário; a memória deixa de ser registrada. |

### D2. O que fazer com a memória automática do Claude Code

| Opção | Comentário |
|---|---|
| **a. Desligar a auto memory e usar só esta (recomendada, se a skill cobrir o uso)** | Uma fonte só, sem duas memórias que discordam. |
| b. Apontar o `autoMemoryDirectory` para a pasta de dados | Aproveita o comportamento nativo do Claude, mas o formato e a escrita ficam sob controle do Claude Code, e as outras CLIs só leem. O comportamento dessa configuração precisa ser verificado. |
| c. Manter as duas | Barato agora, mas recria a divergência que motivou o projeto. |

Em qualquer opção há uma **migração única**: unificar as quatro pastas atuais, resolver a divergência do `fabrica-de-software.md` e descartar as pastas vazias.

### D3. `AGENTS.md` como fonte das regras de projeto

O OpenCode ignora o `CLAUDE.md` quando existe `AGENTS.md`, e o Antigravity nem lê o `CLAUDE.md`. **Recomendação:** neste repositório, o `AGENTS.md` traz as regras e o `CLAUDE.md` só as importa (`@AGENTS.md`). Se funcionar bem, a mudança vai para o `templates/CLAUDE.md` da fábrica num PR separado, lá. O commit inicial deste repositório traz o `CLAUDE.md` do template, sem essa inversão, para a decisão ser tomada no PRD.

### D4. Fronteira com as lições da fábrica

A fábrica já registra lições (label `licao`, skill `/fabrica:licao`) no GitHub. **Recomendação:** a lição é sobre o processo da fábrica e continua no GitHub; a memória guarda fatos sobre o usuário e os projetos. A skill de memória não duplica lições: ela pode apontar para elas como referência.

### D5. Como a VM do `sbx` lê e grava a memória

A VM não enxerga `~/projetos/memoria` nem a pasta de dados do host.

| Opção | Comentário |
|---|---|
| **a. Clone da pasta de dados dentro da VM, com pull no início e push ao gravar (recomendada)** | Usa só o git, que a VM já alcança (`github.com` está na política). Conflito de edição simultânea vira conflito de git, raro com um arquivo por fato. |
| b. Só leitura na VM, gravação só no host | Mais simples, mas o agente na VM perde o que aprende. |
| c. Montar a pasta do host na VM | Depende de recurso do `sbx` a verificar; quebra o isolamento que motivou o `sbx`. |

### D6. Stack dos scripts e testes

**Recomendação:** bash e testes em bash (`scripts/test-*.sh`), como no repositório `fabrica`, com `make test` e `make lint` (shellcheck) para o fluxo da fábrica. Não há runtime nem dependência de pacote.

### D7. Poda e consolidação

Sem LLM em segundo plano. **Recomendação:** a skill traz um modo "revisar memórias" que o usuário chama de vez em quando (ex.: ao fechar um marco) para fundir duplicadas, corrigir as desatualizadas e apagar as erradas. O git guarda o que foi removido.

## 8. Pontos a verificar antes ou durante a spec

- [ ] Caminho do arquivo de regras **global** do Antigravity CLI e se ele aceita incluir outro arquivo.
- [ ] Comportamento do `autoMemoryDirectory` do Claude Code e como desligar a auto memory.
- [ ] Se o hook da fábrica bloqueia só `main`/`master` pelo nome do branch (`githooks/fabrica-hook`), o que viabiliza a opção D1-a.
- [ ] Se o `instructions` do OpenCode v2 aceita caminho absoluto com `~`.
- [ ] Se o link simbólico de uma skill é seguido pelas três CLIs (a alternativa é copiar a skill no instalador).

## 9. Riscos

| Risco | Mitigação |
|---|---|
| A memória crescer e o índice deixar de ser curto | Limite de tamanho do índice e o modo de revisão (D7). |
| Memória desatualizada levar o agente a errar | Data absoluta em cada memória; a skill manda conferir arquivo, função ou flag citada antes de recomendar. |
| Injeção de prompt por texto gravado | Memória curada (requisito 3); a skill proíbe colar texto externo. |
| Uma CLI mudar onde lê regras ou skills | O instalador concentra esses caminhos num lugar só, com teste. |
| Segredos gravados por engano | A skill proíbe credenciais; um teste ou hook recusa padrões de token na pasta de dados. |

## 10. Próximos passos

1. `cd ~/projetos/memoria` e `/fabrica:setup` (labels, modo de isolamento e hooks).
2. `/fabrica:prd`, usando este documento como contexto; a entrevista decide D1 a D7.
3. `/fabrica:backlog` e o ciclo das issues.
