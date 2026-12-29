# Predicción de clics en publicidad digital (pCTR)

Trabajo práctico grupal de Herramientas de Machine Learning en Ads (UBA).

## Objetivo

Seleccionar las variables más útiles para estimar la probabilidad de que una impresión publicitaria reciba un clic (predicted click-through rate, pCTR). El objetivo no es solamente mejorar las métricas del modelo, sino determinar qué información aporta señal real y podría estar disponible al momento de mostrar un anuncio.

## Datos

El proyecto utiliza una versión adaptada del dataset [Ad Display/Click Data on Taobao.com](https://tianchi.aliyun.com/dataset/56), de Alibaba/Tianchi. La muestra contiene **1.274.462 impresiones** de mayo de 2017, con un CTR cercano al 5 %. Cada registro representa una impresión y la variable objetivo indica si recibió un clic.

La separación temporal evita utilizar observaciones posteriores para seleccionar el modelo que se evalúa:

| Conjunto | Período (2017) | Impresiones |
|---|---|---:|
| Entrenamiento | 6–10 de mayo | 778.414 |
| Validación | 11–12 de mayo | 330.705 |
| Test | 13 de mayo | 165.343 |

El archivo Parquet (42,59 MB) no está incluido en este repositorio. Puede descargarse de la [versión publicada para el trabajo práctico](https://github.com/sgduran/ads-data-course/releases/download/tp-v1/taobao-tp-v1.parquet) y guardarse junto al notebook. El material del curso identifica la licencia de los datos como [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Metodología

- **Análisis exploratorio:** cobertura, distribuciones, valores faltantes, CTR por quintiles y categorías, correlaciones, estabilidad diaria y posibles indicios de data leakage.
- **Modelado:** regresión logística a partir del baseline del curso, con preprocesamiento ajustado sobre entrenamiento. Se comparan siete variables candidatas de forma individual y en combinaciones.
- **Selección de variables:** forward selection, drop-column, permutation importance y bootstrap pareado por usuario (1.000 réplicas sobre validación).
- **Evaluación:** log loss, ROC-AUC, Average Precision, Brier score, calibración por deciles y análisis de segmentos. Se reserva el test temporal para comparar la selección final con el modelo de referencia.
- **Viabilidad en producción:** análisis de disponibilidad de las variables, cobertura, tratamiento de valores faltantes y costo de cálculo al servir el anuncio.

## Resultados

Se seleccionaron cuatro variables adicionales:

- `user_ad_affinity`: afinidad entre el usuario y la categoría del anuncio.
- `ad_quality_score`: calidad estimada del anuncio.
- `user_engagement_score`: actividad histórica del usuario.
- `device_type`: tipo de dispositivo utilizado.

La comparación final en el conjunto de test produjo los siguientes resultados:

| Métrica | Baseline | Modelo final |
|---|---:|---:|
| Log loss ↓ | 0,197338 | **0,186086** |
| ROC-AUC ↑ | 0,575533 | **0,700654** |
| Average Precision ↑ | 0,065526 | **0,122334** |

El modelo final redujo el log loss un **5,70 %** y mejoró la capacidad de ordenar las impresiones según su probabilidad de clic. La Average Precision alcanzó 1,87 veces la del baseline.

El tiempo de permanencia en la página de destino fue descartado porque solo se conoce después del clic y generaría data leakage. El puntaje de atractivo visual aportó información redundante con el puntaje de calidad del anuncio, mientras que el segmento de estilo de vida no mostró una mejora relevante.

El rendimiento observado es offline: el test abarca un único día y se desconoce la fecha exacta de generación de algunos scores de entidad. Antes de utilizar el modelo en producción es necesario comprobar que esos valores estén disponibles antes de cada impresión y evaluar su impacto mediante un experimento A/B.

## Reproducibilidad

El notebook [ad_click_prediction.ipynb](ad_click_prediction.ipynb) contiene el análisis completo, el código y los resultados de la ejecución original, incluyendo tablas y gráficos.

Para ejecutarlo con Python 3.12:

1. Descargar el archivo `taobao-tp-v1.parquet` del enlace indicado en la sección Datos y guardarlo en la raíz del repositorio, junto al notebook.
2. Instalar las dependencias: `python -m pip install -r requirements.txt`.
3. Abrir el notebook en Jupyter o VS Code, con el directorio de trabajo en la raíz del repositorio.
4. Ejecutar las celdas en orden. El entrenamiento de múltiples modelos y las réplicas de bootstrap pueden llevar tiempo.

**Herramientas:** Python, pandas, NumPy, scikit-learn, Matplotlib, PyArrow y Jupyter.

## Créditos

El proyecto se realizó en equipo en el marco del curso de Machine Learning en Ads. Se utilizó la [plantilla original del curso](https://github.com/sgduran/ads-data-course) para la preparación de datos, las variables candidatas, el baseline y las funciones iniciales de entrenamiento y evaluación. El equipo desarrolló los análisis exploratorios, los experimentos de selección, la evaluación de las alternativas y las recomendaciones de producción; también adaptó la evaluación final a las variables seleccionadas.
