# 🚀 Observatorio Crossref en Microsoft Fabric

Solución end-to-end de ingeniería de datos en **Microsoft Fabric**: Arquitectura Medallion, ingesta incremental con PySpark gestionada por control de Watermark y modelo semántico en modo **Direct Lake** para monitorear la actividad de la API pública de Crossref.

---

## 📌 Descripción del Proyecto

El **Observatorio Crossref** es una solución diseñada para monitorear, integrar e inspeccionar de manera continua la actividad de publicaciones científicas de 5 revistas académicas de alto impacto:
* *Nature*
* *Science*
* *PLOS One*
* *Scientific Reports*
* *Nature Communications*

A través del consumo de la API REST pública de Crossref, el sistema ingiere metadatos bibliográficos, ejecuta transformaciones de limpieza y deduplicación en capas, y expone un modelo semántico analítico optimizado para consultar tendencias semanales y evaluar la completitud de los datos en tiempo real.

---

## 🛠️ Aspectos Técnicos Destacados

* **Ingesta Incremental Robustecida:** Carga inicial acotada a los 70 días anteriores. Cargas subsecuentes gestionadas mediante tabla de control de Watermark (UTC) con un solapamiento de 24 horas (`from-update-date` / `until-update-date`) para capturar actualizaciones tardías de metadatos.
* **Control de Inmutabilidad y MERGE:** Deduplicación por clave de DOI (`doi_key`) en la capa Silver para evitar registros duplicados producto del solapamiento.
* **Orquestación Automática:** Data Pipeline programado para ejecución diaria a las 08:00 UTC con reintentos configurados.
* **Modelado y Consumo Direct Lake:** Modelo semántico optimizado en modo Direct Lake con medidas DAX para evaluar variaciones semanales y porcentajes de cobertura de metadatos.

---

## 🏗️ Arquitectura Técnica en Microsoft Fabric

La solución está construida sobre una **Arquitectura Medallion** en un Lakehouse de Fabric:

```text
[ API Crossref ] 
       │
       ▼ (PySpark + Watermark Overlap 24h)
┌──────────────┐
│  BRONZE      │ ➔ Archivos JSON y tabla `bronze.crossref_raw_pages`
└──────┬───────┘
       │
       ▼ (Deduplicación & MERGE por DOI)
┌──────────────┐
│  SILVER      │ ➔ Tabla Delta `silver.publications` (DOIs únicos)
└──────┬───────┘
       │
       ▼ (Recálculo de agregaciones)
┌──────────────┐
│  GOLD        │ ➔ Tablas de actividad semanal, editoriales, metadatos y calidad
└──────┬───────┘
       │
       ▼ (Conexión Direct Lake)
[ Modelo Semántico Direct Lake ] ➔ `SM_Crossref_Observatorio`
```

---

## 🎯 Preguntas de Negocio e Indicadores Clave (KPIs)

El modelo semántico y las medidas analíticas responden dinámicamente a las siguientes cuestiones operativas:

* **Clasificación por Tipo de Documento:** Categorización automática de las obras según la taxonomía de la API de Crossref (enfocada en `journal-article`).
* **Calidad y Completitud de Metadatos:** Monitoreo continuo del porcentaje de publicaciones que cuentan con:
  * 🆔 Identificador digital de autor (**ORCID**)
  * 📝 Resumen técnico (**Abstract**)
  * 🔓 Cobertura de **Licencia Abierta**
* **Tendencia Semanal:** Cálculo de promedios móviles a 4 semanas y porcentaje de variación de publicaciones en la última semana cerrada.

---

## 📁 Estructura del Repositorio

```text
.
├── NB_Carga_Incremental.py    # Script PySpark para ingesta incremental (Bronze, Silver, Gold y Watermark)
├── medidas_dax.md             # Fórmulas y definiciones DAX para el Modelo Semántico Direct Lake
└── README.md                  # Documentación principal del proyecto
```

---

## 👤 Créditos y Reconocimientos

Proyecto desarrollado tomando como referencia la arquitectura y caso práctico expuesto por **Vicente Antonio Magallanes** en **Data Days 2026**.
