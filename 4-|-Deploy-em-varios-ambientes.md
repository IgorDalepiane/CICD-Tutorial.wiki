Para termos o processo de integração contínua completa, temos que suportar deploy em todos os ambientes, existem termos diferentes para representar esses ambientes, mas basicamente são três:
* Ambiente de desenvolvimento (DEV ou DLY)
* Ambiente de testes (QA ou INT)
* Ambiente de produção (PROD).

Para isto ser possível, devemos representar isto no nosso arquivo de pipeline, neste repositório representei cada ambiente com um arquivo separado, para ser mais intuitivo, mas fique a vontade como implementar.

## Heroku

No lado do Heroku devemos criar um projeto para cada ambiente, tendo cada um, a sua URL de acesso específica. Logo, temos que especificar no nosso pipeline, o nome do projeto adequado, por exemplo, para o ambiente de DEV:

![image](https://user-images.githubusercontent.com/9628068/171779744-ea2e504c-2896-40a3-aabc-eb3dfceb730b.png)

## Banco de dados

> Uma maneira muito fácil de criar banco de dados SQL online de graça, é utilizando o site [freesqldatabase](https://www.freesqldatabase.com/), temos direito de até 3 bancos de dados com este site.

Após a criação do banco de dados, você recebera um e-mail com as credenciais do banco. Com elas você consegue utilizar no seu projeto, ou se conectar pelo [phpMyAdmin](https://www.phpmyadmin.co/index.php), e-mail das credenciais:

![pass](https://user-images.githubusercontent.com/9628068/171781122-dd85d8dc-f4d1-41f8-af8a-205c8d287bca.png)

Conexão no phpMyAdmin:

![phpMyAdmin](https://user-images.githubusercontent.com/9628068/171781203-a2ac53c9-b79c-41b8-912d-a2a018aa0c53.png)

Uma ideia de como ficaria no seu projeto (Java):

![project](https://user-images.githubusercontent.com/9628068/171781365-3fcfea77-9942-455c-9f0e-9f836763e26e.png)


***


Lembrando que por ser instâncias diferentes e situações diferentes, devemos também possuir um banco de dados para cada ambiente. Para isso utilizaremos as variáveis de ambiente do Heroku para cuidar dessa parte. Com elas definimos, por exemplo, no projeto do ambiente DEV no Heroku, a Connection String do banco de dados para DEV apenas, e isto para os outros ambientes também.

![image](https://user-images.githubusercontent.com/9628068/171782670-3fb9eb45-5bd4-40ba-9331-2d97c717f74f.png)
>Fonte: Professor Fabio Paulo Basso

Para adicionarmos uma variável de ambiente no projeto do Heroku, devemos ir em "Settings" -> "Config Vars" -> "Reveal Config Vars" -> (Preencher com nome e valor) -> "Add"

![settingss](https://user-images.githubusercontent.com/9628068/171782021-735a4909-0c90-4d6a-b5c2-29ec551930aa.png)

![Reveal](https://user-images.githubusercontent.com/9628068/171782028-38caebc0-cce5-409e-80ac-6ce373033a6d.png)

![addVariable](https://user-images.githubusercontent.com/9628068/171782051-343a5616-bf38-4418-8cab-b4fad88768aa.png)

Por outro lado, você também deve fazer com que o seu projeto utilize o valor desta variável de ambiente, isto é um pouco diferente para cada linguagem, então dedique um momento de pesquisa relacionado a isto.

### Ponto de atenção

É de extrema importância que as 'migrations' do banco de dados sejam salvas com backups periódicos pelo lado da equipe. É uma boa prática também, deixar preparado algumas 'seeds', que são basicamente dados iniciais pré-cadastrados em um banco de dados, como alguns usuários/produtos, por exemplo. Isto facilita o trabalho quando temos que apagar todo o banco de dados (apenas em ambientes de desenvolvimento), por algum motivo.
