## Como criar pipelines?

Para começar a utilizar CI/CD nos seus projetos utilizando o GitHub Actions é muito simples, da maneira mais simples e rápida apenas precisamos ir na aba "Actions", lá já esta disponibilizado diversos workflows prontos para uso, cada um especializado em uma tecnologia diferente.

> <img src="https://user-images.githubusercontent.com/9628068/170931411-32d01048-a5d9-4e5f-8854-e191fb6270e5.png" width=900 />

Podemos também criar o nosso próprio workflow do zero, para isso precisamos criar uma pasta na raiz do projeto chamada ".github" e dentro dela outra chamada "workflows".

## Como especificar a branch?

A importância de especificarmos para qual branch aquele workflow sera aplicado, é que muitas vezes apenas queremos que certos passos mais demorados ou que tenham uma grande importancia, por exemplo um deploy da aplicação, só sejam feitos nas branches adequadas, por outro lado tudo seria um caos.

Para fazer isso logo no começo usamos a notação "on" que aceita diversos parametros de controle, mas para este tutorial iremos utilizar o "push", que será executado sempre quando ouver um commit em uma certa branch. Mas para o workflow saber qual branch sera aplicado, usamos o termo "branches" passando as escolhidas logo abaixo.

Neste exemplo o pipeline so será executado quando ouver um merge ou push na branch "develop".

![image](https://user-images.githubusercontent.com/9628068/170933602-fc60014a-84cd-4910-9420-281a908470a6.png)

Já este, quando ouver um pull request aberto, direcionado para a branch "main"

![image](https://user-images.githubusercontent.com/9628068/170933096-7153f9bd-725f-4046-bee9-12eac02f0367.png)

## Como definir a linguagem e o runner?

Certos projetos necessitam de alguns programas ou ferramentas instaladas no computador para poderem ser executados ou compilados, para isso podemos definir as caracteristicas que o computador usado para rodar o projeto terá, normalmente definido como uma maquina ubuntu, a qual ja tem diversos comandos por padrão.

![image](https://user-images.githubusercontent.com/9628068/170933945-bc7a0345-2f2c-46b0-9b57-789c4e286100.png)

## Passos importantes
### Build
### Test
### Format
### Confirmação
Este passo é muito importante quando estamos trabalhando com deploys em ambiente de produção, portanto pedimos o consentimento de pessoas autorizadas a realizar o deploy.

>Podemos definir essa proteção criando o ambiente de produção na aba de ambientes do próprio GitHub.

<img src="https://user-images.githubusercontent.com/9628068/170935237-e90ac4b3-5e1e-4cd1-a54c-ead0e9cef246.png" width=900 />

***

Neste exeplo o ambiente foi nomeado como "prod" e este deve ser referenciado no arquivo do workflow, no passo de deploy.

<img src="https://user-images.githubusercontent.com/9628068/170935282-ee76fda6-442b-4177-a5b4-da3025664ebb.png" width=300 />
<img src="https://user-images.githubusercontent.com/9628068/170935140-f99ae519-a11d-4ddc-81aa-235ced487829.png" width=300 />

***

Definindo nas configurações quais pessoas serão responsáveis pela autorização.

<img src="https://user-images.githubusercontent.com/9628068/170935757-01d09806-1f34-4c90-86ae-1ca49a6b56b8.png" width=600 />

***

Logo, a pipeline não será executada até que seja feita a autorização.

<img src="https://user-images.githubusercontent.com/9628068/170935713-e84bb70b-960d-40a5-a2f0-ca883bbc3a89.png" width=600 />


### Deploy
