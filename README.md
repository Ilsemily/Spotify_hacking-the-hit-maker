# Hacking the Hit-Maker: Señales Tempranas y Data Intelligence para la Curaduría Editorial

## Contexto y problema de negocio
Spotify basa su retención en el descubrimiento musical constante, combinando **algoritmos** y **curaduría humana** (playlists editoriales). Sin embargo, el impacto de las selecciones editoriales es inconsistente: algunas canciones despegan rápidamente y otras no logran tracción pese a su calidad.

Este proyecto busca identificar **señales tempranas de éxito** a partir de métricas de Spotify y plataformas competidoras para apoyar la priorización editorial sin reemplazar el criterio humano.

## Datos y arquitectura del proyecto
* **Fuente y cobertura:** 1,794 registros y 17 variables correspondientes a canciones populares en Spotify durante 2023 (procedencia reportada: Laboratoria, extracción vía API y curaduría humana).
* **Tablas base:** `Track_in_spotify` (métricas internas de Spotify, metadatos y `streams`) y `Track_in_competition` (playlists y *charts* en Apple Music, Deezer y Shazam).
* **Preparación en BigQuery (SQL):**
  * Verificación de nulos (`0` en `track_spotify`; `50` nulos en `in_shazam_charts`, imputados a `0` en `Track_in_competition_clean` tras validar el uso de ceros en las demás columnas).
  * Conversión segura de `streams` a tipo numérico (`SAFE_CAST`) y conservación de *outliers* para capturar comportamientos atípicos de alto impacto.
  * Integración mediante `LEFT JOIN` en `track_spotify_joined_PowerBi`, conectada a Power BI en modo **Importar**.

## Preguntas clave y hallazgos principales (Power BI)

### 1. ¿Las canciones en más playlists generan más streams?
Existe una relación positiva entre la inclusión en playlists y el volumen de streams, con distribuciones de cola larga donde la exposición temprana impulsa la visibilidad.

### 2. ¿La presencia multiplataforma en charts acelera el crecimiento?
Mediante la columna calculada `Total_Charts` en DAX (presencia en 0 a 4 plataformas), se observa que estar en múltiples *charts* eleva el promedio de streams, alcanzando su punto más alto en torno a 2–3 plataformas.

### 3. ¿Existen diferencias significativas según el año o el país?
Al agrupar países por `Región` y observar `released_year`, los lanzamientos más recientes concentran mayores promedios de streams, con expansión notable en regiones como Asia y América Latina.

## Propuesta de señales tempranas
El marco resume el potencial temprano a partir de cuatro ejes:
1. **Exposición inicial en playlists** (y alcance transversal entre géneros/mercados).
2. **Tracción multiplataforma en charts** (rapidez de entrada tras el lanzamiento).
3. **Dinámica de crecimiento de streams**.
4. **Contexto geográfico / regional**.

## Archivos del repositorio
* [Ficha técnica del proyecto](./docs/ficha_tecnica_hacking_the_hit_maker.docx)
* [Informe visual en Power BI (PDF)](./reports/hacking_the_hit_maker_informe_powerbi.pdf)
