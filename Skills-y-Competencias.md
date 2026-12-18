# Skills y Competencias

Esta página muestra las **habilidades técnicas demostradas** por el repositorio, con la
evidencia concreta (archivos, patrones y números) para que sea verificable.

![Radiografía técnica y stack](https://raw.githubusercontent.com/wiki/AAbeijon1/escalera-ai/images/radiografia-tecnica.png)

---

## Matriz de competencias

| Competencia | Qué demuestra el repo | Evidencia concreta |
|---|---|---|
| **Computer Vision** | Pipeline completo: captura → detección → tracking → OCR → evento | **YOLOv8n/m** + modelo custom `escaleras.pt`; `cv2`; **Shapely** para ROI `include`/`exclude`; tracking con `persist=True`; 4 FPS; recorte con padding 100 %; modo noche con `YOLOv8m`; `visualize_rois.py` |
| **Prompt Engineering / LLM** | OCR multimodal con formato forzado + jueces IA para alertas | Prompts estrictos en `ocr/main.py` y `dashboard/app/utils/ai.py`; salida JSON (`response_format=json_object`), temperatura 0; modelo `qwen3-vl-30b`; juez 2 `glm-4.6v`; interceptor `LL000LL` |
| **Python backend** | Servicios asíncronos y API REST propia | **53 archivos · 7.125 líneas**; FastAPI + 6 routers (~53 rutas), sesiones, Jinja2, `asyncio` (`vigilance_loop`), `threading`/`queue`, `subprocess` (ffmpeg/ffprobe) |
| **Data Engineering / SQL** | Modelo relacional para visión + eventos y operación event-driven | `config/init_db.sql`: 4 tablas base + auxiliares; BYTEA para imágenes/thumbnails; índices; `LISTEN/NOTIFY` (`objects_done`, `ocr_done`); transacciones con borrado de intermedios; KPIs SQL con overrides |
| **Confiabilidad / operación** | Tolerancia a caídas y recuperación | Backlog de parquet en `capture`; backlog al arrancar `events`/`ocr`; reconexión con reintentos; `ON CONFLICT DO NOTHING/DO UPDATE`; dedupe `sent_alerts`; borrado seguro de archivos |
| **DevOps / Linux** | Automatización de despliegue y servicios | **9 scripts shell**; `deploy_to_test.sh` (rsync + systemd restart); `start.sh` por servicio; `espacio.sh` (disco + tamaño de DB); cron para `cleanup`; `logrotate`/logs |
| **QA / Calidad de datos** | Protocolo y herramientas de control | `qa_rules.md` (checklist de auth, KPIs, filtros, APIs, modales); validez de patente; whitelist (120) con fuzzy 75 %; overrides; logs de limpieza; `qa_result.md` |
| **Automatización de procesos** | Reportes, alertas y mantenimiento sin intervención | Loop de vigilancia cada **10 s**; reporte diario 14:30; alertas con doble juez; corrección de falsos positivos; auditoría nocturna; `agent_auditor.py` cada 60 s |
| **Prompt/context engineering para dev** | Herramienta para analizar el repo con LLMs | `generarprompt.py`: empaqueta código fuente (por extensión) en un prompt de contexto para modelos |
| **Documentación técnica** | Reglas de operación y QA | `qa_rules.md`, docstrings y comentarios de lógica en los módulos (falta README raíz — ver roadmap) |
| **Integración de IA** | Varios modelos con fallback/roles | OpenRouter + OpenAI SDK (`openai`), LLM multimodal para OCR, Juez 1 y auditor; GLM-4.6v como segundo juez; API de correo SMTP |

---

## Detalle por área

### 1. Visión por computadora aplicada
- Captura **24/7** de clips de 1 minuto desde NVR (RTSP playback) → normaliza a 4 FPS.
- **Dos etapas de detección**: vehículo completo (YOLOv8) → partes sobre el recorte
  (patente, parabrisas, escalera con/sin) → recorte ampliado para dar contexto.
- **ROIs poligonales** incluidas/excluidas y línea verde configurables por cámara;
  validación ponto-en-polígono que filtra falsos positivos por ubicación.
- **Modo nocturno** con modelo más grande y alertas propias.
- Métricas de captura (tamaño antes/después, duración, frames) en un archivo columnar
  **Parquet**.

### 2. IA generativa y Prompt Engineering
- Prompt de OCR: exige solo la patente, formato Mercosur o viejo, y `?` cuando duda.
- Post-procesamiento determinístico: normalización, mapeo de caracteres ambiguos,
  scoring Mercosur vs OLD y **corrección difusa** con `rapidfuzz`.
- Juez IA 1 con prompt de auditor de seguridad (busca rieles, peldaños, colores, contexto);
  Juez IA 2 GLM-4.6v con prompt propio; respuestas siempre JSON.
- Auto-corrección de casos `LL000LL` con regla de negocio explícita y trazabilidad.

### 3. Ingeniería de datos y backend
- Arquitectura **event-driven con PostgreSQL**: `NOTIFY` dentro de la transacción y
  `LISTEN` en los consumidores.
- Esquema con tablas de tránsito (`objects`, `tracking`) que se purgan al consolidar el
  evento; imágenes en `BYTEA` con thumbnails para UI y PDFs.
- Patrón **override**: nunca se sobreescribe el dato crudo; las correcciones viven en
  `events_user_override` y las consultas lo aplican con `COALESCE`.
- Consultas analíticas: conteos por dirección/estado, whitelist hits, balance de
  escaleras, paginación, filtros múltiples, historial por patente.

### 4. Calidad y operación
- Lista blanca de **120 patentes** sincronizada entre DB y archivo; la UI la administra.
- Protocolo QA documentado (login, KPIs, gráfico, tabla paginada, modal de imagen, filtros,
  APIs críticas, configuración) y reglas de "no borrar/no modificar" para el auditor.
- **Bucle de mejora**: las correcciones de los jueces guardan muestras etiquetadas para
  reentrenamiento.
- Auditor nocturno asíncrono con estado por tarea en background.

### 5. DevOps
- Scripts de arranque por servicio con virtualenv y UTF-8.
- Despliegue a servidor de testing con sincronización (excluyendo datos pesados) + reinicio
  de servicio systemd.
- Chequeo de espacio en disco y tamaño de la base de datos (`espacio.sh`).
- Múltiples parámetros operativos por variable de entorno (duración de clip, gap, workers,
  intervalos, umbrales YOLO).

---

## Stack en una tabla

| Categoría | Tecnologías |
|---|---|
| Lenguaje | Python 3, Bash, SQL, HTML/CSS/JS |
| Visión | Ultralytics YOLOv8 (n/m + custom), OpenCV, NumPy, Shapely, PyYAML |
| Video | FFmpeg / ffprobe, RTSP |
| IA / OCR | OpenRouter (OpenAI SDK), `qwen3-vl-30b`, `glm-4.6v`, `rapidfuzz` |
| Datos | PostgreSQL, psycopg2, Parquet (`pandas`/`pyarrow`), ReportLab |
| Web | FastAPI, uvicorn, Jinja2, Starlette Session, Chart.js |
| Correo | `smtplib`, MIME (HTML + imágenes + PDF) |
| Operación | cron, systemd, rsync/SSH, venv, `.env` |

> **Lectura para la compañía:** este repositorio demuestra capacidad de llevar un
> problema de negocio real (control de escaleras en un portón) desde la **señal de cámara**
> hasta una **alerta confiable con evidencia**, con IA, visión, datos y operación.
