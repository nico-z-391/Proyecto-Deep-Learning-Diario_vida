# 🧠 Diario Emocional Inteligente

## Descripción
Sistema híbrido que analiza el estado emocional y de bienestar mental
de una persona a partir de texto libre y factores de vida, usando 
una arquitectura de dos modelos de redes neuronales (MLP) en PyTorch.

## Modelos
- **MLP Bienestar** — predice nivel de bienestar (Bajo/Bueno) 
  basado en factores de vida y contexto climático
- **Clasificador de Sentimientos** — detecta emoción dominante 
  (positiva/negativa/ambigua/neutral) en texto libre

## APIs integradas
- **Open-Meteo** — contexto climático en tiempo real
- **ip-api** — geolocalización automática
- **ZenQuotes** — frase motivacional según emoción detectada
- **Google Translator** — traducción automática español → inglés

## Datasets
- Mental Health Dataset (Kaggle) — 292,364 registros
- GoEmotions (Google/HuggingFace) — 54,263 textos etiquetados

## Descargar este folder
git clone https://github.com/nico-z-391/Proyecto-Deep-Learning-Diario_vida
cd Proyecto-Deep-Learning-Diario_vida

## Stack
- Python 3.12
- PyTorch
- Scikit-learn
- Pandas
- Matplotlib / Seaborn

## Estructura del proyecto

### proyecto.ipynb
- **Objetivo del Proyecto** — descripción y fases CRISP-DM
- **Carga y Validaciones de la data** — exploración de ambos datasets
- **Obteniendo Datos de Open-Meteo** — integración API climática y merge
- **Tratamiento de columnas** — limpieza, encoding y preparación
- **Análisis Estadístico** — KPIs, gráficos y correlaciones
- **Procesamiento Pre-Modelos** — escalado, tensores y DataLoaders
- **Modelos** — MLP Bienestar + Clasificador de Sentimientos en PyTorch
- **Sistema Predictivo** — pipeline final integrado con todas las APIs

### modelos.py
- Definición de arquitecturas MLP_Bienestar y Sentimientos

### modelos/
- modelo_mlp_bienestar.pth
- modelo_sentimientos.pth
- scaler_bienestar.pkl
- vectorizer_sentimientos.pkl
- label_encoder_sentimientos.pkl

### graficos/
- KPIs y curvas de aprendizaje generados durante el análisis

## Metodología
CRISP-DM