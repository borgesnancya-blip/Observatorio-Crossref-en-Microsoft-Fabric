# 📊 Observatorio Crossref en Microsoft Fabric: Arquitectura Medallion & Ingesta Incremental

Este proyecto implementa una solución de **ingeniería de datos y analítica end-to-end en Microsoft Fabric**, diseñada para monitorear e integrar la actividad de publicaciones de cinco revistas científicas relevantes (*Nature*, *Science*, *PLOS One*, *Scientific Reports* y *Nature Communications*) consumiendo la API pública de **Crossref**.

> 🙏 **Agradecimiento y Créditos:** Proyecto desarrollado siguiendo el caso práctico y la guía de **Vicente Antonio Magallanes** en el programa **Data Days 2026**.

---

## 🎯 Alcance y Preguntas de Negocio

El observatorio responde a cinco preguntas estratégicas sobre la actividad de metadatos analizados:

1. **Volumen Semanal:** ¿Cuántos registros nuevos incorpora cada revista por semana?
2. **Tendencia y Variación:** ¿Qué revistas aumentan o reducen su actividad frente a la media de las 4 semanas anteriores?
3. **Concentración por Editorial:** ¿Qué editoriales concentran la mayor parte de las publicaciones observadas?
4. **Distribución por Tipo de Documento:** ¿Cómo se clasifican las obras (ej. 100 % *journal-article*)?
5. **Calidad y Completitud de Metadatos:** ¿Qué porcentaje de registros cuenta con ORCID (53,7 %), resumen (40,6 %) y licencia abierta (98,3 %)?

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
       │
       ▼
[ Reporte Power BI (2 Páginas) ] ➔ Pulso Semanal & Composición de Metadatos
Aspectos Clave de Ingeniería:
Ingesta Incremental Robustecida: Carga inicial acotada a los 70 días anteriores. Cargas subsecuentes gestionadas mediante tabla de control de Watermark (UTC) con un solapamiento de 24 horas (from-update-date / until-update-date) para capturar actualizaciones tardías de metadatos.
Control de Inmutabilidad y MERGE: Deduplicación por clave de DOI (doi_key) en la capa Silver para evitar registros duplicados producto del solapamiento.
Orquestación Automática: Data Pipeline programado para ejecución diaria a las 08:00 con reintentos configurados.
Modelado y Consumo Direct Lake: Modelo semántico optimizado en modo Direct Lake con medidas DAX para variaciones semanales y porcentajes de cobertura de metadatos.
📁 Estructura del Repositorio
.
├── notebooks/
│   └── crossref_incremental.py      # Código PySpark (Bronze, Silver, Gold y Control)
├── informe/
│   ├── Observatorio_Crossref.pbip    # Proyecto del reporte Power BI
│   └── definition/                   # Definiciones TMDL del Modelo Semántico Direct Lake
└── README.md                         # Documentación principal del pr
