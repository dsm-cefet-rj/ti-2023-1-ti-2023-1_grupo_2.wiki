A arquitetura To-Be é uma proposta para melhorar a arquitetura As-Is. Veja abaixo o diagrama de pacotes da arquitetura proposta:

## Modificação na arquitetura To Be

### Front-End

<img
  src="https://raw.githubusercontent.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_2/main/wiki-images/DiagramaDePacotesFrontToBe.png"
  alt="Package Diagram Front"
  title="Package Diagram Front"
  style="display: inline-block; margin: 0 auto; width: 900px; height: 600px"
/>

Usar o Redux Toolkit para gerenciar o estado da aplicação. De acordo com o Redux maintainer Mark Erickson, Redux Toolkit é a nova forma de utilizar redux. Essa biblioteca fornece um conjunto de utilitários e convenções para simplificar e agilizar o desenvolvimento de aplicativos Redux. Ela foi projetada para abordar alguns desafios comuns e pontos problemáticos que os desenvolvedores enfrentam ao trabalhar com o Redux na forma antiga, alguns dos problemas comuns são a dificuldade de configurar e fazer a manutenção do estado do Redux (como adicionar novos actions e reduces), a necessidade de adicionar diversos pacotes do ecossistema do redux, como redux-thunk e redux-saga para implementar uma funcionalidade, e a configuração inicial necessária para implementar o redux no projeto era considera com muito boilerplate. Portanto, algumas vantagens que essa modificação traz para o projeto são:

* Melhora no desenvolvimento de código de alteração de estado, visto que agora a própria ferramenta é capaz de alterar o estado de forma “immutable”, através da integração da biblioteca immer na qual permite escrever código que se parece com atualizações mutáveis, mas na verdade gera um novo estado imutável. Dessa forma, o desenvolvedor realiza atualização no código dos reducers  sem precisar criar um novo estado no reducer (estado “immutable”), permitindo que o estado seja modificado de forma mais simples e legível.

* Melhora na manutenção do código; uma das vantagens é que na forma anterior era necessário configurar tanto módulo “actions.js”, quanto o módulo “reducers”, alguns projetos criam ainda o módulo “action_types.js” para evitar erros de digitação da string da action durante o desenvolvimento. Utilizando o Redux Toolkit cada estado da aplicação, como o estado de Pizzas por exemplo, é de responsabilidade da Slice Pizza, a configuração das actions e reducers são exportadas de acordo com a configuração da Slice pela biblioteca.

* Forma recomendada de usar o Redux de acordo com a documentação e atualizações de melhoria na biblioteca recentes.

* Hooks para realizar queries e mutations na API que é consumida pelo front-end com o RTK Query, trazendo funcionalidades importantes para aplicações como como “SWR” stale-white-revalidate, caching e etc para deixar a aplicação mais interativa e performática com o usuário.

* Melhora no desenvolvimento de reducers e actions uma vez que o Redux Toolkit abstrai muitas das tarefas complexas e repetitivas envolvidas na configuração do Redux store. A biblioteca faz uso de funções como createSlice e createAsyncThunk, para melhorar o desenvolvimento e reduzir o código boilerplate.

* O Redux Toolkit promove um conjunto específico de melhores práticas e convenções para estruturar seu código Redux, promovendo uma arquitetura “Opinionated”. Ele incentiva o uso de uma estrutura de arquivo padronizada, ajuda a organizar ações e redutores e fornece diretrizes para escrever lógica de atualização imutável. Isso torna sua base de código mais consistente e fácil de manter.

* Melhora no uso e manutenção de Redux middlewares, visto que um conjunto a biblioteca vem integrada com Redux Thunk e Redux DevTools Extension. Esses middlewares permitem recursos como ações assíncronas e depuração do estado sem precisar realizar configurações adicionais.

### Back-End

<img
  src="https://raw.githubusercontent.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_2/main/wiki-images/DiagramaDePacoteBackToBe.jpg"
  alt="Package Diagram Back"
  title="Package Diagram Back"
  style="display: inline-block; margin: 0 auto; width: 900px; height: 600px"
/>

Para a melhora arquitetural do back-end faz-se necessário a criação dos seguintes componentes:

* Controllers: Desempenhariam a função de processar solicitações e gerar respostas. Necessário para analisar os dados de entrada recebidos por uma solicitação, os repassar aos modelos, incorporar os resultados dos modelos nas visualizações e, por fim, gerar as respostas de saída.

* Camada de DAO: A camada de DAO em um back-end separaria a lógica de acesso a dados, abstraindo a complexidade do sistema de armazenamento. Isso facilita a reutilização de código, promove a separação de responsabilidades e melhora a testabilidade do sistema.

* Services: Os services em um backend encapsulam a lógica de negócios, promovendo a separação de responsabilidades e a reutilização de código. Eles facilitam os testes unitários e proporcionam uma interface coesa para as operações relacionadas a um domínio específico.

### Padrão de Projeto Sugerido
* Abstract Factory: Fazer uso deste padrão para criação de componentes de uma mesma família de objetos relacionados, uma família de componentes Light e uma família de componentes Dark para renderização da página de acordo com a escolha do usuário.