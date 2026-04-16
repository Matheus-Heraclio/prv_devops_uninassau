

1. Qual a diferença entre git init e git clone? 

O git init cria um repositório Git novo  na pasta atual, sendo usado quando para iniciar um projeto do zero. Já o git clone copia um repositório no github existente para a máquina local, trazendo todo o histórico de commits e branches.

---

2. O que faz o comando git status?

O git status mostra o estado atual do repositório, mostra quais arquivos foram modificados, quais estão prontos para commit e quais ainda não estão sendo rastreados pelo Git.

---

3. Para que serve o git add antes do git commit?

O git add move as alterações feitas para a área de stage, que é uma etapa intermediária. Somente os arquivos adicionados com git add serão incluídos no próximo commit.

---

**4. Qual a diferença entre git pull e git fetch?**

O git fetch baixa as atualizações do repositório remoto, mas não aplica as mudanças na branch local. Já o git pull faz o fetch e em seguida realiza o merge automaticamente, atualizando a branch local com as mudanças remotas.

---

**5. O que é um branch e por que ele é usado?**

Um branch é uma ramificação de desenvolvimento independente dentro do repositório. Ele é usado para isolar o desenvolvimento de novas funcionalidades, ou experimentos sem afetar o código principal. ele permitindo que múltiplas pessoas trabalhem em paralelo sem o risco de afetar o projeto principal na main.

---

**6. O que é um Pull Request no GitHub?**

Um Pull Request é uma solicitação para que as alterações feitas em uma branch sejam revisadas e integradas a outra branch.

---

7. Explique a diferença entre branch de origem e branch de destino em um PR.

A branch de origem é onde contém as novas alterações que se deseja integrar, no caso desta prova, a branch prova/seu-nome-sobrenome. A branch de destino é para onde essas alterações serão mescladas, neste caso, a branch developer.

---
8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?

Ocorre um conflito de merge. O Git não consegue decidir automaticamente qual versão manter, então sinaliza o conflito no arquivo e exige que o dev resolva manualmente, escolhendo qual alteração preservar ou combinando as duas.

---

9. Para que serve o arquivo .gitignore?

O .gitignore lista arquivos e pastas que o Git deve ignorar,ele faz com que não devem ser rastreados nem incluídos nos commits. É usado para excluir arquivos gerados automaticamente, dependências, arquivos de configuração local e dados.

---

10. Qual é a função do README.md em um projeto?

O README.md é um txt. Ele descreve o que o projeto faz, como instalá-lo, como usá-lo e outras informações relevantes. E ele é o primeiro arquivo que as pessoas veem ao acessar o repositório no GitHub.
