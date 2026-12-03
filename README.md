# Clasificación de retinopatía diabética por nivel de severidad

Proyecto final de Redes Neuronales. Clasifica imágenes de fondo de ojo en 5 niveles de
severidad (0 = Sin RD, 1 = Leve, 2 = Moderada, 3 = Severa, 4 = Proliferativa) con una CNN
propia y cuatro arquitecturas preentrenadas en ImageNet (EfficientNetB0, ResNet50,
DenseNet121 y MobileNetV2) mediante transfer learning y fine-tuning.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `notebooks/Retinopatia_diabetica.ipynb` | Notebook completo con exploración, entrenamiento, evaluación y resultados visibles |
| `presentacion/presentación retinopatía diabética.pdf` | Presentación final |
| `requirements.txt` | Dependencias |
| `README.md` | Este archivo |

## Dataset

- **APTOS 2019 Blindness Detection** (Kaggle): https://www.kaggle.com/c/aptos2019-blindness-detection
- **Versión usada:** imágenes redimensionadas a 224x224 y organizadas en carpetas por clase,
  `sovitrath/diabetic-retinopathy-224x224-2019-data` (Kaggle).
- 3,662 imágenes RGB, 5 clases muy desbalanceadas (Sin RD 49.3%, Leve 10.1%, Moderada 27.3%,
  Severa 5.3%, Proliferativa 8.1%).
- Los datos **no se incluyen** en el repositorio. Consulta la licencia y los términos de uso
  en las páginas de Kaggle.

## Metodología

1. **Exploración:** revisión de faltantes, duplicados y distribución de clases.
2. **División:** train / valid / test (2,601 / 547 / 514), estratificada por clase. Las
   imágenes casi idénticas (hash perceptual) se mantienen en el mismo conjunto para evitar
   fuga de datos. El dataset no tiene ID de paciente, por lo que no se puede dividir por paciente.
3. **Desbalance:** comparación de entrenamiento sin pesos, con pesos de clase, submuestreo
   y sobremuestreo.
4. **Modelos:** CNN propia (4 bloques convolucionales) y cuatro arquitecturas preentrenadas
   con base congelada y fine-tuning de las últimas 30 capas (BatchNorm congelada).
5. **Evaluación:** F1 por clase y F1 macro (métricas principales), Quadratic Weighted Kappa
   y matrices de confusión. La accuracy se reporta solo como referencia. Los modelos se
   eligen con validación; el conjunto de prueba solo se reporta.


## Cómo reproducir

### En Kaggle 
1. Crea un notebook nuevo e importa `notebooks/Retinopatia_diabetica.ipynb`.
2. En *Settings*, activa **GPU** e **Internet** (Internet es necesario para descargar los
   pesos de ImageNet).
3. Deja que el notebook lo descargue con `kagglehub`.
4. Ejecuta todas las celdas en orden (*Run All*).

### En Google Colab
1. Sube el notebook y activa la GPU (*Entorno de ejecución > Cambiar tipo de entorno*).
2. Para descargar el dataset con `kagglehub` necesitas una cuenta de Kaggle y tu token de API.
3. Ejecuta todas las celdas en orden.

### Dependencias
```
pip install -r requirements.txt
```


## Limitaciones

- Clases minoritarias con pocas imágenes en prueba (Severa: 31, Proliferativa: 43).
- Imágenes redimensionadas a 224x224: se pierde detalle fino de las lesiones.
- Etiquetas con ruido: hay imágenes casi idénticas con etiquetas distintas.
- Una sola ejecución por configuración en la mayoría de los experimentos.

## Referencias

- APTOS 2019 Blindness Detection, Kaggle.
- Tan, M. y Le, Q. (2019). EfficientNet: Rethinking Model Scaling for CNNs. ICML.
- He, K. et al. (2016). Deep Residual Learning for Image Recognition. CVPR.
- Huang, G. et al. (2017). Densely Connected Convolutional Networks. CVPR.
- Sandler, M. et al. (2018). MobileNetV2: Inverted Residuals and Linear Bottlenecks. CVPR.

## Autora

Rubí Geraldine Lozano Salgado· Redes Neuronales
