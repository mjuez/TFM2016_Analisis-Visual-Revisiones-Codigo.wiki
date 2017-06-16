Una de las piezas clave de Anvireco es su gestor de tareas para obtener datos de GitHub.

A través de la API de Anvireco es posible crear tareas, obtener datos sobre tareas, y obtener información sobre el estado del gestor de tareas.

**NOTA**: En los ejemplos se utilizará http://localhost:3000 como ruta de ejemplo donde estaría desplegada una versión local de Anvireco.

## Obtención del estado del gestor de tareas
Una petición `GET` a la siguiente ruta permite obtener el estado actual del gestor de tareas.

```
/api/taskmanager/status
```

El gestor de tareas puede tener tres estados diferentes:

* **En ejecución**: Actualmente la herramienta se encuentra obteniendo datos de repositorios de GitHub.
* **No hay tareas pendientes**: Actualmente la herramienta se encuentra a la espera de tareas para obtener datos.
* **Error de API**: La API de GitHub puede retornar algun tipo de error. El más común es el error `403` que ocurre cuando la herramienta ha excedido el límite de 5000 peticiones por hora. Éste estado significa que el gestor de tareas se encuentra detenido a la espera de que el error de la API de GitHub se resuelva.

### Parámetros:
*Esta ruta no precisa de parámetros.*

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/taskmanager/status
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "status": "no tasks pending"
}
```

## Obtención de listado de tareas
Una petición `GET` a la siguiente ruta permite obtener un listado de tareas.

```
/api/tasks/:filtro
```

### Parámetros:

* `:filtro` el filtro del listado de tareas puede tomar dos valores:
  * `all` se muestran todas las tareas (pendientes y completadas).
  * `pending` se muestran únicamente las tareas pendientes.

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/tasks/all
```

Se obtiene la siguiente respuesta JSON:

```json
[
    {
        "_document": {
            "_id": "5937fa94c857f7001107f944",
            "type": 0,
            "is_completed": true,
            "creation_date": "2017-06-07T13:07:32.033Z",
            "start_date": "2017-06-07T13:07:32.327Z",
            "end_date": "2017-06-07T13:14:38.402Z",
            "owner": "elastic",
            "repository": "elasticsearch",
            "__v": 0,
            "current_page": null
        }
    },
    {
        "_document": {
            "_id": "5937fa94c857f7001107f945",
            "type": 1,
            "is_completed": true,
            "creation_date": "2017-06-07T13:07:32.114Z",
            "start_date": "2017-06-07T15:07:32.076Z",
            "end_date": "2017-06-07T15:35:22.736Z",
            "owner": "elastic",
            "repository": "elasticsearch",
            "parent": "5937fa94c857f7001107f944",
            "last_processed": 25103,
            "__v": 0,
            "current_page": 1
        },
        "_parentTask": {
            "_document": {
                "_id": "5937fa94c857f7001107f944",
                "type": 0,
                ...
            }
        }
    },
    ...
]
```

## Creación de una tarea
Una petición `POST` a la siguiente ruta permite crear una tarea para obtener datos de un repositorio de GitHub.

```
/api/task/:propietario_repositorio/:nombre_repositorio
```

### Parámetros:

* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/task/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo
```

Se encola una nueva tarea y se obtiene la siguiente respuesta JSON:

```json
{
    "message": "task created successfully."
}
```

**NOTA:** Si el repositorio no existe en GitHub, se obtiene una respuesta con código de error `500`.