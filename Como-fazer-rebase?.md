Sua branch deve nascer da develop. E o pull request deve ser destinado para develop também. Enfim, tudo na develop. =)

Ao criar sua branch tente dar um nome bem significativo. Para aqueles que analisarem o histórico de commits tenham facilidade em entender e encontrar as coisas que precisam.

Antes de fazer seu pull request, faça um rebase:

```bash

# add remoto secundário
git remote add upstream https://github.com/SharebookBR/sharebook-backend.git

# atualize tudo
git fetch --all

# faça um rebase
git rebase upstream/develop

# talvez precise resolver alguns conflitos. Em caso de dúvidas chame o líder técnico.

# faça um push forçado
git push --force

# enfim pode abrir seu pull request no github.

```