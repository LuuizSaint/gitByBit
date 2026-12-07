# Git CheatSheet: Comandos Básicos (`init`, `add`, `commit`, `help`)

## 1. `git init`

Inicializa um novo repositório Git vazio no diretório atual, criando a pasta oculta `.git/` com toda a estrutura necessária para rastrear alterações.

* **Quando usar:** Ao começar um projeto novo ou colocar um projeto existente sob controle de versão.
* **Importante:** O repositório começa vazio; nenhum arquivo é rastreado até você usar `git add` e `git commit`.

### Exemplo: Criar e inicializar um projeto do zero

```bash
mkdir my-awesome-project
cd my-awesome-project
git init
```

```bash
# Primeiro commit para iniciar o histórico
echo "# My Awesome Project" > README.md
git add README.md
git commit -m "Initial commit"
```

---

## 2. `git add`

Move alterações do diretório de trabalho para a **staging area** (*index*), preparando exatamente o que entrará no próximo commit.

* **Por que usar:** Não altera o repositório imediatamente; permite agrupar alterações relacionadas em commits separados (ex.: nova funcionalidade em um commit, ajustes de estilo em outro).

```bash
git add README.md              # Adiciona um arquivo específico
git add .                      # Adiciona todas as alterações do diretório atual (novos e modificados)
git add *.txt                  # Adiciona todos os arquivos com extensão .txt no diretório atual
git add -p                     # (ou --patch) Seleciona interativamente trechos específicos de um arquivo
git restore --staged README.md # Remove o arquivo da staging area (sem desfazer edições)
```

---

## 3. `git commit`

Grava permanentemente no histórico do repositório um **snapshot** do conteúdo atual da staging area, junto com autor, data e mensagem descritiva.

```bash
git commit -m "Add login feature"                  # Commita com mensagem inline
git commit                                         # Abre o editor de texto padrão para escrever a mensagem
git commit -a -m "Refactor codebase"               # Prepara arquivos já rastreados e commita de uma vez
git commit --amend -m "Corrected typo in message"  # Corrige a mensagem ou o conteúdo do último commit
```

### Dica: Usando aspas dentro da mensagem

```bash
# Escapando aspas duplas com barra invertida (\)
git commit -m "This is a \"message\""

# Ou envolvendo a mensagem com aspas simples
git commit -m 'This is a "message"'
```

---

## 4. `git help`

Acessa a documentação, manuais e guias embutidos do próprio Git, sem precisar pesquisar fora do terminal.

```bash
git help commit     # Abre o manual detalhado de um comando específico
git help --all      # Lista todos os comandos disponíveis no Git por categoria
git help -g         # Lista todos os guias e tutoriais conceituais embutidos
git help glossary   # Exemplo: abre um guia específico listado em `git help -g`
```

* **Navegação no terminal:** Use as setas, `Page Up` / `Page Down` para rolar e **`Q`** para sair.