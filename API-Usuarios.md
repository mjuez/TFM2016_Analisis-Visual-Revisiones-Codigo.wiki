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
/api/users
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/users
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "data": [
        {
            "_id": "59384181c857f7001108d8fc",
            "login": "ncdc",
            "id": 354,
            "html_url": "https://github.com/ncdc",
            ...
        },
        {
            "_id": "593841dbc857f7001108d946",
            "login": "AndrewO",
            "id": 550,
            "html_url": "https://github.com/AndrewO",
            ...
        },
        ...
    ],
    "last_page": 16
}
```

## Obtención de listado de usuarios paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de usuarios almacenados. Los resultados están ordenados ascendentemente por fecha de creación.

```
/api/users/page/:número_página
```

### Parámetros:
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/users/page/1
```

Se obtiene una respuesta similar a la mostrada en [Obtención de listado de usuarios](#obtención-de-listado-de-usuarios).

## Obtención de listado de usuarios ordenado y paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de usuarios almacenados ordenados por un criterio concreto.

```
/api/users/order/:criterio/:dirección/page/:número_página
```

### Parámetros:
* `:criterio` es el criterio de ordenación, puede tomar los siguientes valores:
  * `date` ordenación por fecha.
  * `name` ordenación por nombre.
  * `pullrequests` ordenación por número de pull requests creadas.
  * `reviews` ordenación por número de revisiones.
    * `reviews/approved` ordenación por número de revisiones aprobadas.
    * `reviews/commented` ordenación por número de revisiones comentadas.
    * `reviews/changes_requested` ordenación por número de revisiones con petición de cambios.
    * `reviews/dismissed` ordenación por número de revisiones descartadas.
  * `reviewcomments` ordenación por número de comentarios de revisión.
* `:dirección` puede ser ascendente (`asc`) o descendente (`desc`).
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/users/order/date/asc/page/1
```

Se obtiene una respuesta similar a la mostrada en [Obtención de listado de usuarios](#obtención-de-listado-de-usuarios).

## Estadísticas medias de valores numéricos de todos los usuarios
Una petición `GET` a la siguiente ruta permite obtener los siguientes valores medios de todos los usuarios almacenados:
* `pull_request_count` pull requests creadas.
* `reviews_count` revisiones.
* `review_comments_count` comentarios de revisión.

```
/api/users/stats/means
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/users/stats/means
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "pull_request_count": 8,
    "reviews_count": 6,
    "review_comments_count": 22
}
```