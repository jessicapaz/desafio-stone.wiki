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
201 Created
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

## Login
Retorna uma mensagem bem-sucedida e um token para autenticação se o email e a senha estiverem corretos.

**Request:**

`POST` `/login`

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
  "message": "Success",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImdAbWFpbC5jb20iLCJleHAiOjE1NjM5ODM3NzJ9.0ZaBc43VjwPFw399O6pQli9ZlkXHLK0J_G7xdOQbwoE"
}
```

**Response com erros:**

```json 
Content-Type application/json
401 Unauthorized 
{
  "message": "Unauthorized"
}
```

