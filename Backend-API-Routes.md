# API Routes
Aqui estão listadas todas as rotas da API da aplicação

## Criando Usuário

Cria um usuário com determinadas propriedades. 
    POST /users

### Parâmetros

| Nome | Tipo | Descrição |
| ---- | ---- | --------- |
| name | string | Nome do usuário |
| email | string | Email do usuário |
| password | string | Senha do usuário |
| birth_date | date | Data de nascimento do usuário FORMATO DD/MM/YYYY |
| genre | string | Gênero do usuário ('M', 'F' ou 'O') |
| rent | double | Renda do usuário |

### Resposta
    Status: 200 OK
    ---------------------
    {
        "id": 1
    }