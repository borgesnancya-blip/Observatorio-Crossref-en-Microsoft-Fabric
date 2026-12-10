# 📐 Medidas DAX - Observatorio Crossref (Direct Lake)

Este documento contiene las fórmulas DAX adaptadas al esquema físico nativo en Delta Lake del modelo semántico `SM_Crossref_Observatorio` en Microsoft Fabric.

---

## 📊 Medidas de Actividad y Tendencia Semanal (Tabla `journal_weekly_activity`)

```dax
// Recuento básico de publicaciones por semana
Publicaciones nuevas = 
SUM('journal_weekly_activity'[new_publications])

// Publicaciones de la última semana cerrada
Publicaciones última semana = 
VAR _lunesActual = TODAY() - WEEKDAY(TODAY(), 2) + 1
VAR _semanaCerrada = 
    MAXX(
        FILTER(ALL('calendar_week'[week_start]), 'calendar_week'[week_start] < _lunesActual),
        'calendar_week'[week_start]
    )
RETURN 
    CALCULATE([Publicaciones nuevas], 'calendar_week'[week_start] = _semanaCerrada)

// Promedio móvil de las 4 semanas previas a la última cerrada
Media cuatro semanas previas = 
VAR _lunesActual = TODAY() - WEEKDAY(TODAY(), 2) + 1
VAR _semanaCerrada = 
    MAXX(
        FILTER(ALL('calendar_week'[week_start]), 'calendar_week'[week_start] < _lunesActual),
        'calendar_week'[week_start]
    )
VAR _totalPrevio = 
    CALCULATE(
        [Publicaciones nuevas],
        FILTER(
            ALL('calendar_week'[week_start]),
            'calendar_week'[week_start] >= _semanaCerrada - 28 && 'calendar_week'[week_start] < _semanaCerrada
        )
    )
RETURN 
    DIVIDE(_totalPrevio, 4)

// Porcentaje de variación frente al promedio de 4 semanas
Variación frente a cuatro semanas = 
DIVIDE(
    [Publicaciones última semana] - [Media cuatro semanas previas],
    [Media cuatro semanas previas]
)

// Ventana móvil visual de las últimas 5 semanas
Publicaciones últimas cinco semanas = 
VAR _ultima = MAXX(ALL('calendar_week'[week_start]), 'calendar_week'[week_start])
VAR _semana = MAX('calendar_week'[week_start])
RETURN 
    IF(_semana >= _ultima - 28 && _semana <= _ultima, [Publicaciones nuevas])
```

---

## 🔬 Medidas de Calidad y Completitud de Metadatos (Tabla `journal_quality_summary`)

```dax
// Recuento total de publicaciones observadas
Publicaciones observadas = 
SUM('journal_quality_summary'[publications])

// Porcentaje de registros con identificador ORCID
Porcentaje con ORCID = 
DIVIDE(SUM('journal_quality_summary'[with_orcid]), [Publicaciones observadas])

// Porcentaje de registros con resumen (Abstract)
Porcentaje con resumen = 
DIVIDE(SUM('journal_quality_summary'[with_abstract]), [Publicaciones observadas])

// Porcentaje de registros con licencia abierta
Porcentaje con licencia = 
DIVIDE(SUM('journal_quality_summary'[with_license]), [Publicaciones observadas])
```

---

## 🏢 Medidas por Editorial, Tipo de Documento y Ejecución

```dax
// Publicaciones por editorial (Tabla: publisher_summary)
Publicaciones por editorial = 
SUM('publisher_summary'[publications])

// Porcentaje de concentración de la editorial sobre el total
Porcentaje de editorial = 
DIVIDE(
    [Publicaciones por editorial],
    CALCULATE([Publicaciones por editorial], REMOVEFILTERS('publisher_summary'[publisher_name]))
)

// Publicaciones clasificadas por tipo de obra (Tabla: document_type_summary)
Publicaciones por tipo = 
SUM('document_type_summary'[publications])

// Monitoreo de estado de la última carga del Pipeline (Tabla: crossref_runs)
Estado última carga = 
VAR _estado = MAXX(TOPN(1, 'crossref_runs', 'crossref_runs'[finished_at], DESC), 'crossref_runs'[status])
RETURN 
    SWITCH(_estado, 
        "Succeeded", "Correcta", 
        "Failed", "Fallida", 
        _estado
    )
```
