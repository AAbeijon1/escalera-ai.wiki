# Ahorro de Tiempo y Procesos

Esta página resume el **impacto operativo** de Escalera AI para la compañía. Los datos de
inventario (módulos, tablas, frecuencias, modelos) son **reales y verificables en el repo**.
Los **ahorros de horas son estimaciones con supuestos explícitos**, porque el repositorio no
incluye mediciones de volumen de eventos ni una línea base de tiempos previos.

> **Regla de honestidad:** donde no hay dato medido se escribe **sin dato** y se muestra la
> fórmula para recalcularlo con los números reales de operación.

---

## 1. Qué procesos reemplaza el sistema

| Proceso manual previo | Con Escalera AI | Naturaleza del ahorro |
|---|---|---|
| Vigilar el portón por cámaras para registrar entradas/salidas | Servicios persistentes capturan y generan eventos automáticamente | Elimina tarea repetitiva continua |
| Anotar patente y si el vehículo lleva escalera | OCR con LLM + modelo de partes + whitelist | Elimina transcripción manual y errores de tipeo |
| Detectar si un vehículo que sacó escalera volvió sin ella | Alerta automática con doble juez IA y evidencia | Proceso proactivo que antes dependía de que alguien lo note |
| Armar reportes diarios de pendientes/retornos | Reporte por correo a las 14:30 con fotos y tablas | Elimina armado manual de planillas |
| Revisar grabaciones ante un incidente | Vista forense con clips e imágenes ya asociados al evento | Reduce búsqueda de evidencia de decenas de minutos a segundos |
| Clasificar falsos positivos | Jueces IA + corrección con trazabilidad + muestras para reentrenar | Evita revisar alertas falsas y mejora el modelo con el tiempo |
| Mantener la base depurada | `cleanup` cada 5 min + borrado de MP4 procesados | Evita tareas de limpieza y crecimiento de disco/DB |

---

## 2. Estimación de horas ahorradas (con supuestos)

### Supuestos de ejemplo (editables)

| Supuesto | Valor de referencia |
|---|---:|
| Eventos de vehículos por día | **200** (sin dato real en el repo) |
| Tiempo manual por registro (buscar clip, leer patente, anotar escalera) | **1–2 min** |
| Reportes diarios manuales | **2** × 15–30 min |
| Alertas/día que requieren revisión humana | **15** |
| Tiempo manual por alerta (revisar salida y entrada) | **5–10 min** |
| Filtrado de falsos positivos por jueces IA (estimado) | **50–80 %** |
| Investigación de incidentes/día | **2** × 30 min manual → **10 min** con forense |

### Cálculo ilustrativo

| Actividad | Cálculo | Horas/día ahorradas (estimado) |
|---|---|---:|
| Registro manual de eventos | 200 × (1–2 min) | **3,3 – 6,7 h** |
| Armado de reportes diarios | 2 × (15–30 min) | **0,5 – 1,0 h** |
| Triage de alertas | 15 × (5–10 min) × (50–80 %) | **0,6 – 2,0 h** |
| Búsqueda de evidencia en video | 2 × (30→10 min) | **0,7 h** |
| Total | | **≈ 5 – 10 h/día-persona** |

> **Advertencia:** 200 eventos/día es un supuesto, no un dato del repo. El ahorro real
> escala linealmente:
>
> - Registro: `eventos_día × minutos_manual_por_evento / 60`
> - Reportes: `reportes_día × minutos_armado / 60`
> - Alertas: `alertas_día × minutos_revisión × tasa_falsos_positivos / 60`
>
> Si el volumen real es 50 eventos/día, el tramo de registro baja a ~0,8–1,7 h/día.

---

## 3. Ahorro por diseño (sin necesidad de supuestos)

| Mecanismo implementado | Ahorro técnico concreto |
|---|---|
| Captura a **4 FPS** y H.264 CRF 28 | Se descarta el resto de los frames: menos disco y menos cómputo por hora de video |
| **3 workers** por canal | Descarga/re-encode en paralelo; no se encola el backlog |
| Parquet + backfill | Reanudación automática sin reprocesar clips ni perder minutos |
| **LISTEN/NOTIFY** | Etapas reaccionan por evento (sin esperas fijas ni polling pesado) |
| Agrupación de recortes por `track_id` | **1 llamada al LLM por vehículo** en lugar de 1 por frame |
| Whitelist 120 + fuzzy 75 % | Patentes conocidas se corrigen sin intervención |
| Dos jueces IA | Menos alertas falsas enviadas a personas |
| Dedupe `sent_alerts` | Evita alertas repetidas y trabajo duplicado |
| `cleanup` + borrado de MP4 | Controla el crecimiento de DB y disco sin tareas manuales |
| Reporte diario automático | Elimina el armado diario de planillas/recordatorios |
| Forense con clips | Reduce drásticamente el tiempo de búsqueda de evidencia |
| Retraining loop | El esfuerzo de corregir falsos positivos deja de ser solo costo: mejora el modelo |

---

## 4. Ahorro de procesos y riesgo operativo

| Proceso | Antes (sin sistema) | Con el sistema |
|---|---|---|
| **Cobertura horaria** | Depende de que alguien mire cámaras; de noche se pierde | Captura 24/7 + modo nocturno con alerta |
| **Consistencia** | Criterio humano variable para "tiene escalera" | Modelo + reglas + juez IA con doble verificación |
| **Trazabilidad** | Anotaciones en papel/planillas, difíciles de auditar | Evento con imágenes, timestamps, patente, override y auditoría |
| **Retención de evidencia** | Grabaciones sobrescritas sin asociación al caso | Evidencia y clips ligados al evento y conservados según uso |
| **Reportes** | Se preparan solo si alguien tiene tiempo | Automáticos todos los días con destinatarios configurados |
| **Escalabilidad** | Cada cámara o turno exige más personal | El código escala a nuevas cámaras con YAML (ROIs) |
| **Mejora continua** | No existe medición de errores | Cada corrección de falso positivo se guarda etiquetada para reentrenar |
| **Tareas técnicas** | Revisión de discos/DB, limpieza manual | `espacio.sh`, `cleanup` y poda de evidencias |

---

## 5. Cómo convertir la estimación en métrica real

1. **Contar eventos reales**:
   `SELECT date(event_timestamp), count(*) FROM events GROUP BY 1 ORDER BY 1 DESC LIMIT 30;`
2. **Contar alertas enviadas** por día (`sent_alerts`) y tasa de falsos positivos
   corregidos (`events_user_override` donde `user_has_escalera = true`).
3. **Medir tiempo de armado de reporte** con el negocio (encuesta simple: "¿cuánto tardaba
   antes?").
4. **Medir tiempo de investigación** con y sin vista forense.
5. Reemplazar los supuestos de la sección 2 por estas mediciones; el resto del cálculo ya
   está estandarizado.

> Mientras esos datos no existan, **"5–10 h/día" es una estimación**, no una medición.
> Sin dato de volumen real, no se debe presentar como ROI auditado.

---

## 6. En una frase

Escalera AI convierte una tarea **pasiva, repetitiva y dependiente de personas** (mirar
cámaras, anotar patentes, revisar grabaciones, armar reportes) en un **servicio automático
24/7 con IA, evidencia trazable y alertas de alto valor**, liberando horas-operador y
reduciendo pérdidas de escaleras por detección temprana.
