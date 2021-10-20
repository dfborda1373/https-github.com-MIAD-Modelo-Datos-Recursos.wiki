Usted debe crear una sección en su wiki con un informe del perfilamiento de las fuentes de datos entregadas (de aquellas con formato "csv" o "xls"), indicando, si requieren de preparación para utilizarlas en la consultoría y en este caso, debe sugerirla. Adicionalmente, debe incluir el contenido que encontró en las fuentes, si las fuentes son equivalentes o si adicionan información entre ellas y finalmente, si es posible integrarlas. Esto permite entender el rol que desempeña cada fuente en esta etapa del proyecto.

###Descripción General:
Infraestructura Visible busca tener una serie de tableros de control con el fin de tener una visión más clara de negocio sobre diferentes indicadores aeronáuticos. A continuación, se dará una descripción resumida de la información que fue entregada por ellos para lograr los resúmenes planteados que van desde ver numeros de pasajeros por tipo de aeropuerto asi como ver la carga que se transporta en un rango de fechas flexible.

La primera base que tiene de nombre Vuelos.csv contiene información agrupada por mes, año, aerolinea, tipo de equipo y tipo de vuelo en la cual se puede ver la cantidad de carga y sillas potenciales, así como la cantidad de pasajeros y carga efectivamente transportada.

La segunda base que tiene de nombre Aeropuertos contiene toda la información en detalle de las características de cada aeropuerto, en términos de geolocalización, sus características de infraestructura tales como el ancho de la pista y su año de construcción, entre otras.

### Relación entre las bases
Al revisar la información de las bases se encuentra que estas son complementarias, pues no hay información de una que se encuentre repetida en la otra. Sin embargo, teniendo en cuenta los objetivos de Infraestructura Visible, se puede decir que al unir la información de ambas se podría lograr lo que requiere el cliente. Es el caso por ejemplo de poder relacionar la cantidad de carga entrante o saliente (que está en Vuelos.csv) respecto al departamento donde esta ubicado el aeropuerto (que está en Aeropuertos.csv). 

En otras palabras, existe una variable con la cual se puede vincular la información de las dos tablas de información de acuerdo al analisis requerido. Si se trata de un analisis asociado a vuelos de origen se podría cruzar la información de Vuelos.csv - "origen" con la inforrmacion de Aeropuertos.csv "Sigla". En caso de que el objeto del analisis estè orientado a vuelos de salida, se podría cruzar la información con la variable Veulos.csv "destino". Esto se da dado que las tres variables mencionadas tienen en mismo formato IATA.

### Información General Bases
Bases:
Vuelos.csv - 
Total Variables:13
Total Registros Bases: 67,599

Aeropuertos.csv
Total Variables:23
Total Registros Bases: 292

### Analisis Perfilamieto Variables:
En las otras páginas de la Wiki se encuentran el detalle descriptivo asociado a los valores que están teniendo las variables de las bases. Aqui se resumirá los hallazgos encontrados.

#### "Vuelos.csv"


Variables que no aportan o su información es nula

Variable que no se encontro en base y estaba en diccionario

Variables que vienen en String y deberian ser numeros

