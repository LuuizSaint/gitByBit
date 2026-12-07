# Git CheatSheet: Boas Práticas e Conventional Commits

## 1. Commits Atômicos

Cada commit deve representar **uma única unidade lógica de trabalho** — alterações não relacionadas devem ser commitadas separadamente. Um commit é atômico quando não faz mais sentido dividi-lo.

### Ruim vs. Bom

```text
# Ruim (tudo misturado em um único commit)
1a2b3c - Adicionada funcionalidade de cupons (e corrigidos links nos emails) (e refatorado agendador)

# Bom (cada alteração isolada e autocontida)
1a2b3c - Adicionada funcionalidade de cupons
9f5110 - Corrigidos links nos templates de notificação por email
bbc129 - Refatorado o agendador de emails
```

### Vantagens vs. Armadilhas

| Vantagens | Armadilhas *(se usado em excesso)* |
| :--- | :--- |
| **Fácil de entender:** Propósito e impacto claros. | **Granularidade excessiva:** Muitos commits minúsculos difíceis de acompanhar. |
| **Depuração simples:** Fácil achar o commit exato de um bug. | **Perda de contexto:** A visão geral da feature pode se diluir. |
| **Melhor revisão:** Feedback focado em uma tarefa por vez. | **Mais trabalho:** Mais tempo commitando e gerenciando PRs. |
| **Histórico limpo:** Evolução organizada do projeto. | **Reversão de features:** Voltar atrás em features divididas em muitos commits dá mais trabalho. |
| **Reverts e cherry-picks seguros:** Reverter ou copiar sem afetar outras tarefas. | **Legibilidade reduzida:** História da mudança espalhada. |

> **Equilíbrio:** Mantenha commits focados e autocontidos, sem fragmentar a ponto de perderem sentido.

---

## 2. Revise Antes de Commitar

Nunca commite às cegas. Sempre inspecione o que está dentro e fora do stage antes de gravar no histórico.

```bash
# Ruim: adiciona tudo e commita sem conferir
git add .
git commit -m "Fixed login bug"

# Bom: adiciona (tudo ou só o arquivo desejado) e revisa o diff antes
git add src/login.js
git diff --staged
git commit -m "Fixed login bug"
```

### O que costuma passar despercebido sem revisão
* Restos de depuração (`console.log`, variáveis/funções temporárias).
* Código comentado e `TODO`s já concluídos.
* Alterações de outras features misturadas por engano.
* Chaves de API ou segredos (devem estar no `.gitignore`).
* Erros de sintaxe, digitação e formatação.

### Comandos Úteis para Revisão

```bash
git status                 # Lista arquivos alterados
git diff                   # Alterações fora do stage (unstaged)
git diff --staged          # Alterações no stage (prontas para commit)
git diff src/auth.js       # Alterações em um arquivo específico
git diff --word-diff       # Diff detalhado por palavra
```

> **Dica (VS Code / Cursor / IDEs similares):** Use o painel **Source Control** para revisar visualmente os arquivos alterados antes de commitar.

---

## 3. Conventional Commits

Padrão de mensagens que melhora a leitura do histórico, facilita geração de changelogs e automatiza o versionamento (SemVer).

### Estrutura da Mensagem

```text
<type>(<optional scope>): <description>

<optional body>

<optional footer>
```

```bash
git commit -m "<type>(<optional scope>): <description>" \
  -m "<optional body>" \
  -m "<optional footer>"
```

* **Commit inicial:** `chore: init`
* **Merge:** `Merge branch '<branch name>'` *(padrão do Git)*
* **Revert:** `Revert "<reverted commit subject line>"` *(padrão do Git)*

---

### Tipos (`Types`) e Ordem de Decisão

Use a tabela abaixo de cima para baixo para escolher o tipo correto com menos esforço mental (deixando `chore` como último recurso):

| Pergunta | Tipo | Quando usar |
| :--- | :--- | :--- |
| Corrige um bug? | **`fix`** | Corrige bug de API ou UI. |
| Nova funcionalidade ou mudança na API/UI? | **`feat`** | Adiciona, ajusta ou remove funcionalidade na API ou UI. |
| Melhora performance? | **`perf`** | Refatoração focada especificamente em desempenho. |
| Reestrutura código sem mudar comportamento? | **`refactor`** | Reescreve ou reorganiza código sem alterar API/UI. |
| Apenas formatação/estilo? | **`style`** | Espaços, ponto e vírgula, lint (não afeta comportamento). |
| Adiciona ou corrige testes? | **`test`** | Testes novos ou ajustados. |
| Apenas documentação? | **`docs`** | Alterações exclusivas em documentação. |
| Build, dependências ou versão? | **`build`** | Ferramentas de build, pacotes, bump de versão. |
| DevOps, infra ou backups? | **`ops`** | IaC, deploy, CI/CD, monitoramento, recuperação. |
| Qualquer outra tarefa de manutenção? | **`chore`** | Fallback para tarefas não-código (ex.: `.gitignore`, commit inicial). |

---

### Regras de Escrita

* **Scope *(opcional)*:** Contexto adicional definido pelo projeto (ex.: `api`, `shopping-cart`). **Não** use IDs de issues como scope.
* **Description *(obrigatório)*:**
  * Verbo no **imperativo presente** (*"change"*, não *"changed"* nem *"changes"* — pense em *"This commit will..."*).
  * Comece com **letra minúscula** e **sem ponto final**.
* **Body *(opcional)*:** Explica o *porquê* da mudança e contrasta com o comportamento anterior (também no imperativo presente).
* **Footer *(opcional, exceto em Breaking Changes)*:**
  * Referências a issues: `Closes #123`, `Fixes JIRA-456`.
  * **Breaking Changes:** Indique com `!` antes dos dois-pontos no título (ex.: `feat(api)!: ...`) **e/ou** comece o footer com `BREAKING CHANGE:` (1 espaço para descrição em uma linha; 2 quebras de linha para múltiplas linhas).

### Relação com Versionamento Semântico (SemVer)

| Commit na Release | Incremento |
| :--- | :--- |
| Breaking Change (`!` ou `BREAKING CHANGE:`) | **MAJOR** (`2.0.0`) |
| `feat:` (nova funcionalidade API/UI) | **MINOR** (`1.1.0`) |
| Demais tipos (`fix:`, `perf:`, etc.) | **PATCH** (`1.0.1`) |

---

### Exemplos Práticos

```text
feat: add email notifications on new direct messages
feat(shopping cart): add the amazing button
fix(shopping-cart): prevent order an empty shopping cart
perf: decrease memory footprint for determine unique visitors by using HyperLogLog
build(release): bump version to 1.0.0
refactor: implement fibonacci number calculation as recursion
style: remove empty line
```

```text
feat!: remove ticket list endpoint

refers to JIRA-1337

BREAKING CHANGE: ticket endpoints no longer supports list all entities.
```

```text
fix: add missing parameter to service call

The error occurred due to <reasons>.
```

---

### Automação com Git Hooks

* **Local (`commit-msg`):** Use a CLI `git-conventional-commits` para validar mensagens, calcular versões e gerar changelogs.
* **Servidor (`pre-receive`):** Salve em `.git/hooks/pre-receive` e dê permissão de execução (`chmod +x '.git/hooks/pre-receive'`):

```bash
#!/usr/bin/env bash
# Pre-receive hook that will block commits with messages that do not follow regex rule

commit_msg_type_regex='feat|fix|refactor|style|test|docs|build'
commit_msg_scope_regex='.{1,20}'
commit_msg_description_regex='.{1,100}'
commit_msg_regex="^(${commit_msg_type_regex})(\(${commit_msg_scope_regex}\))?: (${commit_msg_description_regex})\$"
merge_msg_regex="^Merge branch '.+'\$"

zero_commit="0000000000000000000000000000000000000000"
# Do not traverse over commits that are already in the repository
excludeExisting="--not --all"

error=""
while read oldrev newrev refname; do
  # branch or tag get deleted
  if [ "$newrev" = "$zero_commit" ]; then
    continue
  fi

  # Check for new branch or tag
  if [ "$oldrev" = "$zero_commit" ]; then
    rev_span=$(git rev-list $newrev$excludeExisting)
  else
    rev_span=$(git rev-list$oldrev..$newrev$excludeExisting)
  fi

  for commit in $rev_span; do
    commit_msg_header=$(git show -s --format=\%s$commit)
    if ! [[ "$commit_msg_header" =~ (${commit_msg_regex})\vert{}(${merge_msg_regex}) ]]; then
      echo "$commit" >&2
      echo "ERROR: Invalid commit message format" >&2
      echo "$commit_msg_header" >&2
      error="true"
    fi
  done
done

if [ -n "$error" ]; then
  exit 1
fi
```