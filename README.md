# insightreach-market-segmentation
Objetivo de este proyecto es analizar el mercado gastronómico de Miami utilizando datos de clientes internos y enriqueciéndolos con la API de Yelp para generar estrategias de marketing basadas en datos

#### **Proyecto Integrador: Optimización de Segmentación -InsightReach**

##### 

##### **Descripción**

Este objetivo de este proyecto es analizar el mercado gastronómico de Miami utilizando datos de clientes internos y enriqueciéndolos con la API de Yelp para generar estrategias de marketing basadas en datos.



##### **Tecnologías**

Lenguaje: Python

Librerías: Pandas, Numpy, Matplotlib, Seaborn

API: Yelp API

Entorno: Google Colab/ Jupyter Notebook

##### 

##### Estructura del Proyecto

**- Avance\_EDA.ypynb:** Limpieza y análisis exploratorio de la base de datos de clientes.



1. **Duplicados:** Ausencia de registros duplicados en el dataset original

2. **Tratamiento de valores imposibles en \*\*edad\*\***: Identificación de valores inverosímiles (-5 y 300) en la variable edad, los cuales fueron tratados mediante análisis de máximos y mínimos. Se aplico una  máscara con np.where para convertir cualquier valor fuera del rango \[0,100] en NaN. Posteriormente, se imputaron estos nulos con la mediana para estabilizar la distribución y se realizó el casteo pasándolo a entero (int)

3. N**egativos en columna \*\*frecuencia\_visita\*:** Se detectaron 1547 registros con valores negativos en la columna mencionada. Se corrigieron reemplazándolos con la media aritmética para mantener consistencia estadística.

4. **Valores nulos en \*\*preferencias\_alimenticias\*\*:** Se optó por imputar los 103 valores faltantes con la etiqueta 'Desconocido'. Esta decisión evita el sesgo que produciría usar la moda para no asumir preferencias sin datos reales.

5. **Columnas \*\*telefono\_contacto\*\* y \*\*correo\_electrónico\*\*:** Presentan aproximadamente un 50% de nulos. Se decidió mantenerlos ya que no son relevantes para el análisis. Sin embargo representa una limitación en el caso que se necesite realizar campañas de marketing personalizadas.





**-Avance\_API\_Yelp:** Enriquecimiento del dataset mediante la integración de fuentes externas y análisis de mercado.

1. **Extracción de datos:** Implementación de un bucle for para superar la restricción de 50 registros por consulta de la API de Yelp. Se incluyó la función time.sleep(1) para garantizar el cumplimiento de los límites de tasa (rate limits) de la API.

2. **Procesamiento de Estructuras Anidadas:** Uso de funciones lambda para iterar sobre los diccionarios de la columna categories y extraer el campo title. Se aplicó la función explode() para desglosar múltiples categorías por negocio, permitiendo un análisis granular del rubro.

3. **Normalización de Precios:** Transformación manual de la simbología de la API ($, $$, $$$, $$$$) hacia una escala categórica (Bajo, Medio, Alto, Muy Alto). Los valores nulos en la columna de precios se gestionaron mediante .fillna('Sin Datos') para evitar la pérdida de registros durante el análisis de distribución.

4. **Categorías y Rating:** Se generó una visualización para evaluar la relación entre la cantidad de categorías por restaurante y su impacto en el Rating, determinando si la especialización o la diversidad de rubros influye en la satisfacción del cliente.






