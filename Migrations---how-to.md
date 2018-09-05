obs: essa page é apenas um rascunho. Sinta-se livre corrigir se ver algo errado.

## Baixei o projeto. Como devo proceder?

### 1 - Configure a sua connection string
No projeto Sharebook.Api, abre o arquivo **appSettings.Development.json** e configure a connection string (ConnectionStrings >> DefaultConnectionString) para o seu banco local. Você pode configurar para uma instância do Sql Server ou para localDb.

### 2 - Configure os projetos
- Selecione o projeto Sharebook.Api como projeto de inicialização (Startup Project).
- No _Package Manager Console_, selecione o projeto Sharebook.Repository como projeto padrão (Default Project).

### 3 - Execute o update
- Execute o comando **Update-Database** para rodar as migrations do projeto

## Preciso alterar um dado. Como devo fazer?
### 1 - Altere o dado
- Na pasta 3-Repository >> ShareBook.Repository >> Mapping, você tem os mapeamentos entre as entidades e as tabelas do banco.
- Na pasta 00 - Domain >> Sharebook.Domain, você tem as classes referentes as tabelas
- Execute as alterações conforme necessário

### 2 - Execute os comandos de migration
- No _Package Manager Console_, execute os comandos
  - **Add-Migration _NOME_SIGNIFICATIVO_** => o nome deve ser facilmente entendido. Logo, faça pequenas alterações, mesmo que com isso você tenha diversas migrations.
  - **Update-Database**

## Preciso incluir uma nova tabela
### 1 - Crie as classes necessárias
- Na pasta 00 - Domain >> Sharebook.Domain, crie a classe referente a tabela
- Na pasta 3-Repository >> ShareBook.Repository >> Mapping, crie o mapeamento entre classe do passo anterior e a tabela do banco.

### 2 - Execute os comandos de migration
- No _Package Manager Console_, execute os comandos
  - **Add-Migration _NOME_SIGNIFICATIVO_** => o nome deve ser facilmente entendido. Logo, faça pequenas alterações, mesmo que com isso você tenha diversas migrations.
  - **Update-Database**

## ATENÇÃO

Sempre faça pequenos processos e efetue o commit. Se você precisa criar 3 tabelas, faça o processo de uma e efetue o commit. Depois vá para a próxima.