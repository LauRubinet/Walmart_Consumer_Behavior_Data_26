# Walmart Omnichannel & AEO: _An Exploratory Case Study (US & MX)_ [Work in Progress]

**Autor:** Laura Rubi (alias Rubinet)<br>
**Fecha de inicio:** 2026-11-26

Este proyecto tiene la expectativa de abordar unificadamente 3 perspectivas de datos de principio a fin:

| (A) Inteligencia del negocio y Análisis de datos | (B) Perspectiva de negocio | (C) Entendimiento del comportamiento del usuario |
| :--- | :--- | :--- |

Así que este repositorio es un "Trabajo en Progreso" especialmente integrando estas tres perspectivas. <br>

> ### Project Overview (English Summary)
> **End-to-End Omnichannel Funnel & Business Analysis**  
> **Author:** Laura Rubi (aka Rubinet)
> **Project Timeline:** 2026-11-26 – Present
>
> This repository presents a full-stack business analysis project designed to holistically integrate three core data perspectives from end to end:
> * **(A)Business Intelligence and Data Analytics:** Structuring, cleaning, and analyzing enterprise datasets for strategic decision-making while aligning with Data Governance & Naming Conventions.
> * **(B)Retail & eCommerce Operations:** Translating omnichannel sales flows into actionable business metrics.
> * **(C) UX & Service Design:** Mapping user behavior, friction points, and the end-to-end customer journey to cross-reference them with hard data.
>
> Therefore, this repository is a 'Work in Progress,' particularly in how it integrates these three perspectives.
---
## 🌐(A) Inteligencia del negocio y Análisis de datos 🛠️
Desde la perspectiva de **Data Analytics and Business Intelligence** enfocada en el ecosistema retail de **Walmart (México y Estados Unidos)**. Realizo tres análisis clave:
1. **Exploratory Data Analysis (EDA):** comportamiento omnicanal (App, Web y visitas físicas a tiendas/POI) y perfil socioeconómico.
2. **Fullstack Data Analysis:** arquitectura reproducible por etapas (Raw $\rightarrow$ Interim $\rightarrow$ Processed) y <modelado relacional ligero> sin depender de servidores externos.
3. **Funnel & SEO / AEO Analysis:** análisis del recorrido hacia la conversión y visibilidad de marca frente a competidores en motores de búsqueda tradicionales y respuestas de IA (*Answer Engine Optimization*).

---

### Alcance y Transparencia de Datos
Dado que este es un proyecto exploratorio de caso de estudio independiente **sin acceso a servidores internos, Google Search Console oficiales de Walmart** tomo como base **M Four Omni Traffic Data Schema de Walmart** publicado en Datarade (https://datarade.ai/data-products/omnichannel-consumer-journeys-1st-party-3b-events-verifi-mfour), la arquitectura de este estudio opera de forma local/portable con los primeros registros del Dataset (CSV + SQLite en memoria/archivo) combinando:
* **Datos estructurados de muestra verificada para USA / y simulados para México:** dataset omnicanal de 30 registros (15 US / 15 MX) basado en esquemas de medición *first-party* (App, Web, POI y exposición publicitaria) y eventos intactos para US y simulados para MX.
* **Datos públicos y observaciones propias:** referencias de tendencias de búsqueda en México (Google Trends) y auditorías manuales de visibilidad en motores de IA (ChatGPT, Gemini, Perplexity y HubSpot).
---
### Contexto del negocio
E-commerce de Walmart: es el canal de venta online de Walmart en general. Incluye productos que Walmart vende directamente y también productos de terceros.
Marketplace de Walmart: es la parte de ese e-commerce donde vendedores externos (sellers) publican y venden sus propios productos a través de Walmart.

---
### Stack tecnológico para el análisis de datos

| Tecnología | Uso |
| :--- | :--- |
| Git & GitHub | Control de versiones, estructura por etapas y publicación del portafolio |
| Google Colab / Python (`pandas`, `numpy`) | Limpieza de datos, homologación de campos y análisis exploratorio (EDA) |
| CSV (`data/raw`, `interim`, `processed`) | Almacenamiento portable por etapas sin servidor ni base de datos externa |
| SQLite (`sqlite3`) / SQL | Modelado relacional ligero en memoria/archivo y consultas de embudo/AEO |
| Google Trends & Motores de IA (AEO) | Tendencias de búsqueda en MX y auditoría de visibilidad frente a competidores |
| HubSpot AI Search Grader (AEO Grader) | Evaluación de visibilidad, menciones y desempeño de marca en motores de búsqueda con IA (AEO) |
---
📁 Estructura del proyecto

```text
walmart-omnichannel-aeo-portfolio/
├── data/
├── docs/
├── notebooks/
├── outputs/
├── sql/
└── src/
```

---

### Estado Actual del Proyecto y Estructura de Archivos

Siguiendo buenas prácticas de gestión de datos (separación estricta entre datos crudos, intermedios y procesados), e imaginando una estructura organizada intermedia (No robusta, de un corporativo). Esta tabla muestra el avance actual de cada componente.

| Carpeta / Archivo | Etapa del Flujo | Descripción | Estado |
| :--- | :--- | :--- | :--- |
| `README.md` | Documentación | Visión general del caso de negocio, alcance y estado de avance. | Completado |
| `data/raw/omnichannel_us_mx_30.csv` | Datos Crudos (*Raw*) | Dataset original de 30 registros (US y MX) intacto para US y simulado para MX. | Completado |
| `data/interim/lookup_nse_mx.csv` | Datos Intermedios (*Interim*) | Tabla de referencia de niveles socioeconómicos en México (AMAI / ENIGH: `A/B` a `E`) para homologación. | Completado |
| `data/processed/omnichannel_clean.csv` | Datos Procesados (*Processed*) | Dataset limpio con la columna `incom_tier_mx` mapeada, tipos validados y nulos auditados. | Pendiente (en análisis local) |
| `notebooks/walmart_seo_aeo_portfolio.ipynb` | Análisis y Modelado | Cuaderno principal en Google Colab (EDA, modelo estrella en SQLite, Funnel y AEO). | Pendiente (en desarrollo en Google Colab) |
| `src/01_clean_omnichannel.py` | Procesamiento / ETL | Script modular para automatizar la limpieza y creación de columnas desde `raw/` hacia `processed/`. | Pendiente |
| `sql/funnel_and_aeo_queries.sql` | Consultas Analíticas | Consultas SQL sobre esquema estrella ligero (`fact_trends_mx`, `fact_aeo_visibility`, `fact_funnel_simulated`). | Pendiente |
| `docs/dataset_context.md` | Documentación | Contexto bilingüe (EN/ES) de *Consumer Behavior Data*, referencia a Datarade/MFour y adaptación de `incom_tier_mx`. | Completado |
| `docs/data_dictionary.md` | Documentación | Diccionario explicativo de variables, monedas (USD vs. MXN) y reglas de valores nulos. | Pendiente <br> 22 de 176 tipos de datos |
| `docs/data_dictionary.csv` | Documentación | Diccionario formal de tipo de datos de variables, monedas (USD vs. MXN) y reglas de valores nulos. | Completado <br> 176 tipos de datos |
| `outputs/` | Entregables | Gráficos exportados (`.png`) y tablas resumen para presentación ejecutivo. | Pendiente |

---

### Modelo de Datos Propuesto (Esquema Estrella Ligero)

Para evitar duplicidad de métricas al cruzar distintas granularidades (búsquedas por fecha, comportamiento omnicanal y etapas de embudo) sin infraestructura en la nube, el proyecto se diseña para correr sobre **SQLite (`sqlite3`) / DuckDB**:

* **Tablas de Hechos (*Facts*):**
  * `fact_omnichannel_events`: eventos de usuario por país, plataforma (`iOS`/`Android`), punto de contacto (`App`, `Web`, `POI`), exposición publicitaria y conversión.
  * `fact_trends_mx`: evolución de interés de búsqueda en México y variación porcentual.
  * `fact_aeo_visibility`: menciones y citas de Walmart vs. competidores en respuestas de motores de IA.
  * `fact_funnel_simulated`: recorrido simulado (`Visit` $\rightarrow$ `Product_View` $\rightarrow$ `Add_to_Cart` $\rightarrow$ `Checkout` $\rightarrow$ `Purchase`).
* **Tablas de Dimensiones (*Dimensions*):** `dim_date`, `dim_brand_competitor` y `dim_category`.

---

### Próximos Pasos
- [ ] Exportar y subir el notebook terminado desde Google Colab a `notebooks/`.
- [ ] Modularizar las reglas de limpieza en `src/01_clean_omnichannel.py`.
- [ ] Completar `docs/data_dictionary.md` con las reglas de homologación entre ingresos anuales (US) y mensuales estimados (MX).
- [ ] Generar visualizaciones clave del embudo y comparativa US vs. MX en `outputs/figures/`.
