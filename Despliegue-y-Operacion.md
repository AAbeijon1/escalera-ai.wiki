# Despliegue y Operación

El sistema se opera como **5 procesos Python persistentes** + la app web + tareas
programadas, sobre un servidor Linux con PostgreSQL, FFmpeg y acceso al NVR por red.

---

## 1. Servicios

| Servicio | Comando / script | Comunicación |
|---|---|---|
| Captura | `cd capture && python main.py` (`capture/start.sh`) | NVR RTSP → disco + `capture.parquet` |
| Detección y tracking | `cd objects && python main.py` (`objects/start.sh`) | Lee carpetas de cámaras → PostgreSQL (`objects`) + `NOTIFY objects_done` |
| OCR | `cd ocr && python main.py` (`ocr/start.sh`) | `LISTEN objects_done` → OpenRouter → `tracking` + `NOTIFY ocr_done` |
| Eventos | `cd events && python main.py` (`events/start.sh`) | `LISTEN ocr_done` → `tracking` → `events` |
| Dashboard | `cd dashboard && uvicorn app.main:app --host 0.0.0.0 --port 8051` (`start_cliente.sh`, `start_client_remote.sh`) | PostgreSQL, NVR, SMTP, OpenRouter |
| Limpieza | `python cleanup/cleanup_orphaned_data.py` (cron cada 5 min) | PostgreSQL (`objects`) |
| Auditor independiente (opcional) | `python dashboard/agent_auditor.py` | PostgreSQL + LLM + SMTP |

Requisitos de sistema: Python 3 con virtualenv, PostgreSQL, FFmpeg/ffprobe en `PATH`,
acceso de red al NVR (RTSP) y salida a OpenRouter/SMTP.

---

## 2. Configuración

### Variables de entorno (nombres; los valores no se publican)

| Grupo | Variables |
|---|---|
| Base de datos | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` |
| NVR | `NVR_USER`, `NVR_PASS`, `NVR_IP`, `NVR_PORT` |
| IA | `OPENROUTER_API_KEY`, `LLM_MODEL` |
| Correo | `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `ALERT_RECIPIENTS` |
| Captura | `CLIP_DURATION_MIN`, `DELAY_MIN`, `STREAMS_PER_CHANNEL` |
| Procesamiento | `CHECK_INTERVAL`, `YOLO_CONF_VEHICLE`, `YOLO_CONF_PLATE`, `YOLO_CONF_NIGHT` |
| Limpieza opcional remota | variables SSH (`HOSTNAME`, `USER`, `SSH_PORT`) |

Los `.env` **no están versionados** (`.gitignore` excluye `.env`, `*/.env`, videos, modelos
`.pt`, datos, backups y logs). Cada servicio carga su `.env` local.

### Archivos de configuración versionados

| Archivo | Contenido |
|---|---|
| `objects/config/cameras.yaml` | Cámaras, `fuente` (carpeta de videos), `roi.include`, `roi.exclude`, `linea_verde` (canal 16) |
| `objects/config/cameras_16_y_17.yaml` | Cámaras 16 (Portón Principal) y 17 (Portón Lateral) con ROIs |
| `ocr/config/whitelist.txt` | 120 patentes válidas/conocidas (sincronizable con DB vía `ocr/sync_whitelist.py`) |
| `dashboard/config/daily_report.json` | Horario, enabled y destinatarios del reporte diario |
| `dashboard/config/night_detection.json` | Enabled, `start_time` (19:00) y `end_time` (06:00), destinatarios |
| `dashboard/config/glm4_config.json` | Toggle del Juez 2 (auditor GLM-4.6v) |
| `dashboard/config/ll_fix_config.json` | Toggle del corrector automático `LL000LL` |
| `config/init_db.sql` | Esquema base (`objects`, `tracking`, `events`, `whitelist`) |
| `config/clean_db.sql` | Vacía tablas para reset de pruebas |

> Los valores sensibles (credenciales, IPs, correos) se mantienen fuera de esta wiki.
> Ver **[Calidad y Roadmap](Calidad-y-Roadmap)** por hallazgos de seguridad del código.

---

## 3. Puesta en marcha (secuencia sugerida)

```bash
# 1) Preparar base de datos (ejemplo con psql)
psql -h <DB_HOST> -U <DB_USER> -d <DB_NAME> -f config/init_db.sql

# 2) Instalar dependencias por módulo (en su virtualenv)
pip install -r capture/requirements.txt
pip install -r objects/requirements.txt
pip install -r ocr/requirements.txt
pip install -r events/requirements.txt
pip install -r dashboard/requirements.txt

# 3) Colocar configuraciones y .env en cada servicio
#    (modelos YOLO en la ruta configurada por objects: yolov8n.pt, yolov8m.pt, escaleras.pt)

# 4) Levantar servicios en orden
python capture/main.py
python objects/main.py
python ocr/main.py
python events/main.py
cd dashboard && uvicorn app.main:app --host 0.0.0.0 --port 8051
```

### Chequeo de salud

- `capture.parquet` crece con filas `saved=true` y `frame_count > 0`.
- `objects`: al procesar un video se insertan filas en `objects` y el MP4 local desaparece.
- `ocr`: procesa `tracking` y emite `ocr_done`.
- `events`: aparecen filas en `events`; `tracking` y `objects` de esos tracks se vacían.
- Dashboard: `GET /api/kpis` y `GET /api/v2/events` responden con sesión iniciada.
- `cleanup`: log de registros eliminados.

---

## 4. Scripts operativos

| Script | Qué hace |
|---|---|
| `capture/start.sh` | Activa venv y ejecuta `python main.py` |
| `objects/start.sh` | Activa venv `/srv/.venv` y ejecuta `main.py` |
| `ocr/start.sh` | Activa venv `/srv/ocr` y ejecuta `main.py` |
| `events/start.sh` | Activa venv `/srv/events` y ejecuta `main.py` |
| `dashboard/start_cliente.sh` | Uvicorn `app.main:app` en puerto 8051 (UTF-8) |
| `dashboard/start_client_remote.sh` | Variante con búsqueda de venv en varias rutas |
| `dashboard/start.sh` | Arranca el dashboard legado `main:app` en 8050 |
| `deploy_to_test.sh` | Sincroniza el proyecto al servidor de testing con `rsync` (excluye datos/videos), instala requirements, reinicia `escalera-dashboard.service` con systemd y muestra estado |
| `espacio.sh` | Reporte de tamaño de `/srv`, tamaño de la base `escalera` y espacio libre en disco |
| `visualize_rois.py` | Toma un frame de un video y dibuja ROI include (azul), exclude (rojo) y línea verde |
| `generarprompt.py` | Recorre directorios del proyecto y arma `Prompt_Contexto.txt` para pedirle a un LLM una explicación del código |

> Los scripts tienen rutas y usuarios del servidor hardcodeados (p. ej. `/srv/...`).
> Conviene parametrizarlos por entorno para reutilizarlos en otra instalación.

---

## 5. Operación diaria

| Tarea | Mecanismo |
|---|---|
| Captura continua | Proceso `capture` con cola y workers |
| Procesamiento de videos | `objects` escanea cada 10 s (`CHECK_INTERVAL`) |
| OCR y eventos | Listeners de `objects_done` y `ocr_done`, con backlog al arrancar |
| Reporte diario de pendientes | `daily_report.json` → 14:30 (reporte completo deshabilitado) |
| Alertas de escalera perdida | Loop de vigilancia cada 10 s + jueces IA + mail |
| Detección nocturna | Franja 19:00–06:00 con alerta por mail |
| Limpieza de `objects` | Cron sugerido cada 5 min |
| Poda de evidencias | Endpoint `POST /api/v2/tools/prune-evidence` |
| Control de disco | `espacio.sh` (manual/cron) |

---

## 6. Solución de problemas

| Síntoma | Dónde mirar |
|---|---|
| No aparecen videos nuevos | Permisos/carpeta `fuente` del YAML, proceso `capture`, logs de ffmpeg, NVR accesible |
| Videos se procesan pero no hay OCR | `objects` debe emitir `objects_done`; `ocr` escuchando; API key de OpenRouter y logs |
| No se generan eventos | `ocr` debe insertar en `tracking` y emitir `ocr_done`; proceso `events` activo |
| No llegan alertas | `sent_alerts`, overrides, toggles GLM/LL, configuración SMTP y destinatarios |
| Crecimiento de disco/DB | `cleanup` corriendo; `espacio.sh`; poda de evidencias y PDFs en `static/reports` |
| Dashboard sin acceso | Puerto 8051, `app.main:app`, logs `vigilancia.log`, sesión/login |
