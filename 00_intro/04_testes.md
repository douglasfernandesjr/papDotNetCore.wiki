# Testes

Vamos criar alguns exemplos simples para a execução de Testes em projetos ASP.NET CORE.

Começamos este passo na branch [topicos/t4/p4](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t4/p4).

## Passo a Passo 1 - Configuração do Projeto
Vamos começar criando o projeto de testes.

1. Clique com o botão direito na solution, e escolha a opção _ADD -> New Project_
-  Na tela selecione .NET Core (Dentro de Visual C#), escolha a opção xUnit Test Project (.NET Core). 
-  No _Name:_ digite: **AcessoDados.Tests**.
2. Através do _NuGet_, no projeto _AcessoDados.Tests_, instale os seguintes pacotes:
-  _Microsoft.AspNetCore.Mvc.Testing_ versão _2.1.3_
-  _Moq_
3. Adicione a referência ao projeto **AcessoDados.API** no projeto **AcessoDados.Tests**.
4. Clique no projeto _AcessoDados.Tests, com o botão direto, escolha a opção _Unload Project_.
5. Clique no projeto _AcessoDados.Tests, com o botão direto, escolha a opção _Edit AcessoDados.Tests.csproj_
-  Mude a linha: `<Project Sdk="Microsoft.NET.Sdk">` para `<Project Sdk="Microsoft.NET.Sdk.Web">`.
-  Adicione a linha> `<PackageReference Include="Microsoft.AspNetCore.App" />`, dentro da tag _ <ItemGroup>_
- [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p4...topicos/t5/p1#diff-90a222b82d6d256459082f4dc008efc8)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p2/AcessoDados/AcessoDados.Tests/AcessoDados.Tests.csproj).

Branch final [topicos/t5/p1](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t5/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p4...topicos/t5/p1).

## Passo a Passo 2 - Criação de Testes de Integração

Vamos criar nosso primeiros testes de integração.

### Projeto AcessoDados.Testes
1. Adicione a pasta _Integration_. 
2. Dentro da pasta _Integration_, adicione a classe _CategoriasControllerTests_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t5/p2/AcessoDados/AcessoDados.Tests/Integration/CategoriasControllerTests.cs).
3. Dentro da pasta _Integration_, adicione a classe _VideosControllerTests_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t5/p2/AcessoDados/AcessoDados.Tests/Integration/VideosControllerTests.cs).


## Passo a Passo 3 - Testando a BLL através de Testes Unitários

## Passo a Passo 4 - TDD