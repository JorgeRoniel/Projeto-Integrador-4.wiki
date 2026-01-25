# Documentação

## Rotas

### wish-list-controller

Rotas relacionadas à lista de desejos

-------------------------------------------------------------------------

> PUT /api/wishlist/notification

*Envio:*

Parameters: No Parameters

Request body:

```
{
  "user_id": 0,
  "book_id": 0,
  "notification": true
}
```

*Retorno:*

```
string
```

Alterna valor da notificação (TRUE, FALSE)

-------------------------------------------------------------------------

> POST /api/wishlist

*Envio:*

Parameters: No Parameters

Request body:

```
{
  "user_id": 0,
  "book_id": 0
}
```

*Retorno:*

```
string
```

Adiciona um livro à lista de desejos

-------------------------------------------------------------------------

> DELETE /api/wishlist

*Envio:*

Parameters: No Parameters

Request body:

```
{
  "user_id": 0,
  "book_id": 0
}
```

*Retorno:*

```
string
```

Remove um livro da lista de desejos

-------------------------------------------------------------------------

### user-controller

Rotas relacionadas ao usuário

> POST /api/user/register

*Envio:*

Parameters: No Parameters

Request body:

```
{
  "username": "string",
  "nome": "string",
  "email": "string",
  "senha": "string",
  "telefone": "string",
  "role": "USER"
}
```

*Retorno:*

```
string
```

Cadastra usuário

-------------------------------------------------------------------------

> POST /api/user/login

*Envio:*

Parameters: No Parameters

Request body:

```
{
  "email": "string",
  "senha": "string"
}
```

*Retorno:*

```
{
  "token": "string",
  "user_id": 0,
  "username": "string",
  "nome": "string",
  "email": "string",
  "foto": [
    "string"
  ],
  "telefone": "string"
}
```

Login do usuário

-------------------------------------------------------------------------

> PUT /api/user/{id}/update

*Envio:*

Parameters: id

Request body:

```
{
  "username": "string",
  "nome": "string",
  "email": "string",
  "senha": "string",
  "foto": [
    "string"
  ],
  "telefone": "string"
}
```

*Retorno:*

```
string
```

Atualizar dados do usuário

-------------------------------------------------------------------------

> DELETE /api/user/{id}/delete

*Envio:*

Parameters: id

Request body:

```
{
  
}
```

*Retorno:*

```
string
```

Deletar usuário

-------------------------------------------------------------------------

> GET /api/user/{id}/wishlist

*Envio:*

Parameters: Id

```
URL: http://localhost:8080/api/user/1/wishlist
```

Request body: No Request body

*Retorno:*

```
[
  {
    "id": 0,
    "titulo": "string",
    "autor": "string",
    "imagem": [
      "string"
    ],
    "media": 0,
    "categorias": [
      "string"
    ],
    "notificacao": true
  }
]
```

Retorna os livros desejados pelos usuários

-------------------------------------------------------------------------

> GET /api/user/ratings/{id}

*Envio:*

Parameters: Id

```
URL: http://localhost:8080/api/user/ratings/1
```

Request body: No Request body

*Retorno:*

```
[
  {
    "id": 0,
    "titulo": "string",
    "autor": "string",
    "imagem": [
      "string"
    ],
    "media": 0,
    "categorias": [
      "string"
    ]
  }
]
```

Imagem do Swagger:

![imagem exemplo do swagger](https://i.imgur.com/Icahxxw.png)

Retorna os livros avaliados pelo usuário

-------------------------------------------------------------------------

### book-controller

Rotas relacionadas aos livros

> GET /api/book

*Envio:*

Parameters: Page

```
{
  "page": 0,
  "size": 1,
  "sort": [
    "string"
  ]
}
```

Request body: No Request body

*Retorno:*

```
{
  "totalPages": 0,
  "totalElements": 0,
  "size": 0,
  "content": [
    {
      "id": 0,
      "titulo": "string",
      "autor": "string",
      "imagem": [
        "string"
      ],
      "media": 0,
      "categorias": [
        "string"
      ]
    }
  ],
  "number": 0,
  "sort": [
    {
      "direction": "string",
      "nullHandling": "string",
      "ascending": true,
      "property": "string",
      "ignoreCase": true
    }
  ],
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": [
      {
        "direction": "string",
        "nullHandling": "string",
        "ascending": true,
        "property": "string",
        "ignoreCase": true
      }
    ],
    "paged": true,
    "pageSize": 0,
    "pageNumber": 0,
    "unpaged": true
  },
  "first": true,
  "last": true,
  "empty": true
}
```

Imagem do swagger:  

![imagem exemplo do swagger](https://i.imgur.com/tIscLHN.png)

Retorna todos os livros do banco de dados no formato de paginação

OBS: O parâmetro Page pode ser enviado como um .Json vazio = {}, com isso, o back-end irá usar um padrão de busca global. Ele só será útil no filtro.

-------------------------------------------------------------------------

> POST /api/book

*Envio:*

Parameters: No Parameters

Request body:

```
{
  "titulo": "string",
  "autor": "string",
  "edicao": "string",
  "ano_publicacao": 0,
  "editora": "string",
  "categorias": [
    "string"
  ],
  "imagem": [
    "string"
  ],
  "descricao": "string"
}
```

*Retorno:*

```
{
  "id_livro": 0
}
```

Insere um livro no banco de dados (Precisa de permissão -> ADMIN)

-------------------------------------------------------------------------

> GET /api/book/{id}/rating

*Envio:*

Parameters: Id

```
URL: http://localhost:8080/api/book/1/rating
```

Request body: No Request body

*Retorno:*

```
[
  {
    "username": "string",
    "fotoDePerfil": [
      "string"
    ],
    "nota": 0,
    "comentario": "string",
    "dataComentario": "2026-01-18"
  }
]
```

Retorna todas as avaliações de um dado livro

-------------------------------------------------------------------------

> POST /api/book/{id}/rating

*Envio:*

Parameters: Id

```
URL: http://localhost:8080/api/book/1/rating
```

Request body:

```
{
  "user_id": 0,
  "nota": 0,
  "comentario": "string"
}
```

*Retorno:*

```
string
```

Avalia um livro

-------------------------------------------------------------------------

> GET /api/book/{id}

*Envio:*

Parameters: Id

```
URL: http://localhost:8080/api/book/1
```

Request body: No Request body

*Retorno:*

```
{
  "id": 0,
  "titulo": "string",
  "autor": "string",
  "categorias": [
    "string"
  ],
  "descricao": "string",
  "imagem": "string",
  "media": 0
}
```

Retorna as informações de um dado livro

-------------------------------------------------------------------------

> DELETE /api/book/{id}/delete

*Envio:*

Parameters: Id

```
URL: http://localhost:8080/api/book/1/delete
```

Request body: No Request body

*Retorno:*

```
string
```

Deleta um livro do banco de dados

-------------------------------------------------------------------------

### dashboard-controller

Rota relacionada às estatísticas presentes no dashboard

OBS: É apenas uma única rota GET que consultará o banco com SELECT's específicos sobre as estatísticas e retornará um único JSON com todos os parâmetros necessários do DashBoard, assim, essa rota só terá um parâmetro ID especificando o ID do usuário, o front pode começar a estruturar a requisição assim mesmo ainda não estando pronto no backend.

Aguardando...

