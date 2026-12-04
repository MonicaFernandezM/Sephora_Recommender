# Sephora Product Recommendation and Customer Insights

## Description

Este proyecto analiza productos de skincare y reseñas de clientes de Sephora para descubrir patrones de valoración y explorar cómo generar recomendaciones personalizadas.

El trabajo combina preparación de datos, análisis exploratorio, segmentación de productos y clientes, y un prototipo de recomendación. La pregunta de negocio es:

- ¿Qué patrones aparecen en el catálogo y en las reseñas?
- ¿Qué productos presentan características y valoraciones similares?
- ¿Cómo podemos sugerir productos a partir de las preferencias observadas?

> El material disponible corresponde a notebooks de análisis y un prototipo. No incluye una aplicación de dashboard interactivo desplegada.

## Tabla de Contenidos

- [Descripción](#description)
- [Instalación](#instalación)
- [Uso](#uso)
- [Dataset](#dataset)
- [Preguntas de Investigación](#preguntas-de-investigación)
- [Análisis](#análisis-realizado)
- [Resultados](#resultados)
- [Conclusiones](#conclusiones)
- [Contribución](#contribución)
- [Autor](#autor)

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone [(https://github.com/MonicaFernandezM/Sephora_Recommender/tree/main)](https://github.com/MonicaFernandezM/Sephora_Recommender.git)
   cd Sephora_Recommender
   ```

2. Crear un entorno e instalar dependencias:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # macOS/Linux
   # .venv\Scripts\activate  # Windows
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Colocar los CSV de entrada en la ruta esperada por los notebooks y abrir Jupyter:

   ```bash
   jupyter notebook
   ```

> Los nombres exactos de los notebooks no aparecen en los fragmentos compartidos. Ejecuta primero el análisis de productos, después el de reseñas y finalmente el de segmentación/recomendación, porque las últimas fases utilizan archivos generados en las anteriores.

## Uso

- Ejecutar los notebooks en orden para limpiar y preparar el catálogo y las reseñas.
- Revisar los gráficos de distribución, categorías y grupos de productos.
- Explorar la segmentación de clientes y los resultados de recomendación.
- Probar el ejemplo de nuevo usuario modificando sus características de piel.

El prototipo utiliza características como el tipo de piel y los patrones de valoración para explorar recomendaciones. Los resultados deben interpretarse como una demostración analítica y no como consejo dermatológico.

## Dataset

El análisis utiliza un catálogo de productos y varios archivos de reseñas. En el código aparecen estos archivos de entrada:

- `product_info.csv`
- `reviews_0-250.csv`
- `reviews_250-500.csv`
- `reviews_500-750.csv`
- `reviews_750-1250.csv`
- `reviews_1250-end.csv`

El origen y la licencia de los datos deben documentarse según la fuente original utilizada. Los fragmentos facilitados no incluyen esa información ni los CSV, por lo que conviene añadirla antes de publicar el repositorio.

Variables utilizadas a lo largo del análisis:

- Productos: rating, número de reseñas, precio, categorías, etiquetas y atributos del producto.
- Reseñas: rating, indicador de recomendación, votos de utilidad, fecha, perfil de piel, producto y autor.
- Recomendación: historial de valoraciones usuario-producto, clúster de producto y características agregadas de clientes.

Los notebooks generan estos archivos intermedios:

- `products_final.csv`
- `products_recommended.csv`
- `reviews_final.csv`

## Preguntas de Investigación

- ¿Cómo se distribuyen los productos de skincare por categoría y precio?
- ¿Qué productos tienen mejores valoraciones y suficiente volumen de reseñas?
- ¿Se pueden identificar grupos de productos con características parecidas?
- ¿Qué patrones de valoración aparecen entre clientes con varias reseñas?
- ¿Puede la similitud entre clientes ayudar a sugerir productos no valorados?

## Análisis realizado

El proyecto incluye:

- Unión y limpieza de los datos de productos y reseñas.
- Revisión de duplicados, nulos, categorías y formatos.
- Normalización de algunas etiquetas y creación de variables binarias a partir de atributos del catálogo.
- Filtrado del catálogo para centrarse en productos de skincare.
- Agrupación de productos con K-Means, con variables escaladas y reducción de dimensionalidad mediante PCA.
- Exploración del número de grupos con método del codo y Silhouette Score.
- Agregación de reseñas por cliente y segmentación exploratoria de usuarios.
- Búsqueda de vecinos mediante distancia coseno sobre una matriz usuario-producto.
- Generación de una lista de productos candidatos a partir de vecinos y grupos de productos.

## Resultados

##### Volumen analizado

En las salidas del notebook se observan estas cifras después de los filtros documentados:

- Catálogo original: **8.494 productos**.
- Catálogo de skincare preparado: **2.383 productos**.
- Productos incluidos en la tabla de recomendación por su rating: **1.848**.
- Reseñas conservadas para el análisis de clientes: **219.106**.
- Autores con al menos tres reseñas: **44.494**.

##### Segmentación de productos

El notebook crea **21 grupos** de productos con K-Means sobre variables transformadas y componentes PCA. Para esa configuración informa un Silhouette Score de **0,617**.

Esta métrica describe la separación de los grupos dentro de las variables utilizadas. No mide directamente si los productos agrupados son útiles para el negocio o si las recomendaciones satisfacen a los clientes.

##### Recomendaciones de ejemplo

El material compartido muestra una ejecución para un nuevo perfil con tipo de piel `oily` y tono `dark`. El prototipo devuelve diez productos ordenados por rating. Es una demostración del flujo; no constituye una evaluación con usuarios ni una recomendación dermatológica validada.

##### Insight clave

La utilidad del sistema depende de algo más que agrupar productos: requiere datos fiables, una estrategia razonable para personas nuevas y una evaluación que compruebe si las recomendaciones recuperan productos relevantes.

## Conclusiones

- La limpieza y transformación de datos permiten unir el catálogo con las reseñas y preparar variables para análisis posteriores.
- El clustering ofrece una forma exploratoria de organizar productos y perfiles, pero cada grupo necesita interpretación antes de convertirlo en una decisión de negocio.
- La búsqueda de usuarios similares permite construir un prototipo de recomendación basado en reseñas existentes.
- El Silhouette Score mide separación geométrica de clústeres; no sustituye una evaluación de calidad de las recomendaciones.
- Antes de presentar el recomendador como reproducible, hay que corregir una celda compartida que llama `knn_classifier_user.fit(X, y)` aunque `X` e `y` no están definidos en ese punto. También conviene revisar las referencias a `knn_classifier` y `knn_classifier_user`.
- El código rellena valoraciones ausentes con cero en la matriz usuario-producto. Para un usuario nuevo, una fila de ceros no contiene preferencias y necesita una estrategia de inicio adecuada.


## Contribución

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama (`git checkout -b feature/mejora`).
3. Realiza los cambios y crea un commit (`git commit -m 'Añadir mejora'`).
4. Abre un Pull Request.
