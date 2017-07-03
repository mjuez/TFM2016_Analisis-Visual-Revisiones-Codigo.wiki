A través de la API de Anvireco es posible obtener datos estadísticos sobre revisiones obtenidas de GitHub.

**NOTA**: En los ejemplos se utilizará http://localhost:3000 como ruta de ejemplo donde estaría desplegada una versión local de Anvireco.

## Estadísticas temporales filtradas por usuario
Una petición `GET` a la siguiente ruta permite obtener las estadísticas sobre revisiones que ha realizado un usuario a lo largo del tiempo.

```
/api/reviews/filter/user/:usuario/stats/alltime
```

Las estadísticas son calculadas desde el momento en el que el usuario hace la primera revisión hasta el momento en el que hace la última. 

El periodo de tiempo es dividido en un máximo de 20 segmentos.

El tamaño mínimo de segmento es un día, por lo que si el número de días entre la primera y la última revisión es menor de 20, habrá tantos segmentos como días.

### Parámetros:
* `:usuario` login de usuario

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/reviews/filter/user/jasontedor/stats/alltime
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "labels": [
        "13/09/2016 - 27/09/2016",
        "27/09/2016 - 10/10/2016",
        "10/10/2016 - 23/10/2016",
        "23/10/2016 - 06/11/2016",
        "06/11/2016 - 19/11/2016",
        "19/11/2016 - 02/12/2016",
        "02/12/2016 - 16/12/2016",
        "16/12/2016 - 29/12/2016",
        "29/12/2016 - 11/01/2017",
        "11/01/2017 - 25/01/2017",
        "25/01/2017 - 07/02/2017",
        "07/02/2017 - 20/02/2017",
        "20/02/2017 - 06/03/2017",
        "06/03/2017 - 19/03/2017",
        "19/03/2017 - 01/04/2017",
        "01/04/2017 - 15/04/2017",
        "15/04/2017 - 28/04/2017",
        "28/04/2017 - 11/05/2017",
        "11/05/2017 - 25/05/2017",
        "25/05/2017 - 07/06/2017"
    ],
    "all": [
        16,
        35,
        39,
        31,
        56,
        49,
        31,
        41,
        26,
        101,
        32,
        61,
        48,
        34,
        54,
        129,
        59,
        56,
        35,
        70
    ],
    "approved": [
        4,
        8,
        8,
        10,
        20,
        16,
        14,
        7,
        13,
        23,
        8,
        17,
        12,
        7,
        21,
        29,
        20,
        14,
        13,
        17
    ],
    "commented": [
        10,
        26,
        23,
        20,
        30,
        24,
        15,
        33,
        12,
        69,
        18,
        41,
        30,
        24,
        22,
        89,
        35,
        31,
        16,
        42
    ],
    "changes_requested": [
        2,
        1,
        8,
        1,
        6,
        9,
        2,
        1,
        1,
        9,
        6,
        3,
        6,
        3,
        11,
        11,
        4,
        10,
        6,
        11
    ],
    "dismissed": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        1,
        0,
        0
    ]
}
```

## Estadísticas temporales filtradas por repositorio
Una petición `GET` a la siguiente ruta permite obtener las estadísticas sobre revisiones realizadas en un repositorio a lo largo del tiempo.

```
/api/reviews/filter/repo/:propietario_repositorio/:nombre_repositorio/stats/alltime
```

Las estadísticas son calculadas desde el momento en el que se realiza la primera revisión en una pull request del repositorio hasta el momento en el que hace la última. 

El periodo de tiempo es dividido en un máximo de 20 segmentos.

El tamaño mínimo de segmento es un día, por lo que si el número de días entre la primera y la última revisión es menor de 20, habrá tantos segmentos como días.

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/reviews/filter/repo/mjuez/TFM2016_Analisis-Visual-Revisiones-Codigo/stats/alltime
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "labels": [
        "20/04/2017 - 21/04/2017",
        "21/04/2017 - 22/04/2017",
        "22/04/2017 - 24/04/2017",
        "24/04/2017 - 25/04/2017",
        "25/04/2017 - 26/04/2017",
        "26/04/2017 - 27/04/2017",
        "27/04/2017 - 28/04/2017",
        "28/04/2017 - 29/04/2017",
        "29/04/2017 - 30/04/2017",
        "30/04/2017 - 02/05/2017",
        "02/05/2017 - 03/05/2017",
        "03/05/2017 - 04/05/2017",
        "04/05/2017 - 05/05/2017",
        "05/05/2017 - 06/05/2017",
        "06/05/2017 - 07/05/2017",
        "07/05/2017 - 08/05/2017",
        "08/05/2017 - 09/05/2017",
        "09/05/2017 - 11/05/2017",
        "11/05/2017 - 12/05/2017",
        "12/05/2017 - 13/05/2017"
    ],
    "all": [
        2,
        0,
        0,
        0,
        0,
        1,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        1
    ],
    "approved": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        1
    ],
    "commented": [
        2,
        0,
        0,
        0,
        0,
        1,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    "changes_requested": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    "dismissed": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ]
}
```