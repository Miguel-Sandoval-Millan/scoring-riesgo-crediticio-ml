# Modelo de Scoring de Riesgo Crediticio y Pérdida Esperada (Machine Learning)

Desarrollo e implementación de un flujo reproducible de **Ciencia de Datos aplicada a Riesgos Financieros** en Python para estimar la **Probabilidad de Incumplimiento ($PD$)** en carteras de crédito al consumo y cuantificar la **Pérdida Esperada ($EL$)** bajo estándares actuariales y regulatorios de Basilea.

---

## 🎯 Objetivo del Proyecto
Construir y comparar modelos de clasificación supervisada capaces de discriminar solicitantes solventes frente a perfiles con alto riesgo de mora, integrando:
* Preprocesamiento limpio mediante `Pipeline` y `ColumnTransformer` (evitando fuga de datos).
* Comparativa entre modelos lineales interpretables (**Regresión Logística**) y ensambles no lineales (**Random Forest** y **Gradient Boosting**).
* Evaluación mediante métricas estándar de banca: **ROC-AUC**, **PR-AUC** y **Estadístico Kolmogorov-Smirnov ($KS$)**.
* Estimación monetaria de **Pérdida Esperada ($EL = PD \times LGD \times EAD$)**.

---

## 🗂️ Estructura del Repositorio

```text
scoring-riesgo-crediticio-ml/
├── README.md                                  # Guía técnica, requisitos y pasos de ejecución
├── requirements.txt                           # Librerías y versiones requeridas
├── docs/
│   └── Documento_Teorico_Scoring_ML.md        # Marco teórico, formulación Basilea y metodología
├── data/
│   └── cartera_crediticia_mx.csv              # Base de datos de 1,500 solicitudes de crédito
└── src/
    └── modelo_scoring_crediticio.ipynb        # Código fuente modularizado y comentado
```

## ⚙️ Requisitos del Entorno

* **Lenguaje:** Python 3.9 o superior.
* **Librerías necesarias:** `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn` (detalladas en `requirements.txt`).

## 🚀 Instrucciones de Ejecución Paso a Paso

1. **Clona el repositorio** en tu equipo local y entra al directorio:

   ```bash
   git clone [https://github.com/Miguel-Sandoval-Millan/scoring-riesgo-crediticio-ml.git](https://github.com/Miguel-Sandoval-Millan/scoring-riesgo-crediticio-ml.git)
   cd scoring-riesgo-crediticio-ml
   ```

2. **Crea un entorno virtual** e instala las dependencias:
   ```bash
   python -m venv venv
   source venv/bin/activate        # En Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Ejecuta el pipeline de entrenamiento y evaluación:

   ```bash
   python src/modelo_scoring_crediticio.py
   ```

## 👤 Autor

**Miguel Sandoval Millán** — Estudiante de Actuaría y Ciencia de Datos.
