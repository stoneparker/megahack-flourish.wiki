# API Routes
Aqui estão listadas todas as rotas da API da aplicação

 # Tabela de Conteudos
1. Usuário 
    1. [Criar um Usuário](#create_user)
    2. [Editar um Usuário](#edit_user)
    3. [Criar uma Sessão](#create_session)

2. Tipo de Custo
    1. [Criar um Tipo de Custo](#create_cost_type)
    2. [Editar um Tipo de Custo](#edit_cost_type)
    3. [Listar Tipos de Custo](#list_cost_type)
    4. [Remover um Tipo de Custo](#remove_cost_type)

3. Custo 
    1. [Criar um Custo](#create_cost)
    2. [Editar um Custo](#edit_cost)
    3. [Listar Custos](#list_cost)
    4. [Remover um Custo](#remove_cost)

4. Dívida 
    1. [Criar uma Dívida](#create_debt)
    2. [Editar uma Dívida](#edit_debt)
    3. [Listar Dívidas](#list_debt)
    4. [Remover uma Dívida](#remove_debt)

5. Meta
    1. [Criar uma Meta](#create_goal)
    2. [Editar uma Meta](#edit_goal)
    3. [Listar Metas](#list_goal)
    4. [Remover uma Meta](#remove_goal)

## Criar um Usuário  <a name="create_user"></a>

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



## Editar um Usuário <a name="edit_user"></a>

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



## Criar uma Sessão <a name="create_session"></a>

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











































## Criar um tipo de custo <a name="create_cost_type"></a>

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


## Editar um tipo de custo <a name="edit_cost_type"></a>

Editando um tipo de custo para um determinado usuário. 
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


## Listar tipos de custo <a name="list_cost_type"></a>

Listando tipos de custo de um determinado usuário. 
    GET /users/:id_user/costs_types

### Exemplo

```json
    rote: /users/1/costs_types
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________
[
    {
        "id": 1,   
        "name": "Aluguel",
        "value": 1500.54,
    },
    {
        "id": 2,   
        "name": "Alimentação",
        "value": 500.54,
    },
]
```

## Remover um tipo de custo <a name="remove_cost_type"></a>

Removendo um tipo de custo de um determinado usuário. 
    DELETE /users/:id_user/costs_types/:id_cost_type

### Exemplo

```json
    rote: /users/1/costs_types/1
```

### Resposta

    Status: 204 No Content











































## Criar um custo <a name="create_cost"></a>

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

## Editar um custo <a name="edit_cost"></a>

Editando um custo para um determinado tipo de custo. 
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

## Listar um custo <a name="list_cost"></a>

Listando os custos de um tipo de custo. 
    GET /costs_types/:id_cost_type/costs

### Exemplo

```json
    rote: /costs_types/1/costs
```

### Resposta

```json
    [
    {
        "id": 1,
        "name": "Mercado",
        "date": "15/03/2020",
        "value": 500.00,
    },
    {
        "id": 2,
        "name": "Mercado",
        "date": "27/03/2020",
        "value": 100.00,
    }
    ]
```


## Remover um custo <a name="remove_cost"></a>

Removendo custo de um tipo de custo. 
    DELETE /costs_types/:id_cost_type/costs/:id_cost

### Exemplo

```json
    rote: /costs_types/1/costs/1
```

### Resposta

    Status: 204 No Content
















































## Criar uma dívida <a name="create_debt"></a>

Criando uma divida para um determinado usuário. 
    POST /users/:id/debts

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome da Dívida |
| value | double | Valor da Dívida |
| interest | double | Juros da Dívida ao Mês |
| term | date | Prazo da Dívida FORMATO: DD/MM/YYYY |

### Exemplo

```json
    rote: /users/1/debts
    json: {
        "name": "Carro",
        "value": 1500.54,
        "interest": 3,
        "term": "15/04/2024",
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


## Editar uma dívida <a name="edit_debt"></a>

Editando uma dívida para um determinado usuário. 
    PUT /users/:id_user/debts/:id_debts

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome da Dívida |
| value | double | Valor da Dívida |
| interest | double | Juros da Dívida ao Mês |
| term | date | Prazo da Dívida FORMATO: DD/MM/YYYY |

### Exemplo

```json
    rote: /users/1/debts/1
    json: {
        "name": "Carro",
        "value": 1500.54,
        "interest": 3,
        "term": "15/04/2024",
    }
```

### Resposta

    Status: 204 No Content


## Listar dívidas <a name="list_debt"></a>

Listando dívidas de um determinado usuário. 
    GET /users/:id_user/debts

### Exemplo

```json
    rote: /users/1/costs_types
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________
[
    {
        "id": 1,   
        "name": "Aluguel",
        "value": 1500.54,
        "interest": 3,
        "term": "15/04/2024",
    },
    {
        "id": 2,   
        "name": "Alimentação",
        "value": 500.54,
        "interest": 3,
        "term": "15/04/2025",
    },
]
```

## Remover uma dívida <a name="remove_debt"></a>

Removendo uma dívida de um determinado usuário. 
    DELETE /users/:id_user/debts/:id_debts

### Exemplo

```json
    rote: /users/1/debts/1
```

### Resposta

    Status: 204 No Content



















































## Criar uma meta <a name="create_goal"></a>

Criando uma meta para um determinado usuário. 
    POST /users/:id/goals

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome da Meta |
| value | double | Valor da Meta |
| proportion | string | Proporção da Meta (meta, metinha, metona) |
| term | date | Prazo da Meta |

### Exemplo

```json
    rote: /users/1/goals
    json: {
        "name": "Casa",
        "value": 1500000,
        "proportion": "metona",
        "term": "24/12/2022",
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


## Editar uma meta <a name="edit_goal"></a>

Editando uma meta para um determinado usuário. 
    PUT /users/:id_user/goals/:id_goal

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome do Tipo de Custo |
| value | double | Valor do Tipo de Custo |
| proportion | string | Proporção da Meta (meta, metinha, metona) |
| term | date | Prazo da Meta |


### Exemplo

```json
    rote: /users/1/goals/1
    json: {
        "name": "Casa",
        "value": 1500000,
        "proportion": "metona",
        "term": "24/12/2022",
    }
```

### Resposta

    Status: 204 No Content


## Listar metas <a name="list_goal"></a>

Listando metas de um determinado usuário. 
    GET /users/:id_user/goals

### Exemplo

```json
    rote: /users/1/goals
```

### Resposta

```json
Status: 200 OK
____________________________________________________________________
[
    {
        "id": 1,
        "name": "Casa",
        "value": 1500000,
        "proportion": "metona",
        "term": "24/12/2022",
    },
    {
        "id": 2,   
        "name": "Casa",
        "value": 1500000,
        "proportion": "metona",
        "term": "24/12/2022",
    },
]
```

## Remover uma meta <a name="remove_goal"></a>

Removendo uma meta de um determinado usuário. 
    DELETE /users/:id_user/goals/:id_goal

### Exemplo

```json
    rote: /users/1/goals/1
```

### Resposta

    Status: 204 No Content

