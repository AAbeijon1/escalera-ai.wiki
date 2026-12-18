# Pipeline de Visión (capture → objects → ocr → events → cleanup)

Cinco servicios independientes encadenados por **tablas de PostgreSQL** y **notificaciones
`LISTEN/NOTIFY`**. Cada uno arranca, procesa pendientes (backlog) y queda escuchando.

```text
capture ──► capture.parquet
capture ──► archivos MP4 (1 min, 4 FPS)
objects ──► INSERT objects ──► NOTIFY objects_done
ocr     ──► INSERT tracking ──► NOTIFY ocr_done
events  ──► INSERT events ──► DELETE tracking/objects
cleanup ──► DELETE objects ya procesados (cron)
```

---

## 1. `capture` — Ingesta de video desde el NVR

| Aspecto | Implementación |
|---|---|
| Fuente | NVR por **RTSP playback** con `starttime`/`endtime` por canal |
| Clip | **1 minuto** (`CLIP_DURATION_MIN` configurable) |
| Descarga | `ffmpeg -rtsp_transport tcp -i <rtsp> -c copy` (copia directa, sin re-encode) |
| Normalización | Re-encode a **4 FPS**, `libx264`, `-preset fast`, `-crf 28`, `yuv420p` |
| Paralelismo | **3 workers (hilos + cola)** por canal (`STREAMS_PER_CHANNEL`) |
| Ventana segura | No pide clips que terminen dentro de los últimos **4 min** (`MIN_GAP_MINUTES`) |
| Backlog | Al arrancar lee `capture.parquet` y descarga los minutos faltantes desde el último clip |
| Manifiesto | `capture.parquet`: `timestamp`, `filename`, `saved`, `download_duration_sec`, `original_size_bytes`, `final_size_bytes`, `frame_count` |
| Métricas | Peso original→final, frames con `ffprobe`, duración de descarga por minuto |
| Zona horaria | `America/Argentina/Buenos_Aires` |
| Limpieza | Borra el archivo temporal raw tras re-encodear |
| Canales | Configurado en `CHANNELS` (hoy canal 16; el repo incluye config de cámaras 16 y 17) |

`capture/init_capture_parquet.py` inicializa el manifiesto con un registro semilla.
`capture/start.sh` activa el virtualenv y ejecuta `python main.py` como proceso
persistente.

**Valor:** el almacenamiento y el cómputo aguas abajo se reducen drásticamente al guardar
solo 4 cuadros/segundo en H.264 CRF 28, sin perder capacidad de detectar un vehículo que
cruza el portón en segundos.

---

## 2. `objects` — Detección, tracking y partes del vehículo

### Modelos y configuración

| Pieza | Valor / archivo |
|---|---|
| Detector de vehículos | **YOLOv8n** (`yolov8n.pt`) en modo día, clases COCO **2, 5, 7** (auto, bus, camión) |
| Detector nocturno | **YOLOv8m** (`yolov8m.pt`) |
| Detector de partes | **`escaleras.pt`** (modelo custom) |
| Clases de interés | `patente` (o `plate`/`patent`/`chapa`), `parabrisas`, `autosinescalera`, `autoconescalera` |
| Cámaras | `objects/config/cameras.yaml` y `cameras_16_y_17.yaml` |
| ROI | Polígonos `include` y `exclude` + `linea_verde` por cámara |
| Validación ROI | `shapely` (`Point` dentro de `Polygon` include y fuera de exclude) |
| Umbrales | `YOLO_CONF_VEHICLE=0.25`, `YOLO_CONF_PLATE=0.25`, noche `YOLO_CONF_NIGHT=0.2` |
| Polling | `CHECK_INTERVAL=10 s` buscando nuevos `.mp4` en la carpeta de cada cámara |
| Escritura | `INSERT INTO objects (...)` con `processed=false` |
| Aviso | `NOTIFY objects_done` al terminar cada video |
| Disco | Borra el MP4 procesado (y opcionalmente borrado remoto por SSH) |

### Lógica por frame (~4 FPS)

1. Escanea la carpeta de la cámara; ignora videos ya registrados en `objects`.
2. Por cada vehículo detectado valida el centroide contra la ROI (`include` / `exclude`).
3. Recorta el vehículo y corre el modelo de partes sobre el recorte.
4. Para clases de escalera (`autosinescalera` / `autoconescalera`) amplía el recorte
   **100 % en cada dirección** para dar contexto (la escalera sobresale del techo).
5. Vuelve a validar el centro de la parte contra la ROI.
6. Guarda el recorte JPEG (calidad 95) en `objects.data` con bounding box, aspecto, píxeles,
   centroide, frame, timestamp del video y `track_id`; `processed=false`.
7. Inserta una fila marcador (`DAY_BATCH` / `NIGHT_BATCH`) para indicar que el video ya fue
   recorrido y emite `NOTIFY objects_done` dentro de la misma transacción.

### Modo nocturno

- Se activa por horario configurado en `dashboard/config/night_detection.json`
  (`enabled`, `start_time`, `end_time`, destinatarios).
- Usa **YOLOv8m** y recorre frames cada ~3 segundos (hasta agotar el video) para reducir costo.
- Inserta en `night_detections`, crea un evento `NOCTURNO` sin escalera y envía un
  **correo de alerta** con la imagen y la hora.
- En modo día, el frame se procesa con `YOLO` tracking persistente (`persist=True`).

### Identificación de tracks

El docstring del módulo define un ID de track legible: **cámara + HHMM + ID de YOLO**
(por ejemplo, canal 16 a las 07:57 con track 143). En el código actual el `track_id` que se
persiste en `objects` es el ID que asigna YOLO por video; el OCR agrupa por ese `track_id`.

---

## 3. `ocr` — Lectura de patente con LLM multimodal + whitelist

`ocr/main.py` (532 líneas) es un servicio event-driven:

1. `LISTEN objects_done` (con backlog inicial al arrancar).
2. Busca `track_id` con imágenes de patente que todavía no estén en `tracking`.
3. Junta **todas las capturas de patente del mismo track** y las combina en una sola
   imagen (más ángulos/frames = más chances de leer bien).
4. Llama a un **LLM multimodal vía OpenRouter** (SDK `openai`, modelo por defecto
   `qwen/qwen3-vl-30b-a3b-instruct`, configurable por `LLM_MODEL`) con un prompt que
   exige devolver solo la patente y respetar estrictamente los formatos argentinos:
   - **Mercosur:** `LL NNN LL`
   - **Formato viejo:** `LLL NNN`
   - Si duda, mantiene el formato con `?`.
5. Normaliza y pasa por `force_argentine_format()`: mapea caracteres ambiguos típicos
   (`O/Q/D→0`, `I/l/|→1`, `Z→2`, `S→5`, `B→8`, `G→6`) y devuelve la mejor interpretación
   Mercosur u OLD.
6. **Corrección difusa con whitelist:** `ocr/config/whitelist.txt` (120 patentes) cargada a
   un set; `rapidfuzz` busca la coincidencia más cercana con umbral **75 %**:
   - match exacto o difuso → reemplaza la patente por la de whitelist y marca `whitelist_hit`.
7. Guarda en `tracking`: patente raw/normalizada/confianza/validez/formato, `whitelist_hit`,
   conteos y coordenadas de `autosinescalera`/`autoconescalera` y mejores imágenes
   (patente, parabrisas, auto con/sin escalera) + thumbnails.
8. `NOTIFY ocr_done`.

`ocr/sync_whitelist.py` sincroniza la tabla `whitelist` de PostgreSQL con el archivo de texto.
La UI permite administrar la whitelist vía API.

**Valor:** el LLM aporta tolerancia a sombras/ángulos/noche y el determinismo del formato +
whitelist evita los errores típicos de OCR (`0/O`, `1/I`).

---

## 4. `events` — Consolidación de eventos

`events/main.py` (246 líneas) escucha `ocr_done` y procesa `tracking`:

- **¿Tiene escalera?** `has_escalera = count_autoconescalera > count_autosinescalera`
  (más evidencia de escalera "con" que "sin").
- **Dirección:** lee los `centroid_x` de `objects` del track ordenados por frame:
  - si `último_x − primer_x > 0` → **`OUT`**
  - si no → **`IN`** (por defecto)
- Selecciona la imagen del auto según `has_escalera` (con/sin escalera).
- Inserta el evento en `events` (`ON CONFLICT (track_id) DO NOTHING`) con patente,
  dirección, escalera, imágenes + thumbnails y `event_timestamp = last_seen`.
- Si insertó, **borra `tracking` y `objects` del track** en la misma transacción.
- Ante error: `rollback` de todo el lote; reconecta a los 5 s si se cae la conexión.
- Heartbeat cada 30 s; `poll()` cada 0.5 s.

### Modelo de datos (PostgreSQL, base `escalera`)

`config/init_db.sql` crea las 4 tablas base:

| Tabla | Campos relevantes |
|---|---|
| `objects` | `id`, `camera_id`, `file`, `video_timestamp`, `frame`, `track_id`, `class_name`, `confidence`, `data` (JPEG), `centroid_x/y`, `width`, `height`, `aspect_ratio`, `pixels`, `processed`, `created_at` + índices por `file`, `processed`, `class_name`, `camera_id` |
| `tracking` | `track_id`, `camera_id`, patente (raw/norm/conf/valid/fmt), `whitelist_hit`, `first_seen`/`last_seen`, conteos y boxes `autosinescalera`/`autoconescalera`, imágenes y thumbnails |
| `events` | `event_id`, `track_id` (unique), `camera_id`, `has_escalera`, `direccion` (`IN`/`OUT` con CHECK), imágenes auto/patente/parabrisas + thumbs, `patente_norm`, `patente_is_valid`, `event_timestamp`, `created_at` |
| `whitelist` | `plate` (PK), `nota`, `created_at` |

Tablas auxiliares que crea el dashboard o se asumen en runtime:
`events_user_override` (overrides de `user_plate`, `user_auth`, `user_direction`,
`user_has_escalera`), `sent_alerts` (deduplicación de alertas), `events_deleted`
(auditoría de borrados), `ai_deep_clean_log` (log de limpiezas IA) y `night_detections`
(detecciones nocturnas).

`config/clean_db.sql` vacía `events`, `tracking`, `objects` y `whitelist` (para entornos de
prueba/reset).

---

## 5. `cleanup` — Higiene de la base

`cleanup/cleanup_orphaned_data.py` (74 líneas):

```sql
DELETE FROM objects
WHERE track_id IN (SELECT track_id FROM tracking
                   UNION
                   SELECT track_id FROM events);
```

- Elimina recortes ya procesados que siguen ocupando espacio/BYTEA.
- Pensado para ejecutarse **por cron cada 5 minutos**.
- Reutiliza la configuración `.env` de `events`.
- Garantiza que la tabla de trabajo `objects` no crezca indefinidamente.

### Resumen de eficiencia del pipeline

| Mecanismo | Efecto |
|---|---|
| 4 FPS + CRF 28 | Menos bytes por clip y menos frames a inferir |
| 3 workers por canal | Descarga/re-encode en paralelo mientras otro clip espera |
| Gap de 4 min | Margen de seguridad del NVR; evita clips incompletos |
| Backlog por parquet | No se pierde nada si el servicio estuvo caído |
| Modelo de partes sobre recorte | Inferencia más barata y precisa que detectar todo en el frame |
| Agrupación de crops por track | Un solo llamado al LLM por vehículo, no uno por frame |
| Formato forzado + whitelist | Menos revisiones manuales por patentes inválidas |
| `LISTEN/NOTIFY` | Sin polling intensivo entre servicios; reacción casi inmediata |
| Cleanup + borrado de MP4 | Evita crecimiento ilimitado de disco y de `objects` |
