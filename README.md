# Proyecto-Final-Data-Analytics
# Análisis del éxito musical en Billboard y su perfil de audio

Proyecto final de análisis de datos con Python y Power BI, cruzando un catálogo de Spotify con el histórico del Billboard Hot 100 (agosto de 1958 a noviembre de 2021).

## Estructura del proyecto

- `01_carga y exploración.ipynb`: revisión inicial de `charts.csv` (330.087 filas) y `dataset.csv` (114.000 filas), nulos, duplicados y rangos.
- `02_union_y_limpieza.ipynb`: normalización de textos, deduplicación, cruce en dos pasos y exportación de `music_clean.csv` (124.969 filas × 35 columnas).
- `03_analisis_y_graficos.ipynb`: análisis descriptivo, comparativas, duraciones, Top 10 de géneros y rankings de permanencia.
- `Informe_analisis_musica_billboard.pdf`: informe técnico con los resultados principales, limitaciones y recomendaciones.
- `Proyecto_final`: Dashboard de Power BI con vista interactiva por año, mes y género sobre el mismo dataset.

## Dos niveles de detalle en `music_clean.csv`

- **Canción única (`77.368` pistas):** para comparar perfiles de audio y calcular la tasa de entrada en Billboard (`2.971` canciones, `3,84 %`).
- **Aparición semanal (`50.572` filas):** para rankings de permanencia y evolución temporal.

## Hallazgos principales

- Las canciones en lista muestran mayor popularidad actual (mediana `66` vs. `35`, como foto del momento de descarga), mayor valencia (`0,558` vs. `0,444`) y menor nivel acústico (`0,111` vs. `0,202`).
- El `90,2 %` de las pistas en Billboard dura entre 2 y 4:59, con los mejores porcentajes en los tramos de 3 y 4 minutos.
- En el notebook, el Top 10 de géneros mide **tasa de entrada** para compensar el muestreo por género de Spotify (`dance` `51,4 %`, `rock` `40,0 %`, `country` `28,3 %`). En Power BI, el gráfico de anillo mide **cuota de semanas-canción acumuladas**, con rotación por décadas (de *disco*/*rock* en los 70 y *synth-pop*/*rock* en los 80 a *hardcore*/*grunge*/*metal* en los 90–2000 y un giro hacia *pop* y *dance* a partir de 2010).
- Hay una tendencia de canciones navideñas que se sitúan en la parte más alta de la lista cuando entramos en el mes de diciembre.
