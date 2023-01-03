# Tabla de datos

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

