obs: essa page é apenas um rascunho. Sinta-se livre corrigir se ver algo errado.

# COMO RODAR O MIGRATIONS?


## 1 - mudar o tipo do dado.

backend >> 3-Repository >> ShareBook.Repository >> Mapping


## 2 - confirmar que está rodando no projeto certo.

EM CIMA: ShareBook.Api ( perto do botão 'start debugging' )

EM BAIXO: ShareBook.Repository ( na janela do powershell )


## 3 - rodar os comandos.

Add-Migration _NOME_SIGNIFICATIVO_

Update-Database


## 4 - mudar a string de conexão e rodar novamente a atualização do banco.

Update-Database