### Performance


- **Disponibilizar imagens em formato de última geração**, como webp, ao invés de png ou jpeg, pois possuem maior capacidade de compressão. A aplicação analisada através da ferramenta *Lighthouse* da Google obteve pontuação 52 de 100 em desempenho em dispositivos móveis, e um dos fatores decisivos na pontuação foi o tempo de carregamento das imagens.


- **Utilizar CDNs (*Content Delivery Networks*)** para aumentar a rapidez em que as imagens são disponibilizadas ao usuário, obtendo a vantagem da entrega de conteúdo por servidores mais próximos ao cliente, além do benefício de cache do navegador.


- **Utilizar a estratégia de *lazy loading*** para identificar recursos não-críticos e carregá-los quando forem necessários. Na aplicação poderia ser utilizada essa estratégia em imagens como por exemplo `<img src="pizza-exemplo-lazy.webp" loading="lazy">` para carregar a imagem somente quando estiver presente na *viewport* do usuário. A ferramenta *Light House* indica também a utilização de lazy loading para a fonte da aplicação, pois a fonte principal renderizada é a "Proxima Nova", a qual não é uma *web safe font*. Logo a solução seria carregar uma fonte padrão, e quando a fonte "Proxima Nova" estiver disponível, aplicá-la aos componentes que a utilizam.


- **Utilizar o protocolo h2 (HTTP/2)**, pois habilita por padrão a compressão das informações do corpo e do cabeçalho da requisição através do gzip. As imagens das pizzas são enviadas utilizando o protocolo h2, mas as demais imagens, fonte e outros arquivos estáticos são enviados através do protocolo http/1.1.


- **Realizar teste de carga** para verificar o desempenho da aplicação à medida em que a quantidade de acessos aumenta e o limite de acessos simultâneos suportados.


### Segurança


> Observação: até o momento em que essa seção do relatório arquitetural encontra-se na etapa de última revisão da escrita (18/06/2023), a aplicação analisada não possui o lado servidor 100% finalizado, logo as sugestões a seguir são indicações gerais e não específicas de melhora


- **Produzir funcionalidade de cadastro com verificação de complexidade da senha digitada pelo usuário**, e o informe via interface caso não esteja dentro dos requisitos estabelecidos (ex.: mínimo de 8 caracteres, ao menos uma letra maiúscula, um caracter especial, um número etc). **Além de bloquear durante um tempo curto e determinado de tempo o login caso o usuário digite a senha incorreta** por volta de 3 vezes, **para que evite ataques de força bruta**. Em complemento avisar por e-mail ou outro meio de contato cadastrado de que houve tentativas falhas consecutivas de acesso ao usuário.


- **Adicionar o .env no gitignore** para não exposição de dados sensíveis da aplicação a indivíduos não autorizados, além de **realizar a autenticação de usuários via JWT** (*JSON Web Token*), verificando a cada requisição se o usuário possui permissão de utilizar aquele recurso. É recomendável que o token possua um tempo determinado de validade.


- **Proteger a aplicação contra vulnerabilidades conhecidas no contexto web** através da configuração de cabeçalhos do protocolo http através do pacote helmet, [recomendado pela documentação do Express](https://expressjs.com/en/advanced/best-practice-security.html#use-helmet) como boa prática de segurança.


- **Realizar Pentest (*Penetration test*)** para identificar vulnerabilidades na aplicação, além de **manter mais de um servidor de *backup*** em posicionamento geográfico distinto e estratégico, precavendo-se de diversas situações, dentre elas de uma infecção por *ransomware*.