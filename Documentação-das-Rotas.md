## Documentação da API

### Rotas

#### wish-list-controller

Rotas relacionadas à lista de desejos

> PUT /api/wishlist/notification

Alterna valor da notificação (TRUE, FALSE)

> POST /api/wishlist

Adiciona um livro à lista de desejos

> DELETE /api/wishlist

Remove um livro da lista de desejos

#### user-controller

Rotas relacionadas ao usuário

> POST /api/user/register

Cadastra usuário

> POST /api/user/login

Login do usuário

> GET /api/user/{id}/wishlist

Retorna os livros desejados pelos usuários

> GET /api/user/ratings/{id}

Retorna os livros avaliados pelo usuário

#### book-controller

Rotas relacionadas aos livros

> GET /api/book

Retorna todos os livros do banco de dados no formato de paginação

> POST /api/book

Insere um livro no banco de dados (Precisa de permissão -> ADMIN)

> GET /api/book/{id}/rating

Retorna todas as avaliações de um dado livro

> POST /api/book/{id}/rating

Avalia um livro

> GET /api/book/{id}

Retorna as informações de um dado livro

