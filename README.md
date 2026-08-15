# ⚡ Análisis de Estaciones de Carga para Vehículos Eléctricos en Francia

## 📖 Descripción del Proyecto
Este proyecto consiste en un análisis exploratorio y descriptivo de la red de infraestructura de recarga para vehículos eléctricos (IRVE) en Francia. El objetivo principal es identificar la distribución geográfica, los principales operadores, los niveles de potencia disponibles y la accesibilidad de los puntos de recarga para entender el estado actual de la red y apoyar la toma de decisiones.

- **Fuente de datos:** [data.europa.eu - List of 25 public charging stations for electric vehicles](https://data.europa.eu/data/datasets/5a7c1c01c751df3e1003eeb5?locale=en)
- **Volumen inicial:** 2.000 filas y 17 columnas.

---

## 📁 Estructura del Repositorio
* `irve_france.xlsx`: Dataset original con los datos crudos.
* `analisis_estaciones_carga.xlsx`: Archivo de trabajo (limpieza, tablas dinámicas y dashboard).
* `README.md`: Documentación e informe del proyecto.

---

## 🛠️ Herramientas Utilizadas
* **Microsoft Excel**: Limpieza y transformación de datos, análisis descriptivo con tablas dinámicas y construcción del Dashboard interactivo.

---

## 🔍 Fases del Proyecto
1. **Transformación y Limpieza de Datos:** Tratamiento de valores nulos, estandarización de tipos de datos, eliminación de duplicados y creación de columnas calculadas.
2. **Análisis Descriptivo:** Agrupación por regiones/departamentos, análisis de potencia de carga (kW) y tipos de acceso.
3. **Dashboard:** Creación de visualizaciones interactivas con segmentaciones de datos para responder a las preguntas clave del negocio.

---

## 📊 Resultados y Conclusiones
1. **Distribución de Potencia ⚡:**
   - La red analizada está liderada por la **Carga Rápida (23-150 kW)**, que representa el segmento principal (~39% del total).
   - Le siguen la **Carga Estándar (≤22 kW)** con un ~32% y la **Carga Ultra-Rápida (>150 kW)** con un ~29%, mostrando una infraestructura moderna y preparada para viajes de media y larga distancia.

2. **Panorama de Operadores 🏢:**
   - Existe una competencia muy equilibrada en la cabecera del mercado entre operadores como **Tesla**, **Powerdot**, **E-Totem**, **Driveco** y **Electra**, todos con volúmenes de instalación similares.
   - Los operadores de escala municipal/local (como *SAINT-LOUIS*) cubren nichos específicos con menor volumen de puntos de recarga.

3. **Accesibilidad y Tarifación 💳:**
   - La oferta se encuentra distribuida casi al 50/50 entre puntos de acceso **Gratuito (Gratuit)** y de **Pago (Payant)**, con una ligera inclinación hacia las opciones gratuitas de recarga.

4. **Interactividad del Dashboard 🎛️:**
   - Mediante la segmentación por **departamento**, los usuarios pueden filtrar dinámicamente y analizar cómo cambian estos tres indicadores según la región geográfica seleccionada.

---

## 👤 Autor
* **David F. Meza** - [@davidf-mezac](https://github.com/davidf-mezac)
