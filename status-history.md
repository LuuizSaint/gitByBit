# Git CheatSheet: Inspeção e Histórico (`status`, `log`, `diff`)

## 1. `git status`

Exibe o estado atual do repositório: branch ativa, arquivos no stage, alterações fora do stage e arquivos não rastreados (*untracked*). Funciona como uma rede de segurança antes de commitar e ainda sugere os próximos comandos.

```bash
git status
```

### Exemplo de Saída

```text
On branch main
Changes to be committed:          # No stage (entrarão no próximo commit)
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html

Changes not staged for commit:    # Modificados no diretório de trabalho (fora do stage)
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

Untracked files:                  # Arquivos novos ainda não rastreados pelo Git
  (use "git add <file>..." to include in what will be committed)
        styles.css
```

---

## 2. `git log`

Exibe o histórico de commits do repositório em ordem cronológica inversa (do mais recente para o mais antigo), mostrando hash de 40 caracteres, autor, data e mensagem.

### Comandos Mais Usados

```bash
git log                                      # Histórico padrão completo
git log --oneline                            # Formato resumido (hash curto + mensagem)
git log --oneline --graph                    # Resumido com gráfico da estrutura de branches
git log --format="%h %ad | %s%d [%an]"       # Formato personalizado (equivalente moderno a --pretty=format)
git log -- path/to/file.txt                  # Histórico de um arquivo específico
git log --since="2023-01-01" --until="2023-01-31"  # Filtra commits por intervalo de datas
git log new-blog-design-branch               # Histórico de uma branch específica
git log 9ds73k2..5ka4j3d                     # Histórico entre dois commits
```

* **Dica (`--`):** O separador `--` informa ao Git que os argumentos seguintes são caminhos de arquivo, evitando ambiguidade com nomes de branches ou commits.
* **Modo *Pager* (saídas longas):** Use as setas ou `PageUp` / `PageDown` para rolar e pressione **`q`** para sair.

---

## 3. `git diff`

Mostra as diferenças exatas entre estados do repositório (diretório de trabalho, staging area, commits ou branches). Também usa o **modo *pager*** (`q` para sair) quando a saída é longa.

* **Principais usos:** Revisar mudanças antes do stage/commit, comparar versões do projeto, inspecionar linhas alteradas em um commit e comparar branches antes de um merge.

### Comandos Mais Usados

```bash
git diff                                       # Alterações fora do stage (working tree vs. staging)
git diff --staged                              # Alterações no stage (prontas para commit)
git diff 1234abc 5678def                       # Diferenças entre dois commits
git diff main feature-branch                   # Diferenças entre duas branches
git diff main feature-branch -- path/to/file.js # Diferenças de um arquivo específico entre duas branches
```

### Como Ler a Saída (Formato *Patch*)

```diff
diff --git a/index.html b/index.html
index 1c2s3z5..4f5g6h7 100644
--- a/index.html
+++ b/index.html
@@ -8,1 +8,3 @@
-<h1>Old header</h1>
+<h2>New header</h2>
+
+<p>New text.</p>
```

| Elemento | Significado |
| :--- | :--- |
| `diff --git a/... b/...` | Indica as duas versões do arquivo sendo comparadas. |
| `index ...` | Metadados internos do Git (pode ignorar na leitura comum). |
| `---` e `+++` | Identificam a versão antiga (`-`) e a versão nova (`+`) do arquivo. |
| `@@ -8,1 +8,3 @@` | Indica os números de linha alterados na versão antiga e na nova (separa blocos de mudança). |
| `-` *(início da linha)* | Linha **removida** na versão nova. |
| `+` *(início da linha)* | Linha **adicionada** na versão nova. |
| *(sem prefixo)* | Linhas inalteradas exibidas apenas para dar contexto. |