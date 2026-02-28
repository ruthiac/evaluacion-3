Alojamientos en Atenas

Descripción del Proyecto

Este proyecto realiza un Análisis Exploratorio de Datos (EDA) sobre un conjunto de alojamientos en Atenas, con el objetivo de comprender la distribución de precios, disponibilidad, tipos de alojamiento y diferencias entre barrios, relación entre precio y valoración. Se busca responder preguntas clave sobre los patrones de precios, la relación entre precio y valoración, y la existencia de valores atípicos.

Dataset contiene columnas principales utilizadas en el análisis las cuales tienen su descripción:

id – ID único del alojamiento

host_id – ID del anfitrión

neighbourhood – Barrio del alojamiento

latitude / longitude – Coordenadas

room_type – Tipo de alojamiento (entire home/apt, private room, etc.)

price – Precio por noche

minimum_nights – Estancia mínima

number_of_reviews – Número total de reseñas

last_review – Fecha de la última reseña

reviews_per_month – Reseñas por mes

calculated_host_listings_count – Número de propiedades por anfitrión

availability_365 – Disponibilidad anual

number_of_reviews_ltm – Número de reseñas últimos 12 meses


Se analizaron varias preguntas para poder hacer la limpieza, transformacion y poder visualizar los datos obtenidos, lo cual permitio obtener interpretaciones significativas como por ejemplo algunos barrios presentan precios mucho más altos y se correspone con zonas de lujo, zonas céntricas y otros precio mas bajos como zonas residenciales o menos turísticas. En otros casos no pudimos ver que haya relacion con las variables como por ejemplo reseñas y precio.

Luego de hacer EDA de manera general me cruce que la limpieza y transformacion de price no era adecuada y lo tuve que volver hacer porque me daba inf. Antes aparecían inf debido a precios cero; se filtraron precios inválidos para obtener resultados reales. 
Se usó el método IQR para identificar outliers en la mayoria de los casos para poder visualizar mejor el grafico de Boxplot. Concluimos que los precios extremos pueden corresponder a: Alojamientos de lujo o muy grandes, Promociones o precios temporales, Errores en la carga de datos, Distribución de la disponibilidad anual.

En uno de los Histogramas vimos cómo varía la disponibilidad (availability_365).
Se implementaron gráficos multicolor por rango de disponibilidad para una visualización más clara.

Analisis:

-Metodología: Limpieza de datos,.Eliminación de precios cero o negativos. Normalización de columnas categóricas (room_type, neighbourhood) a minúsculas y sin espacios. Corrección de errores tipográficos y unificación de categorías

-Análisis estadístico: Cálculo de media, mediana y desviación estándar. Identificación de valores atípicos mediante IQR. Agrupaciones por room_type y neighbourhood

-Visualizaciones: Boxplots: distribución de precios por tipo y barrio. Histogramas: disponibilidad anual y precios.     --Gráficos de barras: mejor relación precio-valoración por tipo de alojamiento.
--Histogramas: distribución de disponibilidad anual y precios
--Gráficos de barras: mejor relación precio-valoración por tipo de alojamiento

Conclusiones:

Los precios extremos afectan la media, por lo que la mediana es más representativa del precio típico.

La dispersión de precios depende del tipo de alojamiento y del barrio.

La relación precio-valoración permite identificar alojamientos que ofrecen mejor valor por euro.

Los outliers y la disponibilidad aportan información relevante sobre alojamientos premium, promociones y posibles errores de datos.

