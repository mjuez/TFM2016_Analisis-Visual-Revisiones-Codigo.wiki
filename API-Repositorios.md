A través de la API de Anvireco es posible obtener datos sobre repositorios obtenidos de GitHub.

**NOTA**: En los ejemplos se utilizará http://localhost:3000 como ruta de ejemplo donde estaría desplegada una versión local de Anvireco.

## Obtención de un repositorio
Una petición `GET` a la siguiente ruta permite obtener datos de un repositorio concreto:

```
/api/repo/:propietario_repositorio/:nombre_repositorio
```

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.

### Ejemplo:
Por ejemplo, el repositorio `mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo` se obtiene desde:

```
http://localhost:3000/api/repo/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "_id": "593a770cde9e290011e6e503",
    "id": 69180490,
    "name": "TFM2016_Analisis-Visual-Revisiones-Codigo",
    "full_name": "mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo",
    "private": false,
    "html_url": "https://github.com/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo",
    "description": "El trabajo tiene como objetivo analizar el uso de revisiones de código...",
    "fork": false,
    "created_at": "2016-09-25T17:49:49.000Z",
    "updated_at": "2017-06-03T08:31:56.000Z",
    "pushed_at": "2017-06-09T10:18:06.000Z",
    "size": 6574,
    "stargazers_count": 0,
    "watchers_count": 0,
    "forks_count": 0,
    "open_issues_count": 8,
    "default_branch": "master",
    "network_count": 0,
    "__v": 0,
    "topics": [],
    "review_comments_count": 1,
    "reviews_count": 4,
    "pull_requests_count": 8,
    "owner": {
        "login": "mjuez",
        "id": 7154276
    }
}
```

## Obtención de listado de repositorios
Una petición `GET` a la siguiente ruta permite obtener los datos de repositorios almacenados.

Los resultados están ordenados ascendentemente por fecha de creación.

Si hay más de 100 resultados se retornan los 100 primeros.

```
/api/repos
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/repos
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "data": [
        {
            "_id": "593855d2c857f7001108dde2",
            "id": 507775,
            "name": "elasticsearch",
            "full_name": "elastic/elasticsearch",
            ...
        },
        {
            "_id": "593a770cde9e290011e6e503",
            "id": 69180490,
            "name": "TFM2016_Analisis-Visual-Revisiones-Codigo",
            "full_name": "mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo",
            ...
        },
        ...
    ],
    "last_page": 1
}
```

## Obtención de listado de repositorios paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de repositorios almacenados. Los resultados están ordenados ascendentemente por fecha de creación.

```
/api/repos/page/:número_página
```

### Parámetros:
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/repos/page/1
```

Se obtiene una respuesta similar a la mostrada en [Obtención de listado de repositorios](#obtención-de-listado-de-repositorios).

## Obtención de listado de repositorios ordenado y paginado
Una petición `GET` a la siguiente ruta permite obtener una página del listado de repositorios almacenados ordenados por un criterio concreto.

```
/api/repos/order/:criterio/:dirección/page/:número_página
```

### Parámetros:
* `:criterio` es el criterio de ordenación, puede tomar los siguientes valores:
  * `date` ordenación por fecha.
  * `name` ordenación por nombre.
  * `pullrequests` ordenación por número de pull requests creadas.
  * `reviews` ordenación por número de revisiones.
* `:dirección` puede ser ascendente (`asc`) o descendente (`desc`).
* `:número_página` número de página [1..n]

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/repos/order/date/asc/page/1
```

Se obtiene una respuesta similar a la mostrada en [Obtención de listado de repositorios](#obtención-de-listado-de-repositorios).

## Obtención de listado de nombres de repositorios
Una petición `GET` a la siguiente ruta permite obtener una lista con todos los nombres completos (`propietario/nombre`) de repositorios almacenados.

```
/api/repos/all
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/repos/all
```

Se obtiene la siguiente respuesta JSON:

```json
[
    "elastic/elasticsearch",
    "mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo"
]
```

## Estadísticas medias de valores numéricos de todos los repositorios
Una petición `GET` a la siguiente ruta permite obtener los siguientes valores medios de todos los repositorios almacenados:
* `stargazers_count` estrellas.
* `watchers_count` seguidores.
* `forks_count` forks.
* `pull_requests_count` pull requests.
* `reviews_count` revisiones.
* `review_comments_count` comentarios de revisión.

```
/api/repos/stats/means
```

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/repos/stats/means
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "stargazers_count": 11550,
    "watchers_count": 11550,
    "forks_count": 4064,
    "pull_requests_count": 5783,
    "reviews_count": 3934,
    "review_comments_count": 16292
}
```

## Fichero CSV con datos sobre pull requests y revisiones de un repositorio
Una petición `GET` a la siguiente ruta permite obtener un fichero .CSV con datos sobre las pull request y sus revisiones de un repositorio concreto.

```
/api/repo/:propietario_repositorio/:nombre_repositorio/csv
```

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.

### Ejemplo:
Por ejemplo, el fichero CSV del repositorio `mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo` se obtiene desde:

```
http://localhost:3000/api/repo/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo/csv
```

En este caso se obtiene una respuesta con datos en formato **csv** con las siguientes columnas:

* `review_id` identificador único de GitHub de la revisión.
* `repository_id` identificador único de GitHub del repositorio.
* `repository_owner` propietario del repositorio.
* `repository_name` nombre del repositorio.
* `language` lenguaje de código del repositorio.
* `repository_creation_date` fecha de creación del repositorio.
* `repository_update_date` fecha de actualización del repositorio
* `pull_request_id` identificador único de GitHub de la pull request.
* `pull_request_title` título de la pull request.
* `pull_request_body` cuerpo de la pull request.
* `pull_request_state` estado de la pull request (`open`/`closed`).
* `pull_request_locked` si la pull request está bloqueada (`true`/`false`).
* `pull_request_creation_date` fecha de creación de la pull request.
* `pull_request_update_date` fecha de actualización de la pull request.
* `pull_request_close_date` fecha de cierre de la pull request.
* `pull_request_merged` si la pull request ha sido fusionada (`true`/`false`).
* `pull_request_mergeable` si la pull request se puede fusionar (`true`/`false`).
* `pull_request_comments` número de comentarios de la pull request.
* `pull_request_reviews` número de revisiones de la pull request.
* `pull_request_review_comments` número de comentarios de revisión de la pull request.
* `pull_request_commits` número de commits de la pull request.
* `pull_request_additions` número de líneas añadidas de la pull request.
* `pull_request_deletions` número de líneas eliminadas de la pull request.
* `pull_request_changed_files` número de ficheros modificados de la pull request.
* `review_state` estado de la revisión (`APPROVED`, `COMMENTED`, `CHANGES_REQUESTED`, `DISMISSED`).
* `review_body` cuerpo de la revisión.
* `reviewer_login` login del usuario revisor.
