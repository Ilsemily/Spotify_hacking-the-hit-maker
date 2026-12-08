# Proyecto: Hacking the Hit-Maker

Para esta sección...

* Se usa Big Query para las consultas
* Se usan dos bases de datos: "Track_spotify" y "Track_in_competition"

## 1. Identificación de valores faltantes o nulos

### Dataset: Track_spotify

1. Se analiza los nulos en el primer dataset

```
SELECT *
FROM `analisis-datos-spotify-494106.analisis_datos_spotify.track_spotify`
WHERE track_id IS NULL
  OR track_name IS NULL
  OR artists_name IS NULL
  OR artist_count IS NULL
  OR main_music_genre IS NULL
  OR main_country IS NULL
  OR released_year IS NULL
  OR released_month IS NULL
  OR released_day IS NULL
  OR in_spotify_playlists IS NULL
  OR in_spotify_charts IS NULL
  OR streams IS NULL;
 ``` 

- El resultado arroja el mensaje: "No hay datos para mostrar" lo que indica que la base de datos está completa en estas variables

### Dataset: Track_in_competition

1. Pasamos al análisis de nulos en el siguiente dataset: "Track_in_competition"

```
SELECT
  COUNTIF(in_apple_playlists IS NULL) AS null_apple_playlists,
  COUNTIF(in_apple_charts IS NULL) AS null_apple_charts,
  COUNTIF(in_deezer_playlists IS NULL) AS null_deezer_playlists,
  COUNTIF(in_deezer_charts IS NULL) AS null_deezer_charts,
  COUNTIF(in_shazam_charts IS NULL) AS null_shazam_charts
FROM `analisis-datos-spotify-494106.analisis_datos_spotify_competition.Track_in_competition`;
```

- El resultado arroja 50 filas con in_shazam_charts IS NULL; es decir, 50 canciones no tienen información de Shazam. 

#### Verificación del tratamiento de nulos en Track_in_competition

- Se rectifica si los valores faltantes se manejan como 0, para entonces imputar los NULL de in_shazam_charts también como 0, con el fin de homologar el dataset.

``` 
SELECT
  COUNTIF(in_apple_playlists = 0) AS zero_apple_playlists,
  COUNTIF(in_apple_charts = 0) AS zero_apple_charts,
  COUNTIF(in_deezer_playlists = 0) AS zero_deezer_playlists,
  COUNTIF(in_deezer_charts = 0) AS zero_deezer_charts
FROM `analisis-datos-spotify-494106.analisis_datos_spotify_competition.Track_in_competition`;

```

- Y bingo, el resultado arroja que:

* Apple Playlists: 23 registros con valor 0
* Apple Charts: 100 registros con valor 0
* Deezer Playlists: 24 registros con valor 0
* Deezer Charts: 558 registros con valor 0

#### Decisión: qué hacer con los nulos

-Se decide crear una tabla nueva (Track_in_competition_clean) con los valores nulos reemplazados por 0, lo que asegura consistencia con las demás columnas.

``` 
CREATE OR REPLACE TABLE `analisis-datos-spotify-494106.analisis_datos_spotify_competition.Track_in_competition_clean` AS
SELECT
  track_id,
  IFNULL(in_apple_playlists, 0) AS in_apple_playlists,
  IFNULL(in_apple_charts, 0) AS in_apple_charts,
  IFNULL(in_deezer_playlists, 0) AS in_deezer_playlists,
  IFNULL(in_deezer_charts, 0) AS in_deezer_charts,
  IFNULL(in_shazam_charts, 0) AS in_shazam_charts
FROM `analisis-datos-spotify-494106.analisis_datos_spotify_competition.Track_in_competition`;
``` 

## 2. Exploración de la distribución de las variables numéricas e identificación de valores extremos (outliers)

Se aplican funciones estadísticas básicas (MIN, MAX, AVG) para detectar posibles outliers y analizar si las variables muestran un comportamiento cercano a una distribución normal.

Nota: las variables categóricas (género, país) y los identificadores (track_id) no se analizan con estas funciones. Las variables de fecha (released_year, month, day) se usan solo con MIN y MAX para conocer el rango temporal de lanzamientos.

### Variables analizadas en Track_spotify
- artist_count
- in_spotify_playlists
- in_spotify_charts
- streams

#### Ajuste de tipo de dato en streams

La columna `streams` está almacenada como string, por lo que se convierte a número usando SAFE_CAST antes de aplicar funciones estadísticas.

```
SELECT
  MIN(SAFE_CAST(streams AS INT64)) AS min_streams,
  MAX(SAFE_CAST(streams AS INT64)) AS max_streams,
  AVG(SAFE_CAST(streams AS FLOAT64)) AS avg_streams,
  MIN(artist_count) AS min_artists,
  MAX(artist_count) AS max_artists,
  AVG(artist_count) AS avg_artists,
  MIN(in_spotify_playlists) AS min_spotify_playlists,
  MAX(in_spotify_playlists) AS max_spotify_playlists,
  AVG(in_spotify_playlists) AS avg_spotify_playlists,
  MIN(in_spotify_charts) AS min_spotify_charts,
  MAX(in_spotify_charts) AS max_spotify_charts,
  AVG(in_spotify_charts) AS avg_spotify_charts
  FROM analisis-datos-spotify-494106.analisis_datos_spotify.track_spotify;

```

#### Resultados
- Streams: la distribución es sesgada (cola larga). Pocas canciones tienen miles de millones de streams, mayoría con valores bajos. 
  min_streams = 2,762
  max_streams = 3,703,895,074
  avg_streams ≈ 536,604,317 

- Artist_count: la distribución es cercana a normal. La mayoría de canciones tienen 1–2 artistas. 
  min_artists = 1
  max_artists = 8
  avg_artists ≈ 1.51

- In_spotify_playlists: distribución sesgada (cola larga). Pocas canciones en miles de playlists, la mayoría está en pocas playlists.  
  min = 31
  max = 52,898
  avg ≈ 5,539

- In_spotify_charts: El rango está más acotado, con un  promedio más cercano al centro. Indica un sesgo es menor que en "streams" o "playlists".  
  min = 0
  max = 147
  avg ≈ 12.4  


### Variables analizadas en Track_in_competition
- in_apple_playlists
- in_apple_charts
- in_deezer_playlists
- in_deezer_charts
- in_shazam_charts

Nota: Se usa la tabla limpia creada previamente Track_in_competition_clean

```
SELECT
  MIN(in_apple_playlists) AS min_apple_playlists,
  MAX(in_apple_playlists) AS max_apple_playlists,
  AVG(in_apple_playlists) AS avg_apple_playlists,
  MIN(in_apple_charts) AS min_apple_charts,
  MAX(in_apple_charts) AS max_apple_charts,
  AVG(in_apple_charts) AS avg_apple_charts,
  MIN(in_deezer_playlists) AS min_deezer_playlists,
  MAX(in_deezer_playlists) AS max_deezer_playlists,
  AVG(in_deezer_playlists) AS avg_deezer_playlists,
  MIN(in_deezer_charts) AS min_deezer_charts,
  MAX(in_deezer_charts) AS max_deezer_charts,
  AVG(in_deezer_charts) AS avg_deezer_charts,
  MIN(in_shazam_charts) AS min_shazam_charts,
  MAX(in_shazam_charts) AS max_shazam_charts,
  AVG(in_shazam_charts) AS avg_shazam_charts
FROM `analisis-datos-spotify-494106.analisis_datos_spotify_competition.Track_in_competition_clean`;

```
#### Resultados

- In_apple_playlists: Hay sesgos pero con un rango más acotado que en Spotify, con un promedio moderado. La mayoría de canciones aparecen en pocas playlists, y unas cuantas en cientos.  
  min = 0  
  max = 672  
  avg ≈ 67.8  

- In_apple_charts: El rango es amplio y el promedio relativamente alto. Es decir, estar en charts de Apple es más común que en otras plataformas.  
  min = 0  
  max = 275  
  avg ≈ 51.9  

- In_deezer_playlists: Distribución muy sesgada. Pocas canciones aparecen en miles de playlists, la mayoría en menos de 500.  
  min = 0  
  max = 12,367  
  avg ≈ 385.2  

- In_deezer_charts: El rango es pequeño y el promedio bajo. Indica que la mayoría de canciones apenas aparecen en charts de Deezer.  
  min = 0  
  max = 58  
  avg ≈ 2.7  

In_shazam_charts: Aquí los outliers muy marcados. Hay canciones que aparecen en más de mil charts de Shazam. Eso indica que Shazam puede ser un predictor fuerte de éxito global, porque refleja descubrimiento espontáneo por usuarios. 
  min = 0  
  max = 1,451  
  avg ≈ 56.8  

### ¿Qué está pasando en ambas tablas?

Se puede observar que los outliers en ambas tablas muestran patrones muy distintos:

1) Playlists en Spotify y Deezer --> playlists como motor de streams
2) Apple --> charts con presencia más amplia
3) Shazam --> descubrimiento orgánico (mucha presencia de outliers) que parecen marcan éxitos globales.

## Integración de datasets 

Se integran las dos tablas principales:  
- `track_spotify` (tabla base con streams y variables de Spotify, nuestra tabla base para el caso de estudio)  
- `Track_in_competition_clean` (tabla limpia con playlists y charts de Apple, Deezer y Shazam).

### Tabla definitiva para visualiación en Power Bi

Se crea la tabla `track_spotify_joined` que integra la información de Spotify con Apple, Deezer y Shazam mediante **LEFT JOIN**.

```
CREATE OR REPLACE TABLE `analisis-datos-spotify-494106.analisis_datos_spotify.track_spotify_joined_PowerBi` AS
SELECT
  track.track_id,
  track.track_name,
  track.artists_name,
  track.artist_count,
  track.main_music_genre,
  track.main_country,
  track.released_year,
  track.released_month,
  track.released_day,
  SAFE_CAST(track.streams AS INT64) AS streams,
  track.in_spotify_playlists,
  track.in_spotify_charts,
  comp.in_apple_playlists,
  comp.in_apple_charts,
  comp.in_deezer_playlists,
  comp.in_deezer_charts,
  comp.in_shazam_charts
FROM `analisis-datos-spotify-494106.analisis_datos_spotify.track_spotify` AS track
LEFT JOIN `analisis-datos-spotify-494106.analisis_datos_spotify_competition.Track_in_competition_clean` AS comp
ON CAST(track.track_id AS STRING) = comp.track_id;

```
La tabla **track_spotify_joined_PowerBi** es la versión integrada y definitiva que se usará en Power BI para las visualizaciones del proyecto.
## Visualización en PowerBI
Para esta sección...

* Se usa PowerBi para las visualizaciones
* Se usa el dataset track_spotify_joined_PowerBi

### Conexión de Power BI a BigQuery

Se conecta Power BI a la tabla definitiva `track_spotify_joined_PowerBi` usando la opción **Importar** en lugar de DirectQuery, ya que:
  1) El dataset es limpio y definitivo .
  2) No requiere actualización en tiempo real (no es un dashboard operativo, sino un proyecto académico/analítico).
  3)  Permite trabajar más rápido en la construcción de visualizaciones, y la rapidez es nuestra amiga en este caso.

### Preguntas del caso de estudio
Para cada una de las visualizaciones, se utilizaron las preguntas del caso de estudio:

1) ¿Las canciones que aparecen en más playlists de Spotify tienden a tener más streams? 
2) ¿Las canciones que entran en los charts de Spotify tienen mayor cantidad de streams que 
las que no aparecen? 
3) ¿Las canciones que están en muchas playlists (Spotify, Apple o Deezer) tienden a tener 
más streams? 
4) ¿Existe relación entre el número total de playlists en distintas plataformas y el éxito de 
una canción? 
5) ¿Las canciones que aparecen en charts de varias plataformas (Spotify, Apple, Deezer o 
Shazam) tienen más streams? 
6) ¿Las canciones con presencia en Shazam charts también aparecen en charts de Spotify? 
7) ¿Las canciones más recientes que entran rápidamente en playlists o charts acumulan más 
streams? 
8) ¿Existe diferencia en streams según el año o mes de lanzamiento? 
Contexto del negocio: Spotify y la curaduría editorial 
9) ¿Las canciones con más artistas colaboradores tienen más streams? 
10) ¿Algunos géneros musicales aparecen con mayor frecuencia en playlists o charts? 
11) ¿Algunos países producen canciones que aparecen más en playlists o charts? 
12) ¿Los streams varían según el país principal de la canción? 

### Análisis del caso.
Para cada una de las visualizaciones, se utilizaron las preguntas del caso de estudio como base para luego compactarlas en 3 preguntas clave.

1) ¿Las canciones en más playlists tienen más streams?  
2) ¿Las canciones en charts de varias plataformas acumulan más streams?  
3) ¿Existen diferencias según año o país?

Las preguntas anteriores son las guías para el ejercicio de visualización con Power BI

#### 1. ¿Las canciones en más playlists tienen más streams?

**Objetivo:** Demostrar si existe relación entre playlists y streams
**Tipo de gráfico:** Dispersión (Scatter plot)  
**Configuración:**
- Eje X --> `in_spotify_playlists` (número de playlists en Spotify)
- Eje Y --> `streams` (número total de streams)
- Color --> `in_spotify_charts` (presencia en charts)
- Información sobre herramientas--> `track_name` (nombre de la canción )
- Tamaño --> `artist_count` (número de artistas colaboradores)

**Interpretación**
- Aunque existe una relación positiva entre el número de playlists y los streams, el tamaño de los puntos (número de artistas) no muestra una correlación directa con el éxito (medido en streams).  
- Las canciones con más artistas tienden a concentrarse en zonas de menor exposición, mientras que las de uno o pocos artistas alcanzan mayores niveles de streams y presencia en playlists.  
- Las colaboraciones múltiples no necesariamente amplían el alcance; por tanto, la curaduría editorial podría favorecer producciones más compactas o con artistas principales reconocidos.

#### 2. ¿Las canciones en charts de varias plataformas acumulan más streams?

**Objetivo:** conocer los promedios de streams por presencia en charts
**Tipo de gráfico:** Barras agrupadas  
**Configuración:**
- Eje X → `Total_Charts` (0–4 plataformas)
- Eje Y → `streams` (promedio)

##### Creación de la columna `Total_Charts` 
Para este caso, se creó la columna `Total_Charts` para representar el número de plataformas en las que una canción aparece en charts, y analizar si si las canciones con presencia en múltiples plataformas acumulan más streams; se usó la siguiente condición:

- Si las columnas contienen posiciones numéricas, se convierten a presencia (1 si >0, 0 si no) antes de sumar.

```(Usando DAX) 
Total_Charts =
    IF([in_spotify_charts] > 0, 1, 0) +
    IF([in_apple_charts] > 0, 1, 0) +
    IF([in_deezer_charts] > 0, 1, 0) +
    IF([in_shazam_charts] > 0, 1, 0)

```

#### Ajuste de visualización

Se probó incluir `main_country` como leyenda para observar diferencias geográficas en el promedio de streams por número de plataformas (`Total_Charts`).  
Sin embargo, la cantidad de países generó saturación visual y dificultó la lectura.  
Se optó por eliminar la leyenda y mantener un color unificado para destacar la tendencia general.


**Interpretación**
- El gráfico muestra una relación positiva entre el número de plataformas en las que una canción aparece en charts y su promedio de streams.  
- Las canciones presentes en tres plataformas alcanzan el mayor promedio de reproducciones, mientras que las que aparecen en cuatro muestran una ligera disminución. Esto sugiere que la exposición multiplataforma tiene un efecto fuerte hasta cierto punto, tras el cual el impacto adicional se estabiliza.
- Lo anterior puede deberse a que: 
  1. Hay pocas canciones con presencia simultánea en las 4 plataformas
  2. Las canciones más masivas ya dominan 3 plataformas y no necesitan aparecer en todas para mantener altos streams
  3. La exposición en múltiples plataformas impulsa el rendimiento, pero el efecto marginal se estabiliza después de tres plataformas.
  4. Y la conclusión final es: estar en tres charts es suficiente para alcanzar el máximo promedio de streams.

#### 3. ¿Existen diferencias en streams según año de lanzamiento y país principal?

**Objetivo:** Observar los streams por año y país.
**Tipo de gráfico:** Columnas apiladas  
**Configuración:**
- Eje X --> `released_year`
- Eje Y --> `streams` (promedio)
- Leyenda --> `Región`

#### Ajuste de visualización. 
- Se creó la columna `Región` para agrupar los países en categorías geográficas y facilitar la interpretación de los gráficos.  
- La clasificación se realizó según la lista de países presentes en el dataset, agrupados en América Latina, Norteamérica, Europa, Asia, África, Caribe y Oceanía.  
- Los países no contemplados explícitamente se asignan a la categoría “Otros”.


**Interpretación:**
- El gráfico permite observar la evolución del promedio de streams por año y país.  
- Los años más recientes muestran mayores promedios, lo que refleja el crecimiento del consumo digital. El pico más alto se da entre 2019 y 2021, lo que coincide con la expansión global del streaming y el auge de plataformas como Spotify y Apple Music.
- Asimismo, algunos países concentran los mayores valores, indicando diferencias en alcance y popularidad según mercado. Norteamérica y Europa dominan los primeros años del gráfico (1940–2000), reflejando su liderazgo histórico en la industria musical.
- A partir de 2010, se observa una diversificación regional: aparecen colores de América Latina, Asia y Oceanía, indicando una mayor participación global.
- En 2019–2021, Asia y Oceanía destacan con picos altos, lo que sugiere un fuerte crecimiento de artistas y audiencias en esas regiones.
- Aunque América Latina tiene menor presencia, se vuelve más constante en los últimos años, lo que refleja la expansión de géneros populares de la región como reggaetón, pop latino y música urbana.

## Señales Tempranas de "éxito" desde las 3 preguntas.

Índice de Éxito Temprano = (Playlists iniciales ponderadas) +  (Presencia multiplataforma) + (Crecimiento de streams) + (Factor regional)

1) Playlists vs Streams
  - Una Alta inclusión en playlists (Las canciones con más playlists tienden a acumular más streams. Si una canción entra rápidamente en muchas playlists, es una señal de tracción inicial).
  - Presencia en playlists de distintos géneros o países indican que la canción tiene atractivo transversal y potencial de expansión.

2) Charts multiplataforma
  - Aparición simultánea en 2–3 charts (Las canciones que logran presencia en varias plataformas alcanzan el máximo promedio de streams. Si una canción entra en más de una plataforma en poco tiempo, es una señal de éxito consolidándose).
  - Cuanto más rápido entra en charts tras su lanzamiento, mayor probabilidad de convertirse en hit.

3) Año y país (Región)
  - Las regiones emergentes con crecimiento sostenido, como Asia o América Latina con picos recientes (2019–2021) muestran expansión del consumo digital. Canciones de estas zonas tienen mayor probabilidad de viralizarse globalmente.
  - Los lanzamientos recientes concentran los mayores promedios, lo que sugiere que la novedad y la exposición digital son factores clave.

## Conclusión:
Las señales tempranas de éxito se basan en exposición inicial (playlists), presencia multiplataforma (charts) y contexto geográfico (región).
Una canción que logra rápidamente visibilidad en playlists y charts, especialmente desde regiones emergentes, tiene alta probabilidad de convertirse en un hit.