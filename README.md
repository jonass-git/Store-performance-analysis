# Análisis de Rendimiento de Tiendas (RetailNow)

Este proyecto es un análisis de datos para la empresa ficticia **RetailNow**. El objetivo es procesar y analizar datos de ventas, inventarios y satisfacción del cliente de una cadena de tiendas minoristas para identificar el rendimiento de las sucursales y ayudar a la dirección a tomar decisiones estratégicas.

El análisis se implementa en un Jupyter Notebook (`.ipynb`) utilizando Pandas para la manipulación de datos y Numpy para cálculos numéricos.

## 🚀 Análisis Realizado

El notebook `analisis_red_tiendas.ipynb` incluye los siguientes pasos:

* **Carga y Limpieza:** Carga de datos desde archivos CSV y eliminación de filas con valores nulos (`dropna()`).
* **Análisis de Ventas (Pandas):**
    * Cálculo de ingresos totales por transacción.
    * Agrupación de ventas totales por tienda y por producto.
    * Generación de estadísticas descriptivas.
* **Análisis de Inventarios (Pandas):**
    * Cálculo de la rotación de inventarios (Ventas / Stock).
    * Filtrado para identificar productos con **inventario crítico** (ventas menores al 10% del stock).
* **Análisis de Satisfacción (Pandas):**
    * Vinculación de la satisfacción del cliente con los ingresos por tienda.
    * Filtrado de tiendas con **baja satisfacción** (menor al 60%).
* **Operaciones Numéricas (Numpy):**
    * Cálculo de la **mediana** y **desviación estándar** de las ventas totales por tienda.
    * Simulación de proyecciones de ventas futuras usando arrays aleatorios.

## 🛠️ Tecnologías Utilizadas

* **Python 3.x**
* **Pandas:** Para la manipulación y análisis de DataFrames.
* **Numpy:** Para operaciones numéricas, estadísticas y simulación.
* **Jupyter Notebook:** Para el análisis interactivo (ejecutado en VS Code).

## ⚙️ Configuración y Uso

Sigue estos pasos para ejecutar el análisis en tu máquina local.

### 1. Prerrequisitos

* [Python 3.8+](https://www.python.org/downloads/)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Extensión de Jupyter para VS Code](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

### 2. Instalación

1.  **Clona el repositorio:**
    ```bash
    git clone [https://github.com/tu-usuario/tu-repositorio.git](https://github.com/tu-usuario/tu-repositorio.git)
    cd tu-repositorio
    ```

2.  **Crea y activa un entorno virtual:**
    * En macOS/Linux:
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```
    * En Windows:
        ```bash
        python -m venv venv
        .\venv\Scripts\activate
        ```

3.  **Instala las dependencias:**
    ```bash
    pip install pandas numpy jupyter
    ```

### 3. Archivos de Datos

Este repositorio no incluye los archivos de datos (ver `.gitignore`). Para ejecutar el notebook, **debes colocar los siguientes archivos CSV en la raíz del proyecto**:

* `sales.csv`
* `inventories.csv`
* `satisfaction.csv`

**Importante:** El script `analisis_red_tiendas.ipynb` asume que las rutas de los archivos son `/workspace/filename.csv`. Deberás **modificar las rutas de los archivos en el notebook** para que coincidan con tu entorno local (por ejemplo, `'sales.csv'`, `'inventories.csv'`, etc.).

### 4. Ejecutar el Análisis

1.  Abre la carpeta del proyecto en Visual Studio Code.
2.  Abre el archivo `analisis_red_tiendas.ipynb`.
3.  Asegúrate de que VS Code esté usando el intérprete de Python de tu entorno virtual (`venv`).
4.  Ejecuta las celdas del notebook de arriba a abajo para ver el análisis completo.
