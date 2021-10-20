## ano - IntegerType
Año en el cual se registró el dato

## mes - IntegerType
Mes en el cual se registró el dato

## origen - StringType
Sigla IATA del aeropuerto donde se origina el trayecto

+------+-----+
|origen|count|
+------+-----+
|   AFI|    2|<br/>
|   TCO|  631|<br/>
|   CPL|  178|<br/>
|   EJU|    1|<br/>
|   GYM| 1155|<br/>
|   FLA| 1071|<br/>
|   CLO| 4037|<br/>
|   OTU|   42|<br/>
|   PPN|  702|<br/>
|   MFS|  120|<br/>
|   9AR|   28|<br/>
|   OCV|  238|<br/>
|   7HF|   11|<br/>
|   AUC| 1924|<br/>
|   URR|    2|<br/>
|   VVC| 5433|<br/>
|   MTR| 1126|<br/>
|   9BI|    5|<br/>
|   ZPS|    1|<br/>
|   BMG|  477|<br/>
+------+-----+
## destino - StringType
Sigla IATA del aeropuerto donde termina el trayecto

+-------+-----+
|destino|count|
+-------+-----+
|    AFI|    1|<br/>
|    CPL|  187|<br/>
|    TCO|  620|<br/>
|    EJU|    1|<br/>
|    GYM| 1156|<br/>
|    FLA| 1074|<br/>
|    CLO| 3981|<br/>
|    OTU|   32|<br/>
|    PPN|  704|<br/>
|    MFS|  158|<br/>
|    9AR|   21|<br/>
|    OCV|  295|<br/>
|    7HF|   15|<br/>
|    AUC| 1892|<br/>
|    URR|    5|<br/>
|    VVC| 5260|<br/>
|    MTR| 1128|<br/>
|    9BI|    3|<br/>
|    BMG|  563|<br/>
|    9AB|   39|<br/>
+-------+-----+
## tipo_equipo - StringType
Código del tipo de avión utilizado para realizar el trayecto

+-----------+-----+
|tipo_equipo|count|
+-----------+-----+
|       AT43| 1728|<br/>
|       PA34| 5808|<br/>
|       E145|  818|<br/>
|       C550|  124|<br/>
|       BE9T|  194|<br/>
|       PA23|   58|<br/>
|        319|  455|<br/>
|       A320| 2371|<br/>
|       B737| 1664|<br/>
|       B190| 6262|<br/>
|       LJ35|   20|<br/>
|       HAWK|  261|<br/>
|        A30|  204|<br/>
|       DH8D| 1081|<br/>
|        DH6|   16|<br/>
|       AT76|   87|<br/>
|       B721|  806|<br/>
|       E170| 1274|<br/>
|       SR22|   10|<br/>
|       BE9L| 1104|<br/>
+-----------+-----+
## tipo_vuelo - StringType
Tipo de operación realizada entre ciudades (e.g., R, T)
+----------+-----+
|tipo_vuelo|count|
+----------+-----+
|         R|24092|<br/>
|      null|67599|<br/>
|         T|41371|<br/>
|         A| 1531|<br/>
|         C|  605|<br/>
+----------+-----+
## trafico - StringType
Tipo de tráfico (e.g, Internacional, nacional)

+-------+-----+
|trafico|count|
+-------+-----+
|    nan|  894|<br/>
|      N|66705|<br/>
|   null|67599|<br/>

## empresa - StringType
Nombre comercial de la empresa (Aerolínea)

## vuelos - StringType
Número de vuelos realizados en el mes especificado

+------+-----+
|vuelos|count|
+------+-----+
|  51.0|   45|<br/>
|  39.0|   37|<br/>
|    55|   54|<br/>
|   149|   14|<br/>
|   444|    2|<br/>
|  11.0|  213|<br/>
|   120|   19|<br/>
|   388|    1|<br/>
|   126|    2|<br/>
|   127|    8|<br/>
| 173.0|    1|<br/>
|     1|17521|<br/>
|   481|    1|<br/>
|   278|    2|<br/>
|   176|    1|<br/>
|  74.0|   16|<br/>
| 114.0|    3|<br/>
|   183|    1|<br/>
|   178|    2|<br/>
| 150.0|    3|<br/>
+------+-----+

## sillas - StringType
Número total de asientos de pasajeros disponibles para la venta

+------+-----+
|sillas|count|
+------+-----+
| 315.0|    1|<br/>
|  39.0|    1|<br/>
|1727.0|    1|<br/>
|  51.0|    2|<br/>
|8436.0|    2|<br/>
|2830.0|    1|<br/>
|3390.0|    1|<br/>
|    55|    3|<br/>
|   444|   22|<br/>
|   149|    3|<br/>
|  6110|    2|<br/>
| 41287|    1|<br/>
|  3432|    1|<br/>
| 16729|    1|<br/>
|  8065|    1|<br/>
|  1975|    1|<br/>
| 45900|    1|<br/>
|  1274|    1|<br/>
| 18460|    1|<br/>
|  1905|    1|<br/>
+------+-----+
## carga_ofrecida - DoubleType
Capacidad de carga total disponible para el transporte de carga y correo


## pasajeros - StringType
Número de pasajeros cuyo transporte le genera una remuneración comercial a la empresa

+---------+-----+
|pasajeros|count|
+---------+-----+
|     39.0|   37|<br/>
|    315.0|    8|<br/>
|     51.0|   32|<br/>
|  29224.0|    1|<br/>
|    763.0|   10|<br/>
|  46582.0|    2|<br/>
|  21771.0|    1|<br/>
|   1153.0|    2|<br/>
|   1792.0|    2|<br/>
|   1727.0|    1|<br/>
|  12771.0|    1|<br/>
|     5210|    1|<br/>
|     5975|    2|<br/>
|      603|    3|<br/>
|    37135|    1|<br/>
|     4967|    3|<br/>
|    11511|    1|<br/>
|     3205|    1|<br/>
|       55|   42|<br/>
|      149|   29|<br/>
+---------+-----+

## carga_bordo - DoubleType
Carga total transportada que le genera una remuneración comercial a la empresa