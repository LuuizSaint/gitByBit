# Git CheatSheet: Repositórios Remotos (`clone`, `fetch`, `pull`, `push`, `remote`)

## 1. `git clone`

Cria uma cópia local completa de um repositório remoto em um novo diretório, configurando automaticamente o remoto `origin`, as branches de rastreamento remoto e fazendo checkout da branch padrão.

```bash
git clone [https://github.com/username/repository.git](https://github.com/username/repository.git)                          # Clona o repositório
git clone [https://github.com/username/repository.git](https://github.com/username/repository.git) my-project               # Clona em um diretório específico
git clone --branch develop --depth 1 [https://github.com/username/repository.git](https://github.com/username/repository.git) # Shallow clone (branch específica, sem histórico completo)
git clone --recursive [https://github.com/username/repository.git](https://github.com/username/repository.git)              # Clona incluindo todos os submódulos
```

> **Nota:** Também funciona com caminhos locais (`git clone /path/to/repo new-copy`), mas para trabalhar em múltiplos diretórios do mesmo repo local, prefira `git worktree`.

---

## 2. `git fetch`

Baixa as atualizações mais recentes do repositório remoto **sem alterar** seus arquivos locais nem fazer merge automático. Apenas atualiza as branches de rastreamento remoto (ex.: `origin/main`) para você revisar antes de integrar.

```bash
git fetch                     # Baixa atualizações do remoto padrão (origin)
git fetch upstream            # Baixa atualizações de um remoto específico
git fetch --all               # Baixa atualizações de todos os remotos configurados
```

### Fluxo Seguro de Revisão pós-Fetch

```bash
git diff main origin/main     # Compara sua branch local com a remota
git merge origin/main         # Integra as alterações quando estiver tudo certo
```

---

## 3. `git pull`

Baixa as atualizações do remoto e **integra imediatamente** na sua branch local. Na prática, executa `git fetch` + `git merge` (ou `git rebase`, se configurado).

```bash
git pull                      # Puxa e integra atualizações na branch atual
git pull origin main          # Puxa atualizações da main (mesmo estando em outra branch)
git pull --rebase             # Puxa e reaplica seus commits locais no topo (histórico linear)
```

### Configurar Rebase como Padrão no `git pull`

```bash
git config pull.rebase true            # Apenas no repositório atual
git config --global pull.rebase true   # Globalmente em todos os repositórios
```

---

## 4. `git push`

Envia seus commits locais para o repositório remoto (é a contraparte do `git fetch`). Se outra pessoa enviou commits para a mesma branch antes de você, o Git recusa o push para evitar sobrescrita — puxe as alterações primeiro.

```bash
git push origin main          # Envia commits da branch local main para origin/main
git push -u origin new-feature # (-u / --set-upstream) Cria a branch no remoto e vincula o rastreamento
git push --all                # Envia todas as branches locais para o remoto
git push --force              # Sobrescreve a branch remota (PERIGOSO)
```

> **Atenção (`--force`):** Pode apagar o trabalho de outras pessoas. Em situações normais, sempre faça `git pull` / `git fetch`, resolva conflitos e envie com `git push` normal.

---

## 5. `git remote`

Gerencia as conexões (*remotos*) vinculadas ao seu repositório local. Ao clonar um projeto, o Git cria automaticamente o remoto padrão chamado `origin`.

```bash
git remote                                                            # Lista os nomes dos remotos
git remote -v                                                         # (-v / --verbose) Lista remotos com suas URLs
git remote add upstream [https://github.com/original-author/project.git](https://github.com/original-author/project.git) # Adiciona um novo remoto
git remote remove old-backup                                          # Remove um remoto
git remote show origin                                                # Mostra detalhes de um remoto específico
git remote rename origin main-repo                                    # Renomeia um remoto
```

---

## Resumo Rápido: Sincronização

| Comando | Direção | Mexe no diretório de trabalho? |
| :--- | :--- | :--- |
| `git clone` | Remoto → Local *(novo repo)* | Sim (cria a pasta e faz checkout) |
| `git fetch` | Remoto → Local *(só histórico/refs)* | **Não** |
| `git pull` | Remoto → Local *(fetch + merge/rebase)* | Sim |
| `git push` | Local → Remoto | Não |