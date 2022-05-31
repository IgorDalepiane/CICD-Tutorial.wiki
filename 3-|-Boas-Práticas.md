Para mantermos um repositório bem organizado, limpo e protegido, podemos utilizar algumas boas práticas, não são obrigatórias, mas ajudam a se concentrar no que é necessário no projeto e não perder tempo com coisas pequenas, ajudando também depois na busca por um código passado:

## Adição de regras no repositório
### Onde adiciono as regras?

> Para adicionar as regras nas branches de escolha, apenas vá em "Settings" e em "Branches", selecionando a opção "Add rule" e especificando o nome da branch a ser adicionada as regras.

Settings

<img src="https://user-images.githubusercontent.com/9628068/170894508-1b1487bf-baeb-4514-8bf4-8c8b2fef6184.png" width="800">
     
Branches

<img src="https://user-images.githubusercontent.com/9628068/170894521-0b575f15-55a1-47e9-99d9-f130f214d219.png" width="800">
     
Add rule

<img src="https://user-images.githubusercontent.com/9628068/170894787-1a5c8b04-a399-4a72-a02b-2f1ef275be49.png" width="800">

Nome da branch

> Este é considerado um padrão do nome, então quando você tiver várias branches começando com "release/" por exemplo, colocando o prefixo "release/*" no nome da branch o asterisco da conta de abranger todas elas.

<img src="https://user-images.githubusercontent.com/9628068/170895008-20e3afae-fa6c-4aef-945d-7c39cdb1f61c.png" width="800">

### Quais regras devo usar?

> As imagens a seguir demonstram como configuro o repositório na maioria das vezes para atividades em aula, algumas configurações são ocasionais, então entenda antes o que cada uma significa, para avaliar se é viável ou não para a situação atual.

* Regra nas branchs principais para apenas aceitar Pull Requests e não commits diretos.
* Regra para que PRs necessitem de um revisor, ou seja, que outra pessoa olhe o código que esta prestes a ser mergeado e aprove o PR.

<img src="https://user-images.githubusercontent.com/9628068/170895619-10bfa716-99ab-4550-a9bf-f98b5e7b13c2.png" width="800">

* Regra para que todos os PRs só possam ser mergeados após a pipeline passar.

<img src="https://user-images.githubusercontent.com/9628068/170895625-c43c171d-da77-4e4d-ba2c-8f5544e3860e.png" width="800">

* Regra para incluir todos os administradores nas regras criadas.

<img src="https://user-images.githubusercontent.com/9628068/170895698-e7f20b64-28d8-4764-8d84-074ba180ef9e.png" width="800">

## Outros bons hábitos

* Adicionar um bot ao repositório para remover as branchs que já foram mergeadas, para não poluir o repositório com diversas branchs. [Link para o Bot](https://github.com/apps/delete-merged-branch)
   
> Para configura-lo você precisa adicionar o arquivo "delete-merged-branch-config.yml" dentro de sua pasta .github.

<img src="https://user-images.githubusercontent.com/9628068/170895553-b8e83fcf-cda1-4374-9695-9f3eac540911.png" width="600">

* Adotar um padrão de nomeação das branchs criadas, por exemplo, quando for para uma nova funcionalidade: "feature/nome-da-feature", ou para uma correção de bug: "bug-fix/nome-do-bug", ou até para versões do projeto: "release/1.0.0". [Material de apoio](https://codingsight.com/git-branching-naming-convention-best-practices/)

* Para melhorar o desempenho da aplicação podemos utilizar o Docker para se tornar mais simples o deploy e a escalabilidade da aplicação. Para isso devemos criar uma Dockerfile na raiz do projeto com os passos para criar a imagem do projeto. Neste repositório não foi explorado por completo esta área, apenas a criação manual do contêiner pode ser feita. [Material de apoio](https://medium.com/trainingcenter/dockerizando-sua-aplica%C3%A7%C3%A3o-e18969613f4b)