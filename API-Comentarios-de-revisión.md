A través de la API de Anvireco es posible obtener datos estadísticos sobre comentarios de revisión obtenidos de GitHub.

**NOTA**: En los ejemplos se utilizará http://localhost:3000 como ruta de ejemplo donde estaría desplegada una versión local de Anvireco.

## Estadísticas temporales filtradas por usuario
Una petición `GET` a la siguiente ruta permite obtener las estadísticas sobre comentarios de revisión que ha realizado un usuario a lo largo del tiempo.

```
/api/reviewcomments/filter/user/:usuario/stats/alltime
```

Las estadísticas son calculadas desde el momento en el que el usuario hace el primer comentario de revisi´no hasta el momento en el que hace el último.

El periodo de tiempo es dividido en un máximo de 20 segmentos.

El tamaño mínimo de segmento es un día, por lo que si el número de días entre el primer y último comentario de revisión es menor de 20, habrá tantos segmentos como días.

### Parámetros:
* `:usuario` login de usuario

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/reviewcomments/filter/user/nik9000/stats/alltime
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "labels": [
        "05/09/2013 - 13/11/2013",
        "13/11/2013 - 20/01/2014",
        "20/01/2014 - 30/03/2014",
        "30/03/2014 - 06/06/2014",
        "06/06/2014 - 14/08/2014",
        "14/08/2014 - 21/10/2014",
        "21/10/2014 - 29/12/2014",
        "29/12/2014 - 07/03/2015",
        "07/03/2015 - 15/05/2015",
        "15/05/2015 - 22/07/2015",
        "22/07/2015 - 29/09/2015",
        "29/09/2015 - 06/12/2015",
        "06/12/2015 - 13/02/2016",
        "13/02/2016 - 21/04/2016",
        "21/04/2016 - 29/06/2016",
        "29/06/2016 - 05/09/2016",
        "05/09/2016 - 13/11/2016",
        "13/11/2016 - 20/01/2017",
        "20/01/2017 - 30/03/2017",
        "30/03/2017 - 06/06/2017"
    ],
    "created": [
        8,
        23,
        13,
        26,
        30,
        13,
        1,
        1,
        1,
        52,
        244,
        229,
        458,
        487,
        555,
        487,
        496,
        345,
        252,
        323
    ]
}
```

## Estadísticas temporales filtradas por repositorio
Una petición `GET` a la siguiente ruta permite obtener las estadísticas sobre comentarios de revisión realizados en un repositorio a lo largo del tiempo.

```
/api/reviewcomments/filter/repo/:propietario_repositorio/:nombre_repositorio/stats/alltime
```

Las estadísticas son calculadas desde el momento en el que se realiza el primer comentario de revisión en una pull request del repositorio hasta el momento en el que hace el último. 

El periodo de tiempo es dividido en un máximo de 20 segmentos.

El tamaño mínimo de segmento es un día, por lo que si el número de días entre el primer y último comentario de revisión es menor de 20, habrá tantos segmentos como días.

### Parámetros:
* `:propietario_repositorio` usuario/organización propietario del repositorio.
* `:nombre_repositorio` nombre del repositorio.

### Ejemplo:
Por ejemplo, con una petición a:

```
http://localhost:3000/api/reviewcomments/filter/repo/elastic/elasticsearch/stats/alltime
```

Se obtiene la siguiente respuesta JSON:

```json
{
    "labels": [
        "18/05/2011 - 06/09/2011",
        "06/09/2011 - 25/12/2011",
        "25/12/2011 - 14/04/2012",
        "14/04/2012 - 02/08/2012",
        "02/08/2012 - 21/11/2012",
        "21/11/2012 - 12/03/2013",
        "12/03/2013 - 30/06/2013",
        "30/06/2013 - 19/10/2013",
        "19/10/2013 - 06/02/2014",
        "06/02/2014 - 28/05/2014",
        "28/05/2014 - 16/09/2014",
        "16/09/2014 - 04/01/2015",
        "04/01/2015 - 25/04/2015",
        "25/04/2015 - 14/08/2015",
        "14/08/2015 - 02/12/2015",
        "02/12/2015 - 22/03/2016",
        "22/03/2016 - 10/07/2016",
        "10/07/2016 - 29/10/2016",
        "29/10/2016 - 17/02/2017",
        "17/02/2017 - 07/06/2017"
    ],
    "created": [
        25,
        16,
        0,
        0,
        0,
        16,
        36,
        110,
        1248,
        1913,
        2417,
        1777,
        2775,
        3943,
        3546,
        3251,
        3432,
        2507,
        3127,
        2443
    ]
}
```