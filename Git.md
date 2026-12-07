# Master Git: [Git Game](https://gitmastery.me/)

## O que é o Git?

O **Git** é um sistema distribuído de controle de versão projetado para registrar o histórico e a evolução de arquivos de código. Ao contrário de sistemas tradicionais que salvam apenas diferenças linha por linha (deltas), o Git registra o estado do projeto como uma **sequência de instantâneos (_snapshots_)** ao longo do tempo.

1. **O Git é um grafo de nós imutáveis:** Cada commit é apenas um nó gravado em pedra contendo o estado do projeto e uma seta apontando para o commit pai. Você nunca "edita" um commit; você apenas cria nós novos.
2. **Branches são apenas _Post-its_:** Uma branch não é uma linha física ou uma pasta separada. Ela é literalmente um arquivo de texto com **41 bytes** contendo apenas o hash do commit mais recente. Quando você cria uma branch, você só cola um post-it novo no commit atual.
3. **`HEAD` é o seu dedo apontando para um Post-it:** O `HEAD` simplesmente diz ao Git: _"se eu fizer um commit agora, a qual post-it eu devo anexar o novo nó?"_.
4. **Quase nada se perde no Git:** Se você já executou `git commit` pelo menos uma vez, o snapshot está gravado no banco de dados local. Mesmo que você delete a branch ou dê um reset acidental, o commit continua existindo no banco de dados e pode ser resgatado pelo `git reflog`.

O **Git** é um sistema distribuído de controle de versão projetado para registrar o histórico e a evolução de arquivos de código. Ao contrário de sistemas tradicionais que salvam apenas diferenças linha por linha (deltas), o Git registra o estado do projeto como uma **sequência de instantâneos (_snapshots_)** ao longo do tempo.

---

## As 3 Áreas de Trabalho do Git

Para entender como o código transita no Git localmente, basta visualizar três áreas principais:

1. **Diretório de Trabalho (_Working Directory_)**: Os arquivos físicos na sua máquina onde você edita, cria e apaga código.
2. **Área de Preparação (_Staging Area_)**: Um espaço intermediário onde você seleciona e organiza exatamente quais alterações farão parte do próximo registro.
3. **Repositório Local (_.git directory_)**: O banco de dados local onde os instantâneos confirmados (_commits_) ficam gravados permanentemente com histórico e metadados.

_(Além do ambiente local, existe o **Repositório Remoto**, como o GitHub ou GitLab, usado para compartilhar e sincronizar o histórico com outros desenvolvedores)._

---

### 1. Configuração Inicial (_Getting Started_)

Antes de executar qualquer ação em repositórios, é mandatório definir sua identidade e preferências globais no arquivo `~/.gitconfig`. Cada snapshot criado gravará esses dados de forma imutável.

```bash
# Identidade obrigatória (nome e e-mail)
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"

# Definir 'main' como nome padrão da ramificação inicial (boa prática moderna)
git config --global init.defaultBranch main

# Conferir as configurações ativas e seus arquivos de origem
git config --list --show-origin
```

- **Boas práticas e recomendações:**
  - **E-mail consistente:** Utilize no `user.email` o mesmo endereço configurado em sua conta do GitHub/GitLab para garantir a atribuição correta das autorias.
  - **Sobrescrita local:** Se precisar de outro e-mail para um projeto específico (por exemplo, empresarial vs. pessoal), rode o comando sem a flag `--global` dentro da pasta do repositório para gravar apenas em `.git/config`.

---

### 2. Criação ou Obtenção do Repositório

Você inicia um projeto no Git de duas formas:

```bash
# Opção A: Iniciar um repositório em uma pasta existente
git init

# Opção B: Clonar um projeto existente
git clone [https://github.com/usuario/projeto.git](https://github.com/usuario/projeto.git)
```

- **Mecanismos internos e boas práticas:**
  - `git init` cria a pasta oculta `.git`, que guarda a estrutura de objetos e metadados. Nenhum arquivo existente começa rastreado automaticamente.
  - `git clone` baixa o banco de dados completo do projeto com todo o seu histórico e configura automaticamente a referência remota `origin` apontando para a ramificação padrão.

---

### 3. Protegendo o Repositório: `.gitignore`

Antes de colocar qualquer código na área de preparação, a primeira boa prática essencial é criar o arquivo `.gitignore` na raiz.

```gitignore
# Exemplo básico de .gitignore
node_modules/
__pycache__/
*.log
.env
.DS_Store
```

- **Boas práticas da comunidade:**
  - **Defina antes do primeiro commit:** O Git não rastreia arquivos ignorados presentes no `.gitignore`. Se você adicionar acidentalmente arquivos binários pesados, dependências ou segredos (como senhas e tokens em `.env`), removê-los do histórico depois exige procedimentos complexos.

---

### 4. Inspeção do Estado Atual (_Working Directory_ vs. _Staging_)

O Git possui ferramentas dedicadas para você auditar o que foi alterado antes de decidir o que vai para o snapshot.

```bash
# Visualizar arquivos modificados, staged e untracked
git status

# Versão compacta em duas colunas (Staging | Working Tree)
git status -s

# Ver exatamente quais linhas mudaram no código (ainda não preparadas)
git diff

# Ver as mudanças exatas que já estão na área de preparação
git diff --staged
```

- **Boas práticas:**
  - Sempre rode `git status` e `git diff` antes de preparar arquivos. Isso evita que linhas de debug (como prints, `console.log` ou testes temporários) sejam preparadas inadvertidamente.

---

### 5. Preparação Granular (_Prepare to Commit_)

A área de preparação (_staging area_) serve exatamente para selecionar e montar uma alteração lógica coerente.

#### Adicionando Arquivos

```bash
# Adicionar um arquivo específico
git add caminho/arquivo.ext

# Adicionar todos os arquivos alterados e novos
git add .

# Adição interativa por trechos (Hunks / Patches) - Altamente recomendada
git add -p
```

- **A prática de Commits Atômicos com `git add -p`:**
  - O padrão profissional é manter commits pequenos e focados em um único propósito (_commits atômicos_).
  - Se você alterou um arquivo fazendo uma correção de bug e também uma refatoração no mesmo arquivo, **evite** fazer um `git add .` indiscriminado.
  - O comando `git add -p` (ou `--patch`) divide as alterações do arquivo em blocos (_hunks_) e pergunta interativamente se você deseja adicionar cada pedaço individualmente (`y` para sim, `n` para não, `s` para dividir o bloco em partes menores).

#### Movimentação e Remoção no Staging

```bash
# Remover arquivo do disco e marcar a exclusão para o próximo commit
git rm arquivo.ext

# Parar de rastrear o arquivo no Git, mas mantê-lo intacto na sua máquina
git rm --cached arquivo.ext

# Renomear ou mover arquivos preservando rastreamento
git mv nome_antigo.ext nome_novo.ext
```

- Se você esqueceu de colocar um arquivo no `.gitignore` e ele acabou sendo rastreado, `git rm --cached` retira o arquivo do Git sem apagá-lo do seu computador.

---

### 6. Desfazendo a Preparação com Comandos Modernos

Caso você tenha colocado algo por engano na área de preparação, o ecossistema moderno do Git (a partir da versão 2.23) recomenda o uso do `git restore` em vez dos comandos legados sobrecarregados (`git reset` e `git checkout`):

| Ação Pretendida | Comando Moderno Recomendado | Comando Legado Equivalente |
| :--- | :--- | :--- |
| **Tirar arquivo da Staging Area** (manter modificações no código) | `git restore --staged <arquivo>` | `git reset HEAD <arquivo>` |
| **Tirar tudo da Staging Area** | `git restore --staged .` | `git reset` |
| **Descartar alterações locais** (reverter arquivo no editor para o último snapshot) | `git restore <arquivo>` | `git checkout -- <arquivo>` |

- **Recomendação de segurança:** Evite `git checkout -- <arquivo>` para desfazer edições. Como o antigo `checkout` servia tanto para trocar de branches quanto para restaurar arquivos, um erro de digitação podia sobrescrever alterações em andamento de forma irreversível. O `git restore` foi criado com escopo restrito para prevenir esse tipo de perda acidental.

---

### 1. Criando Registros Permanentes (_Make Commits_)

Quando você faz um _commit_, o Git captura o estado exato dos arquivos na _staging area_ e grava um **objeto de commit permanente** contendo um ponteiro para a árvore de arquivos (_tree_), dados do autor/committer, data, mensagem e a referência ao commit pai.

```bash
# 1. Commit padrão (abre o editor configurado para escrever a mensagem completa)
git commit

# 2. Exibir o diff das alterações dentro do editor (ótimo para revisar antes de salvar)
git commit -v

# 3. Commit com mensagem inline rápida
git commit -m "feat: implement authentication middleware"

# 4. Atalho: prepara modificações em arquivos já rastreados e commita de uma vez
git commit -am "fix: resolve null pointer in user profile"

# 5. Emendar/corrigir o último commit (adiciona novos arquivos staged ou ajusta a mensagem)
git commit --amend
git commit --amend --no-edit   # Incorpora novas alterações sem reabrir o editor de texto
```

#### Boas Práticas da Comunidade para Commits

- **Commits Atômicos:** Cada commit deve representar uma unidade lógica única e irredutível. Nunca misture correções de bugs com novas funcionalidades ou formatações estéticas no mesmo commit. Isso simplifica revisões de código (_code reviews_) e torna reversões com `git revert` seguras e triviais.
- **A Regra de Ouro da Mensagem (50/72):**
  - Primeira linha com no máximo **50 caracteres**, iniciando com verbo no **modo imperativo** (ex.: _"Add login validation"_, e não _"Added"_ ou _"Adds"_).
  - Deixe **uma linha em branco** obrigatória após o título.
  - Corpo explicativo com quebra de linha em **72 caracteres**, respondendo _o que_ mudou e _por que_ a alteração foi necessária.
- **Cuidado com o `-a` (`git commit -am`):** Embora conveniente, ele pula a auditoria da _staging area_ e pode empacotar alterações ou arquivos temporários indesejados sem você perceber.
- **Atenção ao `--amend`:** O comando reescreve o hash SHA-1 do commit. Só use `--amend` em commits locais que **ainda não foram enviados (_pushed_)** para o repositório remoto, para não quebrar o histórico compartilhado.

---

### 2. Inspecionando o Histórico de Commits

Antes de ramificar seu código, é fundamental auditar a linha do tempo:

```bash
# Histórico padrão detalhado
git log

# Histórico conciso em uma linha por commit com visualização gráfica das branches
git log --oneline --decorate --graph --all

# Ver resumo das alterações de arquivos e contagem de linhas
git log --stat
```

---

### 3. Gerenciamento de Ramificações (_Branches_)

No Git, uma **ramificação (_branch_)** é simplesmente um ponteiro móvel e leve de 41 bytes contendo o hash do commit mais recente daquela linha (_tip/head_). O ponteiro especial chamado **`HEAD`** indica em qual ramificação você está trabalhando no momento.

```bash
# Listar branches locais (* indica onde o HEAD está apontando)
git branch

# Listar branches locais e remotas
git branch -a

# Criar uma branch nova sem trocar para ela
git branch nova-feature

# Renomear a branch atual
git branch -m novo-nome-feature

# Deletar branch de forma segura (impede remoção se houver código não integrado)
git branch -d feature-antiga

# Forçar exclusão de branch (mesmo com commits não integrados)
git branch -D feature-descartada
```

---

### 4. Navegando entre Ramificações (_Move Between Branches_)

Para alternar entre diferentes fluxos de trabalho, o Git moderno (versões 2.23+) separou a responsabilidade de navegação de branches do antigo `git checkout`.

#### O Comando Moderno: `git switch` (Altamente Recomendado)

O `git switch` opera exclusivamente sobre ponteiros de branch, eliminando o perigo de apagar ou restaurar arquivos por engano:

```bash
# Mudar para uma branch existente
git switch feature-login

# Criar e mudar imediatamente para a nova branch (-c de create)
git switch -c feature-pagamento

# Forçar criação ou resetar uma branch existente para o ponto atual
git switch -C feature-pagamento

# Alternar rapidamente entre as duas últimas branches usadas (atalho útil)
git switch -
```

#### O Comando Tradicional: `git checkout`

Ainda amplamente encontrado em projetos legados e tutoriais:

```bash
# Mudar para branch existente
git checkout feature-login

# Criar e mudar para uma nova branch
git checkout -b feature-pagamento
```

| Ação Pretendida | Comando Moderno (`git switch`) | Comando Tradicional (`git checkout`) |
| :--- | :--- | :--- |
| **Alternar de branch** | `git switch <branch>` | `git checkout <branch>` |
| **Criar e alternar** | `git switch -c <branch>` | `git checkout -b <branch>` |
| **Voltar à branch anterior** | `git switch -` | `git checkout -` |

---

### 5. Cuidados Essenciais ao Mudar de Branch

1. **Alterações Pendentes no Diretório de Trabalho:** Se você editar arquivos locais que conflitarem com a versão da branch de destino, o Git **bloqueará a troca** para proteger seu trabalho de sobrescrita acidental. Para prosseguir com segurança:
   - Faça o commit das alterações antes da troca; ou
   - Salve o trabalho temporariamente com `git stash` e recupere-o após a troca com `git stash pop`.
2. **O Estado de _Detached HEAD_ (HEAD Desconectado):**
   - Se você navegar diretamente para a tag ou hash de um commit em vez de uma branch nomeada (ex.: `git switch --detach <hash>` ou `git checkout <hash>`), você entra em _Detached HEAD_.
   - Nesse estado, qualquer commit novo criado fica **órfão**. Ao trocar de branch depois, esses commits deixam de ser referenciados e acabam excluídos na limpeza automática (_garbage collection_).
   - **Como salvar seu trabalho:** Se fizer alterações em _Detached HEAD_, salve-as transformando-as em uma branch com `git switch -c nome-da-nova-branch`.

---

### 1. Diff Staged e Unstaged Changes

O comando `git diff` inspeciona as diferenças exatas linha por linha entre os três estados fundamentais do Git (diretório de trabalho, área de preparação e commits).

```bash
# 1. Mudanças não preparadas (Unstaged Changes)
# Compara o Working Directory com a Staging Area (o que você alterou mas ainda não deu 'git add')
git diff

# 2. Mudanças preparadas (Staged Changes)
# Compara a Staging Area com o último commit (HEAD) (o que será gravado no próximo commit)
git diff --staged

# 3. Todas as mudanças locais (Staged + Unstaged)
# Compara o Working Directory diretamente com o último commit (HEAD)
git diff HEAD

# 4. Inspecionar apenas um arquivo ou diretório específico
git diff caminho/para/arquivo.ext
git diff --staged caminho/para/arquivo.ext
```

- **`--staged` vs `--cached`:** Ambos são sinônimos exatos na linha de comando.
- **Flags úteis no dia a dia:**
  - `git diff --stat`: Exibe um resumo estatístico das alterações, listando os arquivos modificados e a contagem de linhas inseridas ou removidas.
  - `git diff --word-diff`: Destaca alterações no nível de palavras e caracteres, evitando blocos inteiros vermelhos e verdes quando apenas um termo mudou na linha.
  - `git diff --check`: Audita o código em busca de erros de espaços em branco (_trailing whitespace_ e quebras de linha indesejadas) antes da confirmação.

---

### 2. Formas de Referenciar um Commit

Ao comparar o histórico, o Git aceita diferentes identificadores no lugar de `<commit>`:

- **Hash SHA-1:** Completo ou abreviado (pelo menos 4 a 7 caracteres não ambíguos, ex.: `3e887ab`).
- **Nome de ramificação (_branch_):** `main`, `feature-login`.
- **Ramificação remota:** `origin/main`.
- **Tags:** `v1.0.0`.
- **Ponteiro atual:** `HEAD`.
- **Ancestralidade relativa:**
  - `HEAD^` ou `HEAD~1`: O commit pai imediato.
  - `HEAD~3` ou `HEAD^^^`: 3 commits atrás na linha de ancestralidade direta.
  - `HEAD^2`: O segundo pai de um commit de mesclagem (_merge commit_).

---

### 3. Diff Commits

Para comparar versões gravadas no histórico ou verificar o que foi introduzido em determinado ponto da linha do tempo:

```bash
# 1. Inspecionar um commit específico e sua mensagem em relação ao pai direto
git show <commit>
git show HEAD~1
git show <commit> --stat

# 2. Comparar dois commits arbitrários diretamente
git diff <commitA> <commitB>

# 3. Comparar as alterações de um arquivo específico desde um determinado commit
git diff <commit> caminho/para/arquivo.ext

# 4. Resumo estatístico das diferenças entre dois commits
git diff <commitA> <commitB> --stat
```

#### A Diferença entre Dois Pontos (`..`) e Três Pontos (`...`) no `git diff`

Ao analisar branches e commits divergentes, a notação de pontos altera o comportamento da comparação:

```bash
# Dois pontos (ou espaço): Compara diretamente as duas pontas das branches
git diff main..feature
# Equivalente a: git diff main feature

# Três pontos: Compara a ponta da branch alvo com o ancestral comum das duas
git diff main...feature
```

- **Por que a sintaxe de três pontos (`...`) é essencial?** Se a branch `main` avançou após você ter criado a branch `feature`, fazer `git diff main feature` trará também as alterações que outros desenvolvedores adicionaram na `main`, gerando ruído. A sintaxe `git diff main...feature` calcula o ponto de bifurcação (_merge-base_) e mostra estritamente o que foi construído na `feature`, simulando exatamente a visão de _Files Changed_ de um Pull Request no GitHub.

---

### Boas Práticas e Recomendações

- **Audite antes de comitar:** Crie o hábito de rodar `git diff --staged` antes de qualquer `git commit`. Isso impede a inclusão acidental de arquivos de configuração local, logs, tokens ou alterações não relacionadas ao objetivo do commit.
- **Use `--stat` para visões gerais:** Ao comparar branches grandes ou commits distantes, execute primeiro com `--stat` para avaliar o volume de arquivos impactados antes de despejar centenas de linhas de código no terminal.

---

### 1. Descartando Alterações (_Discard Your Changes_)

Descartar alterações exige precisão para evitar a perda irreversível de código não salvo. O Git divide essas operações pelo estado atual dos arquivos (diretório de trabalho, _staging area_ ou arquivos não rastreados).

#### Descartar Alterações Não Preparadas (_Unstaged_)

Quando você editou um arquivo no editor, mas ainda não executou `git add`:

```bash
# Comando moderno recomendado: restaura o arquivo para o estado do último commit/index
git restore caminho/arquivo.ext

# Descartar todas as alterações não preparadas no diretório atual
git restore .

# Comando legado equivalente
git checkout -- caminho/arquivo.ext
```

- **Mecanismo:** Copia o conteúdo do _index_ diretamente para o seu diretório de trabalho, apagando as modificações locais sem chance de recuperação.

#### Tirar Arquivos da Staging Area (_Unstage_)

Se você adicionou alterações por engano com `git add`, mas deseja mantê-las editadas no seu disco:

```bash
# Remove o arquivo da área de preparação mantendo o código no arquivo
git restore --staged caminho/arquivo.ext

# Desfaz o staging de todos os arquivos
git restore --staged .

# Comando legado equivalente
git reset HEAD caminho/arquivo.ext
```

- O `git restore --staged` apenas desfaz a preparação; o seu código no editor continua intacto.

#### Descartar Tudo Simultaneamente (_Staged_ + _Unstaged_)

```bash
# Descarta modificações staged e unstaged em um arquivo específico
git restore --staged --worktree caminho/arquivo.ext

# Limpa todas as alterações de arquivos rastreados no projeto inteiro
git restore --staged --worktree .

# Alternativa clássica no nível de commit
git reset --hard HEAD
```

- **Cuidado:** `git reset --hard` é uma operação destrutiva que sobrescreve tanto o _index_ quanto o diretório de trabalho.

#### Removendo Arquivos Não Rastreados (_Untracked Files_)

Arquivos recém-criados que nunca foram comitados não são afetados pelo `git restore`. Para limpá-los:

```bash
# 1. Simulação segura (Dry-run): lista o que seria apagado sem deletar nada
git clean -d -n

# 2. Remoção definitiva de arquivos e pastas (-f de force, -d de diretórios)
git clean -fd

# 3. Remover também arquivos ignorados pelo .gitignore (ex.: builds e caches)
git clean -fdx
```

- **Boa prática:** Sempre execute `git clean` com `-n` antes do `-f` para verificar se nenhum arquivo local importante será apagado. Caso queira apenas guardar alterações temporárias em vez de destruí-las, use `git stash`.

---

### 2. Editando o Histórico (_Edit History_)

Editar o histórico permite organizar uma sequência de commits em uma narrativa limpa e coerente antes de torná-la pública.

#### Ajustando o Último Commit (`--amend`)

```bash
# Inclui novos arquivos da staging area e permite alterar a mensagem
git commit --amend

# Aplica modificações recém-preparadas mantendo a mesma mensagem de commit
git commit --amend --no-edit
```

- O Git cria um novo commit que substitui inteiramente o anterior na ponta da branch.

#### Desfazendo Commits Locais com `git reset`

O comando `git reset` move o ponteiro da branch atual para um commit anterior, com três níveis fundamentais de impacto:

```bash
# 1. Soft Reset: desfaz o commit, mas mantém as alterações na Staging Area (prontas para novo commit)
git reset --soft HEAD~1

# 2. Mixed Reset (Padrão): desfaz o commit e tira do Staging, mantendo o código no seu editor
git reset HEAD~1
# ou: git reset --mixed HEAD~1

# 3. Hard Reset: apaga o commit, limpa a Staging Area e descarta as mudanças dos arquivos
git reset --hard HEAD~1
```

#### Rebase Interativo (`git rebase -i`)

Ferramenta principal para reordenar, condensar (_squash_), renomear (_reword_) ou excluir (_drop_) commits locais:

```bash
# Iniciar o rebase interativo nos últimos 4 commits
git rebase -i HEAD~4
```

O Git abrirá seu editor de texto listando os commits do mais antigo para o mais novo:

```text
pick 1a2b3c4 feat: create user schema
squash 5d6e7f8 fix: adjust password field in schema
fixup 9a0b1c2 chore: fix typo in validation
reword 3d4e5f6 feat: implement login endpoint
```

- **`pick`**: Mantém o commit como está.
- **`squash` (s)**: Mescla o commit com o commit anterior e abre o editor para combinar as mensagens.
- **`fixup` (f)**: Mescla o commit com o anterior, mas descarta a mensagem deste commit (ideal para pequenos ajustes e correções pontuais).
- **`reword` (r)**: Mantém as alterações do commit, mas permite reescrever a mensagem.
- **`drop` (d)**: Exclui o commit do histórico.

#### A Rede de Segurança: `git reflog`

Se você cometer um erro durante um rebase ou fizer um `reset --hard` acidental, o Git mantém um registro local de cada movimentação do ponteiro `HEAD`:

```bash
# Ver a linha do tempo de ponteiros locais
git reflog

# Restaurar a branch exatamente para o estado anterior ao desastre
git reset --hard HEAD@{1}
# ou restaurar para o hash específico encontrado no reflog:
git reset --hard <hash>
```

> ⚠️ **A Regra de Ouro da Reescrita:** Nunca faça rebase interativo, amend ou reset em commits que já foram enviados (_pushed_) para um repositório compartilhado. Isso força o uso de `git push --force` e desestabiliza o histórico dos demais colaboradores da equipe.

---

### 3. Arqueologia de Código (_Code Archaeology_)

Quando um comportamento inesperado ou bug surge no projeto, o Git disponibiliza ferramentas analíticas para investigar a origem exata da alteração.

#### Inspecionando Autoria com `git blame`

Mostra linha por linha quem foi o último autor a modificar o arquivo, em qual commit e em qual data:

```bash
# Inspecionar autoria de um arquivo completo
git blame caminho/arquivo.ext

# Restringir a análise a um bloco específico de linhas (ex.: linhas 40 a 65)
git blame -L 40,65 caminho/arquivo.ext

# Rastrear movimentação de trechos copiados ou refatorados entre arquivos diferentes
git blame -C -L 10,30 caminho/arquivo.ext
```

- A flag `-C` investiga se o trecho original veio de outro arquivo durante uma refatoração.

#### Rastreando Histórico e Conteúdo no `git log`

```bash
# Ver commits que modificaram um arquivo específico
git log caminho/arquivo.ext

# Continuar seguindo o histórico do arquivo mesmo que ele tenha sido renomeado no passado
git log --follow caminho/arquivo.ext

# Pickaxe (-S): encontra commits que alteraram a quantidade de ocorrências de uma string
git log -S "NOME_DA_FUNCAO" --oneline

# Regex Diff (-G): encontra commits cujas alterações no código casam com uma expressão regular
git log -G "regex_ou_padrao"

# Rastrear a evolução histórica completa de uma função específica no arquivo
git log -L :nome_da_funcao:caminho/arquivo.ext
```

- O parâmetro `git log -S` (_pickaxe_) é ideal para descobrir o momento exato em que uma variável, constante ou chamada de método foi introduzida ou removida do projeto.

#### Busca Binária Automatizada com `git bisect`

O `git bisect` isola o commit exato que introduziu uma falha ou regressão utilizando o algoritmo de busca binária. Em vez de testar dezenas ou centenas de commits linearmente, ele reduz a busca a uma complexidade logarítmica $\mathcal{O}(\log N)$ — por exemplo, analisando 1.000 commits em no máximo 10 passos.

```bash
# 1. Iniciar a sessão de bisect
git bisect start

# 2. Informar que a versão atual contém o bug
git bisect bad

# 3. Informar o último ponto da história onde o código sabidamente funcionava
git bisect good v1.2.0   # ou um hash de commit íntegro

# 4. O Git fará o checkout no commit intermediário. Teste o código e classifique:
git bisect good          # se este ponto estiver funcionando
# ou:
git bisect bad           # se o bug já estiver presente aqui

# 5. Após encontrar o commit culpado, sempre encerre a sessão para retornar à sua branch:
git bisect reset
```

- **Automação com Scripts (`git bisect run`):** Se você tiver um teste automatizado ou script shell (onde código de saída `0` indica sucesso e diferente de `0` indica falha), o Git testa todas as iterações sozinho:

  ```bash
  git bisect start HEAD v1.2.0
  git bisect run npm test
  git bisect reset
  ```

- **Lembrete:** Nunca se esqueça de executar `git bisect reset` ao final, caso contrário o repositório permanecerá preso em estado de _Detached HEAD_.

---

Quando duas ramificações divergem, significa que tanto a sua ramificação atual quanto a de destino receberam commits independentes a partir do mesmo ponto no tempo. O Git oferece quatro formas principais para consolidar e unificar essas histórias: **Merge Tradicional**, **Rebase**, **Squash Merge** e **Cherry-Pick**.

---

### 1. Merge Tradicional (_Fast-Forward_ e _3-Way Merge_)

O comando `git merge` integra o trabalho da ramificação apontada para a ramificação em que você está com o `HEAD`.

```text
Antes do Merge:
      D --- E   (feature)
     /
A---B---C       (main)
```

#### Fast-Forward

Se a ramificação `main` não recebeu novos commits desde que a `feature` foi criada (o histórico é uma linha direta), o Git apenas avança o ponteiro de `main` para o commit mais recente de `feature`. Não há criação de um commit novo.

```bash
git switch main
git merge feature
```

#### 3-Way Merge (True Merge)

Quando ambas divergiram (houve commit `C` em `main` e `D, E` em `feature`), o Git realiza uma **mesclagem de três vias** usando o ancestral comum (`B`) e as duas pontas (`C` e `E`), gerando um novo **snapshot e um _merge commit_ com dois pais**:

```text
Depois do Merge:
      D --- E   (feature)
     /       \
A---B---C-----◇ (main - Merge Commit)
```

```bash
git switch main
git merge feature
```

- **Vantagem:** Preserva com fidelidade cronológica toda a história original e o contexto de desenvolvimento da ramificação.
- **Desvantagem:** Em equipes grandes, múltiplos merge commits simultâneos criam o famoso padrão não linear de "teia de aranha" no gráfico do histórico.

---

### 2. Linearizando o Histórico com `git rebase`

Em vez de criar um nó de junção, o **Rebase** rebobina seus commits locais, avança a sua ramificação para a ponta mais recente da ramificação alvo e reaplica cada commit seu, um por um, no topo da nova base.

```text
Antes:
      D --- E   (feature)
     /
A---B---C       (main)

Depois do Rebase na feature:
A---B---C               (main)
         \
          D' --- E'     (feature - novos hashes SHA-1)
```

```bash
# 1. Troca para a sua branch de trabalho
git switch feature

# 2. Reaplica seus commits no topo da main
git rebase main

# 3. (Opcional) Volta para a main e faz um fast-forward limpo
git switch main
git merge feature
```

- **Vantagem:** Mantém o histórico perfeitamente linear e limpo, como se todo o desenvolvimento tivesse acontecido em sequência.
- **Desvantagem:** Cada commit reaplicado ganha um novo hash SHA-1.
- **A Regra de Ouro:** Nunca faça rebase de commits que já foram enviados (_pushed_) para um repositório compartilhado onde outras pessoas possam ter baseado trabalho neles.

---

### 3. Condensando Tudo com `git merge --squash`

O **Squash Merge** extrai todas as modificações introduzidas pela ramificação e aplica todas elas condensadas na área de preparação (_staging area_) da ramificação alvo, como um único pacote de alterações.

```text
Depois do Squash Merge:
A---B---C---[D+E] (main - 1 commit único com todas as mudanças)
```

```bash
git switch main
git merge --squash feature
git commit -m "feat: implement payment gateway integration"
```

- **Quando usar:** Ideal para _Pull Requests_ de funcionalidades completas, eliminando commits intermediários como "wip", "ajuste de typo" e "teste", mantendo a `main` concisa.

---

### 4. Puxando Commits Isolados com `git cherry-pick`

Se você precisa apenas de uma alteração pontual feita em outra ramificação (por exemplo, a correção de um bug urgente) sem trazer todo o resto da história, utiliza-se o **Cherry-Pick**:

```text
Antes:
      D --- E   (feature)
     /
A---B---C       (main)

Depois de dar cherry-pick em D:
      D --- E   (feature)
     /
A---B---C---D'  (main)
```

```bash
git switch main
git cherry-pick <hash-do-commit-D>
```

---

### 5. Resolução de Conflitos (_Merge Conflicts_)

Conflitos ocorrem quando ambas as ramificações alteram as mesmas linhas do mesmo arquivo de maneiras distintas. O Git interrompe o processo e adiciona marcadores de conflito:

```text
<<<<<<< HEAD
  puts 'código que está na sua branch atual'
=======
  puts 'código que está vindo da branch mesclada'
>>>>>>> feature
```

#### Abortando com Segurança

Se o conflito for grande demais ou você preferir analisar com mais calma antes de prosseguir, volte o repositório exatamente ao estado inicial pré-tentativa:

```bash
git merge --abort    # Cancela um merge com conflito
git rebase --abort   # Cancela um rebase em andamento
```

---

### 1. Restaurar um Arquivo Antigo (_Restore an Old File_)

Quando você precisa recuperar o estado de um arquivo específico como ele existia em um commit anterior (ou em outra ramificação) sem alterar a branch atual ou colocar seu repositório em _Detached HEAD_, o Git permite extrair apenas esse caminho.

```bash
# Comando moderno recomendado (Git 2.23+)
git restore --source <commit> caminho/arquivo.ext
# Atalho com flag reduzida
git restore -s <commit> caminho/arquivo.ext

# Comando legado equivalente
git checkout <commit> -- caminho/arquivo.ext
```

- **Mecanismo:** Esse comando copia a versão do arquivo gravada naquele snapshot diretamente para o seu diretório de trabalho.
- **Por que preferir `git restore`:** O comando tradicional `git checkout <commit> -- <arquivo>` trazia o efeito colateral de já colocar a alteração diretamente na _staging area_. Além disso, o antigo `checkout` misturava navegação de ramificações com restauração de arquivos, abrindo margem para erros acidentais de sintaxe. O `git restore` atua estritamente sobre arquivos e deixa as modificações no seu diretório de trabalho prontas para você avaliar antes de decidir preparar com `git add`.

---

### 2. Adicionando Repositórios Remotos (_Add a Remote_)

Um _remote_ é uma referência configurada que salva URLs longas sob apelidos curtos, permitindo que você envie e receba alterações de servidores de hospedagem como GitHub ou GitLab.

```bash
# 1. Vincular um novo repositório remoto
git remote add <nome> <url>
# Exemplo padrão:
git remote add origin [https://github.com/usuario/projeto.git](https://github.com/usuario/projeto.git)

# 2. Listar remotes configurados com suas respectivas URLs de envio e recebimento
git remote -v

# 3. Inspecionar detalhes de rastreamento e configuração de um remote específico
git remote show origin
```

- **Boas práticas:**
  - O nome `origin` não tem nenhuma propriedade mágica no Git: ele é apenas a convenção e o nome padrão adotado pela comunidade e pelo comando `git clone`.
  - Se você trabalha em modelos de bifurcação (_forks_), a convenção é manter `origin` apontando para o seu fork pessoal e adicionar o repositório central da organização sob o nome `upstream` (`git remote add upstream <url>`).

---

### 3. Enviando Alterações (_Push Your Changes_)

O comando `git push` calcula quais commits existem na sua base local que ainda não foram gravados no servidor remoto e envia essas diferenças.

```bash
# 1. Primeiro envio de uma nova branch (define o vínculo de rastreamento upstream)
git push -u origin nome-da-branch
# (-u é o atalho para --set-upstream)

# 2. Envios subsequentes (uma vez configurado o upstream)
git push

# 3. Enviar tags anotadas criadas localmente
git push --follow-tags
```

#### O Perigo do `--force` e a Solução `--force-with-lease`

Ao reescrever o histórico local de uma branch (após um `rebase` ou `commit --amend`), a ponta da sua branch divergirá do servidor remoto, fazendo com que um `git push` comum seja rejeitado.

- **`git push --force` (`-f`):** Força a atualização do servidor de forma incondicional. Se algum colega tiver enviado novos commits para essa mesma branch enquanto você trabalhava, o `--force` bruto apagará o trabalho dele permanentemente sem nenhum aviso.
- **`git push --force-with-lease`:** Funciona como uma operação de verificação e substituição (_compare-and-swap_). Ele só conclui o envio se a referência do branch no servidor ainda coincidir com a referência de rastreamento local (`origin/nome-da-branch`) mantida na sua máquina. Se outra pessoa fez um push recente, a operação é abortada para proteger os commits dela.

#### O "Ponto Cego" do Auto-Fetch e o `--force-if-includes`

Ambientes de desenvolvimento modernos (como VS Code com `git.autofetch` ativo ou plugins de Git) executam frequentemente comandos `git fetch` silenciosos em segundo plano.

- Quando o editor roda o `fetch` automático, ele atualiza seu `origin/nome-da-branch` para o commit recém-enviado pelo seu colega.
- Nesse momento, o `--force-with-lease` comum compara o servidor com a referência local recém-atualizada pelo editor e acha que os dois lados são iguais, **aprovando a sobregravação e destruindo os commits do seu colega** mesmo com o lease ativo.

**A recomendação moderna (Git 2.30+):** Utilize a flag `--force-if-includes` em conjunto com o lease:

```bash
git push --force-with-lease --force-if-includes
```

Essa opção força o Git a auditar o reflog da sua branch local para garantir que a ponta do commit remoto foi de fato incorporada por você em algum momento antes de permitir a sobregravação. Você pode configurar essa trava de segurança como padrão global com o comando:

```bash
git config --global push.useForceIfIncludes true
```

---

### 4. Baixando e Atualizando Alterações (_Pull Changes_)

Integrar código remoto na sua máquina envolve entender a diferença fundamental entre **buscar** (_fetch_) e **puxar** (_pull_).

```bash
# 1. git fetch: Baixa todas as novidades do servidor SEM alterar seus arquivos locais
git fetch origin

# 2. git pull padrão (Fetch + Merge): Baixa e faz um merge commit se houver divergência
git pull origin main

# 3. git pull --rebase (Fetch + Rebase): Baixa e reaplica seus commits locais no topo
git pull --rebase
```

| Operação | O que faz internamente | Impacto no Diretório de Trabalho |
| :--- | :--- | :--- |
| **`git fetch`** | Apenas sincroniza objetos e atualiza as referências remotas (`origin/main`). | **Nenhum**. Seguro para rodar a qualquer momento. |
| **`git pull` (merge)** | Executa `git fetch` seguido de `git merge`. | Cria um commit de mesclagem se houver divergência de histórico. |
| **`git pull --rebase`** | Executa `git fetch` seguido de `git rebase`. | Reaplica seus commits no topo do histórico recebido, mantendo a história linear. |

---

## Guia de Primeiros Socorros: "Fiz besteira, e agora?"

Em projetos reais, estes são os quatro incidentes mais comuns e as soluções diretas:

#### Cenário A: Comitei direto na `main` sem querer (em vez de uma branch nova)

Você fez 2 commits na `main` local e percebeu que deveria estar em uma branch de feature:

```bash
# 1. Cria a nova branch exatamente onde você está (com os commits novos)
git branch minha-nova-feature

# 2. Volta a main para 2 commits atrás (desfaz os commits da main sem perder nada)
git reset --hard HEAD~2

# 3. Muda para a sua branch de feature (seus commits continuam intactos lá)
git switch minha-nova-feature
```

#### Cenário B: Esqueci de incluir um arquivo no último commit

Você acabou de comitar e viu que faltou um arquivo ou quer ajustar a mensagem:

```bash
git add arquivo-esquecido.ext
git commit --amend --no-edit   # Incorpora o arquivo mantendo a mesma mensagem
```

#### Cenário C: O Rebase ou Merge deu nó e virou bagunça

Se os conflitos forem excessivos e você quiser voltar exatamente para o ponto antes da tentativa:

```bash
git merge --abort    # Se estava em merge
git rebase --abort   # Se estava em rebase
```

#### Cenário D: Dei um `git reset --hard` acidental e perdi commits

Você apagou o histórico local por engano:

```bash
# 1. Olhe a caixa-preta do Git (onde o HEAD esteve nos últimos passos)
git reflog

# 2. Encontre o hash ou índice anterior ao desastre (ex: HEAD@{1}) e restaure
git reset --hard HEAD@{1}
```

---

## O `.gitconfig` Profissional Recomendado

Configure essas diretrizes no seu `~/.gitconfig` para transformar a ferramenta padrão em um ambiente muito mais seguro e amigável:

```bash
# 1. Histórico visual legível em uma linha com grafo
git config --global alias.l "log --graph --oneline --decorate --all"

# 2. Resolução de conflitos em 3 vias (mostra o código original compartilhado)
git config --global merge.conflictstyle diff3

# 3. Memorização automática de resolução de conflitos
git config --global rerere.enabled true

# 4. Pull sempre linear por rebase (evita commits de merge desnecessários)
git config --global pull.rebase true

# 5. Guarda e reaplica alterações pendentes automaticamente ao fazer rebase
git config --global rebase.autoStash true

# 6. Proteção contra sobrescrita acidental em pushes forçados
git config --global push.useForceIfIncludes true
```

---

## A Regra de Ouro

> **"Comite localmente cedo e com frequência; limpe o histórico antes de compartilhar; nunca reescreva o que já é público."**

Enquanto o código está apenas na sua máquina, faça commits atômicos e experimente à vontade. Antes de abrir um Pull Request, use o rebase interativo (`git rebase -i`) para polir seus commits e entregar uma linha do tempo clara para seus revisores.

---