## Tabla de datos - Descripción de los datos

|Nombre de la columna| Tipo | Propósito | Observaciones|
|--------------------|------|-----------|--------------|
|index               |String => Int| Ordena la lista de manera numérica|  |
|budget              |String => Int| Muestra el presupuesto de la película||
|genres              |String| Muestra los géneros que tiene la película||
|homepage            |String| Indica la URL de la película| La mayoría de las URL proporcionadas ya no funcionan|
|id                  |String => Int| Indica la identificación de la película||
|keywords            |String| Muestra las palabras clave de la película||
|original_languaje   |String| Muestra el idioma original de la película||
|original_title      |String| Muestra el título original de la película||
|overview            |String| Resume la película||
|popularity          |String => Int| Muestra la popularidad alcanzada||
|production_companies|String => Json  | Muestra las compañías que produjeron la película| Primera vez que se ve el formato Json|
|production_countries|String => Json  | Muestra en que países se realizó la película||
|release_date        |String => Date | Indica la fecha y hora de publicación de la película| La mayoría de las películas se publicaron a la misma hora, 00:00:00|
|revenue             |String => Int| Muestra las ganancias totales recaudadas por la película||
|runtime             |String => Int| Indica cuanto dura, en minutos, la película||
|spoken_languajes    |String => Json  | Indica los idiomas que esta disponible la película||
|status              |String| Indica el estado de la película, si esta en producción, lanzada o cancelada| Algunas películas han sido canceladas por falta de presupuesto|
|tagline             |String| Muestra el eslogan utilizado para la película||
|title               |String| Muestra el título final de la película| Muchas películas se quedaron con el título original|
|vote_average        |String => Double| Muestra la puntuación promedio obtenido por la película||
|vote_count          |String => Int| Indica el total de puntuaciones||
|cast                |String| Indica los actores principales que participaron en la película| Muchas películas usan actores reconocidos como estrategia de marketing|
|crew                |String => Json  | Muestra a todos los involucrados en la creación de la película||
|director            |String| Indica la persona encargada de dirigir la película||

## Lectura del CSV

Para la lectura del dataset se hizo necesario el uso del repositorio del programador **Toshiyuki Takahashi**, también conocido como “tototoshi”, el repositorio antes mencionado es llamado _**scala-csv**_. Para comenzar con la lectura del dataset fue necesario el importar la librería del repositorio scala-csv al archivo SBT del programa. 

Importación en el **SBT**.
```Scala
libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10"
```
Código usado para la lectura.
```Scala
val reader = CSVReader.open(new File("<ruta>\\movie_dataset.csv"))
```
El valor "reader" almacena la información del CSV, el comando "`CSVReader.open`" abre el archivo en la ubicación deseada
```Scala
  val data = reader.allWithHeaders()
```
El valor "data" lee todos los datos de un archivo y los almacena
```Scala
  reader.close()
```
Se cierra el archivo previamente abierto

## Análisis exploratorio 

### Columnas numéricas

Para las columnas numéricas se hizo un análisis numérico, mínimo, máximo y promedio, el análisis de todas las columnas numéricas esta disponible en el programa [Análisis Numérico](https://github.com/GloomiePie/ProyectoIntegrador/blob/main/AnalisisNumerico.scala).

Ejemplo con la columna "_**budget**_".
```Scala
val presupuesto = data
.flatMap(elem => elem.get("budget"))
```
Se define el valor donde se va a almacenar la información de la columna, con `data.flatMap(elem => elem.get("budget"))` se define la columna que se quiere procesar, devuelve una lista de valores opcionales que adentro tiene cadenas, para evitar esto se usa `.flatMap`, esto devuelve una lista de cadenas.

Procesos
```Scala
presupuesto.maxBy(x => x.toInt) 
```
La función `.maxBy(x => x.toInt)` primero transforma en enteros los valores procesados, una vez procesados saca el valor más alto que encuentre.
```Scala
presupuesto.minBy(x => x.toInt)
```
La función `.minBy(x => x.toInt)` primero transforma en enteros los valores procesados, una vez procesados saca el valor más bajo que encuentre.
```Scala
presupuesto.map(x => x.toDouble).sum/ presupuesto.size)
```
Primero mapea los valores para transformarlos en números reales, después los suma a todos con el comando `.sum`, una vez sumados los divide con el tamaño de la lista, para sacar el tamaño se usa `.size`

### Columnas no numéricas

Para las columnas no numéricas, excluyendo las de tipo Json, se opto por usar la distribución de frecuencias, el análisis de las columnas no numéricas esta disponible en el programa [Main3](https://github.com/GloomiePie/ProyectoIntegrador/blob/main/Main3.scala).

Ejemplo con la columna "_**genres**_".
```Scala
val generoMax = generos.groupBy(x => x).toList.maxBy(_._2.size)._2.size
```
Primero se los agrupa con `groupBy(x => x)` que devuelve un mapa con clave -> valor, se transforma en una lista con `.toList`. Finalmente, se utiliza la función maxBy para encontrar el grupo con la mayor cantidad de valores y se devuelve su tamaño con ._2.size.
```Scala
val nomGeneroMax = generos.groupBy(x => x).toList.maxBy(_._2.size)._1
```
Su funcionamiento es el mismo que el código de arriba, en lo único que varía es que al final envés de la cantidad de datos, se pide el nombre del valor más alto.
```Scala
val generoMin = generos.groupBy(x => x).toList.minBy(_._2.size)._2.size
```
Igual que el primer código lo que varía es el valor, envés de ser el máximo, es el mínimo.
```Scala
val nomGeneroMin = generos.groupBy(x => x).toList.minBy(_._2.size)._1 
```

## Limpieza de la columna _crew_




