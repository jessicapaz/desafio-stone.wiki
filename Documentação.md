## Health Check
Retorna uma mensagem bem-sucedida se a API estiver funcionando. 

**Request:**

`GET` `/`

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
{
  "message":"Everything is ok"
}
```
## Users
### Criar um usuário 

**Request:**

`POST` `/users`

**Parâmetros:**

Nome       | Tipo   | Obrigatório | Descrição
-----------|--------|-------------|------------
email      | string | sim         | Email do usuário.
password   | string | sim         | Senha do usuário.

**Exemplo:**

```json
{
  "email": "myname@mail.com",
  "password": "secret123"
}
```

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
{
  "message": "User created",
  "id": 1,
  "email": "myname@mail.com"
}
```

**Response com erros:**

```json 
Content-Type application/json
400 Bad Request
{
  "errors": [
     "Email: must be a valid email",
     "Password: is required"
  ],
}
```
