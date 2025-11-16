**Predicción de Calidad del Vino con PySpark (Resumen)**

Este proyecto construye un modelo de Regresión Logística en PySpark para predecir si un vino es bueno (≥7) o malo (<7) utilizando datos fisicoquímicos de los datasets Wine Quality Red y White.

** Objetivo**

Clasificar la calidad del vino y conocer qué variables químicas influyen más en dicha calidad.

**Datos**

Características analizadas:

acidez fija

acidez volátil

ácido cítrico

azúcar residual

cloruros

dióxido de azufre libre

dióxido de azufre total

densidad

pH

sulfatos

alcohol
**
Etiqueta:**

1 = vino bueno

0 = vino malo/regular

Metodología 

Preparación de datos

Union de datasets

Binarización de la calidad

Escalado de variables

Entrenamiento de la regresión logística

Evaluación del modelo

Análisis de coeficientes

 
 **Resultados Principales**
 
✔ Métricas del modelo

AUC: 0.820

Accuracy: 0.823

Precision: 0.798

Recall: 0.823

F1 Score: 0.791

✔ Variables con mayor efecto positivo en la calidad

azúcar residual

alcohol

acidez fija

✔ Variables con impacto negativo

densidad

acidez volátil

dióxido de azufre total

**Conclusión breve**

El dataset contiene mayormente vinos de calidad baja, pero el modelo logra un desempeño sólido (AUC 0.82).
Las características químicas muestran relaciones claras con la calidad, especialmente alcohol, azúcar y acidez.

 Autor

Montserrat Zaragoza Carrillo
