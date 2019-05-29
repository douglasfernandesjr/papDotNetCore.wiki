# Repositórios

Neste exemplo vamos criar um exemplo básico de repositório para manipulação de dados, e a criação de um repositório genérico.

Começamos este passo na branch [topicos/t3/p4](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t3/p4).

## Passo a Passo 1 - Web API

Vamos criar a projeto de API, junto com o restante da estrutura do projeto BLL ( regras de negócio ) e DL ( Modelos e Classes)

1. Clique com o botão direito na solution, e escolha a opção _ADD -> New Project_
-  Na tela selecione .NET Core (Dentro de Visual C#), escolha a opção Class Library (.NET Core). 
-  No _Name:_ digite: **AcessoDados.BLL**.
2. Clique com o botão direito na solution, e escolha a opção _ADD -> New Project_
-  Na tela selecione .NET Core (Dentro de Visual C#), escolha a opção Class Library (.NET Core). 
-  No _Name:_ digite: **AcessoDados.DL**.
3. Clique com o botão direito na solution, e escolha a opção _ADD -> New Project_
-  Na tela selecione .NET Core (Dentro de Visual C#), escolha a opção ASP.NET Core Web Application. 
-  No _Name:_ digite: **AcessoDados.API**.
-  Confirme que a versão está como ASP.NET Core 2.1
-  Escolha o modelo _API_
-  Em _Authentication_ deixe a configuração **No Authentication**.
-  Clique em OK.

### Projeto AcessoDados.DAL
1. Adicione o projeto _AcessoDados.DL_ como referência.
2. Através do _NuGet_, vá a aba de pacotes instalados _Installed_. Volte a versões dos seguintes pacotes para a 2.1.11, isso é portante para a compatiblidade com a versão da API, com o ASP.NET Core 2.1 ( Faça na ordem).
-  _Microsoft.EntityFrameworkCore.SqlServer_
-  _Microsoft.EntityFrameworkCore.Tools_
-  _Microsoft.EntityFrameworkCore.Design_

### Projeto AcessoDados.BLL
1. Adicione o projeto _AcessoDados.DAL_ como referência.
2. Adicione o projeto _AcessoDados.DL_ como referência.

### Projeto AcessoDados.API
1. Adicione o projeto _AcessoDados.BLL_ como referência.
2. Adicione o projeto _AcessoDados.DAL_ como referência.
3. Adicione o projeto _AcessoDados.DL_ como referência.
4. Clique com o botão direito no projeto _AcessoDados.API_, e escolha a _Set as StartUp Project_

Branch final [topicos/t4/p1](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t4/p1).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t3/p4...topicos/t4/p1).

## Passo a Passo 2 - Swagger + API de Categorias

Vamos criar nossa primeira API, de Listagem de categorias

### Projeto AcessoDados.DL
1. Adicione a pasta _API_. 
2. Dentro da pasta _API_, Adicione a pasta _Response_. 
3. Dentro da pasta _API.Response_, adicione a classe _CategoriaResponseModel_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p2/AcessoDados/AcessoDados.DL/API/Response/CategoriaResponseModel.cs).

### Projeto AcessoDados.BLL
1. Adicione a pasta _Services_. 
2. Dentro da pasta _Services_, adicione a classe _CategoriaService_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p2/AcessoDados/AcessoDados.BLL/Services/CategoriaService.cs).


### Projeto AcessoDados.API
1. Dentro da pasta _Controllers_, adicione a classe _CategoriasController_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p2/AcessoDados/AcessoDados.API/Controllers/CategoriasController.cs).
2. Através do _NuGet_ adicione o pacote _Swashbuckle.AspNetCore_.
3. Vamos alterar o arquivo _Startup.cs_, para configurar o swagger na aplicação.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p1...topicos/t4/p2#diff-5cc4d69e8b4b1b78ecb7a4a91031065d)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p2/AcessoDados/AcessoDados.API/Startup.cs).

Execute o projeto, e acesse _/swagger_ para ver a API publicada.

Branch final [topicos/t4/p2](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t4/p2).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p1...topicos/t4/p2).

## Passo a Passo 3 - Repositório com Injeção de Dependências

Vamos alterar os repositórios usar a estrutura de injeção de dependência, ter algumas simplificações, e conseguir ter acesso ao usuário que está logado.

### Projeto AcessoDados.DAL
1. Vamos alterar o arquivo _RepositorioComum.cs_, para este usar a dependência de usuário logado.  [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3#diff-a164c9f0e0c054b12a5016d79c825efe)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p3/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioComum.cs).
2. Vamos Deletar o arquivo _RepositorioCategoria.cs_, por ser redundante.
3. Vamos atualizar o arquivo  _RepositorioVideos.cs_, para herdar a dependência. 
[DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3#diff-6077b056fccf080584a9d4fe482aa22c)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p3/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioVideos.cs).

### Projeto AcessoDados.BLL
1. Vamos atualizar o arquivo _CategoriaService_, para utilizar a estrutura de injeção de dependência através do construtor.[DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3#diff-85dd2432c8a200cc66725acb18da2a46) [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p3/AcessoDados/AcessoDados.BLL/Services/CategoriaService.cs).

### Projeto AcessoDados.API
1. Vamos alterar o arquivo _Startup.cs_, para configurar as injeções de dependência.  [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3#diff-5cc4d69e8b4b1b78ecb7a4a91031065d)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p3/AcessoDados/AcessoDados.API/Startup.cs).
2. Vamos alterar a classe _CategoriasController_, para usar a estrutura de injeção de dependências. [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3#diff-8485c0093783224dfdc8de4d91ce63dd) [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p3/AcessoDados/AcessoDados.API/Controllers/CategoriasController.cs).


### Projeto AcessoDados.ConsoleApp
1. Vamos alterar o arquivo _Program.cs_, para remover erros de compilação   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3#diff-85ace1d345cf77bca9c2f680739c3860)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p3/AcessoDados/AcessoDados.ConsoleApp/Program.cs).

Execute o projeto, e acesse _/swagger_ para ver a API publicada.

Branch final [topicos/t4/p3](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t4/p3).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p2...topicos/t4/p3).

## Passo a Passo 4 - API de Vídeos

Vamos criar nossa primeira API, de Listagem de categorias

### Projeto AcessoDados.DL
1. Adicione a pasta _API_. 
2. Dentro da pasta _API_, Adicione a pasta _Request_. 
3. Dentro da pasta _API.Request_, adicione a classe _VideoCreateRequest_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.DL/API/Request/VideoCreateRequest.cs).
4. Dentro da pasta _API.Response_, adicione a classe _ResponsavelResponseModel_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.DL/API/Response/ResponsavelResponseModel.cs).
5. Dentro da pasta _API.Response_, adicione a classe _VideoResponseModel_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.DL/API/Response/VideoResponseModel.cs).

### Projeto AcessoDados.DAL
3. Vamos atualizar o arquivo  _RepositorioVideos.cs_, para criar um novo método de listagem. 
[DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p3...topicos/t4/p4#diff-6077b056fccf080584a9d4fe482aa22c)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.DAL/EntityCodeFirst/RepositorioVideos.cs).

### Projeto AcessoDados.BLL
1. Dentro da pasta _Services_, adicione a classe _VideoService_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.BLL/Services/VideoService.cs).

### Projeto AcessoDados.API
1. Vamos alterar o arquivo _Startup.cs_, para configurar o _VideoService_ na injeção de dependência.   [DIFF alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p3...topicos/t4/p4#diff-5cc4d69e8b4b1b78ecb7a4a91031065d)  [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.API/Startup.cs).
1. Dentro da pasta _Controllers_, adicione a classe _VideosController_. [Arquivo final](https://github.com/douglasfernandesjr/papDotNetCore/blob/topicos/t4/p4/AcessoDados/AcessoDados.API/Controllers/VideosController.cs).



Execute o projeto, e acesse _/swagger_ para ver a API publicada.

Branch final [topicos/t4/p4](https://github.com/douglasfernandesjr/papDotNetCore/tree/topicos/t4/p4).
Para ver as alterações completas [DIFF das alterações](https://github.com/douglasfernandesjr/papDotNetCore/compare/topicos/t4/p3...topicos/t4/p4).