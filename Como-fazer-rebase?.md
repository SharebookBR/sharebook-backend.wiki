Sua branch deve nascer da master. Porque a master é a versão mais estável. E sua branch fica livre para ser entregue sem ter que esperar seus colegas que ainda estão trabalhando na develop.

Ao criar sua branch tente dar um nome bem significativo. Para aqueles que analisarem o histórico de commits tenham facilidade em entender e encontrar as coisas que precisam.

Antes de fazer seu pull request, faça um rebase:

```bash

# add remoto secundário
git remote add upstream https://github.com/SharebookBR/sharebook-backend.git

# atualize tudo
git fetch --all

# faça um rebase
git rebase upstream/develop

# faça um push forçado
git push --force

# enfim pode abrir seu pull request no github.

```