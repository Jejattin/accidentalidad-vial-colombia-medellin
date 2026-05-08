# 🚦 Análisis de Accidentalidad Vial en Colombia

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)

Análisis exploratorio de datos (EDA) sobre la accidentalidad vial en Colombia,
identificando patrones temporales, geográficos y de gravedad a partir de datos
del portal de datos abiertos del gobierno colombiano.

---

## 📊 Hallazgos principales

| Indicador | Valor |
|-----------|-------|
| Total de accidentes analizados | *Completa con tu resultado* |
| Hora pico de accidentalidad | *Completa con tu resultado* |
| Día de la semana más crítico | *Completa con tu resultado* |
| Zona de mayor incidencia | *Completa con tu resultado* |
| Gravedad predominante | *Completa con tu resultado* |

---

## 📈 Visualizaciones

### Accidentes por hora del día
![Hora](images/accidentes_por_hora.png)

### Mapa de calor: día vs. hora
![Heatmap](images/heatmap_dia_hora.png)

### Top comunas con más accidentes
![Comunas](images/top_comunas.png)

---

## 🛠 Tecnologías utilizadas

- **Python 3.10** — lenguaje principal
- **Pandas** — manipulación y limpieza de datos
- **Matplotlib / Seaborn** — visualizaciones
- **Jupyter Notebook** — entorno de análisis narrativo

---

## 🚀 Cómo ejecutar el proyecto

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU-USUARIO/accidentalidad-vial-colombia.git
cd accidentalidad-vial-colombia

# 2. Crear y activar entorno virtual
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Abrir el notebook
jupyter notebook notebooks/analisis_accidentalidad.ipynb
```

---

## 📂 Estructura del proyecto

```
accidentalidad-vial-colombia/
│
├── data/
│   └── accidentes.csv
├── notebooks/
│   └── analisis_accidentalidad.ipynb
├── images/
│   ├── accidentes_por_hora.png
│   ├── accidentes_por_dia.png
│   ├── heatmap_dia_hora.png
│   ├── gravedad_accidentes.png
│   └── tendencia_anual.png
├── requirements.txt
└── README.md
```

---

## 📋 Dataset

**Fuente:** Portal de Datos Abiertos del Gobierno de Colombia — [datos.gov.co](https://datos.gov.co)  
**Tema:** Accidentalidad vial — Secretaría de Movilidad de Medellín  
**Licencia:** Datos públicos del gobierno colombiano

---

## 👤 Autor

**Juan Jattin**  
Ingeniero de Sistemas | Data Analyst  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](www.linkedin.com/in/juan-eduardo-jattin-982349191)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Jejattin)

---

*Proyecto parte del portafolio de análisis de datos — Mayo 2026*
