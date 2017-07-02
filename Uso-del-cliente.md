Anvireco posee un cliente web para el análisis visual de revisiones de código. El análisis se puede realizar a tres niveles:

* A nivel de repositorio.
* A nivel de pull request.
* A nivel de usuario.

## Ruta de acceso al cliente

El cliente web es accesible desde la raíz (`/`) de la ruta donde está desplegada la aplicación. Si está desplegada en `http://localhost:3000/`, el cliente se encuentra en esa misma dirección.

## Elementos del cliente

A continuación se muestra una imagen con los elementos que se pueden encontrar en todas las pantallas del cliente:

![Esqueleto del cliente](http://i.imgur.com/1Wom0DB.png)

* **Menú lateral:** permite navegar hacia los listados de los tres tipos de entidades para los que se puede hacer el análisis visual de los datos.
* **Información sobre el proyecto:** la información académica del proyecto (título, autor, tutores...).
* **Estado del gestor de tareas:** estado actual del gestor de tareas, tiene tres posibles estados:
  * **Esperando tareas:** la herramienta de obtención de datos está a la espera de que nuevos repositorios sean encolados.
  * **Obteniendo datos:** la herramienta está ocupada obteniendo datos de GitHub.
  * **Error API GitHub:** el gestor de tareas se encuentra pausado debido a un error de la API de GitHub, la obtención de datos se reanudará más adelante automáticamente.

<p align="center">
<img src="http://i.imgur.com/hSWkbOd.png" alt="Estados gestor de tareas" />
</p>