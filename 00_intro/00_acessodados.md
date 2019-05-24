# Acesso a Dados

Neste exemplos será demonstrada o acesso a dados através de duas maneiras: _ADO.NET_ e _Entity Framework_.

Começamos este passo na branch [topicos/t1/p1](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t1/p1), que é uma branch vazia.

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
**Importante**: Será utilizada uma base SQL Server para os teste a partir deste ponto. Para construção de sua própria base de dados, que pode ser feita em SQL Server Express, utilize os seguines arquivos:  [Criação da estrutura do banco](files/sample-model.sql) e [Massa de dados Inícial](files/sample-data.sql).


### AcessoDados.DAL
1. Vamos começar no projeto _AcessoDados.DAL_.
2. Através do [NuGet](https://docs.microsoft.com/pt-br/nuget/quickstart/install-and-use-a-package-in-visual-studio) dentro do visual studio, adicione a referência ao pacote  _System.Data.SqlClient_


A proposta é adicionar validações para os objetos da nossa API Rest Simples.

Referência: [Spring REST Validation Example](https://www.mkyong.com/spring-boot/spring-rest-validation-example/)

Começamos este passo na branch [topicos/t8/p1](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t8/p1).

Inicialmente foi feita uma limpeza no código para tira arquivos necessários, e referências que não estavam sendo usada, para fazer as mesma alteraçoes veja a [DIFF com a branch anterior](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t7/p3...topicos/t8/p1)

## Passo a Passo 1
Para adicionar a validação simples, será necessário adicionar a _annotation_ _@Valid_ no parametro de entrada. Depois destas alterações, chamadas inválidas irão retornar um objeto padrão de erro especificando as pendências.

1. Altere o controller _ApiClientController_, para adicionar _@Valid_. [DIFF alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p1...topicos/t8/p2#diff-ccc2febc9b7f61dc3245e949678d33cb) [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t8/p2/demo/src/main/java/com/example/demo/controller/ApiClientController.java).

Branch final [topicos/t8/p2](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t7/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p1...topicos/t8/p2)

## Passo a Passo 2
Agora vamos fazer um validador customizado, para validar o campo phone do cadastro.

1. Criar a package: _com.example.demo.model.validators_.
2. Dentro da package _com.example.demo.model.validators_, crie uma nova @interface _Phone_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t8/p3/demo/src/main/java/com/example/demo/model/validators/Phone.java).
3. Dentro da package _com.example.demo.model.validators_, crie uma nova classe _PhoneValidator_. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t8/p3/demo/src/main/java/com/example/demo/model/validators/PhoneValidator.java).
4. Atualize o modelo _ClientCreateRequest_, para adicionar a nova validação. [Arquivo final](https://github.com/douglasfernandesjr/papSpringBoot/blob/topicos/t8/p3/demo/src/main/java/com/example/demo/model/request/ClientCreateRequest.java).

Branch final [topicos/t8/p3](https://github.com/douglasfernandesjr/papSpringBoot/tree/topicos/t8/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papSpringBoot/compare/topicos/t8/p2...topicos/t8/p3)


Siga para o próximo tópico: [Spring Security](https://github.com/douglasfernandesjr/papSpringBoot/wiki/08_resttests)

