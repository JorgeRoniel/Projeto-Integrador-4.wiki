# Casos de uso completos
### Criar uma conta - CDU001
* **Pré-requisito:** Estar na tela de cadastro
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja utilizar as funcionalidades da aplicação
* **Garantia de sucesso:** Usuário cria sua conta e consegue entrar
* **Fluxo Principal:**
* * Usuário informa seu nome, sobrenome, telefone, e-mail, nome de usuário e sua senha
* * Sistema verifica se o e-mail já existe no sistema
* * Sistema permite a criação da conta do usuário
* **Fluxo Alternativo:**
* 1. E-mail já existe no sistema
* * * Sistema pede para que o usuário informe um e-mail que ainda não foi usado para cadastro de conta
* **Diagrama UML:**

![caso de uso 1](https://i.imgur.com/xfXTwYs_d.webp?maxwidth=760&fidelity=grand)

### Busca de um livro - CDU002
* **Pré-requisito:** Estar na tela de busca
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário quer buscar um livro no sistema para ver suas avaliações
* **Garantia de sucesso:** Usuário encontra o livro desejado
* **Fluxo Principal:**
* * Usuário acessa a barra de pesquisa
* * Usuário informa o nome do livro
* * Usuário encontra o livro
* * Usuário vê o que as outros usuários acharam do livro
* **Fluxo Alternativo:**
* 1. Livro não encontrado
* * * Sistema pede para que o usuário informe um livro que esteja disponível
* **Diagrama UML:**

![caso de uso 2](https://i.imgur.com/R62uU4e_d.webp?maxwidth=760&fidelity=grand)


### Avaliação de livro - CDU003
* **Ator principal:** Usuário
* **Pré-requisito:** Ter uma conta no sistema
* **Interessados:**
* * Usuário deseja avaliar um livro que leu
* **Garantia de sucesso:** Usuário consegue avaliar o livro que leu
* **Fluxo Principal:**
* * A funcionalidade "Meus livros" é acessada
* * Usuário clica no ícone do livro desejado
* * Usuário da a nota em estrelas
* * Usuário escreve um comentário(opcional)
* * Sistema atualiza a nota geral do livro contando com a media das somas das notas dadas adicionando a do usuário
* **Diagrama UML:**

![caso de uso 3](https://i.imgur.com/okTN10x_d.webp?maxwidth=760&fidelity=grand)

### Notificar - CDU04
* **Pré-requisito:** Ter uma conta no sistema e um ou mais livros na lista de desejos
* **Ator principal:** Sistema
* **Interessados:**
* * Usuário deseja receber informações de seu livro na lista de desejo que ainda não lançou
* **Garantia de sucesso**: O aplicativo envia notificação quando algo relacionado ao livro acontece no sistema
* **Fluxo Principal:**
* * Sistema notifica o usuário dos seguintes ocorridos:
* * * Livro está perto de lançar (uma semana antes do lançamento)
* * * Livro lançou
* **Diagrama UML:**

![caso de uso 4](https://i.imgur.com/uA6zvqk_d.webp?maxwidth=760&fidelity=grand)

### Editar Avaliação - CDU05
* **Pré-requisito:** Ter uma conta no sistema e ter avaliado um livro
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja editar sua nota e/ou comentário
* **Garantia de sucesso**: Usuário consegue editar sua Avaliação do livro
* **Fluxo Principal:**
* * A funcionalidade "Meus livros" é acessada
* * Usuário clica no ícone do livro desejado
* * Usuário edita a nota em estrelas
* * Usuário edita seu comentário (opcional)
* * Sistema atualiza a nota geral do livro contando com a media das somas das notas dadas substituindo a nota do usuário
* **Diagrama UML:**

![caso de uso 5](https://i.imgur.com/1d3gPjf.png)