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
Content-Type application/json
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
Content-Type application/json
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

## Invoice

**Obs:** Nesse endpoint a autenticação é obrigatória, portanto o token deve ser incluído no cabeçalho HTTP de autorização. O token deve ser prefixado pela string "Bearer", com espaços em branco separando as duas strings. 

**Exemplo:**

`Authorization: Bearer 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b`

### Criar Nota Fiscal

**Request:**

`POST` `/invoices`

**Parâmetros:**

Nome            | Tipo   | Obrigatório | Descrição
----------------|--------|-------------|------------
reference_month | int    | sim         | Mês de referência. Opções: 1 à 12
reference_year  | int    | sim         | Ano de referência.
document        | string | sim         | Documento (CPF ou CNPJ).
description     | string | sim         | Descrição.
amount          | float  | sim         | Montante. Aceita até duas casas decimais.

**Exemplo:**

```json
Content-Type application/json
Authorization Bearer cadebd9622c70b883e952683d277a12ffc50d856
{
  "reference_month": 3,
  "reference_year": 2017,
  "document": "03245665454",
  "description": "Some notes",
  "amount": 38.89
}
```

**Response bem-sucedida:**

```json 
Content-Type application/json
201 Created
{
  "id": 108,
  "reference_month": 3,
  "reference_year": 2017,
  "document": "03245665454",
  "description": "Some notes",
  "amount": 38.89,
  "is_active": 1,
  "created_at": "2019-07-20T16:08:15.68717Z"
}
```

**Response com erros:**

```json 
Content-Type application/json
400 Bad Request
{
  "errors": [
    "ReferenceMonth: must be less than or equal to 12",
    "Description: is required"
  ],
}
```

### Listar Notas Fiscais

**Request:**

`GET` `/invoices`

**Query String Parameters:**

Nome            | Descrição
----------------|------------
reference_month | Mês de referência. Opções: 1 à 12.
reference_year  | Ano de referência.
document        | Documento (CPF ou CNPJ).
limit           | Limite. Define quantas notas serão listadas. Se o parâmetro não for passado o valor padrão é 10.
offset          | Define quantas linhas devem ser puladas. Se o parâmetro não for passado o valor padrão é 0.
sort            | Ordenação. Define por quais campos a lista deve ser ordenada. Opções: `document`, `reference_month` e `reference_year` (ou combinações entre). Pode ser ordenada de maneira crescente (asc) ou decrescente (desc).

**Exemplo:**

`GET` `/invoices?document=03245665454&limit=2&sort=reference_month desc`

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
[
  {
    "id": 115,
    "reference_month": 6,
    "reference_year": 2017,
    "document": "03245665454",
    "description": "Some notes",
    "amount": 38.89,
    "is_active": 1,
    "created_at": "2019-07-20T16:08:15.68717Z"
  },
  {
    "id": 108,
    "reference_month": 3,
    "reference_year": 2017,
    "document": "03245665454",
    "description": "Some notes",
    "amount": 89.89,
    "is_active": 1,
    "created_at": "2019-07-20T16:08:15.68717Z"
  }
]
```

### Alterar Nota Fiscal

**Request:**

`PUT` `/invoices/:id`

**Exemplo:**

```json
Content-Type application/json
Authorization Bearer cadebd9622c70b883e952683d277a12ffc50d856
{
  "reference_month": 3,
  "reference_year": 2019,
  "document": "03245665454",
  "description": "Some notes",
  "amount": 38.89
}
```

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
{
  "id": 108,
  "reference_month": 3,
  "reference_year": 2019,
  "document": "03245665454",
  "description": "Some notes",
  "amount": 38.89,
  "is_active": 1,
  "created_at": "2019-07-20T16:08:15.68717Z"
}
```

**Response com erros:**

```json 
Content-Type application/json
400 Bad Request
{
  "errors": [
    "ReferenceMonth: must be less than or equal to 12",
    "Description: is required"
  ],
}
```

### Alterar Parcialmente Nota Fiscal

**Request:**

`PATCH` `/invoices/:id`

**Exemplo:**

```json
Content-Type application/json
Authorization Bearer cadebd9622c70b883e952683d277a12ffc50d856
{
  
  "document": "03245898789"
}
```

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
{
  "id": 108,
  "reference_month": 3,
  "reference_year": 2019,
  "document": "03245898789",
  "description": "Some notes",
  "amount": 38.89,
  "is_active": 1,
  "created_at": "2019-07-20T16:08:15.68717Z"
}
```

### Buscar Nota Fiscal

**Request:**

`GET` `/invoices/:id`

**Exemplo:**

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
{
  "id": 108,
  "reference_month": 3,
  "reference_year": 2019,
  "document": "03245898789",
  "description": "Some notes",
  "amount": 38.89,
  "is_active": 1,
  "created_at": "2019-07-20T16:08:15.68717Z"
}
```

### Desativar Nota Fiscal

Retorna a nota fiscal com o campo `is_active` igual a zero (desativado).

**Request:**

`DELETE` `/invoices/:id`

**Exemplo:**

**Response bem-sucedida:**

```json 
Content-Type application/json
200 OK
{
  "id": 108,
  "reference_month": 3,
  "reference_year": 2019,
  "document": "03245898789",
  "description": "Some notes",
  "amount": 38.89,
  "is_active": 0,
  "created_at": "2019-07-20T16:08:15.68717Z",
  "deactivated_at": "2019-07-22T12:23:35.334259Z"
}
```