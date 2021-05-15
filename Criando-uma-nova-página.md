# Criando uma nova página

Para criar uma nova página no projeto Nuxt, é só criar um arquivo `.vue` dentro do diretório `~/pages`. É interessante seguir alguns padrões para o nome de arquivos de páginas já que eles serão usados para gerar a rota na URL, por exemplo, ao criar um arquivo chamado `~/pages/estoque.vue` essa página vai ficar acessível a partir do endereço `http://localhost:3000/estoque`.

Dito isso, é interessante manter um padrão nos nomes dos arquivos e seguir umas boas práticas, como por exemplo:

* manter todos os caracteres minúsculos: `Animais.vue` ❌ , e `animais.vue` ✅ 

* os nomes dos arquivos não podem ter espaços em branco, ao invés disso, usar um hífen: `eventos de vacinacao.vue` ❌, mas `eventos-de-vacinacao.vue` ✅ ✅ 

* não usar acentuação: `vacinação.vue` ❌ e `vacinacao.vue` ✅ 

Depois de criar o arquivo dentro do diretório `pages`, é só adicionar o código da página dentro das tags `<template>`.