# **2. Objetivos**

## **2.1 Objetivo general**

Diseñar y desarrollar un dashboard interactivo que permita visualizar y analizar la interacción entre las variables operativas y comerciales de los medidores de acueducto a partir de la información registrada en la tabla historico, con la implementación de un modelo de Machine Learning de clasificación binaria que facilite la identificación de patrones asociados al desgaste metrológico y contribuya a la toma de decisiones oportuna sobre si un medidor debe ser reemplazado antes de presentar un fallo total en la ciudad de Barranquilla.

## **2.2 Objetivos específicos**

1. Describir la estructura general de la tabla promedio_consumo: Identificar los tipos de datos, cantidad de registros y la completitud de la información 
técnica, operativa y comercial de la base de usuarios actuales en la ciudad de Barranquilla.

2. Evaluar el desbalance de la variable respuesta: Determinar la proporción real entre los medidores activos que actualmente requieren cambio ("Sí") frente 
a los que se mantienen en condiciones óptimas de operación ("No"), con el fin de mitigar sesgos en el entrenamiento del modelo.

3. Analizar la distribución del promedio de metros cúbicos y variables cuantitativas: Utilizar estadísticas descriptivas y visualizaciones para entender el 
comportamiento del promedio de consumo facturado (calculado desde 2021), la "Lectura Acumulada" y la "Edad del Medidor".

4. Identificar patrones comerciales y operativos asociados al deterioro: Comparar las características físicas y tecnológicas de los equipos actuales 
(tecnología, diámetro y marca) en relación con sus tendencias de consumo promedio para descubrir qué factores aceleran la necesidad de sustitución del medidor.

5. Detectar correlaciones y dependencias entre variables: Evaluar las relaciones existentes entre el promedio de m³ facturados desde 2021, las "Observaciones 
del Lector" y las especificaciones del equipo, generando conclusiones clave para la selección de variables del modelo predictivo.

