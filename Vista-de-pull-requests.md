La sección de pull requests muestra una lista con todas las pull requests que se encuentran almacenadas en la base de datos de la aplicación.

![Lista de pull requests](http://i.imgur.com/fewETel.png)

## Filtrado de la lista de pull requests

Mediante el control desplegable de la parte superior derecha, es posible filtrar la lista de pull requests para mostrar únicamente las de un repositorio concreto.

El control muestra la lista de repositorios almacenados en la aplicación, incluye un cuadro de búsqueda para localizar más facilmente el repositorio deseado.

<p align="center">
<img src="http://i.imgur.com/OtyQr4s.png" alt="Filtrando pull requests">
</p>

## Ordenación de la lista de pull requests

Mediante el control desplegable de la parte superior derecha, es posible ordenar la lista de pull requests de diferentes modos:

* **Fecha de creación:** permite ordenar las pull requests por fecha de creación.
* **Nombre:** permite ordenar las pull requests alfabéticamente por nombre.
* **Número de revisiones:** permite ordenar las pull requests por la cantidad de revisiones que contienen.

La ordenación se puede hacer de forma ascendente (0-9, a-z...) o de forma descendente (9-0, z-a...).

<p align="center">
<img src="http://i.imgur.com/rR44CT5.png" alt="Ordenando pull requests">
</p>

**NOTA:** La orientación de la flecha indica el tipo de ordenación. Ascendente hacia arriba, descendente hacia abajo.

## Información de una pull request

Cada elemento de la lista contiene la siguiente información:
* Título de la pull request.
* Repositorio al que pertenece la pull request.
* Número de la pull request.
* Usuario creador de la pull request.
* Número de revisiones.
* Número de comentarios de revisión.

<p align="center">
<img src="http://i.imgur.com/2fQ1KcL.png" alt="Elemento de la lista">
</p>

## Paginación de resultados

El listado cuenta con un sistema de paginación en la parte inferior de la vista. Cada página contiene un máximo de 100 elementos.

<p align="center">
<img src="http://i.imgur.com/uzcoOv1.png" alt="Paginación de resultados">
</p>

## Análisis de datos de una pull request

Al pulsar en el nombre de una de las pull requests, se navega a su página de análisis visual, donde se muestran una serie de gráficos:

* Gráficos comparativos sobre el tamaño de la pull request:
  * Número líneas añadidas y eliminadas.
* Gráficos comparativos de la pull request con los valores medios de todas las pull requests almacenadas: 
  * Número de líneas añadidas.
  * Número de líneas eliminadas.
  * Número de ficheros modificados.
  * Número de commits.
  * Número de comentarios.
  * Número de revisiones.
  * Número de comentarios de revisión.

![Vista de pull request](http://i.imgur.com/oBe4Fjb.png)

### Acciones en la vista de repositorio

En la parte superior derecha hay un botón **Ver en GitHub** que redirecciona a la página de la pull request en GitHub.