# Detección de enfermedades en hojas de tomate con redes neuronales convolucionales

Proyecto final de la materia de Inteligencia Artificial
Tecnológico Nacional de México, Campus Ensenada
Alumno: Armando Velázquez

## Descripción

Modelo de inteligencia artificial que, a partir de la foto de una hoja de tomate, identifica si la planta está sana o si tiene alguna de estas enfermedades:

| Clase | Cómo se ve la hoja |
| --- | --- |
| Sana | Verde, sin manchas |
| Tizón temprano | Manchas cafés con anillos |
| Tizón tardío | Manchas grandes y oscuras |
| Mancha bacteriana | Puntos pequeños y oscuros |
| Virus del enrollamiento | Amarilla y enrollada |

El modelo es una red neuronal convolucional (CNN) diseñada y entrenada desde cero con TensorFlow/Keras en Google Colab, sin modelos preentrenados.

## Resultados

Se entrenaron tres versiones. Cada una corrige un problema de la anterior:

| Versión | Qué cambia | Exactitud en laboratorio | Exactitud en campo |
| --- | --- | --- | --- |
| A | Red sencilla (2 capas convolucionales) | 84.89% | 20.67% |
| B | 3 capas, aumento de datos y dropout (sin sobreajuste) | 84.44% | 24.00% |
| C | Arquitectura B + fotos de campo en el entrenamiento | **85.78%** | **42.00%** |

- Laboratorio: 225 imágenes de prueba de PlantVillage.
- Campo: 150 fotos reales de PlantDoc, que no se usaron para entrenar.

El hallazgo principal: un modelo entrenado solo con fotos de laboratorio casi no funciona con fotos reales (cerca de 20%, como adivinar al azar entre 5 clases). Agregar fotos de campo al entrenamiento duplicó la exactitud en campo.

## Estructura del repositorio

```
├── README.md
├── crear_dataset_tomate.ipynb     # Cómo se armó el dataset
├── entrenar_modelo_tomate.ipynb   # Preprocesamiento, entrenamiento, evaluación y aplicación
├── app_tomate.ipynb               # Carga el modelo entrenado y abre la aplicación web
└── resultados_tomate/
    ├── modelo_tomate_C.keras      # Modelo final (versión C)
    ├── modelo_tomate.keras        # Mejor modelo entre A y B
    ├── clases.txt
    ├── comparacion_modelos.csv
    ├── comparacion_B_vs_C.csv
    ├── curvas_Version_A.png
    ├── curvas_Version_B.png
    ├── curvas_Version_C.png
    ├── matriz_confusion.png
    ├── matriz_confusion_C_campo.png
    └── ejemplos_predicciones.png
```
  (los modelos .keras están en la carpeta de Google Drive)
## Datos

Por su tamaño, las imágenes están en Google Drive: (https://drive.google.com/drive/folders/1lF1jpFB-LUScrWe77wHzTr8zWOdSDT2O?usp=sharing)


| Carpeta | Contenido | Uso |
| --- | --- | --- |
| `dataset_tomate/` | 1,500 imágenes de laboratorio (300 por clase) | Entrenamiento, validación y prueba (70/15/15) |
| `fotos_campo_entrenamiento/` | 184 fotos de campo | Entrenamiento de la versión C |
| `fotos_campo/` | 150 fotos de campo (30 por clase) | Solo prueba |

Las fotos de campo para entrenar y las de prueba no se repiten: se compararon por nombre y por contenido visual.

## Cómo usarlo

**Para probar el modelo (sin entrenar):**
1. Abrir `app_tomate.ipynb` en Google Colab.
2. Tener la carpeta `resultados_tomate` en Google Drive y ajustar la ruta en la celda 2.
3. Correr las 4 celdas y abrir el enlace que termina en `gradio.live`.
4. Subir la foto de una hoja de tomate.

**Para volver a entrenar:**
1. Subir las carpetas de datos a Google Drive.
2. Abrir `entrenar_modelo_tomate.ipynb` en Colab y activar la GPU (Entorno de ejecución → T4 GPU).
3. Correr las celdas en orden.

Nota: el entrenamiento en GPU no es completamente repetible; los resultados pueden variar uno o dos puntos entre corridas.

## Herramientas

Python, TensorFlow/Keras, scikit-learn, Google Colab, Google Drive y Gradio.

## Fuentes de los datos

- Hughes, D. P. y Salathé, M. (2015). *An open access repository of images on plant health to enable the development of mobile disease diagnostics through machine learning and crowdsourcing*. arXiv:1511.08060. Imágenes obtenidas de https://github.com/spMohanty/PlantVillage-Dataset
- Singh, D., Jain, N., Jain, P., Kayal, P., Kumawat, S. y Batra, N. (2020). PlantDoc: A dataset for visual plant disease detection. *CoDS COMAD 2020*. https://doi.org/10.1145/3371158.3371196. Imágenes obtenidas de https://github.com/pratikkayal/PlantDoc-Dataset
- Mohanty, S. P., Hughes, D. P. y Salathé, M. (2016). Using deep learning for image-based plant disease detection. *Frontiers in Plant Science, 7*, 1419. https://doi.org/10.3389/fpls.2016.01419
