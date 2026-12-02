# TC_CalidadVino

Sistema Inteligente de Soporte a la Toma de Decisiones para la evaluación de la calidad del vino tinto. El proyecto integra selección de características mediante un Algoritmo Genético, clasificación supervisada con modelos de Aprendizaje Automático y un sistema de inferencia difusa Mamdani para generar una recomendación final.

## Descripción breve para GitHub

Implementación de un sistema inteligente para evaluar la calidad del vino tinto mediante algoritmos genéticos, modelos de aprendizaje automático y lógica difusa Mamdani.

## Objetivo

Construir un flujo integrado que utilice las características fisicoquímicas del vino tinto para estimar si pertenece a la categoría de calidad buena y complementar esa estimación con una recomendación difusa.

## Dataset

Se utiliza el conjunto **Wine Quality (Red)** del repositorio UCI Machine Learning Repository. Contiene 1 599 muestras y 11 características fisicoquímicas. La variable original `quality` se transforma en una clasificación binaria: calidad buena cuando `quality >= 7`, y no buena en caso contrario.

El notebook intenta descargar automáticamente el archivo desde UCI. Para una ejecución sin conexión, coloca `winequality-red.csv` en la carpeta raíz del proyecto.

## Módulos implementados

1. **Búsqueda y optimización – Algoritmo Genético (DEAP):** busca un subconjunto de características y utiliza F1-Score como función de aptitud. En la ejecución registrada en el notebook seleccionó cinco características: `volatile acidity`, `residual sugar`, `total sulfur dioxide`, `sulphates` y `alcohol`.
2. **Aprendizaje Automático:** compara Random Forest y SVM con kernel RBF. Se emplea partición estratificada de entrenamiento y prueba, validación cruzada estratificada y métricas como Accuracy, Precision, Recall y F1-Score.
3. **Conocimiento e incertidumbre – Lógica Difusa:** un sistema Mamdani combina la probabilidad estimada por el modelo con el nivel de alcohol y produce una puntuación de recomendación entre 0 y 100, interpretada como `No Recomendar`, `Revisar` o `Recomendar`.

## Resultados registrados

En las salidas guardadas en el notebook, Random Forest obtuvo Accuracy de 0.9406 y F1 de prueba de 0.7532, mientras que SVM (RBF) obtuvo Accuracy de 0.9031 y F1 de prueba de 0.4746. El Algoritmo Genético registró un mejor fitness de 0.4058. En dos pruebas del sistema difuso se obtuvieron puntuaciones de 83.11 y 50.00.

Estos valores corresponden a la ejecución cuyos resultados están guardados en el notebook; pueden variar si se vuelve a ejecutar el algoritmo genético u otros pasos aleatorios.

## Requisitos

- Python. El notebook adjunto registra una ejecución con Python 3.14.8.
- Visual Studio Code con las extensiones **Python** y **Jupyter**, o Jupyter Notebook.
- Conexión a Internet para descargar automáticamente el dataset de UCI, salvo que se proporcione el CSV localmente.

Las dependencias de Python están listadas en `requirements.txt`.

## Instalación y ejecución en Visual Studio Code (Windows)

1. Descarga o clona este repositorio y abre la carpeta `TC_CalidadVino` en Visual Studio Code.
2. Abre la terminal integrada: **Terminal → New Terminal**.
3. Crea un entorno virtual:

   ```powershell
   py -m venv .venv
   ```

4. Activa el entorno virtual:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   Si PowerShell bloquea la activación, abre una terminal **Command Prompt (cmd)** y ejecuta:

   ```cmd
   .venv\Scripts\activate.bat
   ```

5. Instala las dependencias:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. En VS Code, abre `TC_CalidadVino.ipynb`. En la esquina superior derecha, selecciona el kernel de Python ubicado en `.venv`.
7. Ejecuta las celdas en orden, desde la primera hasta la última. La última celda genera las cuatro imágenes dentro de `figuras/`.

## Estructura del repositorio

```text
TC_CalidadVino/
├── TC_CalidadVino.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── figuras/
    └── (imágenes generadas al ejecutar el notebook)
```

## Archivos generados

Durante la ejecución se guardan `mejor_modelo.pkl` y `scaler.pkl` en la carpeta raíz. La última celda crea:

- `figuras/matriz_confusion.png`
- `figuras/funciones_membresia.png`
- `figuras/convergencia_ag.png`
- `figuras/comparacion_modelos.png`

## Observación metodológica

En la versión actual, el Algoritmo Genético selecciona características antes de realizar la partición de entrenamiento y prueba del módulo predictivo. Por ello, para una evaluación experimental más estricta, convendría realizar la selección únicamente con los datos de entrenamiento o integrarla dentro de un procedimiento de validación cruzada. Las métricas incluidas en el informe deben interpretarse teniendo presente esta limitación.

## Autores

Sheyla Gutiérrez Pérez, Yaniska Mendoza Hodelín y Yordanis Licea Santana.

Universidad de las Ciencias Informáticas – Grupo 401.
