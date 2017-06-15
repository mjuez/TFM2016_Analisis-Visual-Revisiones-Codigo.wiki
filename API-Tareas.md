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