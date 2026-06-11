# **5. Limpieza y preparación de datos**

**Comprobación de duplicados**

#Número de filas duplicadas
df.duplicated().sum()

Como podemos observar no hay filas duplicadas.


**Conteo de datos faltantes y porcentaje**

missing_values = df.isnull().sum()
missing_percentage =df.isnull().mean() * 100
missing_data = pd.DataFrame({
    "Valores Faltantes": missing_values,
    "Porcentaje Faltante (%)": missing_percentage
})
missing_data

df.isnull().sum().sum()

Es decir, tenemos 446.700 Na’s o datos faltantes.

**Análisis de datos atípicos**

Para el presente estudio del parque de micromedición, el análisis y tratamiento de datos atípicos (outliers) se aborda bajo una estricta perspectiva de lógica de negocio y comportamiento físico de los activos, bajo los siguientes criterios:
 - **Comportamiento del Consumo** (Ultimo Consumo Facturado y Promedio de Consumo Real): Los valores extremos en estas variables (como consumos de $0\text{ m}^3$ o registros inusualmente elevados) no se consideran errores de registro ni ruido que deba ser removido. En el contexto de micromedición, un consumo en cero continuo o una fluctuación severa es el comportamiento anómalo esperado que delata un medidor frenado, dañado o con manipulación. Eliminar estos registros sesgaría el modelo, ya que son precisamente la evidencia de la anomalía que se busca predecir.
 - **Deterioro del Consumo** (Deterioro del Consumo): Las caídas drásticas o porcentajes de deterioro significativos representan el núcleo analítico de la submedición. Estos valores "extremos" reflejan la pérdida de la capacidad de registro del medidor a lo largo del tiempo. Por ende, se conservan intactos dado que contienen el patrón matemático que el modelo de clasificación requiere para identificar la necesidad de reemplazo.
 - **Edad del Medidor** (Edad del Medidor): Se observan valores atípicos superiores en la antigüedad de los medidores (equipos con más de 15 o 20 años instalado). Estos datos corresponden a la realidad operativa del parque de medidores rezagado y no a errores de captura. Al ser la obsolescencia tecnológica un factor crítico de priorización, mantener estos valores extremos es indispensable para la precisión del modelo.
 - **Variables de Identificación y Geolocalización** (Cuenta, Latitud, Longitud): Las variables de coordenadas geográficas se validan mediante rangos espaciales para asegurar que pertenezcan a la delimitación técnica del municipio evaluado. Al tratarse de identificadores y ubicaciones reales fijas de los predios, no están sujetas a variabilidad estadística clásica de extremos.

