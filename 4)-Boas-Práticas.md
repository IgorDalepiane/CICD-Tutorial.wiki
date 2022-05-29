## Boas práticas
Para mantermos um repositório bem organizado, limpo e protegido, podemos utilizar algumas boas práticas, não são obrigatórias mas ajudam a se concentrar no que é necessário no projeto e não perder tempo com coisas pequenas, ajudando também depois na busca por um código passado: 
   * Regra nas branchs principais para apenas aceitar Pull Requests e não commits diretos.
   * Regra para que todos os PRs so possão ser mergeados após a pipeline passar.
   * Adicionar um bot ao repositório para remover as branchs que ja foram mergeadas, para não poluir o repositório com diversas branchs
   * Adotar um padrão de nomeação das branchs criadas, por exemplo quando for para uma nova funcionalidade: "feature/nome-da-feature", ou para uma correção de bug: "bug-fix/nome-do-bug", ou até para versões do projeto: "release/1.0.0".
   * Regra para que PRs necessitem de um revisor, ou seja, que outra pessoa olhe o código que esta prestes a ser mergeado e aprove o PR.