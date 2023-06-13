## Arquitetura As-Is
[Documentação em progresso](https://docs.google.com/document/d/1psWltSW16jq47uutMP_NkE6zdWVwm1QyKzwH4tO5ccI/edit?usp=sharing)
### Análise Estrutural do Código
O software Projeto Pizza & Beer DUKAHRIOCA utiliza o estilo arquitetural client-server e o padrão de projeto REST API.

<img
  src="https://raw.githubusercontent.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_2/main/wiki-images/DiagramaDePacotes.drawio.png"
  alt="Package Diagram"
  title="Package Diagram"
  style="display: inline-block; margin: 0 auto; width: 900px; height: 600px"
/>

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo:

| **Componente** | **Responsabilidade**                                                                                                                                                                                                                                                                                                                                             |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pages          | Esse módulo é responsável pela exibição das páginas da aplicação de forma interativa com o usuário. Existem páginas de início, pedido e carrinho.                                                                                                                                                                                                                |
| Components     | Os componentes da aplicação são responsáveis por exibir elementos de uma página que é comum entre diversas páginas ou que aparece várias vezes na mesma página. Existem os componentes de cabeçalho e rodapé da página; botão; item do carrinho; exibir categorias; ordenar pizzas por avaliação, preço ou nome; e para exibir uma pizza junto de seus detalhes  |
| Redux          | O redux é responsável de gerenciar o estado global em aplicações, facilitando compartilhamento e atualização de dados entre os componentes (adicionar, excluir, remover, editar, diminuir quantidade, filtrar)                                                                                                                                                   |

<br/>

| **Componente** | **Responsabilidade**                                                                                                                                                            |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Routes          | É responsável por definir e gerenciar as rotas (ou endpoints) de uma aplicação Express. O Express é um framework web para Node.js que facilita a criação de aplicativos e APIs.  |
| Database        | É responsável por estabelecer a conexão com um banco de dados MongoDB e retornar a instância do banco de dados para que possa ser usada em outras partes do código.              |

<br/>

### Análise do Caso de Uso
O diagrama de comunicação foi elaborado visando representar ordenação estrutural em que as mensagens são trocadas entre os objetos do sistema. Com uma ênfase nos objetos de um caso de uso principal, e suas mensagens.

Em nosso diagrama de comunicação, tratamos do caso de uso no qual um usuário faz um pedido de uma pizza, passamos por todas as etapas desde o entrar no site, na HomePage até o pedido ser aceito e incluso no Banco de Dados.

Com isso, o nosso objetivo foi demostrado como os componentes em um caso de uso fundamental para a aplicação conversam.

<img
  src="https://raw.githubusercontent.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_2/main/wiki-images/Imagem%20do%20WhatsApp%20de%202023-06-13%20%C3%A0(s)%2011.13.07.jpg"
  alt="Package Diagram"
  title="Package Diagram"
  style="display: inline-block; margin: 0 auto; width: 900px; height: 600px"
/>

<br/>

### Padrões de Projeto Encontrados
Durante a análise de arquitetura as-is alguns padrões de projeto foram encontrados são eles:

* Builder: No react.js, uma página é renderizada de forma que uma uma página complexa é construída a partir de componentes que se preocupam apenas com a respecitva lógica do componente. Portanto, é utilizado o padrão de design criacional builder no qual que permite construir objetos complexos passo a passo, visto que o Builder sugere que você extraia o código de construção do objeto de sua própria classe e o mova para objetos separados.
* Observer: O código utiliza o padrão de projeto observer, esse padrão permite definir um mecanismo de inscrição para notificar vários objetos sobre quaisquer eventos que ocorram com o objeto que estão observando. No código é utilizado o hook useState, quando ocorre uma atualização no conteúdo desse hook, os componentes que o utilizam renderizam novamente para apresentar a DOM atualizada.
* Facade: No código deles é utilizado o facade, existem arquivos “index.js” na pasta “pages” e na pasta “components” que são utilizados como uma faxada para exportar todos os módulos daquele pacote, os pacotes importam os módulos desejados chamando o arquivo index.js daquele pacote.

