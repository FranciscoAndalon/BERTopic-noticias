# BERTopic con noticias en español

## Archivos

- `datos/muestra_noticias.csv`: las 1,500 noticias analizadas, sus identificadores originales y longitudes.
- `datos/prensa_original.csv`: descarga del corpus de 10,000 noticias.
- `resultados/`: tablas de limpieza, comparación, tópicos, asignaciones y ejemplos.
- `figuras/`: histograma, barras de términos y jerarquía de tópicos.

La fuente es [Prensa chilena de Bastián Olea](https://github.com/bastianolea/prensa_chile). El encoder es [`intfloat/multilingual-e5-small`](https://huggingface.co/intfloat/multilingual-e5-small).