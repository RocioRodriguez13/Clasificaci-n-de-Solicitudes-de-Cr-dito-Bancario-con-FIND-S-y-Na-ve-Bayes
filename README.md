# TP1 — Aprendizaje Automático  
Clasificación de Solicitudes de Crédito Bancario con FIND-S y Naïve Bayes

## Descripción

Este trabajo práctico fue realizado para la materia **Aprendizaje Automático** de la **Tecnicatura en Inteligencia Artificial** de la Universidad Nacional de Hurlingham (UNAHUR).

El objetivo del proyecto es aplicar e interpretar algoritmos clásicos de Machine Learning sobre un dataset de solicitudes de crédito bancario.

Se trabajó con:

- **FIND-S** para aprendizaje de conceptos
- **Naïve Bayes Discreto**
- Métricas de evaluación:
  - Accuracy
  - Recall
  - Precisión
  - F1-score
  - ROC/AUC

El dataset utilizado contiene aproximadamente **45.000 solicitudes de crédito** con atributos categóricos y una variable objetivo que indica si el préstamo fue:

- `OTORGADO`
- `RECHAZADO`

---

## Algoritmos Implementados

### FIND-S

Se utilizó el algoritmo FIND-S para aprender la hipótesis más específica compatible con los ejemplos positivos.

Características:

- Ignora ejemplos negativos
- Generaliza atributos mediante `?`
- Construye una hipótesis interpretable

Hipótesis final obtenida:

```text
[ ?, ?, ?, NO ]
```

Interpretación:

> El modelo aprueba créditos únicamente cuando la persona no posee préstamos previos impagos.

---

### Naïve Bayes Discreto

Se implementó un clasificador probabilístico utilizando:

- Probabilidades a priori
- Verosimilitudes condicionales
- Supuesto de independencia entre atributos
- Suavizado de Laplace

También se construyó:

- Curva ROC
- Cálculo manual del AUC

---

## 📊 Resultados

### FIND-S

| Métrica | Resultado |
|---|---|
| Accuracy | 71.4% |
| Recall | 100% |
| Precisión | 50.0% |
| F1-score | 66.7% |

---

### Naïve Bayes

| Métrica | Resultado |
|---|---|
| Accuracy | 76.2% |
| Precisión | 48.2% |
| Recall | 40.9% |
| F1-score | 44.3% |
| AUC | 0.83 |

---

## Estructura del Proyecto

```text
├── Trabajo_practico_N°1.ipynb
├── TP1_AprendizajeAutomatico.pdf
└── README.md
```

---

## Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Objetivos de Aprendizaje

Durante este trabajo se practicaron conceptos fundamentales de:

- Aprendizaje supervisado
- Clasificación binaria
- Evaluación de modelos
- Curvas ROC
- Probabilidades condicionales
- Suavizado de Laplace
- Interpretación de métricas en datasets desbalanceados

---

## Autores

- Rocio Rodriguez
- Juan Manuel Gerez

Docente:

- Dra. Andrea Alejandra Rey

---

## Contexto Académico

Trabajo Práctico N.º 1 — Aprendizaje Automático  
Tecnicatura en Inteligencia Artificial  
Universidad Nacional de Hurlingham (UNAHUR)
