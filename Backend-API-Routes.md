# API Routes
Aqui estão listadas todas as rotas da API da aplicação

## Criando Usuário

Criando um usuário com determinadas propriedades. 
    POST /users

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| username | string | Nome do usuário |
| email | string | Email do usuário |
| password | string | Senha do usuário |
| birth_date | date | Data de nascimento do usuário FORMATO DD/MM/YYYY |
| genre | string | Gênero do usuário ('M', 'F' ou 'O') |
| rent | double | Renda do usuário |

### Exemplo
    Rota: /users
    {
        "username": "Vinicius",
        "email": "vinicius@gmail.com",
        "password": "123456",
        "birth_date": "05/12/2002",
        "genre": "M",
        "rent": 1500.65
    }

### Resposta
    Status: 200 OK
    ____________________________________________________________________
    {
        "id": 1
    }


## Editando Usuário

Editando um usuário com determinadas propriedades. 
    PUT /users/:id

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| username | string | Nome do usuário |
| email | string | Email do usuário |
| password | string | Senha do usuário |
| birth_date | date | Data de nascimento do usuário FORMATO DD/MM/YYYY |
| genre | string | Gênero do usuário ('M', 'F' ou 'O') |
| rent | double | Renda do usuário |

### Exemplo
    Rota: /users/1
    {
        "username": "Vinicius",
        "email": "vinicius@gmail.com",
        "password": "123456",
        "birth_date": "05/12/2002",
        "genre": "M",
        "rent": 1500.65
    }

### Resposta
    Status: 204 No Content
    ____________________________________________________________________



## Criar uma Sessão

Criando uma sessão que autoriza um usuário. 
    POST /session

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| username | string | Nome do usuário |
| password | string | Senha do usuário |

### Exemplo
    Rota: /session
    {
        "username": "Vinicius",
        "password": "123456",
    }

### Resposta
    Status: 200 OK
    ____________________________________________________________________

    {
        "id": 1
    }

