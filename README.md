# 🎵 ¿Qué tienen en común las canciones que llegan al Billboard Hot 100?
 
Proyecto final del máster de Data Analyst (THE POWER). Análisis exploratorio con **Python (pandas, matplotlib)** y un cuadro de mando en **Power BI**, cruzando dos fuentes independientes: el catálogo de Spotify y el histórico semanal del Billboard Hot 100.
 
## 🎯 Objetivo
 
Averiguar si el perfil de audio, el género y la duración de una canción se asocian con que llegue al Billboard Hot 100, y cuánto tiempo permanece en la lista.

## 🗃️ Fuentes de datos

| Fuente | Contenido | Enlace |
|---|---|---|
| Spotify Tracks Dataset (`dataset.csv`) | ~114.000 pistas con variables de audio, popularidad y género | [Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) |
| Billboard Hot 100 (`charts.csv`) | Apariciones semanales en la lista (1958–2021) | [Kaggle](https://www.kaggle.com/datasets/dhruvildave/billboard-the-hot-100-songs) |

No comparten identificador, así que el cruce se hace por **título y artista normalizados** (primero artista completo, después primer artista). Solo ~10 % de las canciones del Billboard (2.971 de 29.681) se encuentran en el muestreo de Spotify.

## 🗂️ Estructura del proyecto
 
```
├── CSV/
│   ├── dataset.csv              # Spotify (crudo)
│   ├── charts.csv               # Billboard (crudo)
│   └── music_clean.zip          # dataset final
├── NOTEBOOKS/
│   ├── 01_carga_y_exploracion.ipynb
│   ├── 02_union_y_limpieza.ipynb
│   └── 03_analisis_y_graficos.ipynb
├── DASHBOARD/
│   ├── Dashboard.png
│   └── Proyecto_final.pbix     # subido al release por límite de tamaño.
├── INFORME/
│   └── Informe_analisis_musica_billboard.pdf
├── README.md
└── requirements.txt
```
 
## 🧹 Dataset final
 
`music_clean`: **124.969 filas × 35 columnas**, 77.368 canciones únicas. Pesa unos 31,5 MB, por encima del límite de 25 MB de GitHub web, por lo que se sube **comprimido (`music_clean.zip`, ~9 MB)**; `pd.read_csv("music_clean.zip")` lo lee directamente.
 
Limpieza principal: eliminación de duplicados (filas exactas y `track_id` repetidos), normalización de textos, cruce en dos pasadas y variable `en_billboard`.
 
**Granularidad:** una fila del cruce es una aparición semanal; para hablar de canciones se usa `track_id`.
 
## 🔎 Hallazgos principales
 
- **Tasa de entrada:** solo el 3,84 % de las canciones del catálogo (2.971 de 77.368) llegó al Billboard.
- **Popularidad:** es la variable con mayor diferencia (mediana 66 frente a 35), pero mide popularidad *actual*, no la que tenía al entrar en la lista.
- **Perfil de audio:** las que entran son más positivas (valence), menos acústicas y menos instrumentales. El tempo apenas varía.
- **Género:** las tasas de entrada más altas son dance (51 %), rock (40 %) y country (28 %); 31 de los 114 géneros no tienen ninguna canción en Billboard.
- **Duración:** el 90 % de las canciones de Billboard dura entre 2 y 4:59 minutos; el tramo de 3–4 minutos tiene la mejor tasa de entrada (~5 %).
- **Permanencia:** Blinding Lights (The Weeknd) lidera con 90 semanas en lista; The Beatles es el artista con más apariciones semanales (444).
- **Géneros por década (por apariciones semanales):** años 70 disco (25 %); 80 synth-pop (26 %) y disco (20 %); 90 hardcore (12 %) y grunge (11 %); 2000 grunge (18 %) y metal (13 %); 2010 dance (19 %); 2020 pop (26 %). Las etiquetas de género de Spotify son amplias (p. ej. Nickelback aparece como grunge).
- **Navidad:** no hay evidencia de un efecto estacional fuerte: las canciones navideñas son el 2,4 % de las apariciones de diciembre y solo hay 6 apariciones en el top 10 en diciembre, todas en 2019 y 2020.
 
## ⚠️ Limitaciones
 
- Solo se analiza la parte del Billboard que aparece en Spotify (~10 %).
- Spotify está muestreado (~1.000 pistas por género): el número de canciones por género refleja la construcción del dataset, no el mercado.
- La popularidad es la actual, no la histórica.
- Los resultados muestran asociaciones, no causalidad.
- Se comparan canciones con distinta antigüedad.
 
## 📊 Dashboard

Cuadro de mando en Power BI con la tasa de entrada por género, el perfil de audio, la duración y el ranking de canciones y artistas.

![Dashboard](DASHBOARD/Dashboard.png)

## 📥 Archivo de Power BI

Por el límite de 25 MB por archivo de GitHub, el archivo de Power BI (`Proyecto_final.pbix`, ~107 MB) está en la sección de Releases:

👉 [Descargar Proyecto_final.pbix](https://github.com/RubenPerez00/Proyecto-Final-The-Power-Data-Analytics/releases/download/Proyecto_Final/Proyecto_final.pbix)

El resto del proyecto (datasets, notebooks e informe) está en las carpetas de este repositorio.
 
 
## 🚀 Próximos pasos
 
Ampliar el cruce con más fuentes, usar la popularidad en la fecha de entrada y modelar la probabilidad de entrada con regresión logística.

## 🧩 Dificultades del proyecto

Este proyecto me ha costado bastante, sobre todo por dos motivos:

- **Encontrar dos datasets que se pudieran combinar.** No fue fácil dar con dos fuentes que compartieran algo con lo que unirlas. Al final elegí Spotify y el Billboard Hot 100, pero me di cuenta de que muchas canciones no se solapan: solo se pudo analizar alrededor de un 10 % de las canciones del Billboard (2.971 de 29.681), porque el catálogo de Spotify es una muestra y no incluye todas.
- **Problemas al hacer el merge.** Como no hay un identificador común, la unión se hace por título y artista, y al principio no tuve en cuenta las colaboraciones. Todas las canciones con un "feat." o algo parecido en el artista se quedaban fuera si no coincidían exactamente con el nombre del artista original. Lo resolví normalizando los textos y haciendo la unión en dos pasadas: primero por el artista completo y después por el primer artista.

Aun así, el resultado cumple el objetivo, aunque las conclusiones se refieren solo a esa parte de las canciones que sí se pudieron emparejar.

## 👤 Autor
 
Rubén Pérez Fernández
