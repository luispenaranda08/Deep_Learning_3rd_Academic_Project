# Proyecto Integrador de Aprendizaje Automático

**Universidad del Norte — Curso de Deep Learning, 2026**

---

## Segmentación de células e interpretación de texto mediante modelos de deep learning: evaluación, comparación y despliegue básico

Este proyecto integrador desarrolla, entrena, evalúa y compara modelos de deep learning
en dos dominios aplicados:

- **Segmentación de imágenes biomédicas** sobre el dataset [Sartorius Cell Instance Segmentation](https://www.kaggle.com/competitions/sartorius-cell-instance-segmentation/overview) (Kaggle)
- **Clasificación de texto (NLP)** sobre el dataset [Jarvis Calling Hiring Contest](https://www.kaggle.com/competitions/jarvis-calling-hiring-contest/overview) (Kaggle)

---

## Objetivo general

Construir modelos funcionales desde cero o mediante transfer learning, implementar
pipelines reproducibles, ajustar hiperparámetros, evaluar con métricas apropiadas
e interpretar resultados de manera crítica, culminando en un despliegue básico tipo MLOps.

---

## Equipo

| Integrante | Rol |
|---|---|
| Luis Peñaranda | Segmentación celular — HoVer-Net, EDA, MobileSAM, Cellpose, UNet++, Mask R-CNN |
| David Márquez | Clasificación de texto — NLP |
| Johan Díaz | Segmentación celular — Pipeline de Datos|
| Cristian Linero | Clasificación de texto — NLP|

---

## Contenido del proyecto

### Clasificación de Texto — NLP

Desarrollo y comparación de modelos de clasificación de texto sobre el dataset
Jarvis Calling Hiring Contest. Se implementaron y evaluaron múltiples arquitecturas:
BiLSTM, CNN 1D, FastText, XGBoost con TF-IDF, y embeddings Word2Vec, analizando
su desempeño en precisión, recall, F1 y accuracy.

### Segmentación de Instancias Celulares — Sartorius

Dataset de microscopía con 606 imágenes en escala de grises, tres tipos celulares
(shsy5y, cort, astro) y 96.7% de solapamiento entre instancias. Se evaluaron
cinco modelos bajo una suite de 13 métricas estandarizadas:

| Métrica | Tipo |
|---|---|
| Dice, IoU, Precision, Recall | Pixel-level |
| AUC, Balanced Accuracy | Clasificación binaria |
| Hausdorff Distance | Geometría |
| Panoptic Quality (PQ, DQ, SQ) | Instancia |
| AP @ IoU 0.5 / 0.7 / 0.9 | Detección |

Los cinco modelos evaluados fueron:

1. **UNet++** con encoder EfficientNet
2. **MobileSAM** — Segment Anything Model ligero
3. **Mask R-CNN + Swin Transformer**
4. **HoVer-Net** — separación por campos horizontales y verticales
5. **Cellpose v4** — arquitectura cpsam basada en SAM

---

## Estructura del repositorio

```
PROYECTO3_DEEPLEARNING/
├── intro.md                        # Esta página
├── _config.yml                     # Configuración del JBook
├── _toc.yml                        # Tabla de contenidos
├── notebook_NLP.ipynb              # Proyecto NLP completo
├── 01_EDA.ipynb                    # Análisis exploratorio Sartorius
├── 02_preprocessing (1).ipynb      # Pipeline de datos
├── 03_model_unet_plusplus (1).ipynb
├── 04_model_mobilesam (3).ipynb
├── 05_model_maskrcnn_swin (2).ipynb
├── 06_model_hovernet (1).ipynb
└── 07_model_cellpose (3).ipynb
```

---

*Proyecto Integrador — Deep Learning · Universidad del Norte · 2026*
