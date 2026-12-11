<div align="center">

<a href="https://uriblue.github.io/Data_Science_Models/">
<img src="assets/banner.png" alt="Datos reales, preguntas concretas. Portafolio de ciencia de datos de Uriel Molina" width="100%">
</a>

<br>

<a href="https://uriblue.github.io/Data_Science_Models/"><img src="https://img.shields.io/badge/Portafolio-en%20vivo-EE6A3C?style=for-the-badge&labelColor=07080D&logo=githubpages&logoColor=white" alt="Portafolio en vivo"></a>
<img src="https://img.shields.io/badge/Python-EE6A3C?style=for-the-badge&labelColor=07080D&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Jupyter-notebooks-EE6A3C?style=for-the-badge&labelColor=07080D&logo=jupyter&logoColor=white" alt="Jupyter">
<img src="https://img.shields.io/badge/Proyectos-5-EE6A3C?style=for-the-badge&labelColor=07080D" alt="5 proyectos">

<a href="#español"><b>Español</b></a> · <a href="#english"><b>English</b></a>

</div>

<img src="assets/stats.png" alt="−74.8 % Metrobús en la pandemia · 182 países en 4 perfiles · R² 0.86 en vivienda · F1 0.87 en fraude · −38 % de error en precio de energía" width="100%">

## Español

Soy **Uriel Molina**, estudiante de **Ciencia de Datos en ESCOM-IPN** (Ciudad de México). Este repositorio reúne cinco proyectos completos con datos reales. Cada uno responde una pregunta concreta y recorre el flujo completo: obtener y limpiar los datos, explorarlos, modelar, validar y comunicar los resultados.

### Portafolio interactivo

Los cinco proyectos están organizados como una ruta: cada proyecto es una parada, con gráficas que se pueden mover para entender qué revelan los datos.

<a href="https://uriblue.github.io/Data_Science_Models/">
<img src="assets/portfolio.png" alt="Vista del portafolio interactivo" width="100%">
</a>

<a href="https://uriblue.github.io/Data_Science_Models/dashboard.html">
<img src="assets/dashboard.png" alt="Vista del dashboard completo" width="100%">
</a>

<p align="center"><a href="https://uriblue.github.io/Data_Science_Models/"><b>Abrir el portafolio</b></a> · <a href="https://uriblue.github.io/Data_Science_Models/dashboard.html"><b>Abrir el dashboard completo</b></a></p>

### Proyectos

<a href="https://uriblue.github.io/Data_Science_Models/#energia">
<img src="assets/card-cenace.png" alt="Pronóstico del precio de energía, CENACE: 265 $/MWh de error medio" width="100%">
</a>

**Pronóstico probabilístico del precio de energía (CENACE).** ¿Qué tan bien se puede anticipar el precio del Mercado del Día en Adelanto y qué tan confiables son sus intervalos? Comparo naive, SARIMAX por hora y LightGBM global sobre 8 zonas de carga (2017–2026). Después agrego regresión cuantílica con calibración conformal y una alerta de picos de precio.
<br>[Notebooks](Data%20Science%20Proyects/CENACE_PEND) · [README del proyecto](Data%20Science%20Proyects/CENACE_PEND/README.md) · [Ver en el portafolio](https://uriblue.github.io/Data_Science_Models/#energia)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://uriblue.github.io/Data_Science_Models/#movilidad">
<img src="assets/card-metrobus.png" alt="Metrobús y la pandemia: −74.8 %" width="100%">
</a>
<b>Movilidad urbana en la CDMX.</b> Afluencia diaria del Metrobús de 2005 a 2026: tendencia, estacionalidad, el golpe de la pandemia y una recuperación muy desigual entre líneas.
<br><a href="Data%20Science%20Proyects/metrobus_afluencia/main-code.ipynb">Notebook</a> · <a href="https://uriblue.github.io/Data_Science_Models/#movilidad">Ver en el portafolio</a>
</td>
<td width="50%" valign="top">
<a href="https://uriblue.github.io/Data_Science_Models/#paises">
<img src="assets/card-paises.png" alt="182 países agrupados en 4 perfiles" width="100%">
</a>
<b>Segmentación socioeconómica de países.</b> 182 países agrupados en 4 perfiles de desarrollo con K-Means, visualizados con PCA y validados con clustering jerárquico.
<br><a href="Data%20Science%20Proyects/%28Clustering%29/world_2023.ipynb">Notebook</a> · <a href="https://uriblue.github.io/Data_Science_Models/#paises">Ver en el portafolio</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://uriblue.github.io/Data_Science_Models/#vivienda">
<img src="assets/card-vivienda.png" alt="Precio de vivienda en la CDMX: R² 0.86" width="100%">
</a>
<b>Precios de vivienda en la CDMX.</b> 17,312 inmuebles y cinco modelos para estimar el precio a partir de tamaño, ubicación y tipo. El Random Forest reduce 52 % el error del modelo lineal.
<br><a href="Data%20Science%20Proyects/Regression_proyect/City.ipynb">Notebook</a> · <a href="https://uriblue.github.io/Data_Science_Models/#vivienda">Ver en el portafolio</a>
</td>
<td width="50%" valign="top">
<a href="https://uriblue.github.io/Data_Science_Models/#fraude">
<img src="assets/card-fraude.png" alt="Fraude con tarjeta: 74 de 95 fraudes detectados, F1 0.87" width="100%">
</a>
<b>Detección de fraude con tarjeta.</b> 284,807 transacciones con 0.17 % de fraude. Balanceo, ensambles y ajuste del umbral de decisión, con un simulador de costos.
<br><a href="Data%20Science%20Proyects/Classificatio_proyect_fraude_transacciones/Deteccion_de_fraudes.ipynb">Notebook</a> · <a href="https://uriblue.github.io/Data_Science_Models/#fraude">Ver en el portafolio</a>
</td>
</tr>
</table>

### Resumen de resultados

| Proyecto | Tipo | Datos | Mejor modelo | Resultado |
|---|---|---|---|---|
| Precio de energía · CENACE | Series de tiempo | 685,632 horas-zona · CENACE | LightGBM + conformal | **MAE 265 $/MWh** (−38 % vs. naive) · cobertura 80 % → **78.2 %** · **74 %** de picos detectados |
| Movilidad CDMX | EDA | 36,505 días-línea · Datos Abiertos CDMX | — | Línea 1 = **41 %** de la afluencia · caída de **74.8 %** en COVID |
| Fraude con tarjeta | Clasificación | 284,807 transacciones · Kaggle | XGBoost | **F1 0.87** · **AP 0.825** · 2 falsas alarmas en 56,651 |
| Vivienda CDMX | Regresión | 17,312 inmuebles · Kaggle | Random Forest | **R² 0.8585** · MAE **$74,688 USD** (−52 % vs. lineal) |
| Países | Clustering | 182 países · Kaggle | K-Means (k = 4) | ARI **0.56** vs. jerárquico · 51.5 % de varianza en 2 PC |

### Cómo trabajo

```
Pregunta  →  Datos y limpieza  →  Análisis exploratorio  →  Modelado  →  Validación  →  Comunicación
```

- **Sin fuga de información:** escalado, balanceo y rezagos se ajustan solo con datos de entrenamiento.
- **Siempre contra una línea base:** cada modelo se compara con uno simple para medir cuánto aporta.
- **Métricas que corresponden al problema:** F1 y AP para clases desbalanceadas, MAE en unidades reales, cobertura y pinball para intervalos.
- **Decisiones documentadas:** cada notebook explica por qué se limpió, transformó o descartó algo.

### Herramientas

<p>
<img src="https://img.shields.io/badge/Python-11131C?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/pandas-11131C?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/NumPy-11131C?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/scikit--learn-11131C?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/XGBoost-11131C?style=flat-square" alt="XGBoost">
<img src="https://img.shields.io/badge/LightGBM-11131C?style=flat-square" alt="LightGBM">
<img src="https://img.shields.io/badge/statsmodels-11131C?style=flat-square" alt="statsmodels">
<img src="https://img.shields.io/badge/SciPy-11131C?style=flat-square&logo=scipy&logoColor=white" alt="SciPy">
<img src="https://img.shields.io/badge/imbalanced--learn-11131C?style=flat-square" alt="imbalanced-learn">
<img src="https://img.shields.io/badge/Matplotlib-11131C?style=flat-square" alt="Matplotlib">
<img src="https://img.shields.io/badge/Seaborn-11131C?style=flat-square" alt="Seaborn">
<img src="https://img.shields.io/badge/Plotly-11131C?style=flat-square&logo=plotly&logoColor=white" alt="Plotly">
<img src="https://img.shields.io/badge/Streamlit-11131C?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Jupyter-11131C?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

### Estructura

```
Data_Science_Models/
├── Data Science Proyects/
│   ├── CENACE_PEND/                                 # series de tiempo + app de Streamlit
│   ├── metrobus_afluencia/main-code.ipynb           # EDA
│   ├── Classificatio_proyect_fraude_transacciones/  # clasificación
│   ├── Regression_proyect/City.ipynb                # regresión
│   └── (Clustering)/world_2023.ipynb                # clustering
├── docs/
│   ├── index.html                                   # portafolio interactivo (GitHub Pages)
│   └── dashboard.html                               # dashboard completo con mapas y figuras
└── assets/                                          # imágenes de este README
```

### Cómo correrlo

```bash
git clone https://github.com/Uriblue/Data_Science_Models.git
cd Data_Science_Models
pip install pandas numpy scipy scikit-learn xgboost lightgbm \
            statsmodels imbalanced-learn matplotlib seaborn plotly jupyter
jupyter lab
```

El proyecto de CENACE tiene su propio [`requirements.txt`](Data%20Science%20Proyects/CENACE_PEND/requirements.txt) y su guía para descargar los datos del CENACE y correr el dashboard de Streamlit.

### Contacto

<a href="mailto:urisour009@gmail.com"><img src="https://img.shields.io/badge/Email-urisour009%40gmail.com-EE6A3C?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://github.com/Uriblue"><img src="https://img.shields.io/badge/GitHub-Uriblue-EE6A3C?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>

<p align="right"><a href="#español">↑ Volver arriba</a></p>

---

## English

I'm **Uriel Molina**, a **Data Science student at ESCOM-IPN** (Mexico City). This repository brings together five end-to-end projects built on real-world data. Each one answers a concrete question and covers the full workflow: data collection and cleaning, exploration, modeling, validation and communicating results.

**[Open the interactive portfolio](https://uriblue.github.io/Data_Science_Models/)** · **[Open the full dashboard](https://uriblue.github.io/Data_Science_Models/dashboard.html)**

| Project | Type | Data | Best model | Result |
|---|---|---|---|---|
| [Electricity price forecast · CENACE](Data%20Science%20Proyects/CENACE_PEND) | Time series · probabilistic forecasting | 685,632 zone-hours, 8 load zones 2017–2026 · CENACE | LightGBM + conformal calibration | **MAE 265 $/MWh** (−38 % vs. naive) · 80 % interval coverage **78.2 %** · **74 %** of price spikes caught |
| [Urban mobility in Mexico City](Data%20Science%20Proyects/metrobus_afluencia/main-code.ipynb) | EDA | Daily Metrobús ridership 2005–2026 · CDMX Open Data | — | Line 1 = **41 %** of ridership · **74.8 %** drop during COVID |
| [Credit card fraud detection](Data%20Science%20Proyects/Classificatio_proyect_fraude_transacciones/Deteccion_de_fraudes.ipynb) | Classification | 284,807 transactions, 0.17 % fraud · Kaggle | XGBoost | **F1 0.87** · **AP 0.825** |
| [Mexico City housing prices](Data%20Science%20Proyects/Regression_proyect/City.ipynb) | Regression | 17,312 listings · Kaggle | Random Forest | **R² 0.8585** · MAE **$74,688 USD** |
| [Socioeconomic segmentation of countries](Data%20Science%20Proyects/%28Clustering%29/world_2023.ipynb) | Clustering | 182 countries · Kaggle | K-Means (k = 4) | ARI **0.56** vs. hierarchical clustering |

**How I work:** no data leakage (scalers, resampling and lags are fit on training data only), every model is compared against a simple baseline, metrics match the problem (F1/AP for imbalance, MAE in real units, coverage and pinball loss for intervals), and every cleaning decision is documented in the notebooks.

**Tools:** Python · pandas · NumPy · scikit-learn · XGBoost · LightGBM · statsmodels · SciPy · imbalanced-learn · Matplotlib · Seaborn · Plotly · Streamlit · Jupyter

<p align="right"><a href="#english">↑ Back to top</a></p>
