# **6. Análisis Exploratorio de Datos (EDA)**

## **6.1 Análisis univariado**

def resumen(variable):
    return {
        "mean": variable.mean(),
        "sd": variable.std(),
        "median": variable.median(),
        "IQR": variable.quantile(0.75) - variable.quantile(0.25),
        "min": variable.min(),
        "max": variable.max(),
        "Q1": variable.quantile(0.25),
        "Q3": variable.quantile(0.75),
    }

### **6.1.1 Variable prioridad_cambio**

frecuencia = df['prioridad_cambio'].value_counts().sort_index()
proporciones = df['prioridad_cambio'].value_counts(normalize=True).sort_index() * 100
#combinar en dataframe
df_plot = pd.DataFrame({
    "Tipo": ["No cambiar", "Cambiar"],
    "Frecuencia": frecuencia.values,
    "Proporcion": proporciones.values
})


fig = px.bar(
    df_plot,
    x="Tipo",
    y="Frecuencia",
    color="Tipo",
    color_discrete_sequence=["#1f77b4", "#1f77b4"],
    text=df_plot.apply(lambda x: f"{x['Frecuencia']:,}<br>{x['Proporcion']:.2f}%", axis=1),
)


fig.update_traces(
    textposition="outside",
    hovertemplate="<b>%{x}</b><br>Cantidad: %{y:,}<br>%{text}<extra></extra>"
)

fig.update_layout(
    title="Distribución de prioridades: cambiar vs no cambiar",
    xaxis_title="Tipo de prioridad",
    yaxis_title="Número de cambios",
    plot_bgcolor="white",
    yaxis=dict(gridcolor="lightgrey"),
    showlegend=False
)

display(HTML(fig.to_html(include_plotlyjs="cdn", full_html=False)))

**Análisis de Desbalance de la Variable Respuesta**

Se observa un desbalance severo en la variable respuesta prioridad_cambio. Con un universo total de *397,716 medidores evaluados*, la distribución de las clases se comporta de la siguiente manera:

**Clase 0 (Estado Normal):** Un total de 49,101 registros (12.35%) corresponden a medidores que operan bajo parámetros estandarizados y no requieren una intervención inmediata.

**Clase 1 (Prioridad de Cambio):** Un total de 348,615 registros (87.65%) corresponden a dispositivos catalogados bajo prioridad de cambio debido a alertas críticas de submedición, obsolescencia o frenado físico.

### **6.1.2 Variables Numéricas Críticas (Edad y Deterioro)**

# Histograma Interactivo para la Edad del Medidor
fig_edad = px.histogram(df, x="Edad del Medidor", 
                         marginal="box", 
                         title="Distribución de la Edad del Medidor",
                         labels={"Edad del Medidor": "Antigüedad (Años)", "count": "Cantidad de Medidores"},
                         color_discrete_sequence=['#1f77b4'])
fig_edad.update_layout(template="plotly_white")
fig_edad.show()

# Histograma Interactivo para el Deterioro del Consumo
fig_deterioro = px.histogram(df, x="Deterioro del Consumo", 
                              marginal="box", 
                              title="Distribución del Deterioro del Consumo",
                              labels={"Deterioro del Consumo": "Porcentaje o Índice de Caída", "count": "Cantidad de Registros"},
                              color_discrete_sequence=['#ff7f0e'])
fig_deterioro.update_layout(template="plotly_white")
fig_deterioro.show()

### **6.1.3 Variables Categóricas Críticas (Tecnología y Método Facturado)**

# Conteo de Tecnología de Medidores
df_tec = df['Tecnologia'].value_counts().reset_index()
fig_tec = px.bar(df_tec, x='count', y='Tecnologia', 
                 orientation='h',
                 title="Frecuencia por Tecnología de Medidores",
                 labels={'count': 'Cantidad de Medidores', 'Tecnologia': 'Tipo de Tecnología'},
                 color='Tecnologia', color_discrete_sequence=['#ff7f0e'])
fig_tec.update_layout(template="plotly_white", showlegend=False)
fig_tec.show()

# Conteo de Tecnología de Medidores
df_tec = df['Ultimo Metodo Facturado'].value_counts().reset_index()
fig_tec = px.bar(df_tec, x='count', y='Ultimo Metodo Facturado', 
                 orientation='h',
                 title="Frecuencia por Último Método de Facturación",
                 labels={'count': 'Cantidad de Medidores', 'Ultimo Metodo Facturado': 'Tipo de Método'},
                 color='Ultimo Metodo Facturado', color_discrete_sequence=['#1f77b4'])
fig_tec.update_layout(template="plotly_white", showlegend=False)
fig_tec.show()

## **6.2 Análisis Bivariado (Cruces vs. Variable Respuesta)**

### **6.2.1 Edad del Medidor vs. Prioridad de Cambio (Validación de Obsolescencia)**

# 1. Aseguramos que la edad sea numérica (ya sabemos que es int64, pero esto limpia cualquier anomalía)
df['Edad del Medidor'] = pd.to_numeric(df['Edad del Medidor'], errors='coerce')

# 2. Forzamos a que prioridad_cambio sea de tipo entero para evitar problemas de mapeo
df['prioridad_cambio'] = pd.to_numeric(df['prioridad_cambio'], errors='coerce').fillna(-1).astype(int)

# 3. Mapeamos las etiquetas usando un diccionario seguro
df['prioridad_label'] = df['prioridad_cambio'].map({0: 'No cambiar (0)', 1: 'Cambiar (1)'})

# 4. Filtramos el DataFrame para excluir filas que no tengan un mapeo válido (para que no pasen NaN a Plotly)
df_clean = df[df['prioridad_label'].isin(['No cambiar (0)', 'Cambiar (1)'])].copy()

# 5. Volvemos a limpiar cualquier fila donde la Edad haya quedado vacía
df_clean = df_clean.dropna(subset=['Edad del Medidor'])

# 6. Dibujamos el Boxplot interactivo
fig_box_edad = px.box(df_clean, 
                      x="prioridad_label", 
                      y="Edad del Medidor",
                      color="prioridad_label",
                      title="Análisis Compartivo: Edad del Medidor según Estado de Prioridad",
                      labels={"prioridad_label": "Estado del Activo", "Edad del Medidor": "Antigüedad (Años)"},
                      color_discrete_map={'No cambiar (0)': '#2ca02c', 'Cambiar (1)': '#d62728'})

# Ajuste extra para asegurar que el eje Y se escale automáticamente y se muestre limpio
fig_box_edad.update_layout(
    template="plotly_white", 
    showlegend=False,
    yaxis=dict(autorange=True, title="Antigüedad (Años)")
)

fig_box_edad.show()

### **6.2.2 Deterioro del Consumo vs. Prioridad de Cambio (Validación de Submedición)**

fig_box_det = px.box(df, x="prioridad_label", y="Deterioro del Consumo",
                     color="prioridad_label",
                     title="Análisis Comparativo: Deterioro del Consumo según Estado de Prioridad",
                     labels={"prioridad_label": "Estado del Activo", "Deterioro del Consumo": "Variación del Consumo"},
                     color_discrete_map={'Normal (0)': '#2ca02c', 'Prioridad de Cambio (1)': '#d62728'})
fig_box_det.update_layout(template="plotly_white", showlegend=False)
fig_box_det.show()

### **6.2.3 Tecnología vs. Prioridad de Cambio (Gráfico Apilado al 100%)**

# Calculamos las proporciones cruzadas
df_cross = pd.crosstab(df['Tecnologia'], df['prioridad_label'], normalize='index').reset_index()
# Despivotamos para Plotly
df_cross_melt = df_cross.melt(id_vars='Tecnologia', value_name='Proporción')

fig_stack = px.bar(df_cross_melt, x='Tecnologia', y='Proporción', color='prioridad_label',
                   title="Proporción del Estado de Prioridad según la Tecnología del Medidor",
                   labels={'Proporción': 'Porcentaje (0.0 a 1.0)', 'Tecnologia': 'Tecnología'},
                   color_discrete_map={'Normal (0)': '#2ca02c', 'Prioridad de Cambio (1)': '#d62728'})
fig_stack.update_layout(template="plotly_white", barmode='stack')
fig_stack.show()

## **6.3 Análisis Multivariado y Correlación**

### **6.3.1 Matriz de Correlación Numérica Interactiva**

# Seleccionamos las columnas numéricas clave
columnas_num = ['Edad del Medidor', 'Deterioro del Consumo', 'Ultimo Consumo Facturado', 'Promedio de Consumo Real', 'prioridad_cambio']
corr_matrix = df[columnas_num].corr()

fig_heat = px.imshow(corr_matrix,
                     text_auto='.2f', # Muestra el valor con dos decimales dentro del cuadro
                     aspect="auto",
                     title="Matriz de Correlación Interactiva (Pearson)",
                     color_continuous_scale='RdBu_r', # Escala de Azul (positivo) a Rojo (negativo)
                     labels=dict(color="Coeficiente"))
fig_heat.show()

### **6.3.2 Simulación de Mapa Geográfico (Scatter Espacial)**

# 1. Aseguramos la limpieza previa de etiquetas
df['prioridad_cambio'] = pd.to_numeric(df['prioridad_cambio'], errors='coerce').fillna(0).astype(int)
df['prioridad_label'] = df['prioridad_cambio'].map({0: 'No cambiar (0)', 1: 'Cambiar (1)'})

# 2. Calculamos las proporciones de cambio agrupadas por Barrio
df_barrio = pd.crosstab(df['Barrio'], df['prioridad_label'], normalize='index').reset_index()

# Multiplicamos por 100 para tener el valor en porcentaje real de criticidad
df_barrio['Porcentaje_Critico'] = df_barrio['Cambiar (1)'] * 100

# 3. Contamos cuántos medidores totales tiene cada barrio para evitar mostrar 
# barrios con 1 solo medidor que distorsionen el porcentaje (opcional pero muy técnico)
conteo_medidores = df['Barrio'].value_counts().reset_index()
conteo_medidores.columns = ['Barrio', 'Total_Medidores']

# Unimos las tablas
df_barrio = df_barrio.merge(conteo_medidores, on='Barrio')

# Filtramos para quedarnos con barrios que tengan una muestra representativa (ej. más de 50 medidores)
df_barrio_filtrado = df_barrio[df_barrio['Total_Medidores'] > 50].copy()

# 4. Seleccionamos el Top 20 de barrios con mayor porcentaje de medidores a cambiar
top_barrios = df_barrio_filtrado.sort_values(by='Porcentaje_Critico', ascending=False).head(20)

# Ordenamos de menor a mayor para que en el gráfico horizontal el peor quede arriba
top_barrios = top_barrios.sort_values(by='Porcentaje_Critico', ascending=True)

# 5. Creamos el gráfico de barras horizontales interactivo con Plotly
fig_barrios = px.bar(
    top_barrios, 
    x='Porcentaje_Critico', 
    y='Barrio',
    orientation='h',
    title="Top 20 Barrios con Mayor Índice de Criticidad (Prioridad de Cambio)",
    labels={'Porcentaje_Critico': 'Medidores en Prioridad de Cambio (%)', 'Barrio': 'Barrio'},
    color='Porcentaje_Critico',
    color_continuous_scale='Oranges', # Escala de naranjas a rojos para denotar riesgo
    text_auto='.1f' # Muestra el porcentaje exacto al final de cada barra
)

fig_barrios.update_layout(
    template="plotly_white",
    xaxis=dict(ticksuffix="%"),
    height=700,
    showlegend=False
)

fig_barrios.show()

