# Repositórios

Neste exemplo vamos criar um exemplo básico de repositório para manipulação de dados, e a criação de um repositório genérico.

Começamos este passo na branch [topicos/t2/p2](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t1/p4).

## Passo a Passo 1 - Repositórios Básicos

Vamos criar um repositório simples para fazer algumas operações básicas.

### Projeto AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Na pasta _EntityCodeFirst_, crie a classe _RepositorioCategoria_. [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p1/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioCategoria.cs).

### Projeto AcessoDados.ConsoleApp
1. Vamos alterar o projeto _AcessoDados.ConsoleApp_.
2. Vamos alterar o arquivo _Program.cs_, para instânciar o objeto de conexão com o banco, e exibir os resultado.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t2/p2...topicos/t3/p1#diff-85ace1d345cf77bca9c2f680739c3860)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p1/AcessoDados/AcessoDados.ConsoleApp/Program.cs).

Branch final [topicos/t3/p1](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t3/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t2/p2...topicos/t3/p1).

## Passo a Passo 2 - Repositório Genérico

Vamos criar um repositório genérico para fazer algumas operações básicas reutilizáveis.

### Projeto AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Na pasta _EntityCodeFirst_, crie a classe _RepositorioComum_. [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p2/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioComum.cs).
2. Na pasta _EntityCodeFirst_, altere a classe _RepositorioCategoria_.[DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p1...topicos/t3/p2#diff-c83e3620ca6dc8289e210a2eb9722ba5) [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p2/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioCategoria.cs).

### Projeto AcessoDados.ConsoleApp
1. Vamos alterar o projeto _AcessoDados.ConsoleApp_.
2. Vamos alterar o arquivo _Program.cs_, para instânciar o objeto de conexão com o banco, e exibir os resultado.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p1...topicos/t3/p2#diff-85ace1d345cf77bca9c2f680739c3860)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p2/AcessoDados/AcessoDados.ConsoleApp/Program.cs).

Branch final [topicos/t3/p2](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t3/p2).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p1...topicos/t3/p2).

## Passo a Passo 3 - Corrigindo coluna.
Na entidade de _Responsavel_ a propriedade _Nome_ deveria estar como _string_, e está como _int_ 😱. Mas podemos usar as migrations para corrigir isso!
1. Na pasta _EntityCodeFirst.Modelos_, altere a classe _Responsavel_.[DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p2...topicos/t3/p3#diff-71dc8e466ec1471be1500384480aecef) [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p3/AcessoDados/AcessoDados.DAL/EntityCodeFirst/Modelos/Responsavel.cs).
2. Abra o _Package Manager Console_, mude o _Default project_: Para _AcessoDados.DAL_. execute os comandos: 

    `Add-Migration CorrigirColuna -Context CodeFirstDBContext`

    Este comando irá criar a pasta _Migrations_, com os seguintes arquivos dentro: _20190528181408_CorrigirColuna.cs_ e _20190528181408_CorrigirColuna.Designer.cs_.

3. Abra o _Package Manager Console_, mude o _Default project_: Para _AcessoDados.DAL_. execute os comandos: 

    `Update-Database -Context CodeFirstDBContext`

    Este comando irá criar as tabelas no banco de dados.

Branch final [topicos/t3/p3](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t3/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p2...topicos/t3/p3).

## Passo a Passo 4 - Repositório Avançado.

Vamos criar um exemplo de extensão do repositório padrão.

### Projeto AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Na pasta _EntityCodeFirst_, crie a classe _RepositorioVideos_. [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p4/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioVideos.cs).

### Projeto AcessoDados.ConsoleApp
1. Vamos alterar o projeto _AcessoDados.ConsoleApp_.
2. Vamos alterar o arquivo _Program.cs_, para instânciar o objeto de conexão com o banco, e exibir os resultado.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p3...topicos/t3/p4#diff-85ace1d345cf77bca9c2f680739c3860)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p4/AcessoDados/AcessoDados.ConsoleApp/Program.cs).


Branch final [topicos/t3/p4](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t3/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p3...topicos/t3/p4).