1. Caso não tenha começado a trabalhar numa branch nova ainda
* Na master, git pull origin master para atualizar a master do seu computador com a master do github
* Se necessário, bundle install, yarn install e/ou rails db:migrate para fazermos instalações necessárias
* Comece sua nova feature/alteração numa nova branch com git checkout -b nome-da-branch. Ela estará atualizada
2. 2 Caso já esteja trabalhando numa branch e ficou sabendo do merge
* Antes de mais nada,  git add . && git commit -m na sua branch. Seu git status deve falar que está clean
* Vá para a sua branch da master, isto é, git checkout master
* Na master, git pull origin master para atualizar a master do seu computador com a master do github
* Se necessário, bundle install, yarn install e/ou rails db:migrate para fazermos instalações necessárias
* Volte para a branch que você estava trabalhando, isto é git checkout nome-da-branch
* Na sua branch, git merge master para atualizar a sua branch com a master do seu computador
* Em caso de conflitos (vai estar escrito MERGING), resolva-os. No big deal. Depois, git add . && git commit -m "Conflict resolved"
* Sua branch agora está atualizada. Siga em frente
