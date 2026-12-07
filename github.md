# Git CheatSheet: Colaboração, Releases e Versionamento

## 1. Fork

Cópia completa de um repositório na sua própria conta, servindo como ponte entre o projeto original e a sua cópia pessoal para propor alterações via *Pull Request*.

* **Por que usar:**
  * **Propor alterações:** Corrigir bugs ou adicionar features em projetos de terceiros (muito comum em *open source*).
  * **Experimentar livremente:** Testar ideias sem risco de quebrar o repositório original.
  * **Colaborar:** Convidar outras pessoas para contribuir no seu fork antes de propor o merge no projeto principal.
* **Exemplos notáveis:** LibreOffice *(fork do OpenOffice)*, Jenkins *(fork do Hudson)*, Bitcoin Cash *(fork do Bitcoin)*.

### Fluxo Típico com Forks
1. Escolha o repositório alvo (ex.: no GitHub) e faça o **fork**.
2. **Clone** o repositório forkado para sua máquina.
3. Crie uma **nova branch** para as alterações.
4. Faça as modificações e **commite** na sua branch.
5. Dê **push** para o seu repositório forkado.
6. Abra um **Pull Request** do seu fork para o repositório original.
7. Os mantenedores revisam, dão feedback e decidem pelo merge.

### Fork vs. Branch

| Fork | Branch |
| :--- | :--- |
| Cria uma **cópia separada** do repositório inteiro. | Existe **dentro do mesmo** repositório. |
| Usado para contribuições externas e colaboração entre contas. | Usado para organização e desenvolvimento interno. |

---

## 2. Pull Request (PR)

* **Sinônimo:** *Merge Request* (nomenclatura usada no GitLab).
* **O que é:** Proposta formal para integrar alterações de uma branch (ou fork) em outra — normalmente de uma branch de feature para a `main`.
* **Fluxo básico:** Fork (se não tiver permissão de escrita) → Alterações → Abertura do PR → Revisão pelos mantenedores → Merge.
* **Benefícios:** Organiza a discussão e a revisão de código, garante qualidade e acelera a implementação de ideias sem depender de terceiros para escrever o código.

---

## 3. Releases

Versões empacotadas do projeto prontas para distribuição aos usuários.

* **Relação com o Git:** Não é um recurso exclusivo do Git, mas normalmente é vinculada a uma **tag** em um commit específico e alinhada ao **versionamento semântico**.
* **No GitHub:** Cada release tem uma página própria com **notas de lançamento** (*release notes*) e **anexos (*assets*)** prontos para download, como binários compilados, código-fonte e documentação.

---

## 4. Versionamento Semântico (*SemVer*)

Padrão que usa o número da versão no formato **`MAJOR.MINOR.PATCH`** (ex.: `2.1.7`) para comunicar o impacto das mudanças e garantir previsibilidade na retrocompatibilidade.

| Parte | Quando incrementar | Quebra compatibilidade? | Exemplo *(a partir de `1.2.3`)* |
| :--- | :--- | :--- | :--- |
| **MAJOR** | Mudanças incompatíveis na API | **Sim** | `2.0.0` |
| **MINOR** | Novas funcionalidades retrocompatíveis | Não | `1.3.0` |
| **PATCH** | Correções de bugs retrocompatíveis | Não | `1.2.4` |

* **Gerenciadores de pacotes (`npm`, `pip`, `composer`):** Usam SemVer para definir intervalos seguros de atualização.
  * Exemplo: `^1.2.3` aceita qualquer versão `1.x.x` com patch maior ou igual a `3`, recebendo *patches* e *minors* automaticamente sem quebrar o código.

---

## 5. Outros Tipos de Versão e Rótulos

| Rótulo | Exemplo | Significado e uso |
| :--- | :--- | :--- |
| **Build** | `1.0.0-build123` | Número sequencial que identifica uma compilação/empacotamento específico (uso interno para rastrear bugs de build). |
| **Nightly** | `1.0.0-nightly.20220315` | Gerada automaticamente toda noite a partir do código mais recente; usada por devs para testar novidades. |
| **Alpha** | `1.0.0-alpha.35` | Em desenvolvimento ativo e instável; liberada para coletar feedback inicial. |
| **Beta** | `1.0.0-beta.1` | Quase pronta, mas ainda fora de produção; testada por *beta testers* em cenários reais para eliminar bugs. |
| **Release Candidate (RC)** | `1.0.0-rc.1` | Estável e candidata à versão final; testada por um público maior antes da promoção a *Stable*. |
| **Stable** | `1.0.0` | Estável, pronta para produção e recomendada para uso geral. |
| **LTS** *(Long-Term Support)* | `1.0.0-lts` | Mantida por anos com atualizações de segurança e correções de bugs (comum em SOs, frameworks e libs em produção). |