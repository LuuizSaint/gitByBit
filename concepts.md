# Git CheatSheet: Conceitos-Chave e Fluxos de Trabalho

## 1. Sistema de Controle de Versão (VCS)

* **Em inglês:** *Version Control System* (`VCS`)
* **Função:** Acompanhar a evolução do projeto ao longo do tempo, registrar edições, permitir retorno a versões anteriores e viabilizar colaboração sem conflitos.

### Centralizado vs. Distribuído

| Modelo | Como funciona | Limitação / Vantagem |
| :--- | :--- | :--- |
| **Centralizado** | Tudo fica em um servidor principal; exige conexão constante. | Se o servidor cair, a equipe inteira para. |
| **Distribuído** *(ex.: Git)* | Cada dev tem uma cópia completa do projeto e do histórico localmente. | Mais rápido, flexível e resiliente. |

### Vantagens do Modelo Distribuído
* **Trabalho offline:** O projeto e o histórico completos ficam na máquina local.
* **Espaço para experimentar:** Permite testar ideias e refatorar isoladamente, integrando ao código principal só quando estiver sólido.
* **Redundância embutida:** Cada clone local funciona como um backup completo do repositório.

---

## 2. O que é o Git?

Sistema de controle de versão distribuído criado em **2005 por Linus Torvalds** (criador do kernel Linux). É a base de plataformas como **GitHub**, **GitLab** e **Bitbucket**.

* **Repositório:** Diretório do projeto que armazena a versão atual dos arquivos e o histórico completo de alterações desde a inicialização.
* **Problema que resolve:** Evita conflitos e perda de trabalho em equipe, registrando **quem** alterou, **o quê** e **quando**, além de permitir trabalho paralelo em **branches** separadas.

### Interfaces do Git (CLI vs. GUI)
* **CLI (Linha de Comando):** Interface principal do Git (ex.: Terminal).
* **GUI (Interface Gráfica):** Alternativa visual amigável, frequentemente integrada a IDEs como **VS Code** e **IntelliJ IDEA**.

---

## 3. Histórico Comum vs. Git

| Ferramentas comuns *(Google Docs, Word, Dropbox)* | Git |
| :--- | :--- |
| Rastreiam alterações **arquivo por arquivo**, de forma independente. | Rastreia o **projeto inteiro** através de *snapshots* (commits). |
| Desfazer uma mudança espalhada exige reverter cada arquivo manualmente. | Um único commit captura mudanças em vários arquivos e pode ser revertido de uma só vez. |

---

## 4. Fluxos de Trabalho do Git (*Git Workflows*)

Define como a equipe interage com o Git e como as alterações trafegam entre branches e repositórios.

| Fluxo | Como funciona | Quando usar |
| :--- | :--- | :--- |
| **Centralized Workflow** | Todos trabalham diretamente em uma única branch (`main`). | Equipes migrando de VCS centralizados; sem isolamento de features. |
| **Feature Branch Workflow** | Cada nova funcionalidade nasce em sua própria branch e é mergeada na `main` ao finalizar. | **Mais comum.** Permite desenvolvimento paralelo sem atrapalhar a equipe. |
| **Gitflow Workflow** | Usa branches fixas (`main`, `develop`) e temporárias (`feature`, `release`, `hotfix`). | Projetos grandes com múltiplas releases em paralelo (complexo para projetos pequenos). |
| **Forking Workflow** | Cada dev trabalha em seu próprio *fork* (cópia) e envia alterações via *Pull Request* para revisão. | Projetos **open source** ou cenários onde contribuidores não têm acesso de escrita ao repo principal. |