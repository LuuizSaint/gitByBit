# Git CheatSheet: Checkout, Configuração e Tags (`checkout`, `config`, `tag`)

## 1. `git checkout`

Comando versátil (e hoje considerado legado) usado para alternar entre branches, ir para commits específicos ou restaurar arquivos do diretório de trabalho.

> **Observação (Git 2.23+):** Embora continue com suporte, o `git checkout` foi dividido em dois comandos mais claros e seguros para evitar erros acidentais: **`git switch`** (branches) e **`git restore`** (arquivos).

### Equivalência: Legado vs. Moderno

| Ação | `git checkout` *(Legado)* | Recomendado *(Git 2.23+)* |
| :--- | :--- | :--- |
| **Trocar para branch existente** | `git checkout feature-branch` | `git switch feature-branch` |
| **Criar e trocar de branch** | `git checkout -b new-feature` | `git switch -c new-feature` |
| **Restaurar arquivo ao último commit** | `git checkout -- path/to/file.js` | `git restore path/to/file.js` |

### Outros Usos e Detalhes

```bash
git checkout 1a2b3c4d             # Vai para um commit específico (entra em detached HEAD)
git checkout -- path/to/file.js   # O separador `--` evita ambiguidade entre arquivo e branch/commit
```

---

## 2. `git config`

Define opções de comportamento, identidade e preferências do Git.

### Níveis de Configuração
* **Global (`--global`):** Vale para todos os repositórios da sua conta de usuário no computador (ideal para a configuração inicial).
* **Local *(sem `--global`)*:** Vale apenas para o repositório atual e sobrescreve a configuração global.

### Comandos Mais Usados

```bash
# Definir identidade global (nome e e-mail)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Consultar uma configuração específica ou listar todas as globais
git config --global user.name
git config --global --list

# Definir branch padrão para novos repositórios e editor padrão (ex.: VS Code)
git config --global init.defaultBranch "main"
git config --global core.editor "code --wait"

# Sobrescrever o e-mail apenas no repositório atual (nível local)
git config user.email "work.email@example.com"
```

---

## 3. `git tag`

Cria rótulos **fixos** (que não mudam de lugar como branches) para marcar pontos importantes do histórico, como versões de release (`v1.0.0`, `v2.0.0`). Não altera os commits e é muito usada em automações de build e deploy.

### Tipos de Tags

| Tipo | Como funciona | Quando usar |
| :--- | :--- | :--- |
| **Leve (*Lightweight*)** | Ponteiro simples para um commit específico. | Referências rápidas e locais com nome legível. |
| **Anotada (*Annotated*)** | Objeto completo no Git (autor, e-mail, data, mensagem e suporte a assinatura GPG). | **Recomendada** para releases oficiais. |

### Comandos Mais Usados

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"  # Cria uma tag anotada
git tag v1.0.1                                # Cria uma tag leve
git tag                                       # Lista todas as tags
git tag -d v1.0.1                             # Exclui uma tag local
git push origin v1.0.0                        # Envia uma tag específica para o remoto
git push origin --tags                        # Envia todas as tags locais para o remoto
```