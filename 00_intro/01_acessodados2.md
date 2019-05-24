# Acesso a Dados

Neste exemplo será demonstrada o acesso a dados através do _Entity Framework_, utilizar _Code First_ e _Data Base First_.

Começamos este passo na branch [topicos/t1/p4](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t1/p4).

## Passo a Passo 1 - Entity Framework - DataBase First

Neste caso, vamos fazer o Entity Framework ler nossa estrutura de banco de dados, e gera toda as nossas classes de acesso, e entidades.

### Projeto AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Através do [NuGet](https://docs.microsoft.com/pt-br/nuget/quickstart/install-and-use-a-package-in-visual-studio) dentro do Visual Studio, adicione a referência ao pacote  _Microsoft.EntityFrameworkCore.SqlServer_.
3. Através do [NuGet](https://docs.microsoft.com/pt-br/nuget/quickstart/install-and-use-a-package-in-visual-studio) dentro do Visual Studio, adicione a referência ao pacote  _Microsoft.EntityFrameworkCore.Tools_.
4. Adicione a pasta _EntityDBFirst_, aonde iremos criar os nossos arquivos. 
5. Abra o terminal dentro do Visual Studio: _Tools_ -> _ NuGet Package Manager_ -> _Package Manager Console_.
6. Mude o _Default project_: _ Para _AcessoDados.DAL_.
7. Digite e Execute o comando :
 ```
 Scaffold-DbContext "<SUA CONEXÂO AQUI>" Microsoft.EntityFrameworkCore.SqlServer -OutputDir EntityDBFirst
 ```

4. Dentro da pasta _AdoNet_, crie uma nova classe _CustomerSQLModel_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t1/p4/AcessoDados/AcessoDados.DAL/AdoNet/CustomerSQLModel.cs).
5. Dentro da pasta _AdoNet_, crie uma nova classe _ConexaoSimples_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t1/p4/AcessoDados/AcessoDados.DAL/AdoNet/ConexaoSimples.cs).
6. Coloquei a string de conexão para o banco de dados que providênciou.


## Passo a Passo 1
Vamos começar criando o projeto básico:
1. Através do Visual Studio: _File -> New -> Project_
2. Na tela selecione .NET Core (Dentro de Visual C#), escolha a opção Console APP (.NET Core). 
3. No _Solution name:_ digite: **AcessoDados**.
4. No _Name:_ digite: **AcessoDados.ConsoleApp**.

![Criando o novo Projeto](imgs/00_newconsoleapp.png)

**Importante**: O projeto deve ser criado na versão 2.1 do dotnet core. Para confirmar, abra o arquivo AcessoDados.ConsoleApp.csproj, e verifica se existe a seguinte linha:

`<TargetFramework>netcoreapp2.1</TargetFramework>`

Branch final [topicos/t1/p2](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t1/p2).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t1/p1...topicos/t1/p2)

## Passo a Passo 2
Vamos criar um projeto secundário para criar nosso _DAL ( Data Access Layer)_.

1. Clique com o botão diretou na solution, e escolha as opções _ADD -> New Project _

![Add New Project](imgs/01_newproject_menu.png)

2. Na tela selecione .NET Core (Dentro de Visual C#), escolha a opção Class Library (.NET Core). 
3. No _Name:_ digite: **AcessoDados.DAL**.

![New Project - AcessoDados.DAL ](imgs/02_newproject.png)

**Importante**: O projeto deve ser criado na versão 2.1 do dotnet core. Para confirmar, abra o arquivo AcessoDados.ConsoleApp.csproj, e verifica se existe a seguinte linha:

`<TargetFramework>netcoreapp2.1</TargetFramework>`

Branch final [topicos/t1/p3](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t1/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t1/p2...topicos/t1/p3)

## Passo a Passo 3 - Ado.NET
**Importante**: Será utilizada uma base SQL Server para os teste a partir deste ponto. Para construção de sua própria base de dados, que pode ser feita em SQL Server Express, utilize os seguintes arquivos:  [Criação da estrutura do banco](files/sample-model.sql) e [Massa de dados Inícial](files/sample-data.sql).


### Projeto AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Através do [NuGet](https://docs.microsoft.com/pt-br/nuget/quickstart/install-and-use-a-package-in-visual-studio) dentro do Visual Studio, adicione a referência ao pacote  _System.Data.SqlClient_.
3. Adicione a pasta _AdoNet_, aonde iremos criar os nossos arquivos
4. Dentro da pasta _AdoNet_, crie uma nova classe _CustomerSQLModel_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t1/p4/AcessoDados/AcessoDados.DAL/AdoNet/CustomerSQLModel.cs).
5. Dentro da pasta _AdoNet_, crie uma nova classe _ConexaoSimples_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t1/p4/AcessoDados/AcessoDados.DAL/AdoNet/ConexaoSimples.cs).
6. Coloquei a string de conexão para o banco de dados que providênciou.

### Projeto AcessoDados.ConsoleApp
1. Vamos começar no projeto _AcessoDados.ConsoleApp_.
2. Adicione o projeto _AcessoDados.DAL_ como referência.
3. Vamos alterar o arquivo _Program.cs_, para instânciar o objeto de conexão com o banco, e exibir os resultado.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t1/p3...topicos/t1/p4#diff-85ace1d345cf77bca9c2f680739c3860) [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t1/p4/AcessoDados/AcessoDados.ConsoleApp/Program.cs).


Branch final [topicos/t1/p4](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t1/p4).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t1/p3...topicos/t1/p4).

## Passo a Passo 3 - Entity Framework - DataBase First


