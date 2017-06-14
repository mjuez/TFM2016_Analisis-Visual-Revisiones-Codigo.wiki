A través de la API de Anvireco es posible obtener datos sobre usuarios obtenidos de GitHub.

**NOTA**: En los ejemplos se utilizará http://localhost:3000 como ruta de ejemplo donde estaría desplegada una versión local de Anvireco.

## Obtención de un usuario
Una petición `GET` a la siguiente ruta permite obtener datos de un usuario concreto:

```
/api/user/:usuario
```

### Parámetros:
* `:usuario` login de usuario.

### Ejemplo:
Por ejemplo, el usuario `mjuez` se obtiene desde:

```
http://localhost:3000/api/user/mjuez
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "_id": "593a7709de9e290011e6e501",
    "login": "mjuez",
    "id": 7154276,
    "html_url": "https://github.com/mjuez",
    "type": "User",
    "name": "Mario Juez",
    "public_repos": 14,
    "public_gists": 0,
    "followers": 1,
    "following": 0,
    "created_at": "2014-04-03T19:54:01.000Z",
    "updated_at": "2017-06-05T20:05:45.000Z",
    "updated_on_task": "593a76fede9e290011e6e4dd",
    "__v": 0,
    "review_comments_count": 1,
    "reviews_dismissed_count": 0,
    "reviews_changes_requested_count": 0,
    "reviews_commented_count": 2,
    "reviews_approved_count": 0,
    "reviews_count": 2,
    "pull_request_count": 7
}
```

## Obtención de listado de usuarios
Una petición `GET` a la siguiente ruta permite obtener los datos de usuarios almacenados.
Los resultados están ordenados ascendentemente por fecha de creación.
Si hay más de 100 resultados se retornan los 100 primeros.

```
/api/user/:usuario
```

### Parámetros:
* `:usuario` login de usuario.

### Ejemplo:
Por ejemplo, el usuario `mjuez` se obtiene desde:

```
http://localhost:3000/api/user/mjuez
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "_id": "593a7709de9e290011e6e501",
    "login": "mjuez",
    "id": 7154276,
    "html_url": "https://github.com/mjuez",
    "type": "User",
    "name": "Mario Juez",
    "public_repos": 14,
    "public_gists": 0,
    "followers": 1,
    "following": 0,
    "created_at": "2014-04-03T19:54:01.000Z",
    "updated_at": "2017-06-05T20:05:45.000Z",
    "updated_on_task": "593a76fede9e290011e6e4dd",
    "__v": 0,
    "review_comments_count": 1,
    "reviews_dismissed_count": 0,
    "reviews_changes_requested_count": 0,
    "reviews_commented_count": 2,
    "reviews_approved_count": 0,
    "reviews_count": 2,
    "pull_request_count": 7
}
```