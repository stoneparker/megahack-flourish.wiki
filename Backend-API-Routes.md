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

```json
rote: /users
json: {
    "username": "Vinicius",
    "email": "vinicius@gmail.com",
    "password": "123456",
    "birth_date": "05/12/2002",
    "genre": "M",
    "rent": 1500.65
}
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________

{
    "id": 1
}
```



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

```json
rote: /users/1
json: {
    "username": "Vinicius",
    "email": "vinicius@gmail.com",
    "password": "123456",
    "birth_date": "05/12/2002",
    "genre": "M",
    "rent": 1500.65
}
```

### Resposta

    Status: 204 No Content



## Criar uma Sessão

Criando uma sessão que autoriza um usuário. 
    POST /sessions

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| username | string | Nome do usuário |
| password | string | Senha do usuário |

### Exemplo

```json
rote: /sessions
json: {
    "username": "Vinicius",
    "password": "123456",
}
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________

{
    "id": 1
}
```



## Criar um tipo de custo

Criando um tipo de custo para um determinado usuário. 
    POST /users/:id/costs_types

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome do Tipo de Custo |
| value | double | Valor do Tipo de Custo |

### Exemplo

```json
    rote: /users/1/costs_types
    json: {
        "name": "Aluguel",
        "value": 1500.54,
    }
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________

{
    "id": 1
}
```


## Alterando um tipo de custo

Alterando um tipo de custo para um determinado usuário. 
    PUT /users/:id_user/costs_types/:id_cost_type

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome do Tipo de Custo |
| value | double | Valor do Tipo de Custo |

### Exemplo

```json
    rote: /users/1/costs_types/1
    json: {
        "name": "Aluguel",
        "value": 1500.54,
    }
```

### Resposta

    Status: 204 No Content


## Removendo um tipo de custo

Removendo um tipo de custo de um determinado usuário. 
    DELETE /users/:id_user/costs_types/:id_cost_type

### Exemplo

```json
    rote: /users/1/costs_types/1
```

### Resposta

    Status: 204 No Content


## Criar um custo

Criando um custo para um determinado tipo de custo. 
    PUT /costs_types/:id/costs

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome do Custo |
| date | date | Data do Custo FORMATO: DD/MM/YYYY |
| value | double | Valor do Custo |

### Exemplo

```json
    rote: /costs_types/1/costs
    json: {
        "name": "Mercado",
        "date": "15/03/2020",
        "value": 500.00,
    }
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________

{
    "id": 1
}
```

## Alterar um custo

Alterando um custo para um determinado tipo de custo. 
    PUT /costs_types/:id_cost_type/costs/:id_cost

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome do Custo |
| date | date | Data do Custo FORMATO: DD/MM/YYYY |
| value | double | Valor do Custo |

### Exemplo

```json
    rote: /costs_types/1/costs/1
    json: {
        "name": "Mercado",
        "date": "15/03/2020",
        "value": 500.00,
    }
```

### Resposta

```json
Status: 204 No Content
```


## Remover um custo

Removendo custo de um tipo de custo. 
    DELETE /costs_types/:id_cost_type/costs/:id_cost

### Exemplo

```json
    rote: /costs_types/1/costs/1
```

### Resposta

    Status: 204 No Content
