# Análisis de Comportamiento del Cliente y Generación de Ingresos | NovaRetail+

## 📌 Contexto del Proyecto
NovaRetail+ es una empresa e-commerce en crecimiento que busca comprender qué hábitos y comportamientos de sus usuarios impactan directamente en el **ingreso anual generado** (`ingreso_anual`). 

El objetivo principal de este análisis exploratorio y correlacional es proporcionar insights basados en datos para apoyar al equipo de Crecimiento y Retención en la optimización de sus campañas publicitarias y estrategias de fidelización.

---

## 🎯 Preguntas Clave de Negocio
1. ¿Qué factores de interacción (*engagement*) están más fuertemente asociados con el ingreso anual de los clientes?
2. ¿Cómo influyen el uso de la app móvil, el gasto publicitario dirigido y la membresía premium en el valor del cliente?
3. ¿Existen diferencias significativas en el comportamiento según el dispositivo principal utilizado?

---

## 🛠️ Herramientas y Tecnologías
* **Lenguaje:** Python
* **Librerías de Análisis:** `pandas`, `numpy`
* **Librerías de Visualización:** `seaborn`, `matplotlib`
* **Entorno de Trabajo:** Jupyter Notebook / Google Colab
* **Metodología:** Análisis Exploratorio de Datos (EDA), Estadística Descriptiva, Coeficientes de Correlación (Pearson, Spearman).

---

## 📊 Principales Hallazgos (Insights)
* **Punto de Mayor Impacto:** Las variables de interacción frecuente (compras anuales y clics publicitarios) presentan la correlación positiva más alta con el ingreso generado.
* **Membresías Premium:** Los usuarios con suscripción activa no solo presentan mayor retención, sino un gasto promedio significativamente superior en comparación con usuarios estándar.
* **Correlación vs. Causalidad:** Se identificó que el gasto en publicidad dirigida correlaciona bien con el ingreso, pero requiere un análisis de atribución para validar la causalidad real de las campañas.

---

## 💡 Recomendaciones para la Toma de Decisiones
1. **Priorizar Retención Premium:** Fortalecer los beneficios de la membresía para incentivar la conversión de usuarios de alto tráfico.
2. **Optimización de Canales Digitales:** Diseñar experiencias personalizadas según el dispositivo de mayor uso por segmento de clientes.
3. **Estrategia Ad-Targeting:** Continuar la inversión en publicidad dirigida, implementando pruebas A/B para aislar el efecto incremental de la pauta.

---

## 📁 Estructura del Repositorio
* `NovaRetail_Customer_Behavior_Analysis.ipynb`: Cuaderno de Jupyter con el código documentado, visualizaciones y conclusiones.
* `README.md`: Resumen ejecutivo y contexto del proyecto.

---
*Proyecto desarrollado como parte de la formación profesional en Análisis de Datos en TripleTen.*
