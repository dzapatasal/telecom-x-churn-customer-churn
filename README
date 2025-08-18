

<p align="center">
  <img src="figuras_exportadas/Churn-rate.png" alt="Descripción" width="400"/>
</p>

# Análisis de Evasión de Clientes (Churn) – Telecom X

<p align="center">
  <img src="https://img.shields.io/badge/Proyecto-An%C3%A1lisis%20de%20Churn-blue?style=flat-square" alt="Proyecto">
  <img src="https://img.shields.io/badge/Estado-Completado-brightgreen?style=flat-square" alt="Estado">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=flat-square&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/Dependencias-Pandas%20%7C%20Numpy%20%7C%20Matplotlib%20%7C%20Plotly%20%7C%20Seaborn-informational?style=flat-square" alt="Dependencias">
  <img src="https://img.shields.io/badge/Licencia-MIT-green?style=flat-square" alt="Licencia">
</p>

---

## 📌 Objetivo General

El objetivo de este proyecto es analizar la evasión de clientes (churn) en la empresa Telecom X, identificando patrones y factores que influyen en la cancelación de servicios. El análisis busca extraer información estratégica para apoyar la toma de decisiones y el desarrollo de modelos predictivos de retención.

---

## 🗂️ Estructura del Repositorio

```
challenge-2-telecom-x/
│
├── data/
│   └── TelecomX_Data.json
├── figuras_exportadas/
│   ├── cargo_mensual_segun_evasion.png
│   ├── meses_de_permanencia.png
│   ├── recuento_evasion.png
│   ├── tipo_de_contrato.png
│   ├── total_vs_senior.png
│   └── uso_de_servicios.png
├── notas_aclaratorias/
│   ├── bloques_codigo_explicacion.md
│   └── TelecomX_diccionario.md
├── notebooks/
│   └── TelecomX_LATAM.ipynb
├── requirements.txt
└── README.md
```

---

## 🛠️ Herramientas y Librerías Usadas

- **Python 3.9+**: Lenguaje principal de desarrollo.
- **Jupyter Notebook**: Entorno interactivo para análisis y visualización.
- **Pandas**: Manipulación y análisis de datos tabulares.
- **NumPy**: Operaciones numéricas y manejo eficiente de arrays.
- **Matplotlib**: Visualización de datos mediante gráficos estáticos.
- **Seaborn**: Visualización estadística avanzada sobre Matplotlib.
- **Plotly**: Visualización interactiva de datos.
- **OS**: Manejo de rutas y archivos en el sistema operativo.

---

## ⚙️ Instalación de dependencias

Para instalar todas las dependencias necesarias, ejecuta el siguiente comando en la raíz del proyecto:

```sh
pip install -r requirements.txt
```

## 📈 Análisis Realizado

### 1. **Importación y Normalización de Datos**
- Se importan los datos desde un archivo `.json` y se normalizan columnas anidadas para obtener un DataFrame plano (`df_norm`).
- Se realiza una inspección inicial de los datos: tipos, valores nulos y estructura.

### 2. **Limpieza y Transformación**
- Se eliminan espacios en blanco y se estandarizan valores categóricos.
- Variables binarias ('Yes'/'No', 'Male'/'Female') se convierten a formato numérico (0/1).
- Se reemplazan valores vacíos y nulos en la variable objetivo `Churn` y en variables numéricas como `Charges.Total`.
- Se eliminan registros sin valor en la variable objetivo para evitar sesgos.
- Se crea la variable `Cuentas_diarias` para analizar el gasto diario promedio.

### 3. **Análisis Exploratorio de Datos (EDA)**
- Se generan estadísticas descriptivas para entender la distribución de las variables.
- Se agrupan variables como `tenure` en rangos para facilitar el análisis de permanencia.
- Se exploran variables categóricas y numéricas mediante gráficos de barras, histogramas y boxplots.
- Se exportan las visualizaciones relevantes a la carpeta `figuras_exportadas`.

### 4. **Visualización y Resultados**
- Gráficos de distribución de churn, tipo de contrato, permanencia, servicios contratados y cargos.
- Comparación entre clientes que abandonaron y los que permanecen, segmentando por variables clave.

---

## 📊 Resultados Obtenidos y su Interpretación

- **Tasa de evasión:** <br>
El 26.5% de los clientes han abandonado la empresa.
- **Edad:** <br>
Solo el 16% de los clientes son adultos mayores, pero no son el grupo con mayor evasión.
- **Tipo de contrato:** <br>
Los contratos mensuales presentan una tasa de evasión significativamente mayor.
- **Permanencia:** <br>
Los clientes con menor antigüedad (menos de 12 meses) tienen mayor probabilidad de abandonar.
- **Servicios adicionales:** <br>
Los clientes que contratan servicios como soporte técnico o protección de dispositivos presentan menor churn.
- **Cargos:** <br>
Los clientes que abandonan tienden a tener cargos mensuales ligeramente superiores.
- **Visualizaciones:** <br>
Se generaron gráficos claros y exportables que resumen los principales hallazgos.

---
## 💡 Recomendaciones

```md
1. Fomentar contratos a largo plazo
```
Ofrecer incentivos para que los clientes elijan contratos anuales o bianuales puede reducir la evasión.

```md
2. Programas de retención para nuevos clientes
``` 
Implementar campañas de bienvenida y seguimiento durante los primeros meses.

```md
3. Promover servicios adicionales
```
Incentivar la contratación de servicios de valor agregado (soporte, protección) para aumentar la fidelización.

```md
4. Monitorear clientes con cargos altos
```
Identificar y contactar proactivamente a clientes con cargos mensuales elevados para ofrecerles planes personalizados.

```md
5. Análisis continuo
```
Mantener el monitoreo de patrones de churn y actualizar los modelos con nuevos datos para anticipar tendencias.

---
## 📜 Licencia

Este proyecto está licenciado bajo la Licencia MIT.

---

## 🙏 Agradecimientos

Agradezco a **Alura LATAM** por brindar una plataforma de aprendizaje de alta calidad, que me permitió desarrollar y profundizar mis habilidades en análisis de datos y ciencia de datos aplicada a problemas reales de negocio.

