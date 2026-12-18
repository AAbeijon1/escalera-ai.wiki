# Arquitectura

![Arquitectura del repositorio Escalera-AI](https://raw.githubusercontent.com/wiki/AAbeijon1/escalera-ai/images/arquitectura-repositorio.png)

Escalera AI es una **arquitectura MLOps modular orientada a visión por computadora y gestión
de datos visuales**. Separa la captura, la inferencia (detección + OCR), la lógica de negocio
y la visualización en servicios independientes que conversan a través de **PostgreSQL** y
notificaciones asíncronas **`LISTEN/NOTIFY`**.

---

## 1. Los 6 bloques del sistema

| Bloque | Directorio | Responsabilidad | Tecnología clave |
|---|---|---|---|
| **Captura y reconocimiento visual** | `capture/`, `objects/`, `ocr/` | Bajar video, detectar vehículos/patentes/escalera, leer la patente | FFmpeg, RTSP, YOLOv8, OpenCV, Shapely, LLM visión |
| **Eventos y monitoreo** | `events/`, `dashboard/` | Consolidar eventos y monitorearlos en tiempo real | PostgreSQL `LISTEN/NOTIFY`, FastAPI, Jinja2, vanilla JS |
| **Mantenimiento e higiene** | `cleanup/`, `config/` | Limpiar datos intermedios, esquema y ajustes | SQL, psycopg2, cron |
| **Despliegue y ejecución remota** | `*.sh`, `start*.sh` | Arranque de servicios y despliegue remoto | Bash, rsync/SSH, systemd, uvicorn |
| **Generación y visualización** | `visualize_rois.py`, `generarprompt.py` | Validar ROIs sobre video y empaquetar contexto de código para LLMs | OpenCV, Python |
| **Reglas de calidad** | `qa_rules.md`, correcciones, retraining | Checklists funcionales y captura de muestras para reentrenar | Markdown, auditoría IA |

---

## 2. Vista de componentes

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                             SERVICIOS PYTHON                                 │
│                                                                              │
│  capture/main.py ──► capture.parquet          (manifiesto de clips)          │
│  capture/*.mp4   ──► /srv/capture/data/CAMxx                                  │
│                                                                              │
│  objects/main.py ──► PostgreSQL: objects     ──NOTIFY objects_done──┐        │
│        │  YOLOv8n + YOLOv8m (noche) + escaleras.pt + ROI Shapely     │        │
│        └─ borra el MP4 local al procesar                             ▼        │
│                                                         ocr/main.py           │
│                                                         LISTEN objects_done   │
│                                                         LLM visión (OpenRouter)│
│                                                         + whitelist difusa      │
│                                                              │               │
│                                                              ▼               │
│                                                    PostgreSQL: tracking       │
│                                                       ──NOTIFY ocr_done──┐   │
│                                                                         ▼   │
│                                                              events/main.py   │
│                                                              LISTEN ocr_done  │
│                                                              tracking → events│
│                                                                          │   │
└──────────────────────────────────────────────────────────────────────────┼───┘
                                                                           ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  dashboard/app (FastAPI :8051)                                               │
│  ├── auth (sesión / login)                                                   │
│  ├── eventos & KPIs        ├── reportes diarios (SMTP)                       │
│  ├── forense (imágenes/clips) └── vigilancia automática (loop 10 s)          │
│  │       ├── Juez 1: qwen3-vl-30b (¿falso positivo?)                         │
│  │       ├── Juez 2: GLM-4 (auditoría externa opcional)                      │
│  │       └── alertas: correo con PDF + imágenes                              │
│  └── mantenimiento: limpiezas, auditoría, ingreso manual, auditoría nocturna │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Flujo end-to-end de un vehículo

1. **Captura**: `capture` baja del NVR el clip de 1 minuto correspondiente (vía RTSP
   playback) y lo re-encodea a 4 FPS / H.264 CRF 28. Registra métricas en
   `capture.parquet`. Trabaja con 3 hilos por canal y un gap mínimo de 4 min.
2. **Detección y tracking**: `objects` detecta vehículos con **YOLOv8n** (clases 2, 5, 7),
   valida el centro contra el polígono **ROI include/exclude**, recorta el vehículo y
   ejecuta el modelo de partes **`escaleras.pt`** (clases `autosinescalera`,
   `autoconescalera`, `patente`/`plate`/etc.). Guarda el recorte JPEG (BYTEA) en
   `objects` con `track_id`, centroide y confianza. Al terminar emite `NOTIFY objects_done`.
3. **OCR**: `ocr` despierta con `objects_done`, agrupa los recortes de patente de un mismo
   `track_id`, los combina en una imagen y consulta al **LLM multimodal** (OpenRouter).
   Fuerza formato argentino (**Mercosur `LL NNN LL`** o **viejo `LLL NNN`**) y corrige
   contra la **whitelist** (120 patentes) con fuzzy matching ≥ 75 %. Persiste en `tracking`
   y emite `NOTIFY ocr_done`.
4. **Eventos**: `events` calcula `has_escalera` (más detecciones `autoconescalera` que
   `autosinescalera`) y la dirección (`OUT` si el centroide X creció entre primer y último
   frame; `IN` en caso contrario). Inserta en `events` y elimina `tracking`/`objects` del
   track en la misma transacción.
5. **Observación**: el dashboard muestra KPIs, tabla paginada, imágenes y trazabilidad
   forense. Un loop de fondo analiza desvíos y manda alertas/reportes.
6. **Higiene**: `cleanup` borra de `objects` cualquier `track_id` ya procesado.

---

## 4. Decisiones de arquitectura

| Decisión | Motivo |
|---|---|
| **Desacople por `LISTEN/NOTIFY`** | Cada etapa avanza por eventos de PostgreSQL; no hay polling entre servicios y se toleran caídas (cada servicio procesa backlog al arrancar). |
| **Downsample a 4 FPS** | Un vehículo cruza el portón en segundos; 4 FPS alcanzan para detectar y leer la patente con una fracción del cómputo y del almacenamiento. |
| **Dos modelos YOLO + ROIs** | Detectar el vehículo entero y después sus partes sobre el recorte (con padding del 100 % alrededor de la escalera) mejora el contexto y evita falsos positivos. |
| **OCR con LLM multimodal** | Generaliza mejor que OCR clásico ante ángulos, noche y movimiento; el prompt obliga el formato y la whitelist corrige confusiones típicas (`O`/`0`, `I`/`1`). |
| **Doble juez IA para alertas** | Una alerta sensible (vehículo que vuelve sin escalera) tiene dos instancias: modelo multimodal + GLM-4; recién si ambas confirman se dispara la alerta. |
| **Imágenes en BYTEA + thumbnails** | Evidencia autocontenida para auditoría y reconstrucción de casos sin depender de archivos externos. |
| **Correcciones vía `events_user_override`** | Las decisiones humanas/IA no pisan el dato crudo: quedan en una tabla aparte que el dashboard prioriza al consultar. |
| **Arquitectura separada para reentrenamiento** | Las correcciones de falsos positivos se guardan como muestras etiquetadas para mejorar el modelo. |

---

## 5. Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Lenguaje / runtime | Python 3, virtualenv, `.env` (`python-dotenv`) |
| Visión | Ultralytics YOLOv8 (`n`/`m` + modelo custom), OpenCV, NumPy, Shapely |
| Video / redes | FFmpeg, RTSP playback de NVR, `requests` |
| OCR / IA | `openai` SDK contra OpenRouter (multimodal), `rapidfuzz` para fuzzy |
| Datos | PostgreSQL, `psycopg2` (`RealDictCursor`), SQL (`init_db.sql`) |
| Backend / UI | FastAPI, uvicorn, Jinja2, Starlette Session, HTML/JS/CSS vanilla, ReportLab (PDF) |
| Comunicaciones | SMTP (correo), `smtplib` / MIME |
| Operación | Bash, cron, systemd, rsync/SSH, logs de aplicación |

---

## 6. Datos y persistencia (visión general)

| Tabla | Rol |
|---|---|
| `objects` | Detecciones crudas por frame (clase, confianza, bounding box, centroide, imagen JPEG). Se purga al procesarse. |
| `tracking` | Resultado OCR y conteo de escalera por track, en tránsito hacia evento. |
| `events` | Evento final consolidado (dirección, escalera, patente, imágenes y thumbnails, timestamp). |
| `whitelist` | Patentes autorizadas/conocidas usadas para corrección difusa. |
| `events_user_override` | Correcciones manuales/IA de patente, dirección, escalera y autorización. |
| `sent_alerts` | Control de duplicados: alertas ya enviadas por evento. |
| `events_deleted` | Registro de eventos eliminados (auditoría). |
| `ai_deep_clean_log` | Log de limpiezas profundas asistidas por IA. |
| `night_detections` | Detecciones del modo nocturno. |

> El detalle de cada tabla, índices y flujos está en **[Pipeline de Visión](Pipeline-de-Vision)**.
