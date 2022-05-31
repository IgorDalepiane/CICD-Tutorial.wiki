## Como criar pipelines?

Para começar a utilizar CI/CD nos seus projetos utilizando o GitHub Actions é muito simples, da maneira mais simples e rápida apenas precisamos ir à aba "Actions", lá já estão disponibilizados diversos workflows prontos para uso, cada um especializado em uma tecnologia diferente.

> <img src="https://user-images.githubusercontent.com/9628068/170931411-32d01048-a5d9-4e5f-8854-e191fb6270e5.png" width=900 />

Podemos também criar o nosso próprio workflow do zero, para isso precisamos criar uma pasta na raiz do projeto, chamada ".github" e dentro dela outra, chamada "workflows".

## Como especificar a branch?

>[Material de apoio](https://docs.github.com/pt/actions/using-workflows/workflow-syntax-for-github-actions)

A importância de especificarmos para qual branch aquele workflow sera aplicado, é que muitas vezes apenas queremos que certos passos mais demorados ou que tenham uma grande importância, por exemplo, um deploy da aplicação, só sejam feitos nas branches adequadas, por outro lado, tudo seria um caos.

Para fazer isso logo no começo usamos a notação "on" que aceita diversos parâmetros de controle, mas para este tutorial vamos utilizar o "push", que será executado sempre quando houver um commit em uma certa branch. Mas para o workflow saber qual branch sera aplicado, usamos o termo "branches" passando as escolhidas logo abaixo.

Neste exemplo o pipeline só será executado quando ouver um merge ou push na branch "develop".

![image](https://user-images.githubusercontent.com/9628068/170933602-fc60014a-84cd-4910-9420-281a908470a6.png)

Já este, quando houver um pull request aberto, direcionado para a branch "main".

![image](https://user-images.githubusercontent.com/9628068/170933096-7153f9bd-725f-4046-bee9-12eac02f0367.png)

## Como definir a linguagem e o runner?

Certos projetos necessitam de alguns programas ou ferramentas instaladas no computador para poderem ser executados, ou compilados, para isso podemos definir as características que o computador usado para rodar o projeto terá, normalmente definido como uma maquina Ubuntu, a qual já tem diversos comandos por padrão.

![image](https://user-images.githubusercontent.com/9628068/170933945-bc7a0345-2f2c-46b0-9b57-789c4e286100.png)

## Passos importantes
Todos os passos estão presentes nos arquivos deste próprio repositório. 

### Build
Neste passo, compilamos o projeto para termos certeza que nenhum erro acontecerá com as novas mudanças implementadas. Utilizando NestJs, primeiramente instalamos as dependências do projeto e depois executamos o comando build.

![image](https://user-images.githubusercontent.com/9628068/170938008-8d0121a9-b228-4e5a-bf69-57d5aae388fe.png)
![image](https://user-images.githubusercontent.com/9628068/170938039-44805b06-e97e-472f-92f4-3ff740875deb.png)

### Test
Não basta o projeto estar sendo compilado sem problemas, temos que ter certeza que todos os testes estão verdes, para isso simplesmente rodamos o comando de testes da tecnologia do projeto, como estamos utilizando NestJs, o comando é "npm run test".

![image](https://user-images.githubusercontent.com/9628068/170938347-c117259a-8430-4f8e-938c-d2ffc48d6cd3.png)

### Confirmação
Este passo é muito importante quando estamos trabalhando com deploys em ambiente de produção, portanto, pedimos o consentimento de pessoas autorizadas a realizar o deploy.

>Podemos definir essa proteção criando o ambiente de produção na aba de ambientes do próprio GitHub.

<img src="https://user-images.githubusercontent.com/9628068/170935237-e90ac4b3-5e1e-4cd1-a54c-ead0e9cef246.png" width=900 />

***

Neste exemplo o ambiente foi nomeado como "prod" e este deve ser referenciado no arquivo do workflow, no passo de deploy.

<img src="https://user-images.githubusercontent.com/9628068/170935282-ee76fda6-442b-4177-a5b4-da3025664ebb.png" width=300 />
<img src="https://user-images.githubusercontent.com/9628068/170935140-f99ae519-a11d-4ddc-81aa-235ced487829.png" width=300 />

***

Definindo nas configurações quais pessoas serão responsáveis pela autorização.

<img src="https://user-images.githubusercontent.com/9628068/170935757-01d09806-1f34-4c90-86ae-1ca49a6b56b8.png" width=600 />

***

Logo, a pipeline não será executada até que seja feita a autorização.

<img src="https://user-images.githubusercontent.com/9628068/170935713-e84bb70b-960d-40a5-a2f0-ca883bbc3a89.png" width=600 />

### Deploy
Logo para o deploy, devemos escolher em que lugar vamos o realizar, neste exemplo foi usado o [Heroku](https://devcenter.heroku.com/categories/reference).

Primeiramente devemos criar o projeto no próprio Heroku, após criar a conta e estar na tela de listagem de seus projetos, clique em "New" -> "Create new app"

![image](https://user-images.githubusercontent.com/9628068/171103621-be59fd30-a344-4b87-abf3-95304298b6bd.png)

Depois, apenas coloque um nome que esteja disponível e crie seu projeto.

![image](https://user-images.githubusercontent.com/9628068/171103875-4afda4b3-b28c-401b-a250-00badb7e392a.png)

Logo após copiaremos a API Key, que será necessária para fazer o deploy a partir da pipeline. Conseguimos ela, nas configurações da conta no final da página.

![image](https://user-images.githubusercontent.com/9628068/170939067-b9fc42df-c9d0-4bef-a5a6-0065b6aec1c5.png)

Após, devemos colocar essa variável dentro do nosso repositório, mas como é um dado sensível, não podemos deixar visível em qualquer lugar, logo na aba de "Settings" -> "Secrets" -> "Actions" setaremos um novo secret com o nome de "HEROKU_API_KEY".

![image](https://user-images.githubusercontent.com/9628068/170940117-9c4962f0-4fee-4176-ac32-7b3f3e9c92a8.png)

Depois utilizaremos um pacote para fazer o deploy para nós, ele precisa de algumas variáveis como "heroku_api_key", "heroku_app_name" (nome do projeto no hiroku), "heroku_email" (e-mail do dono do projeto no heroku) e "usedocker".

![image](https://user-images.githubusercontent.com/9628068/170939737-e757fc6e-96ac-4d41-a59d-f382b8ad02ab.png)

E então quando realizarmos o deploy da nossa aplicação, podemos acompanhar os logs pelo console do Hiroku que pode ser aberto em "More" -> "View logs".

![image](https://user-images.githubusercontent.com/9628068/171105429-5c08450d-9f1b-43fd-8213-430dba1f09f7.png)

![image](https://user-images.githubusercontent.com/9628068/171105299-0cce543d-be4c-44e8-81df-318f6b1bf58b.png)



