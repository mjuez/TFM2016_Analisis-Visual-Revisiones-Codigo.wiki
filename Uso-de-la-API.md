Anvireco ofrece una API REST pública con diferentes puntos de acceso (rutas) para la obtención de recursos como por ejemplo pull requests.

## Ruta base
La ruta base de la API de la herramienta es la ruta donde está desplegada la aplicación seguida de `/api`. Por ejemplo, si la aplicación está desplegada en `http://localhost:3000`, la API es accesible desde: 

```url
http://localhost:3000/api
```

## Posibles códigos de respuesta
Las llamadas a la API pueden tener los siguientes códigos de respuesta:

### 200
Un código `200` significa que la petición se ha procesado correctamente, el cuerpo de la respuesta contendrá el recurso solicitado en formato JSON, por ejemplo:

```json
{
    "_id": "593a770cde9e290011e6e503",
    "id": 69180490,
    "name": "TFM2016_Analisis-Visual-Revisiones-Codigo",
    "full_name": "mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo",
    "private": false,
    "html_url": "https://github.com/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo",
    "description": "El trabajo tiene como objetivo analizar...",
    "language": "TypeScript",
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

### 404
Un código `404` significa que el recurso solicitado no existe, y por tanto no se puede retornar. El cuerpo de la respuesta será el siguiente:

```json
{ 
    "message": "Page not found."
}
```

### 500
Un código `500` significa que ha ocurrido algun problema interno en la API, por ejemplo un problema de conexión a la base de datos, y en ese momento no se puede resolver la petición. El cuerpo de la respuesta será el siguiente:

```json
{ 
    "message": "Oops, something went wrong."
}
```

## Paginación de resultados
Algunos recursos de la API, como por ejemplo el listado de pull requests, ofrecen paginación. Cada página retorna **100 resultados** (actualmente el número de resultados por página no se puede parametrizar). Para acceder a una página concreta se debe especificar en la ruta `/page/:número_página`, por ejemplo, para obtener la primera página de todas las pull requests almacenadas la ruta sería: 

```url
http://localhost:3000/api/pulls/page/1
```

El formato de la respuesta de resultados paginados es el siguiente:

```json
{
    "data": [ ... ],
    "last_page": 1
}
```

* `data` contiene un array de recursos solicitados.
* `last_page` indica el número de la última página.

**NOTA:** La primera página siempre es `1`, no `0`.

## Ordenación de resultados
Algunos recursos de la API, como por ejemplo el listado de pull requests, ofrecen ordenación de resultados. Para ordenar los resultados por un criterio concreto se debe especificar en la ruta `/order/:criterio/:dirección`, por ejemplo, para obtener el listado de pull requests ordenado por nombre de la A-Z (dirección ascendente), la ruta sería la siguiente:

```url
http://localhost:3000/api/pulls/order/name/asc
```

Hay dos tipos de dirección:
* `asc`: Dirección ascendente (A-Z, 0-9).
* `desc`: Dirección descendente (Z-A, 9-0).