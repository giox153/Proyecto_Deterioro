# **3. Metodología**

El presente estudio se desarrolla bajo un enfoque cuantitativo, pues se trabaja con variables numéricas, métricas de consumo y estadísticas operativas, de alcance descriptivo-correlacional, ya que se busca describir el estado actual de los equipos y evaluar cómo se relacionan estas variables operativas y comerciales con la necesidad de sustitución. Esto tiene como fin la identificación de patrones de desgaste y la predicción oportuna del fallo total en los medidores de acueducto de la ciudad de Barranquilla. La metodología se estructura en las siguientes fases técnicas:

## **3.1 Tratamiento Estadístico y Pruebas No Paramétricas**

Dado que las variables cuantitativas del conjunto de datos, tales como la "Edad del Medidor", la "Lectura Acumulada" y el promedio de metros cúbicos facturados desde 2021, suelen presentar distribuciones asimétricas, una alta presencia de valores atípicos (debido a consumos atípicos de grandes clientes o predios desocupados) y un marcado desbalance de clases (donde la cantidad de medidores operativos supera a los que requieren cambio inmediato), se realizarán pruebas no paramétricas para mayor robustez.

En consecuencia, se aplicará la prueba no paramétrica de U de Mann-Whitney. Esta prueba permite comparar las medianas de las distribuciones de consumo y edad entre el grupo de medidores que requieren reemplazo ("Sí") y los que no ("No"), sin asumir una distribución normal, garantizando la validez estadística de las comparaciones realizadas en el Análisis Exploratorio de Datos (EDA).

Por otro lado, para evaluar la capacidad discriminativa de las variables continuas con respecto a la decisión de sustitución, se calculará el coeficiente de correlación biserial puntual (RBC). Este coeficiente permite cuantificar la relación entre una variable numérica (ej. promedio de m³ consumidos) y una variable binaria (la variable respuesta de cambio de medidor: 0 = No cambiar, 1 = Sí cambiar). Valores de RBC cercanos a $\pm1$ indican que la variable separa claramente ambos grupos, mientras que valores cercanos a 0 indican un fuerte solapamiento y poca capacidad discriminativa, empleando la siguiente escala de evaluación:

Rango de RBC (Valor Absoluto)         -- Capacidad Discriminante

$\lvert RBC \rvert > 0.5$             -- Alta capacidad discriminante

$0.3 \le \lvert RBC \rvert \le 0.5$   -- Capacidad discriminante moderada

$\lvert RBC \rvert < 0.3$             -- Baja capacidad discriminante


## **3.2 Análisis de Solapamiento**

Un componente importante a definir en el análisis del parque de medidores es el solapamiento de clases. Este fenómeno ocurre cuando los valores de una variable predictora (por ejemplo, tener una "Edad del Medidor" de 5 años o un consumo promedio de 15 m³) se mezclan o coinciden tanto en el grupo de medidores que fallaron como en el grupo de los que siguen funcionando óptimamente.

Identificación: Se analiza y visualiza mediante diagramas de densidad y diagramas de caja (boxplots). Un alto solapamiento indica que la variable por sí sola no permite distinguir si el medidor debe cambiarse o no, debido a que ambos grupos comparten comportamientos muy similares. Por el contrario, un bajo solapamiento señala un alto poder predictivo de la variable.

Justificación: Analizar el solapamiento es crucial para entender por qué ciertas variables comerciales o técnicas pueden carecer de fuerza predictiva individual y comprender por qué los modelos de clasificación podrían presentar errores (falsos positivos o falsos negativos) en zonas críticas de la distribución donde ambos estados del medidor comparten características idénticas.

## **3.3 Análisis Multivariado y Control de Multicolinealidad**

Para asegurar la estabilidad, interpretabilidad y correcto desempeño del modelo predictivo (inicialmente planteado mediante una regresión logística), se analizarán los siguientes componentes:

1. Matrices de Correlación: Para identificar relaciones lineales y dependencias directas entre las variables numéricas del sistema (por 
ejemplo, la relación natural entre la "Lectura Acumulada" y la "Edad del Medidor").

2. Factor de Inflación de la Varianza (VIF): Utilizado para detectar problemas de multicolinealidad. Esto permitirá descartar variables 
redundantes (como un fuerte solapamiento entre el "Último Consumo Facturado" mensual y el "Promedio de Consumo desde 2021"), optimizando 
la eficiencia computacional y la precisión del modelo base.

## **3.4 Fases del Procesamiento**

El flujo de trabajo técnico sigue el estándar metodológico de la ciencia de datos:

1. Preprocesamiento: Verificación de la integridad de la tabla historico, ejecutando la revisión de valores faltantes (especialmente en campos abiertos como "Observación del Lector"), registros duplicados por cuenta de cliente y consistencia en los tipos de datos. Adicionalmente, se aplicarán transformaciones matemáticas (como el logaritmo natural) en las variables de consumo y lectura acumulada dentro de las visualizaciones para facilitar la interpretación de datos altamente sesgados.

2. Análisis Exploratorio (EDA): Realización de análisis univariado y bivariado cruzando las variables predictoras contra la variable respuesta (Cambio de medidor: Sí/No), evaluando el impacto de la "Tecnología", "Diámetro" y "Marca" en la durabilidad del equipo. Se incluye el análisis multivariado y control de multicolinealidad descrito anteriormente.

3. Evaluación del Desbalance: Análisis de la proporción de la clase minoritaria (medidores que efectivamente requieren sustitución) para contextualizar y seleccionar correctamente las métricas de desempeño del modelo (como F1-Score o AUC-ROC en lugar del Accuracy simple).

4. Modelado Base: Implementación de un modelo de regresión logística para establecer un punto de referencia (baseline) en la predicción binaria del deterioro de medidores.

## **3.5 Herramientas Tecnológicas**

El análisis, procesamiento y modelado se ejecutan utilizando el lenguaje de programación Python, apoyado en un ecosistema de librerías especializadas:

1. pandas y numpy: Para la manipulación, limpieza, filtrado y transformación de la estructura de datos de la tabla historico.

2. scipy.stats y pingouin: Para la ejecución robusta de las pruebas estadísticas de U de Mann-Whitney y los cálculos del coeficiente de correlación biserial puntual (RBC).

3. matplotlib, seaborn y plotly: Para la construcción de la línea gráfica del proyecto, generando diagramas de caja, curvas de densidad y gráficos interactivos que permitan entender visualmente el comportamiento de los medidores.

4. statsmodels: Para el cálculo del Factor de Inflación de la Varianza (VIF) y el control de la multicolinealidad en el modelado.

5. warnings: Para el control y gestión de alertas del sistema, garantizando un flujo de ejecución limpio durante el procesamiento de los datos.

