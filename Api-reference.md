
## API Reference

## Register
```http
  POST /api/auth/register
```
### Descripcion
Resgistro de usuarios cuyo microservicio encargado es auth-microservice

### Body
```json
{
    "username": "test",
    "password": "123456",
    "email": "test@gmail.com",
    "role": "species"
}
```

| Parameter   | Type     | Description                             |
| :--------   | :------- | :---------------------------------------|
| `username`  | `string` | **Required**. Nombre de usuario         |
| `password`  | `string` | **Requerido*** Contraseña               |
| `email`     | `string` | **Requerido** Email valido              |
| `role`      | `string` | **Requerido** Rol basado en preferencias|

Los roles pueden ser los siguientes:
| email | films | locations | species | vehicles | people |

Ejemplo de response
```json
{
    "id": "6633f98c39e29c4c7f7cac28",
    "username": "test",
    "email": "test@gmail.com",
    "role": "species",
    "createdAt": "2024-05-02T20:37:32.911Z",
    "updatedAt": "2024-05-02T20:37:32.911Z"
}
```


## Login
```http
  POST /api/auth/login
```

### Descripcion
Login de usuarios cuyo microservicio encargado es auth-microservice

### Body
```json
{
    "password": "123456",
    "email": "test@gmail.com"
}
```

| Parameter   | Type     | Description                             |
| :--------   | :------- | :---------------------------------------|
| `password`  | `string` | **Requerido*** Contraseña               |
| `email`     | `string` | **Requerido** Email valido              |

### Response
```json
{
    "user": {
        "id": "6633f98c39e29c4c7f7cac28",
        "username": "test",
        "email": "test@gmail.com",
        "role": "species",
        "createdAt": "2024-05-02T20:37:32.911Z",
        "updatedAt": "2024-05-02T20:37:32.911Z"
    },
    "token": "jwt_string"
}
```

## Get user
```http
  GET /api/users/
```

### Descripcion
Retorna el usuario actual que esta logeado ya que se toma el token del usuario para hacer la busqueda

### Headers
Se requiere token de autorizacion de tipo Bearer

Authorization: Bearer <tu_token_aquí>


### Response
```json
{
    "user": {
        "id": "6633f98c39e29c4c7f7cac28",
        "username": "test",
        "email": "test@gmail.com",
        "role": "species",
        "createdAt": "2024-05-02T20:37:32.911Z",
        "updatedAt": "2024-05-02T20:37:32.911Z"
    },
    "token": "jwt_string"
}
```



## Get all user
```http
  POST /api/users/
```

### Descripcion
Este servicio solo puede ser consumido por usuarios con rol ***admin*** ya que expone todos los usuarios incluso los borrados ya que no se borran por completo, es un softdelete y cuenta con paginacion y varios filtros de busqueda

### Headers
Se requiere token de autorizacion de tipo Bearer

Authorization: Bearer <tu_token_aqui>

### Params
Para la paginacion es necesario enviar los valores limit y page de tipo opcionales, en caso de no ser enviados se tendra por automatico page=1 y limit=10

|   Key |   Type     |
|:------|------------|
| page   |  `string` |
| limit  |  `string` |

### Body
```json
{
    "username": "test",
    "deleted": false,
    "email": "test@gmail.com"
}
```


| Parameter   | Type     | Description                             |
| :--------   | :------- | :---------------------------------------|
| `username`  | `string` | **Opcional*** Contraseña               |
| `deleted`   | `string` | **Opcional** Email valido              |
| `email`     | `string` | **Opcional** Email valido              |



### Response
```json
{
    "users": [
        {
            "id": "6633385daa6da117917893bc",
            "username": "peope",
            "email": "people@gmail.com",
            "role": "people",
            "createdAt": "2024-05-02T06:53:17.494Z",
            "updatedAt": "2024-05-02T06:53:17.494Z",
            "deleted": false
        },
        {
            "id": "663342065d81b22c7ebcd192",
            "username": "films",
            "email": "films@gmail.com",
            "role": "films",
            "createdAt": "2024-05-02T07:34:30.012Z",
            "updatedAt": "2024-05-02T07:34:30.012Z",
            "deleted": false
        }
    ],
    "metadata": {
        "totalRegisters": 18,
        "page": 1,
        "limit": 2,
        "totalPages": 9
    }
}
```



## Update user
```http
  PATCH /api/users/
```

### Descripcion
Actualizar el usuario actual. El rol de  ***admin*** no puede ser seleccionado por este metodo por cuestiones de segurirdad

### Headers
Se requiere token de autorizacion de tipo Bearer

Authorization: Bearer <tu_token_aquí>

### Body
```json
{
    "username": "test1",
    "email": "test@gmail.com",
    "role": "species"
}
```

| Parameter   | Type     | Description                             |
| :--------   | :------- | :---------------------------------------|
| `username`  | `string` | **Opcional** Nombre de usuario         |
| `email`     | `string` | **Opcional** Email valido              |
| `role`      | `string` | **Opcional** Rol basado en preferencias|



### Response
```json
{
    "user": {
        "id": "6633f98c39e29c4c7f7cac28",
        "username": "test",
        "email": "test@gmail.com",
        "role": "species",
        "createdAt": "2024-05-02T20:37:32.911Z",
        "updatedAt": "2024-05-02T20:37:32.911Z"
    },
    "token": "jwt_string"
}
```


## Update any user
```http
  PATCH /api/users/{:id}
```

### Descripcion
Actualizar cualquier usuario siempre y cuando se ejecute por un usuario  con rol ***admin*** 

### Headers
Se requiere token de autorizacion de tipo Bearer

### Params
Se requiere el id del ususario a actualizar


Authorization: Bearer <tu_token_aquí>

### Body
```json
{
    "username": "testupdated1",
    "email": "updated@gmail.com",
    "role": "admin"
}
```

| Parameter   | Type     | Description                             |
| :--------   | :------- | :---------------------------------------|
| `username`  | `string` | **Opcional** Nombre de usuario         |
| `email`     | `string` | **Opcional** Email valido              |
| `role`      | `string` | **Opcional** Rol basado en preferencias|



### Response
```json
{
    "id": "6633385daa6da117917893bc",
    "username": "testupdated1",
    "email": "updated@gmail.com",
    "role": "admin",
    "createdAt": "2024-05-02T06:53:17.494Z",
    "updatedAt": "2024-05-02T22:11:46.560Z"
}
```


## Delete user
```http
  DELETE /api/users/{:id}
```

### Descripcion
Elimina cualquier usuario siempre y cuando se ejecute por un usuario  con rol ***admin*** 

### Headers
Se requiere token de autorizacion de tipo Bearer

Authorization: Bearer <tu_token_aquí>


### Response
```json
{
    "id": "6633385daa6da117917893bc",
    "username": "testupdated1",
    "password": "$2b$10$xt4Uk7kfHE1BIWJaPEqcOOMmOYr9o9.UkLB3m3314GqRMxenC6tRu",
    "email": "updated@gmail.com",
    "role": "admin",
    "deleted": false,
    "createdAt": "2024-05-02T06:53:17.494Z",
    "updatedAt": "2024-05-02T22:11:46.560Z"
}
```


## Get ghibli
```http
  GET /api/users/ghibli/
```

### Descripcion
Retorna contenido basado en el rol del usuario, excepto para los usuarios admin

### Headers
Se requiere token de autorizacion de tipo Bearer

Authorization: Bearer <tu_token_aquí>







