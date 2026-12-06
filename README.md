# Sistema de identificación de refacciones automotrices con una CNN

Evidencia integradora y ED3 de Inteligencia Artificial, grupo 7A, Universidad Politécnica del Estado de Morelos.

Integrantes: Jonathan Jael Contreras Rodríguez y Diego Fernando Ortiz Sánchez.

## Descripción

Red neuronal convolucional hecha con Keras, basada en el ejercicio CNN_7A visto en clase. Recibe la imagen de una pieza y muestra su nombre, el sistema del vehículo al que pertenece y la confianza de la predicción. Reconoce seis piezas: batería, bujía, espejo lateral, radiador, resorte helicoidal y rin. Si la confianza es menor a 80 % muestra Pieza no reconocida.

## Entregables

| Archivo | Contenido |
|---|---|
| AE1.CD3.I1_EI_7A_JonathanContreras_DiegoOrtiz_Video.txt | Link al video en YouTube |
| AE1.CD3.I1_EI_7A_JonathanContreras_DiegoOrtiz_Datos.zip | Carpeta datos_refacciones con 1,081 imágenes, 755 de entrenamiento, 162 de validación y 164 de prueba |
| AE1.CD3.I1_EI_7A_JonathanContreras_DiegoOrtiz_Codigo.zip | Notebook CNN_Refacciones_7A.ipynb, modelo entrenado, requirements.txt, este README e imágenes para probar con la cámara |

Fuente de las imágenes: Kaggle, 50 Types of Car Parts. Se usaron seis clases y se renombraron al español.

## Cómo ejecutarlo

1. Descargar Datos.zip y Codigo.zip y descomprimir los dos en una misma carpeta. Ambos traen la carpeta datos_refacciones, que se une sola al descomprimir.
2. Revisar que quede esta estructura, que es la que usan las rutas relativas del código. No hay que cambiar nombres de carpetas ni rutas.

```
carpeta_del_proyecto/
├── CNN_Refacciones_7A.ipynb
├── requirements.txt
├── Imagenes_prueba_camara.pdf
└── datos_refacciones/
    ├── entrenamiento/
    │   ├── BATERÍA/
    │   ├── BUJÍA/
    │   ├── ESPEJO LATERAL/
    │   ├── RADIADOR/
    │   ├── RESORTE HELICOIDAL/
    │   └── RIN/
    ├── validación/        (mismas 6 carpetas)
    ├── prueba/            (mismas 6 carpetas)
    └── modelo/
        ├── CNN_refacciones.keras
        └── CNN_refacciones.weights.h5
```

3. Tener Python 3.11 e instalar las librerías con el comando `pip install -r requirements.txt`
4. Abrir esa carpeta completa en VS Code o Jupyter y desde ahí abrir CNN_Refacciones_7A.ipynb.
5. Para usar el modelo ya entrenado no hace falta entrenar otra vez. Basta con ejecutar la primera celda y después las celdas de evaluación, desde la que carga el modelo.
6. La celda de la cámara usa `cv2.VideoCapture(1)`, que en nuestra Mac es la cámara del iPhone. En otra computadora puede ser necesario cambiar el 1 por 0. La ventana se cierra con la tecla Esc.

No se deben renombrar las carpetas de las clases ni quitarles los acentos, porque la red toma los nombres de las clases de esas carpetas.

## Resultados

Precisión en prueba de 89.0 % y de 97.7 % cuando la confianza supera 80 %.
