# Git CheatSheet: Branches e Integração (`branch`, `switch`, `merge`)

## 1. `git branch`

Lista, cria ou exclui branches locais. Uma branch é um ponteiro para um commit específico que representa uma linha de desenvolvimento isolada.

```bash
git branch                 # Lista todas as branches locais
git branch new-feature     # Cria uma nova branch (sem trocar para ela)
git branch -d old-feature  # Exclui uma branch local
```

> **Dica:** A partir do Git 2.23, prefira `git switch` para trocar de branch ou criar e já mudar para ela em um único comando.

---

## 2. `git switch`

Alterna entre branches, atualizando o diretório de trabalho para o estado da branch escolhida. Introduzido no Git 2.23 para substituir o `git checkout` nessa tarefa e reduzir erros.

```bash
git switch login-feature          # Troca para uma branch existente
git switch -c login-form-bugfix   # (ou --create) Cria uma nova branch e já troca para ela
git switch -                      # Volta para a branch anterior
git switch --detach a1b2c3d       # Vai para um commit específico (entra em detached HEAD)
```

---

## 3. `git merge`

Integra as alterações de outra branch na branch atual (normalmente trazendo features ou correções para a branch principal).

### Tipos de Merge

| Tipo | Quando acontece | Resultado no histórico |
| :--- | :--- | :--- |
| **Fast-forward** | A branch de destino não divergiu da origem. | Apenas avança o ponteiro da branch de destino; mantém o histórico linear sem criar novo commit. |
| **Commit de merge** | Ambas as branches tiveram novos commits (divergiram). | Cria um novo commit de junção com **dois commits pais** (um de cada branch). |

* **Merge vs. Rebase:** Para manter o histórico linear mesmo quando há divergência, costuma-se usar `git rebase` (reaplica seus commits no topo da outra branch) em vez de criar commits de merge.
* **Boa prática:** Antes de fazer merge, atualize sua branch com o remoto (`git fetch` seguido de `git merge` ou `git rebase`) para evitar conflitos desnecessários.

### Comandos

```bash
git merge new-feature                 # Faz merge de 'new-feature' na branch atual
git merge --no-ff login-form-bugfix   # Força a criação de um commit de merge (mesmo podendo ser fast-forward)
git merge --abort                     # Cancela um merge com conflitos e volta ao estado anterior
```

```bash
# Após resolver conflitos manualmente nos arquivos:
git add .
git merge --continue
```