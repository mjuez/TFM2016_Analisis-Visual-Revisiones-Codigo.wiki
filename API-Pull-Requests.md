A través de la API de Anvireco es posible obtener datos sobre pull requests de repositorios obtenidos de GitHub.

**NOTA:** En los ejemplos se utilizará `http://localhost:3000` como ruta de ejemplo donde estaría desplegada una versión local de Anvireco.

## Obtención de una pull request
Una petición `GET` a la siguiente ruta permite obtener datos de una pull request concreta:

```
/api/pull/:propietario_repositorio/:nombre_repositorio/:número_pull_request
```

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.
* `:número_pull_request` número de la pull request.

### Ejemplo:
Por ejemplo, la pull request número `28` del repositorio `TFM2016_Analisis-Visual-Revisiones-Codigo` creado por `mjuez` se obtiene desde:

```
http://localhost:3000/api/pull/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo/28
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "_id": "593a76ffde9e290011e6e4e8",
    "id": 116943347,
    "html_url": "https://github.com/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo/pull/28",
    "number": 28,
    "state": "closed",
    "locked": false,
    "title": "Cierre de Sprint 5 / Prueba codebeat",
    "body": "Integración de todos los cambios realizados durante...",
    "created_at": "2017-04-21T09:16:23.000Z",
    "updated_at": "2017-04-28T08:41:46.000Z",
    "closed_at": "2017-04-21T09:18:39.000Z",
    "merged_at": "2017-04-21T09:18:39.000Z",
    "merge_commit_sha": "949af47a0572484c14f06d7fc72f4c26d8a4af12",
    "__v": 0,
    "changed_files": 109,
    "deletions": 26,
    "additions": 17100,
    "commits": 26,
    "comments": 1,
    "merged_by": {
        "site_admin": false,
        "type": "User",
        "received_events_url": "https://api.github.com/users/mjuez/received_events",
        "events_url": "https://api.github.com/users/mjuez/events{/privacy}",
        "repos_url": "https://api.github.com/users/mjuez/repos",
        "organizations_url": "https://api.github.com/users/mjuez/orgs",
        "subscriptions_url": "https://api.github.com/users/mjuez/subscriptions",
        "starred_url": "https://api.github.com/users/mjuez/starred{/owner}{/repo}",
        "gists_url": "https://api.github.com/users/mjuez/gists{/gist_id}",
        "following_url": "https://api.github.com/users/mjuez/following{/other_user}",
        "followers_url": "https://api.github.com/users/mjuez/followers",
        "html_url": "https://github.com/mjuez",
        "url": "https://api.github.com/users/mjuez",
        "gravatar_id": "",
        "avatar_url": "https://avatars1.githubusercontent.com/u/7154276?v=3",
        "id": 7154276,
        "login": "mjuez"
    },
    "mergeable": null,
    "merged": true,
    "review_comments": 1,
    "reviews": 3,
    "user": {
        "id": 7154276,
        "login": "mjuez"
    },
    "base": {
        "user": {
            "id": 7154276,
            "login": "mjuez"
        },
        "repo": {
            "name": "TFM2016_Analisis-Visual-Revisiones-Codigo",
            "id": 69180490,
            "owner": {
                "id": 7154276,
                "login": "mjuez"
            }
        }
    },
    "head": {
        "user": {
            "id": 7154276,
            "login": "mjuez"
        },
        "repo": {
            "name": "TFM2016_Analisis-Visual-Revisiones-Codigo",
            "id": 69180490,
            "owner": {
                "id": 7154276,
                "login": "mjuez"
            }
        }
    },
    "milestone": {
        "closed_at": "2017-04-21T09:29:19.000Z",
        "due_on": "2017-04-21T07:00:00.000Z",
        "updated_at": "2017-04-21T09:29:19.000Z",
        "created_at": "2017-04-08T15:32:54.000Z",
        "state": "closed",
        "closed_issues": 8,
        "open_issues": 0,
        "description": "Estudio de la API de github y avances en prototipado.",
        "title": "Sprint 5",
        "number": 5,
        "id": 2444717,
        "creator": {
            "id": 7154276,
            "login": "mjuez"
        }
    },
    "requested_reviewers": [],
    "assignees": [
        {
            "_id": "593a7701de9e290011e6e4f5",
            "id": 7154276,
            "login": "mjuez"
        }
    ]
}
```

## Obtención de listado de pull requests
Una petición `GET` a la siguiente ruta permite obtener el listado de pull requests almacenados.

Los resultados están ordenados ascendentemente por fecha de creación. 

Si hay más de 100 resultados, se retornan los 100 primeros.

```
/api/pulls
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "data": [
        {
            "_id": "5937fa95c857f7001107f94c",
            "id": 1767,
            "html_url": "https://github.com/elastic/elasticsearch/pull/356",
            "number": 356,
            "state": "closed",
            ...
        },
        {
            "_id": "5937fa95c857f7001107f94d",
            "id": 4077,
            "html_url": "https://github.com/elastic/elasticsearch/pull/368",
            "number": 368,
            "state": "closed",
            ...
        },
        ...
    ],
    "last_page": 116
}
```

## Obtención de listado de pull requests paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de pull requests almacenados.
Los resultados están ordenados ascendentemente por fecha de creación. 

```
/api/pulls/page/:número_página
```

### Parámetros:
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls/page/1
```

Se obtiene una respuesta JSON similar a la mostrada en [Obtención de listado de pull requests](#obtención-de-listado-de-pull-requests).

## Obtención de listado de pull requests ordenado y paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de pull requests almacenados ordenados por un criterio concreto.

```
/api/pulls/order/:criterio/:dirección/page/:número_página
```

### Parámetros:
* `:criterio` es el criterio de ordenación, puede tomar los siguientes valores:
  * `date` ordenación por fecha.
  * `name` ordenación por nombre.
  * `reviews` ordenación por número de revisiones.
* `:dirección` puede ser ascendente (`asc`) o descendente (`desc`).
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls/order/date/asc/page/1
```

Se obtiene una respuesta JSON similar a la mostrada en [Obtención de listado de pull requests](#obtención-de-listado-de-pull-requests).

## Obtención de listado de pull requests de un repositorio concreto, ordenado y paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de pull requests de un repositorio concreto ordenados siguiendo un criterio determinado.

```
/api/pulls/filter/repo/:propietario_repositorio/:nombre_repositorio/order/:criterio/:dirección/page/:número_página
```

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.
* `:criterio` es el criterio de ordenación, puede tomar los siguientes valores:
  * `date` ordenación por fecha.
  * `name` ordenación por nombre.
  * `reviews` ordenación por número de revisiones.
* `:dirección` puede ser ascendente (`asc`) o descendente (`desc`).
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls/filter/repo/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo/order/date/asc/page/1
```

Se obtiene una respuesta JSON similar a la mostrada en [Obtención de listado de pull requests](#obtención-de-listado-de-pull-requests).

## Estadísticas medias de valores numéricos de todas las pull requests
Una petición `GET` a la siguiente ruta permite obtener los siguientes valores medios de todas las pull requests almacenadas:
* `changed_files` ficheros modificados.
* `additions` líneas añadidas.
* `deletions` líneas eliminadas.
* `commits`.
* `comments` comentarios.
* `reviews` revisiones.
* `review_comments` comentarios de revisión.

```
/api/pulls/stats/means
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls/stats/means
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "changed_files": 34,
    "additions": 1664,
    "deletions": 764,
    "commits": 16,
    "comments": 4,
    "reviews": 1,
    "review_comments": 4
}
```

## Estadísticas medias de valores numéricos de pull requests filtradas por repositorio
Una petición `GET` a la siguiente ruta permite obtener los siguientes valores medios de las pull requests de un repositorio concreto:
* `changed_files` ficheros modificados.
* `additions` líneas añadidas.
* `deletions` líneas eliminadas.
* `commits`.
* `comments` comentarios.
* `reviews` revisiones.
* `review_comments` comentarios de revisión.

```
/api/pulls/filter/repo/:propietario_repositorio/:nombre_repositorio/stats/means
```

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls/filter/repo/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo/stats/means
```

Se obtiene una respuesta JSON similar a la mostrada en [Estadísticas medias de valores numéricos de todas las pull requests](#estadísticas-medias-de-valores-numéricos-de-todas-las-pull-requests).

## Estadísticas medias de valores numéricos de pull requests filtradas por usuario
Una petición `GET` a la siguiente ruta permite obtener los siguientes valores medios de las pull requests creadas por un usuario concreto:
* `changed_files` ficheros modificados.
* `additions` líneas añadidas.
* `deletions` líneas eliminadas.
* `commits`.
* `comments` comentarios.
* `reviews` revisiones.
* `review_comments` comentarios de revisión.

```
/api/pulls/filter/user/:usuario/stats/means
```

### Parámetros:
* `:usuario` usuario que ha creado las pull requests.

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/pulls/filter/user/mjuez/stats/means
```

Se obtiene una respuesta JSON similar a la mostrada en [Estadísticas medias de valores numéricos de todas las pull requests](#estadísticas-medias-de-valores-numéricos-de-todas-las-pull-requests).