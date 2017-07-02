El cliente web cuenta con una interfaz para solicitar datos de revisiones de código.
Estos datos son obtenidos desde repositorios de código alojados en GitHub.

## Ruta

La interfaz de obtención de datos se encuentra en la ruta base (`/`) del cliente web (inicio). Por ejemplo, si la aplicación está desplegada en `http://localhost:3000/`, en esa misma ruta se encuentra el formulario para obtener datos de revisiones.

![Inicio](http://i.imgur.com/aGt4Uih.png)

## Formulario

El formulario de obtención de datos consta de dos campos:

* **Propietario:** nombre del propietario del repositorio, es el login del usuario o la organización que ha creado el repositorio.
* **Repositorio:** nombre del repositorio.

Tras rellenar el formulario se debe pulsar el botón de color violeta: **¡Adelante!**. Se enviará una petición a la API de Anvireco para añadir el repositorio a la cola de obtención de datos.

A continuación se muestra un ejemplo:

![Formulario](http://i.imgur.com/UI4wOTL.png)

## Datos de repositorio correctos

Tras enviar el formulario, el sistema comprueba si los datos introducidos son válidos, de ser así, el usuario verá un mensaje informativo en la parte superior:

![Mensaje OK](http://i.imgur.com/j7t3OmE.png)

## Datos de repositorio erróneos

Si por el contrario, los datos introducidos no se corresponden con ningún repositorio de GitHub, el usuario verá el siguiente mensaje de error en la parte superior:

![Mensaje KO](http://i.imgur.com/lINSEMj.png)