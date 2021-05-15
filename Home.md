A Wiki serve para documentar e escrever sobre o projeto, aqui vão ter algumas informações úteis para tirar dúvidas básicas sobre o desenvolvimento da aplicação.

As principais tecnologias usadas no desenvolvimento da aplicação são:

* O framework [Nuxt.js](https://nuxtjs.org). Um framework Vue que facilita muito o desenvolvimento de aplicações front-end mas também full-satck, ele fornece um ecossitema bem fácil de entender e expandir, e também uma estrutura de diretórios padrão que torna a organização do projeto simples.

* O pacote [Express.js](https://expressjs.com) é usado para desenvolver uma API REST que implementa a lógica da aplicação e comunicação com as entidades no banco de dados, é consumida diretamente pela aplicação cliente desenvolida com Nuxt.

* O [PostgreSQL](https://www.postgresql.org) foi escolhido como SGBD. É um banco de dados relacional bastante moderno que fornece recursos interessantes e fácil de manipular, é usado o módulo `pg-promise` do Node no lado do servidor para comunicação com o banco através de Promises em JavaScript.

* O [Docker](https://www.docker.com) é usado para abstrair a configuração do banco de dados em diferentes máquinas, uma definição de imagem é fornecida para o banco de dados da aplicação e ele pode ser executada em qualquer máquina sem precisar de configuração especial para uma plataforma específica.