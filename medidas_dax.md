# 📐 Medidas DAX - Observatorio Crossref (Direct Lake)

Este documento contiene las fórmulas DAX utilizadas en el modelo semántico `SM_Crossref_Observatorio` en Microsoft Fabric.

---

## 📊 Medidas de Actividad y Tendencia Semanal (Tabla Actividad Semanal)

```dax
// Recuento básico de publicaciones por semana
Publicaciones nuevas = 
SUM('Actividad semanal'[Recuento semanal])

// Publicaciones de la última semana cerrada
Publicaciones última semana = 
VAR _lunesActual = TODAY() - WEEKDAY(TODAY(), 2) + 1
VAR _semanaCerrada = 
    MAXX(
        FILTER(ALL('Semanas'[Semana]), 'Semanas'[Semana] < _lunesActual),
        'Semanas'[Semana]
    )
RETURN 
    CALCULATE([Publicaciones nuevas], 'Semanas'[Semana] = _semanaCerrada)

// Promedio móvil de las 4 semanas previas a la última cerrada
Media cuatro semanas previas = 
VAR _lunesActual = TODAY() - WEEKDAY(TODAY(), 2) + 1
VAR _semanaCerrada = 
    MAXX(
        FILTER(ALL('Semanas'[Semana]), 'Semanas'[Semana] < _lunesActual),
        'Semanas'[Semana]
    )
VAR _totalPrevio = 
    CALCULATE(
        [Publicaciones nuevas],
        FILTER(
            ALL('Semanas'[Semana]),
            'Semanas'[Semana] >= _semanaCerrada - 28 && 'Semanas'[Semana] < _semanaCerrada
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
VAR _ultima = MAXX(ALL('Semanas'[Semana]), 'Semanas'[Semana])
VAR _semana = MAX('Semanas'[Semana])
RETURN 
    IF(_semana >= _ultima - 28 && _semana <= _ultima, [Publicaciones nuevas])
```

---

## 🔬 Medidas de Calidad y Completitud de Metadatos (Tabla Revistas)

```dax
// Recuento total de publicaciones observadas
Publicaciones observadas = 
SUM('Revistas'[Publicaciones])

// Porcentaje de registros con identificador ORCID
Porcentaje con ORCID = 
DIVIDE(SUM('Revistas'[Con ORCID]), [Publicaciones observadas])

// Porcentaje de registros con resumen (Abstract)
Porcentaje con resumen = 
DIVIDE(SUM('Revistas'[Con resumen]), [Publicaciones observadas])

// Porcentaje de registros con licencia abierta
Porcentaje con licencia = 
DIVIDE(SUM('Revistas'[Con licencia]), [Publicaciones observadas])
```

---

## 🏢 Medidas por Editorial y Tipo de Documento

```dax
// Publicaciones por editorial
Publicaciones por editorial = 
SUM('Editoriales'[Publicaciones])

// Porcentaje de concentración de la editorial sobre el total
Porcentaje de editorial = 
DIVIDE(
    [Publicaciones por editorial],
    CALCULATE([Publicaciones por editorial], REMOVEFILTERS('Editoriales'[Editorial]))
)

// Publicaciones clasificadas por tipo de obra
Publicaciones por tipo = 
SUM('Tipos de documento'[Publicaciones])

// Monitoreo de estado de la última carga del Pipeline
Estado última carga = 
VAR _estado = MAXX(TOPN(1, 'Ejecuciones', 'Ejecuciones'[Fin], DESC), 'Ejecuciones'[Estado])
RETURN 
    SWITCH(_estado, 
        "Succeeded", "Correcta", 
        "Failed", "Fallida", 
        _estado
    )
```
