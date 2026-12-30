# Optimización Logística y Rentabilidad en Cadena de Suministro Global

Proyecto integral de Business Analytics (Reto 9) orientado a diagnosticar los cuellos de botella operativos, predecir el riesgo de retraso en las entregas mediante Machine Learning y segmentar la cartera de clientes para optimizar el margen neto de una red de distribución internacional.

**Autora:** Eva Plana  
**Stack Tecnológico:** Python (Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn), Jupyter Notebooks, VS Code, Power BI Desktop

---

## 1. Contexto y Problemática de Negocio

El análisis abarca **180.519 registros de pedidos** distribuidos en cinco mercados globales (*Europe, USCA, Pacific Asia, LATAM, Africa*) con un volumen de facturación de **\$36,78M** y un beneficio neto de **\$3,97M** (margen global del **10,78 %**).

La auditoría inicial identificó tres áreas críticas de mejora operativa y financiera:
* **Incumplimiento de plazos de entrega (OTD):** El **54,83 %** de los pedidos se entregan con retraso respecto al plazo programado (tasa *On-Time Delivery* del 45,17 %).
* **Erosión de márgenes:** El **18,71 %** de las órdenes registradas presentan rentabilidad negativa.
* **Riesgo operativo y fraude:** El **4,30 %** del volumen total corresponde a pedidos cancelados (2,05 %) o bloqueados por sospecha de fraude (2,25 %).

---

## 2. Arquitectura del Repositorio

```text
Proyecto_BA_Reto9_EvaPlana/
├── data/               # Datasets originales, limpios y enriquecidos (excluidos en .gitignore si superan límite)
├── docs/               # Memoria técnica (.docx), informe de evaluación de modelos (.docx) y presentación (.pptx)
├── graficos/           # Visualizaciones estadísticas del EDA, evaluación de modelos y capturas de Power BI
├── notebooks/          # 01_Limpieza_EDA.ipynb y 02_Modelos_ML.ipynb
├── powerbi/            # Visualizaciones_Dashboard_BA_Reto9_EvaPlana.pbix
└── README.md           # Documentación principal del proyecto
```

---

## 3. Metodología y Hallazgos Principales

### 3.1 Preparación de Datos y Prevención de Data Leakage
* **Limpieza y privacidad:** Eliminación de variables 100 % nulas o constantes (`Product Description`, `Product Status`) y supresión de datos personales sensibles en cumplimiento de normativa GDPR.
* **Ingeniería de características:** Creación de métricas de desviación logística (`Shipping_Delay_Days`), indicadores de rentabilidad (`Is_Loss_Order`, `Profit_Margin_Pct`), extracción de patrones horarios (`Order_Hour`) e integración de un indicador externo proxy del Índice de Desempeño Logístico (LPI) del Banco Mundial por mercado.
* **Rigor en el modelado:** Para evitar fugas de información (*Data Leakage*), se excluyeron del entrenamiento todas las variables posteriores al registro de la compra (`Days for shipping (real)`, `Delivery Status`, fechas reales de expedición).

### 3.2 Análisis Exploratorio (EDA)
* **Paradoja en envíos urgentes:** Las modalidades con compromisos más exigentes concentran las mayores tasas de retraso: **First Class (95,32 %)** y **Second Class (76,63 %)**, frente a **Same Day (45,74 %)** y **Standard Class (38,07 %)**.

![Tasa de Retraso por Modalidad](graficos/eda_01_retraso_por_modalidad.png)

### 3.3 Modelado Predictivo (Clasificación Supervisada)
Se entrenaron y evaluaron tres algoritmos sobre **172.765 pedidos operativos activos** (división estratificada 80 % entrenamiento / 20 % prueba), optimizando hiperparámetros mediante `RandomizedSearchCV`:

| Modelo | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Regresión Logística | 0,7140 | 0,8902 | 0,5713 | 0,6959 | 0,7457 |
| Árbol de Decisión | 0,7256 | 0,8798 | 0,6034 | 0,7158 | 0,7892 |
| Random Forest (Base) | 0,7246 | 0,8933 | 0,5897 | 0,7104 | 0,8048 |
| **Random Forest Optimizado** | **0,7291** | **0,8861** | **0,6049** | **0,7190** | **0,8247** |

* **Drivers principales:** El plazo de envío programado (`Days for shipment (scheduled)`, ~18,8 %), la modalidad de envío (~30 % acumulado) y la hora de entrada del pedido (`Order_Hour`, ~12,6 %) explican la mayor parte del riesgo de incumplimiento.

![Evaluación de Modelos ML](graficos/ml_01_evaluacion_modelos.png)

### 3.4 Segmentación Estratégica de Clientes (Clustering K-Means)
La agrupación no supervisada (`k = 4`) permitió clasificar la cartera de clientes según recurrencia, facturación, margen y nivel de servicio recibido:

| Segmento | Clientes | Pedidos Medios | Ventas Medias ($) | Beneficio Medio ($) | Tasa Retraso Media |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Cluster 2 (VIP Rentables)** | 3.605 | 6,70 | 4.289,56 | 738,80 | 54 % |
| **Cluster 1 (Recurrentes Margen Estrecho)** | 6.024 | 4,54 | 2.622,47 | 126,41 | 56 % |
| **Cluster 0 (Riesgo Crítico de Abandono)** | 5.936 | 1,26 | 478,32 | 49,88 | 99 % |
| **Cluster 3 (Ocasionales Servicio Óptimo)** | 5.087 | 1,33 | 527,58 | 48,35 | 3 % |

![Segmentación de Clientes](graficos/ml_03_segmentacion_clientes.png)

---

## 4. Dashboard Ejecutivo en Power BI

El modelo predictivo y la segmentación se integraron en un cuadro de mando interactivo de tres páginas en Power BI Desktop:
1. **Resumen Ejecutivo:** Monitorización de KPIs globales, distribución geográfica de ventas y cumplimiento por modalidad de envío.
2. **Rentabilidad y Segmentación:** Análisis de margen por categoría de producto, control de estados de pedido (fraude/cancelaciones) y aportación por cluster.
3. **Predicción de Riesgo ML:** Torre de control operativa con alertas tempranas para pedidos activos cuya probabilidad estimada de retraso supera el 75 %.

![Resumen Ejecutivo Power BI](graficos/pbi_01_resumen_ejecutivo.png)

---

## 5. Plan de Acción Prescriptivo e Impacto Estimado

1. **Recalibración de SLA en envíos urgentes:** Ajustar los tiempos prometidos en *First Class* y *Second Class* (+1 a +2 días realistas) o renegociar operadores, con una reducción estimada de incidencias por incumplimiento del **25 % al 30 %**.
2. **Priorización operativa basada en riesgo ML y valor de cliente:** Activar alertas preventivas cuando `Probabilidad_Retraso_ML > 0,75` (88,61 % de precisión) priorizando pedidos del **Cluster 2 (VIP)** para proteger más de **$2,6M** en margen acumulado.
3. **Reorganización de cortes horarios de almacén:** Reforzar los turnos de preparación vespertinos para absorber los pedidos registrados entre las 15:00 y las 21:00 h (`Order_Hour`), incrementando el OTD global entre **+8 y +10 puntos porcentuales**.
4. **Control de política comercial y descuentos:** Limitar descuentos superiores al 20 % en categorías deficitarias para reducir el volumen de pedidos con pérdidas (18,71 %) en al menos un **15 %**, generando un ahorro estimado de **$450K a $600K** anuales.
