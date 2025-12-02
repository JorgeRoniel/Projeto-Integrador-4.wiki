# Requisitos Funcionais
### Cadastrar livros - RF001 - Essencial
* O sistema deve permitir inserir novos livros com título, autor, categoria e ano.

### Cadastrar Usuários - RF002 - Essencial
* O sistema deve permitir registrar usuários com nome, nome de usuário, contatos(e-mail e telefone) e senha.

### Editar Usuário - RF003 - Importante
* O sistema deve permitir editar nome de usuários, foto de perfil, contatos(e-mail e telefone) e senha.

### Apagar conta - RF004 - Importante
* O sistema deve permitir que o usuário consiga apagar sua própria conta.

### Busca por livros - RF005 - Essencial
* O sistema deve permitir pesquisar livros por título, autor e categoria.

### Avaliação de livros (nota) - RF006 - Essencial
* O sistema deve permitir dar uma nota(em estrelas, de 0 a 5) nos livros lidos pelo usuário.

### Avaliação de livros (comentário) - RF007 - Essencial
* O sistema deve permitir fazer um comentário, de no máximo 255 caracteres, nos livros lidos pelo usuário.

### Notificação de lista de desejo - RF008 - Desejável
* O sistema deve notificar o usuário, por meio do e-mail, quando um livro na sua lista de desejos estiver disponível, também notificando o usuário uma semana antes da disponibilidade do livro.

### Nota geral - RF009 - Importante
* O sistema deve conseguir calcular a nota geral de avaliação de usuários.

### Comentários visíveis - RF010 - Desejável
* O sistema deve conseguir mostrar ao usuário comentários de outros usuários sobre os livros.


# Requisitos não funcionais
### Usabilidade - RNF001
* A Interface é simples e intuitiva, de modo com que o usuário demore em media 5 minutos para conhecer toda a interface e conseguir utilizar o sistema, contando com uma interface responsiva, podendo ser visualizada em dispositivos  com diferentes tamanhos de tela (Desktop e Mobile).

### Segurança - RNF002
* Os Dados dos usuários devem ser armazenados de forma segura em um banco de dados, com controle de acesso de conta através da autenticação e autorização do usuário, com direito a recuperação de conta caso tenha esquecido sua senha.

### Desempenho - RNF003
* O sistema deve ter tempo de resposta menor que 2 segundos para as solicitações do usuário.

### Escalabilidade - RNF004
* O sistema deve ser escalável a ponto de aguentar muitos usuários ao mesmo tempo sem que o sistema caia ou aconteça muitos erros.

