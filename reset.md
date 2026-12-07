# Git CheatSheet: Desfazendo Alterações (`reset`, `restore`, `revert`)

## 1. `git reset`

Move o `HEAD` e o ponteiro da branch atual para um commit diferente ("rebobinando" o histórico).

* **Uso moderno (Git 2.23+):** Use `git reset` para mover o histórico/branch e prefira `git restore` para mexer no diretório de trabalho e na staging area.
* **Referências:** `HEAD~N` volta `N` commits (ex.: `HEAD~1`, `HEAD~3`). Também aceita hash de commit ou nome de branch.

### Modos do `git reset`

| Comando | Staging Area | Working Tree | Quando usar |
| :--- | :--- | :--- | :--- |
| `git reset HEAD~1` *(padrão / `--mixed`)* | Redefinida | Mantida *(alterações fora do stage)* | Dividir um commit feito às pressas em commits mais focados. |
| `git reset --soft HEAD~3` | Mantida *(alterações no stage)* | Mantida | Juntar vários commits locais bagunçados em um único commit limpo. |
| `git reset --hard HEAD~2` | Redefinida | Redefinida *(descarta tudo)* | Abandonar um experimento local por completo. |

> **Atenção:**
> * `--hard` pode descartar **permanentemente** alterações não commitadas em arquivos rastreados. Na dúvida, use `git stash` antes.
> * O `git reset` **não apaga commits** de verdade — ele apenas move o ponteiro da branch. Os commits continuam no banco de dados (acessíveis pelo hash).

---

## 2. `git restore`

Devolve arquivos do diretório de trabalho e/ou da staging area a um estado conhecido. Introduzido no Git 2.23 como alternativa mais segura e focada ao `git reset`, pois **não altera o histórico de commits**.

### Casos de Uso Rápidos

| Objetivo | Comando |
| :--- | :--- |
| Descartar alterações locais *(volta ao stage ou último commit)* | `git restore .` *(padrão: `--worktree`)* |
| Tirar tudo do stage, mantendo edições nos arquivos | `git restore --staged .` |
| Descartar edições feitas depois do stage, mantendo o stage | `git restore .` *(ou `--worktree`)* |
| Jogar fora tudo *(stage + diretório de trabalho)* | `git restore --worktree --staged .` |

### Exemplos

```bash
git restore README.md                         # Descarta alterações locais de um arquivo específico
git restore .                                 # Descarta alterações locais do diretório atual
git restore --staged README.md                # Tira um arquivo do stage (mantém edições no arquivo)
git restore --worktree --staged .             # Limpa stage e diretório de trabalho voltando ao último commit
git restore --source a1b2c3d4 README.md       # Restaura um arquivo a partir de um commit específico
git restore -p                                # (ou --patch) Escolhe interativamente o que manter ou descartar
```

---

## 3. `git revert`

Cria um **novo commit** que aplica o inverso das alterações de um commit específico, anulando seus efeitos **sem reescrever o histórico**.

* **Quando usar:** É a forma mais segura de desfazer alterações em **branches compartilhadas**, pois evita conflitos de histórico com a equipe e permite remover cirurgicamente um commit antigo sem afetar commits posteriores.

### Exemplo

```bash
# Reverte um commit específico (abre o editor para confirmar a mensagem do novo commit)
git revert b2c3d4e
```

```text
# Resultado no histórico (o commit original permanece e o revert é adicionado no topo):
f4b5a62 (HEAD -> main) Revert "Fix typo in main code"
a1b2c3d Update README
b2c3d4e Fix typo in main code
c3d4e5f Add new feature
2a291cc Initial commit
```

---

## Resumo Rápido: Qual usar?

| Preciso... | Comando |
| :--- | :--- |
| Desfazer edições locais ou tirar arquivos do stage | `git restore` |
| Voltar/limpar commits **locais** (ainda não compartilhados) | `git reset` |
| Desfazer um commit já **compartilhado** sem reescrever histórico | `git revert` |