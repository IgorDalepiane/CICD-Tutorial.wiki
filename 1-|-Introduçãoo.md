## O que é CI/CD?
Com a busca cada vez maior por automação e eficiência no desenvolvimento de software alguns métodos foram criados, um deles é o Continous Integration (CI) ou Continous Delivery (CD) que basicamente busca estar frequentemente entregando um produto para o cliente. Para isto acontecer utilizando o Git, algumas medidas devem ser tomadas, como proteger as branchs principais como _main_ e _develop_, para que todas as mudanças realizadas no projeto sejam aplicadas por um Pull Request (PR), utilizando o método _merge_, adicionando _pipelines_ para proteger ainda mais o código destas branchs, obrigando as PRs a passar por etapas de testes, compilação, formatação, etc. E quando as mudanças forem aprovadas e validadas, uma nova versão do software é implantada.

[Material de apoio](https://www.redhat.com/pt-br/topics/devops/what-is-ci-cd)

## Ambientes
Após o código modificado ser integrado a sua branch de destino, _pipelines_ de deploy serão ativadas para que o time de desenvolvimento não precise se preocupar em colocar no ar a aplicação. É essencial que a _pipeline_ possua um filtro para saber qual branch esta sendo executada no momento, com isso podemos, por exemplo, quando o código for mergeado na branch _develop_, será feito o _deploy_ no ambiento de Daily (DLY), já quando for em uma branch especifica para uma versão do projeto, como "release.X.X.X" é realizado o deploy no ambiente de integração / homologação (INT). Por fim quando o código for enviado para a principal branch do repositório, a "main" na maioria das vezes, será realizado o deploy no ambiente de produção (PROD), onde o cliente já vai ter acesso às novas features que foram adicionadas.

## Tutorial prático
O tutorial prático busca demonstrar como implementar uma pipeline utilizando o GitHub Actions, para este exemplo foi utilizado um projeto simples em Nest.js, mas com um pouco de pesquisa a pipeline pode ser adaptada para qualquer linguagem. Nas pipelines alguns passos são essenciais como:
   * Build do projeto
   * Execução dos testes
   * Deploy da aplicação em diferentes ambientes
   * Filtro por branch


