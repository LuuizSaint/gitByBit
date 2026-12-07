# Git CheatSheet: Estrutura, Histórico, Branches e Remotos

## 1. Diretório de Trabalho (*Working Tree*)

* **Sinônimos:** *Working Directory*, *Working Copy*.
* **O que é:** A árvore hierárquica de diretórios e arquivos editáveis do projeto no seu computador.
* **`.git/` vs. Working Tree:** A pasta oculta `.git/` guarda metadados e o banco de dados de objetos do Git (não deve ser editada manualmente). Todo o restante (`src/`, `index.html`, etc.) compõe o diretório de trabalho rastreado pelo Git.
* **Como funciona:** O Git compara o diretório de trabalho com o último commit da branch atual. Trocar de branch ou puxar alterações atualiza esses arquivos imediatamente.

```bash
git status                    # Verifica o status do diretório de trabalho
git diff                      # Mostra diferenças entre o diretório de trabalho e o último commit
git restore path/to/file.txt  # Descarta alterações locais de um arquivo
git add .                     # Envia todas as alterações do diretório atual para a staging area
```

---

## 2. Repositório (*Repository / Repo*)

Estrutura de dados que armazena todo o histórico de revisões de um projeto: estado atual, versões anteriores, branches, tags e metadados.

* Cada desenvolvedor possui uma cópia local completa (permite trabalho offline) que pode ser sincronizada com um **repositório remoto** (GitHub, GitLab, Bitbucket).

```bash
git init                                    # Inicializa um novo repositório no diretório atual
git clone [https://github.com/user/project.git](https://github.com/user/project.git)  # Clona um repositório remoto para a máquina local
```

---

## 3. Staging Area (*Index*)

Área intermediária onde você seleciona exatamente quais alterações entrarão no próximo commit.

* **Por que usar:**
  * **Commits focados:** Separa alterações sem relação entre si (ex.: nova feature vs. correção de typo), facilitando reversões futuras.
  * **Revisão prévia:** Permite conferir o que será gravado antes de commitar.
  * **Trabalho incremental:** Monta um conjunto estável aos poucos.
  * **Segurança:** Permite descartar alterações fora do stage sem afetar o que já está preparado.

```bash
git status                              # Status da staging area e do working tree
git add myfile.txt                      # Adiciona um arquivo específico ao stage
git add src/                            # Adiciona todas as alterações de um diretório
git add .                               # Adiciona todas as alterações do diretório atual
git commit -m "Add feature XYZ"         # Commita o que está no stage
git restore --staged .                  # Remove tudo do stage (mantém edições nos arquivos)
git restore --staged path/to/file.txt   # Remove um arquivo específico do stage
```

---

## 4. Commits, Hashes e Referências

### Commit
* **Snapshot** do projeto em um momento específico (adições, edições ou exclusões) acompanhado de uma **mensagem** explicando *o quê* mudou e *por quê*.
* Uma cadeia cronológica de commits forma o histórico do projeto, permitindo reconstruir qualquer ponto no tempo (ex.: com `git switch`).

### Hash do Commit (*Commit Hash*)
* Identificador único SHA-1 de **40 caracteres hexadecimais** (ex.: `346ca091076783c70623aba03fb7139d3d27134f`).
* Pode ser encurtado para os **7 primeiros caracteres** (ex.: `346ca09`), desde que seja único no repositório.
* Exemplo de uso: `git diff 346ca09`.

### Referências de Commit (*Commit References*)

| Tipo | Exemplo | O que aponta |
| :--- | :--- | :--- |
| **Hash** | `346ca09` | Commit exato pelo ID único. |
| **Tag** | `v1.0` | Nome legível e fixo atribuído a um commit específico. |
| **Branch** | `main`, `feature/login` | Commit mais recente daquela linha de desenvolvimento. |
| **`HEAD`** | `HEAD` | Commit atualmente em checkout no diretório de trabalho. |
| **Relativa** | `HEAD~5`, `HEAD^` | 5 commits antes do `HEAD` / commit imediatamente anterior ao `HEAD`. |

---

## 5. `HEAD` e *Detached HEAD*

* **`HEAD`:** Ponteiro especial que indica onde você está no histórico (semelhante ao diretório atual no terminal). Normalmente aponta para o último commit da branch ativa e avança automaticamente a cada novo commit.
* ***Detached HEAD*:** Estado inofensivo que ocorre quando você faz checkout diretamente de um commit (pelo hash ou tag) em vez de uma branch.
  * **O que fazer:** Ótimo para explorar ou revisar código antigo. Se criar commits nesse estado, eles ficarão isolados — para salvá-los, crie uma nova branch a partir dali (`git switch -c nova-branch`).

---

## 6. Tags

Marcadores **estáticos** (não mudam após criados) que apontam para um commit específico.

* **Principais usos:**
  * **Versionamento de releases:** Ex.: `v2.3.1` (o prefixo `v` evita conflito com branches nomeadas `X.Y.Z`).
  * **Marcos importantes:** Ex.: `feature-x-completion`.
  * **Referência rápida:** Dispensa memorizar hashes de commit.

```bash
git tag v1.0.0                          # Cria uma tag simples
git tag -a v1.2.0 -m "Release 1.2.0"    # Cria uma tag anotada com mensagem
git tag                                 # Lista todas as tags
git checkout v1.2.0                     # Faz checkout de uma tag específica
git diff v1.2.0..HEAD                   # Compara a tag com o HEAD atual
```

---

## 7. Branches

Sequências paralelas e isoladas de commits (padrão inicial: `main`). São leves, instantâneas e não duplicam arquivos.

* **Feature branches:** Branches comuns dedicadas a uma tarefa (ex.: `feature/login`, `bugfix/issue-123`).

```bash
git switch -c new-feature               # Cria e muda para uma nova branch
git switch main                         # Troca para a branch main
git merge other-feature                 # Integra outra branch na branch atual
git branch -d other-feature             # Exclui uma branch local
git branch -u origin/feature            # Vincula a branch atual à remota (permite usar só `git pull`)
```

---

## 8. Merge e Conflitos de Merge (*Merge Conflicts*)

### Merge
Combina alterações de uma branch em outra:
* **Fast-forward:** Quando não há conflitos nem divergência, o Git apenas avança o ponteiro da branch de destino.
* **Conflito de merge:** Ocorre quando o Git não consegue decidir automaticamente qual versão manter (mesmas linhas alteradas, ou arquivo editado em uma branch e excluído/renomeado em outra).

> **Nota:** Erros como `"your local changes would be overwritten"` não são conflitos de merge; o Git apenas bloqueou a operação antes de começar para proteger alterações locais não salvas.

### Onde conflitos podem ocorrer
`git merge` · `git rebase` · `git pull` · `git cherry-pick` · `git revert` · `git stash pop` / `apply`

### Marcadores de Conflito
```text
<<<<<<< HEAD
a versão da sua branch atual
=======
a versão que o Git está tentando trazer
>>>>>>> feature-branch
```

### Atenção: `ours` vs. `theirs`

| Operação | `ours` (*current*) | `theirs` (*incoming*) |
| :--- | :--- | :--- |
| **`git merge feature`** *(estando na `main`)* | `main` (branch atual) | `feature` (branch sendo trazida) |
| **`git rebase main`** *(estando na `feature`)* | `main` (base em checkout no rebase) | `feature` (seu commit sendo reaplicado) |

> **Cuidado:** `git restore --ours <arquivo>` e `git restore --theirs <arquivo>` escolhem um lado inteiro. Durante um **rebase**, escolher `--ours` descarta a alteração da sua própria branch.

### Fluxo para Resolver Conflitos
1. Rode `git status` para listar os arquivos em conflito.
2. Edite cada arquivo mantendo o código correto e **remova os marcadores** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Revise o resultado (o Git não valida a lógica da sua resolução).
4. Marque como resolvido com `git add <arquivo>`.
5. Finalize: faça o commit do merge, ou rode `git merge --continue` / `git rebase --continue`.
* **Para cancelar e voltar ao estado anterior:** `git merge --abort` ou `git rebase --abort`.

---

## 9. Repositório Remoto (*Remote*)

Versão compartilhada do projeto hospedada online (GitHub, GitLab, Bitbucket).

* **Benefícios:** Colaboração assíncrona, backup externo, acesso de qualquer máquina e integração com automações (testes, build e deploy).

```bash
git remote add origin [https://github.com/user/repo.git](https://github.com/user/repo.git)  # Vincula um repositório remoto
git pull origin main                                    # Baixa e integra alterações da branch remota
git push origin main                                    # Envia commits locais para o remoto
git clone [https://github.com/user/repo.git](https://github.com/user/repo.git)              # Clona o repositório remoto
git diff main origin/main                               # Compara a branch local com a remota
```

---

## 10. Branches de Rastreamento Remoto (*Remote-Tracking Branches*)

Cópias **somente leitura** das branches do repositório remoto, nomeadas como `<remote>/<branch>` (ex.: `origin/main`).

* **Como surgem e se atualizam:**
  * `git clone` cria branches de rastreamento para todas as branches remotas, mas só faz checkout local da branch padrão (`main`).
  * `git fetch` (e `git pull`) atualiza as existentes e adiciona novas.
  * Branches deletadas no remoto só somem localmente ao rodar `git fetch --prune`.

```bash
git fetch                               # Atualiza branches de rastreamento sem mexer no working tree
git fetch --prune                       # Remove referências locais de branches apagadas no remoto
git diff main origin/main               # Compara branch local com o estado do remoto
git reset --hard origin/main            # Reseta a branch local (ex.: main) para igualar ao remoto
git switch -c feature origin/feature    # Cria branch local a partir de uma branch remota
```