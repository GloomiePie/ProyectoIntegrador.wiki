## Tabla de datos - Descripción de los datos

|Nombre de la columna| Tipo | Propósito | Observaciones|
|--------------------|------|-----------|--------------|
|index               |String => Int| Ordena la lista de manera numérica|  |
|budget              |String => Int| Muestra el presupuesto de la película||
|genres              |String| Muestra los géneros que tiene la película| Existen datos NULOS|
|homepage            |String| Indica la URL de la película| La mayoría de las URL proporcionadas ya no funcionan y existen datos NULOS|
|id                  |String => Int| Indica la identificación de la película||
|keywords            |String| Muestra las palabras clave de la película| Existen datos NULOS|
|original_languaje   |String| Muestra el idioma original de la película||
|original_title      |String| Muestra el título original de la película||
|overview            |String| Resume la película||
|popularity          |String => Int| Muestra la popularidad alcanzada||
|production_companies|String => Json  | Muestra las compañías que produjeron la película| Formato de Tipo Json y existen campos vacios|
|production_countries|String => Json  | Muestra en que países se realizó la película| Formato de Tipo Json y existen campos vacios|
|release_date        |String => Date | Indica la fecha y hora de publicación de la película| La mayoría de las películas se publicaron a la misma hora, 00:00:00|
|revenue             |String => Int| Muestra las ganancias totales recaudadas por la película||
|runtime             |String => Int| Indica cuanto dura, en minutos, la película||
|spoken_languajes    |String => Json  | Indica los idiomas que esta disponible la película| Formato de Tipo Json y existen campos vacios|
|status              |String| Indica el estado de la película, si esta en producción, lanzada o cancelada| Algunas películas han sido canceladas por falta de presupuesto|
|tagline             |String| Muestra el eslogan utilizado para la película| Existen datos NULOS|
|title               |String| Muestra el título final de la película| Muchas películas se quedaron con el título original|
|vote_average        |String => Double| Muestra la puntuación promedio obtenido por la película||
|vote_count          |String => Int| Indica el total de puntuaciones| |
|cast                |String| Indica los actores principales que participaron en la película| Muchas películas usan actores reconocidos como estrategia de marketing y nn varias peliculas no se posee un "Cast"|
|crew                |String => Json  | Muestra a todos los involucrados en la creación de la película|Formato de Tipo Json, el cual tiene una peculiaridad con sus caracteres especialmente en el apartado de "name" que no permiten la lectura del Json de una forma correcta|
|director            |String| Indica la persona encargada de dirigir la película| En una gran minoría de peliculas no se tiene registro de un director|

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
## Gráficos generados

### Columnas numéricas

Gráfico de budget

![budget](https://user-images.githubusercontent.com/92599790/217418351-8d68b058-1061-49e7-aedd-ae4dbd93b9cd.png)

Gráfico de popularity

![popularity](https://user-images.githubusercontent.com/92599790/216864683-4b059346-2a0c-4e42-be59-dfc7863bb
98e.png)

Gráfico de revenue

![revenue](https://user-images.githubusercontent.com/92599790/217418397-7a1398b7-8175-493b-8be8-3043c168e7fe.png)

Gráfico de vote_average

![vote_average](https://user-images.githubusercontent.com/92599790/216864708-edda4f84-1a01-4cc8-9efc-b4c34c1262b2.png)

Gráfico de vote_count

![vote_count](https://user-images.githubusercontent.com/92599790/216864723-3004fada-51a4-4a7b-841d-ddeb1275d392.png)

### Columnas no numéricas

Gráfico de años_lanzamiento

![añosLanzamiento](https://user-images.githubusercontent.com/92599790/216869095-2329f618-f6e8-43a0-85a1-7731d6955f06.png)

Gráfico de genres

![genero](https://user-images.githubusercontent.com/92599790/216869127-abd37170-e0b0-41db-bd3c-58b6f59722c5.png)

Gráfico de languages

![lenguages](https://user-images.githubusercontent.com/92599790/216869200-5a2b4217-1f9e-41ee-923b-69035cd3ca4b.png)

Gráfico de status

![status](https://user-images.githubusercontent.com/92599790/216869252-a3f87ade-1890-4cfe-a36e-757c46f21104.png)

## Limpieza de la columna _crew_

Para la lectura y procesos de datos tipo **_Json_**, se hizo uso de la librería [play-json](https://github.com/playframework/play-json), una vez agregada la librería en el archivo **_SBT_** se procedió a limpiar la columna "crew".

Al tratar de procesar la columna la librería no podía procesarla por su formato que no acepta la librería. A pesar de ser parecida al formato estándar de Json, no es el mismo, todas los datos envés de empezar con comillas dobles (") empieza con comillas simples ('), además de este problema había otros, generalmente en el apartado 'name', donde dentro del valor contenía comillas dobles o comillas simples.

Se logró encontrar 3 patrones diferentes.

El primero donde contenía comilla simple dentro del valor, el segundo donde contenía comillas dobles dentro del valor y el tercero que contiene comillas simples dentro del valor.

Para esto tuvimos que modificar toda la columna usando los diferentes patrones para que cambien esos datos Json.

Ejemplo-primer patrón: `'name': "Mónica O'Brien"`

Ejemplo-segundo patrón: `'name': 'Mark "Tubby" Taylor'`

Ejemplo-tercer patrón: `'name': '"Weird Al" Yankovic'`

Proceso

```Scala
  val pattern1 = "(\\s\"(.*?)\",)".r
  val pattern2 = "([a-z]\\s\"(.*?)\"\\s*[A-Z])".r
  val pattern3 = "(:\\s'\"(.*?)',)".r

def replacePattern4(original: String, pattern: Regex): String = {
    var txtOr = original
    for (m <- pattern.findAllIn(original)) {
      if (pattern == pattern2) {
        txtOr = txtOr.replace(m, m.replace("\"", "-u0022"))
      } else if (pattern == pattern1) {
        txtOr = txtOr.replace(m, m.replace("'", "-u0027"))
      } else if (pattern == pattern3) {
        txtOr = txtOr.replace(m, m.replace("\"", "-u0022"))
      }
    }
    txtOr
  }
```

El proceso es sencillo, primero se declaran valores que contengan los patrones `val pattern1 = "(\\s\"(.*?)\",)".r`, patrón 1, `val pattern2 = "([a-z]\\s\"(.*?)\"\\s*[A-Z])".r`, patrón 2, `val pattern3 = "(:\\s'\"(.*?)',)".r`, patrón 3. Se crea una función que acepta una cadena y una expresión regular, dentro de esta función el archivo CSV va a pasar múltiples veces por los patrones para limpiarla. una vez procesada y limpiada se devuelve el valor procesado. 

Importación de la librería al archivo **SBT**.
```Scala
libraryDependencies += "com.typesafe.play" %% "play-json" % "2.9.3"
```


El programa con la solución lista esta [aquí](https://github.com/GloomiePie/ProyectoIntegrador/blob/main/LimpiezaCrew.scala).

## Trabajo con base de datos

Para la conexión y la inserción de datos hacia la base de datos fue necesario utilizar la librería [ScalikeJDBC](https://github.com/scalikejdbc/scalikejdbc).

Una vez procesados y limpiados los datos su inserción fue sencilla, pero primero es necesario hacer la conexión con la base de datos deseada.

Ejemplo de conexión.

```Scala
 Class.forName("com.mysql.cj.jdbc.Driver")
 ConnectionPool.singleton("jdbc:mysql://localhost:3306/<nombre_baseDeDatos>", "root", "<contraseña>")
 implicit val session: DBSession = AutoSession
```

El comando `Class.forName("com.mysql.cj.jdbc.Driver")` se encarga de cargar el controlador de la base de datos en la memoria. Esto es necesario ya que más adelante se establece la conexión con la base de datos con el comando `ConnectionPool.singleton("jdbc:mysql://localhost:3306/<nombre_baseDeDatos>", "root", "<contraseña>")`. Una vez establecido la conexión se declara un valor implícito llamado "session" que es de tipo "DBSession". `DBSession` es una clase en el framework de acceso a bases de datos **_Scala Active Record_** que representa una sesión de base de datos. `AutoSession` es una clase que proporciona una sesión de base de datos automática para una transacción, lo que significa que no se requiere gestionar manualmente la apertura y cierre de la sesión.

### Creación de las tablas e inserción de los datos

Para la creación de la base de datos y las tablas se hizo de manera "manual", es decir, se utilizó el _workbench_ de MySQL y dentro de la base de datos se hizo sentencias SQL para crear tanto la base de datos con las tablas que esta posee.

Para la inserción de datos, primero se mapea la columna a insertar, se trabaja con los datos que se desea ingresar, por último se filtra aquellas filas que no estén vacías. 

Se trabajo con la misma librería mencionada anteriormente, [ScalikeJDBC](https://github.com/scalikejdbc/scalikejdbc), y se emplea sentencias SQL combinada con un poco de programación funcional.

Ejemplo.

```Scala
 generos = data
    .map(elem => (elem("id"), elem("genres").replace("Science Fiction", "Science_Fiction")))
    .filter(_._2.nonEmpty)
    .map(x => (x._1, x._2.split(" ")))
    .flatMap(x => x._2.map((x._1, _)))
    .map(x => (x._1.toInt, x._2))
    .sortBy(_._1)
```

Como se explico anteriormente se mapea los datos con los que se quiere trabajar, `.map(elem => (elem("id"), elem("genres")`, se filtra aquellas columnas que no estén vacías con el comando `.filter(_._2.nonEmpty)`.El comando `map(x => (x._1, x._2.split(" ")))` toma una tupla `(x._1, x._2)` y devuelve otra tupla con el primer elemento `x._1` y el segundo elemento es una matriz de **_strings_**, o cadenas, obtenida a partir de la separación de `x._2` por espacios.

El siguiente comando, `flatMap(x => x._2.map((x._1, _)))`, toma cada tupla resultante del paso anterior y devuelve una serie de tuplas con el primer elemento `x._1` y el segundo elemento es cada una de las palabras en `x._2`. `map(x => (x._1.toInt, x._2))` convierte el primer elemento de cada tupla a un entero y deja el segundo elemento sin cambios.

Por ultimo `sortBy(_._1)` ordena las tuplas resultantes por el primer elemento (el número entero) en orden ascendente.

Una vez procesados los datos a insertar se envía esta información a una sentencia SQl desde el programa Scala.

```Scala
generos.map(elem =>
    sql"""
         |INSERT INTO genres(idMovie, name)
         |VALUES
         |(${elem._1}, ${elem._2})
               """.stripMargin
      .update
      .apply())
```

En el apartado de `|(${elem._1}, ${elem._2})` se envía la información anteriormente procesada, en el caso de `elem._1` obtiene el id de la columna, por otro lado la sentencia `elem._2` obtiene el nombre de la columna.

El programa con la solución esta [aquí](https://github.com/GloomiePie/ProyectoIntegrador/blob/main/SentenciasInsertInto.scala).







