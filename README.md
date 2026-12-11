# Análisis de Producción, Calidad y Predicción de Riesgo de Scrap — Planta Juárez

Proyecto integral de **Análisis de Datos**, **Business Intelligence (Power BI)** y **Machine Learning (Python / scikit-learn)** aplicado a operaciones de manufactura en Planta Juárez.

## Resumen Ejecutivo
A partir de un conjunto de **3,500 registros** operativos, el análisis consolida **1,092,518 piezas producidas** y **32,020 piezas de scrap** (~2.93 % de rechazo general), complementado con un tablero interactivo en la nube y un modelo predictivo para anticipar corridas con alto riesgo de scrap.

## Hallazgos Operativos Clave
- **Focos principales de scrap:** el turno **`3ro_Noche`** (**12,806 piezas**) y la línea **`Fusibles_B`** (**12,135 piezas**) concentran los mayores volúmenes de rechazo.
- **Defectos críticos:** **`Dimension_Fuera_Rango`** (**7,823 piezas**) y **`Componente_Faltante`** (**7,215 piezas**) lideran el impacto por tipo de defecto, seguidos por fallas de soldadura.
- **Factores predictivos (`RandomForestClassifier`):** el modelo alcanzó un **ROC AUC de 0.855** y **81 % de accuracy** para detectar registros de alto riesgo de scrap, destacando **`Motivo_Paro_Falta_Material_Almacen`**, el turno y el tiempo muerto como variables de mayor peso.

## Entregables en Este Repositorio
- **`Analisis_Calidad_Scrap_Juarez.ipynb`**: Cuaderno de Google Colab con limpieza/preparación, análisis exploratorio, entrenamiento del modelo predictivo, importancia de variables y ranking de riesgo.
- **`dashboard_portafolio_juarez.png`**: Panel visual con 4 gráficas clave (scrap por línea, scrap por turno, Pareto de defectos reales y top variables predictoras).
- **`producción_calidad_limpio.csv`** y **`producción_calidad_juárez.csv`**: Conjuntos de datos utilizados para el análisis y modelado.
- **Power BI (`Produccion_Calidad_Juarez`)**: Tablero interactivo publicado con tarjetas de KPIs, segmentadores por turno y línea, producción por turno y defectos de scrap.
