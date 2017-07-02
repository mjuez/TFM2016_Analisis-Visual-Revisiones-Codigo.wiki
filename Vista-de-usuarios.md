La sección de usuario muestra una lista con todos los usuarios que se encuentran almacenados en la base de datos de la aplicación.

![Lista de usuarios](http://i.imgur.com/M5BSgtG.png)

## Ordenación de la lista de usuarios

Mediante el control desplegable de la parte superior derecha, es posible ordenar la lista de usuarios de diferentes modos:

* **Fecha de creación:** permite ordenar los usuarios por fecha de creación.
* **Login:** permite ordenar los usuarios alfabéticamente por login.
* **Número de revisiones:** permite ordenar los usuarios por la cantidad de revisiones que han realizado.
  * **Número de revisiones aprobadas:** permite ordenar los usuarios por la cantidad de revisiones que han aprobado.
  * **Número de revisiones comentadas:** permite ordenar los usuarios por la cantidad de revisiones que han comentado.
  * **Número de revisiones con petición de cambios:** permite ordenar los usuarios por la cantidad de revisiones en las que han pedido cambios.
  * **Número de revisiones descartadas:** permite ordenar los usuarios por la cantidad de revisiones que han descartado.
* **Número de comentarios de revisión:** permite ordenar los usuarios por la cantidad de comentarios de revisión que han realizado.
* **Número de pull requests:** permite ordenar los usuarios por la cantidad de pull requests que han creado.

La ordenación se puede hacer de forma ascendente (0-9, a-z...) o de forma descendente (9-0, z-a...).

<p align="center">
<img src="http://i.imgur.com/nvRKGfF.png" alt="Ordenando repositorios">
</p>

**NOTA:** La orientación de la flecha indica el tipo de ordenación. Ascendente hacia arriba, descendente hacia abajo.

## Información de un usuario

Cada elemento de la lista contiene la siguiente información:

* Login
* Nombre
* Número de revisiones.
  * Número de revisiones aprobadas.
  * Número de revisiones comentadas.
  * Número de revisiones con petición de cambios.
  * Número de revisiones descartadas.
* Número de comentarios de revisión.
* Número de pull requests.

<p align="center">
<img src="http://i.imgur.com/Temu0Js.png" alt="Elemento de la lista">
</p>

## Paginación de resultados

El listado cuenta con un sistema de paginación en la parte inferior de la vista. Cada página contiene un máximo de 100 elementos.

## Análisis de datos de un repositorio

Al pulsar en el nombre de uno de los repositorios, se navega a su página de análisis visual, donde se muestran una serie de gráficos:

* Gráficos comparativos del repositorio con los valores medios de todos los repositorios almacenados:
  * Número de stargazers.
  * Número de watchers.
  * Número de forks.
  * Número de pull requests.
  * Número de revisiones.
  * Número de comentarios de revisión.
* Gráficos comparativos sobre revisiones del repositorio:
  * Porcentaje de revisiones de cada tipo (comentadas, aprobadas, con petición de cambios, descartadas).
  * Número de revisiones a lo largo del tiempo.
* Gráficos comparativos sobre pull requests del repositorio:
  * Porcentaje de pull requests abiertas y cerradas.
  * Número de pull requests a lo largo del tiempo.
* Número de comentarios de revisión a lo largo del tiempo.

![Vista de repositorio](http://i.imgur.com/QSMcHIS.png)

### Acciones en la vista de repositorio

En la parte superior derecha hay tres botones que permiten hacer varias acciones sobre el repositorio:

* **Pull Requests**: muestra el listado de pull requests de ese repositorio.
* **CSV de Revisiones**: descarga de un fichero `.csv` con datos sobre revisiones y pull requests del repositorio.
* **Ver en GitHub**: redirecciona a la página del repositorio en GitHub.