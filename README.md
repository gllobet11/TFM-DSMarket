# TFM: Predicción de Demanda y Optimización de Stock (DSMarket)

Este proyecto contiene el análisis, desarrollo de modelos y conclusiones para el Trabajo de Fin de Máster en Data Science. El objetivo es asesorar una empresa retail ofreciendo nuestros servicios como Data Scientist y ver en que aspectos operativos puede mejorar la empresa. Para ello se realizo un Clustering por producto, se exploro tambien la opcion de clustering por tiendas, y finalmente se elaboro un modelo predictivo de ventas para la optimización del aprovisionamiento de stock e impactar sobre las ventas realizadas si es posible.

---

##  Puesta en Marcha (Setup)

Sigue estos pasos para configurar el entorno y poder ejecutar el proyecto.

### 1. Instalación de Dependencias

Se recomienda crear un entorno virtual para este proyecto.

```bash
# 1. Clona este repositorio
git clone [https://github.com/gllobet11/TFM-DSMarket.git](https://github.com/gllobet11/TFM-DSMarket.git)
cd TFM-DSMarket

# 2. (Opcional) Crea y activa un entorno virtual
python -m venv venv
source venv/bin/activate  # En Windows usa: venv\Scripts\activate

# 3. Instala las librerías necesarias
pip install -r requirements.txt
````

### 2\. Descarga de Archivos de Datos

Los archivos de datos principales son demasiado grandes para estar en GitHub. Están alojados en Kaggle.

1.  **Descarga los datos** desde el siguiente enlace:

      * **[https://www.kaggle.com/datasets/gerardllobet/tfm-data-files](https://www.kaggle.com/datasets/gerardllobet/tfm-data-files)**

2.  **Archivos necesarios** (asegúrate de descargar todos):

      * `item_sales.csv`
      * `item_prices.csv`
      * `daily_calendar_with_events.csv`
      * `df_final.csv` *(Este es un archivo pre-procesado necesario para el modelo final)*

3.  **Coloca los archivos** en la carpeta correcta. Deben estar en la ruta:

      * `Python/data/`

-----

## 📚 Ejecución de los Notebooks

Los notebooks están en la carpeta `/Notebooks` y están diseñados para ser explorados en el siguiente orden:

1.  **`1.merging_tables.ipynb`**

      * **Propósito:** Carga los datos crudos (`sales`, `prices`, `calendar`) y realiza la fusión inicial.
      * **Resultado:** Genera `df_merged.parquet`, que sirve como base para otros análisis.

2.  **`merging_tables_v2.ipynb`** (o `2.data_prep_clustering.ipynb`)

      * **Propósito:** Realiza transformaciones adicionales sobre los datos para preparar el dataset específico que se usará en la segmentación.
      * **Resultado:** Genera el archivo de datos (`df_clustering_productos.csv` o similar) necesario para el siguiente notebook.

3.  **`clustering_productos.ipynb`**

      * **Propósito:** Aplica algoritmos de clustering (ej. K-Means) para segmentar los productos en diferentes grupos basados en sus características de venta.

4.  **`clustering_tiendas.ipynb`**

      * **Propósito:** Aplica algoritmos de clustering para segmentar las tiendas.

5.  **`Time_Series_model_clean.ipynb`**

      * **Propósito:** Es el notebook principal. Contiene el Análisis Exploratorio (EDA), la preparación final de los datos, la creación del modelo de predicción de ventas (ej. LightGBM, Prophet) y la propuesta de política de abastecimiento de stock.
      * **Importante:** Este notebook lee el archivo `df_final.csv` que descargaste de Kaggle, el cual ya contiene los resultados de los clusterings integrados.

-----

## 📁 Estructura del Proyecto

```
.
├── Docs/                  # PDFs (Memoria Final, Presentación)
├── Notebooks/             # Jupyter Notebooks con el análisis y modelado
├── Python/
│   ├── data/              # Archivos CSV y Parquet (Ignorados por .gitignore)
│   └── ...                # Posibles scripts .py
├── .gitignore             # Archivos a ignorar por Git
├── README.md              # Este archivo
└── requirements.txt       # Dependencias de Python
```

