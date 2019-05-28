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

## Passo a Passo 2 - Repositório Genérico

Vamos criar um repositório genérico para fazer algumas operações básicas reutilizáveis.

### Projeto AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Na pasta _EntityCodeFirst_, crie a classe _RepositorioComum_. [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p2/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioComum.cs).
2. Na pasta _EntityCodeFirst_, altere a classe _RepositorioCategoria_.[DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p1...topicos/t3/p2#diff-c83e3620ca6dc8289e210a2eb9722ba5) [Arquivo Final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p2/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioCategoria.cs).

### Projeto AcessoDados.ConsoleApp
1. Vamos alterar o projeto _AcessoDados.ConsoleApp_.
2. Vamos alterar o arquivo _Program.cs_, para instânciar o objeto de conexão com o banco, e exibir os resultado.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p1...topicos/t3/p2#diff-85ace1d345cf77bca9c2f680739c3860)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t3/p2/AcessoDados/AcessoDados.ConsoleApp/Program.cs).