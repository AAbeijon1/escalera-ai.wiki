# Dashboard (FastAPI) y automatización

Aplicación web **FastAPI** con autenticación por sesión, plantillas Jinja2 y vanilla JS.
Se sirve con Uvicorn en el puerto **8051** (`app.main:app`). Convive con un
`dashboard/main.py` **legado** (monolítico, ~410 líneas) que se conserva por compatibilidad.

```bash
cd dashboard
uvicorn app.main:app --host 0.0.0.0 --port 8051
```

---

## 1. Estructura modular (`dashboard/app/`)

| Archivo | Responsabilidad |
|---|---|
| `app/main.py` | Crea la app FastAPI, middleware de autenticación (redirige a `/login` salvo `/static`, `/login`, `/docs`, `/openapi.json`), monta estáticos, registra 6 routers y lanza `vigilance_loop` al iniciar |
| `app/config.py` | Configuración por entorno: DB, SMTP, NVR/RTSP, OpenRouter/LLM, rutas de templates/estáticos y estado del sistema |
| `app/database.py` | `get_db_connection()` + creación de `sent_alerts` y `ai_deep_clean_log` |
| `app/background.py` | **Loop de vigilancia** (cada 10 s): scheduler de reportes diarios + alertas con jueces IA |
| `app/routes_auth.py` | Login/logout, listado de usuarios, cambio de contraseña (admin y propio) |
| `app/routes_events.py` | KPIs, eventos paginados/filtrados, historial por patente, sugerencia de patentes, PDF de vista |
| `app/routes_config.py` | Estado del sistema, configuración de reportes diarios, toggles GLM-4 y LL000LL, envío de reportes de prueba/retroactivos |
| `app/routes_data.py` | Status de retornos, whitelist (CRUD), blacklist, candidatos a corrección |
| `app/routes_forensic.py` | Vista forense de un evento, datos completos, imagen completa por tipo |
| `app/routes_maintenance.py` | Limpiezas, auditorías con IA, borrado de evidencias, LLM judge retro, ingreso manual, corrección de OCR/escalera, auditoría nocturna, config nocturna |
| `app/utils/` | `media` (imágenes/clips), `report` (PDF/emails), `ai` (jueces LLM), `daily_report`, `email_sender`, `cleanup`, `training` |
| `agent_auditor.py` | Auditor independiente que revisa eventos cada 60 s con umbral de confianza 0.8 y notifica por correo |

**Rutas API (aprox.):** ~53 endpoints únicos entre el app modular y el legado
(26 GET, 24 POST, 3 DELETE), incluyendo alias de compatibilidad `/api/...` y `/api/v2/...`.

---

## 2. Funcionalidades de la interfaz

- **Login** con sesión y roles/usuarios en base.
- **Dashboard principal:** KPIs (`total`, con/sin escalera, entra/sale, diferencia de
  escaleras), gráfico (Chart.js) y tabla de eventos con **scroll infinito/paginación**.
- **Filtros:** rango de fechas, cámara, dirección (`IN`/`OUT`), estado de escalera
  (`CON`/`SIN`), búsqueda de patente, whitelist, tipo de alerta.
- **Modal de imagen** y evidencia: patente, parabrisas, auto.
- **Vista forense** (`/forence?id=...`): comparación lado a lado de imágenes y descarga de
  clips del NVR.
- **Historial por patente** y **PDF** de historial/vista actual con ReportLab.
- **Administración:** whitelist, blacklist, configuración de reportes diarios, estado de los
  auditores GLM-4/LL000LL, cambio de contraseña.
- **Mantenimiento:** limpieza/no-escalera, limpieza profunda, auditoría externa GLM-4,
  poda de evidencias, corrección manual de eventos, ingreso manual de eventos, corrección
  OCR, corrección de escalera, auditoría nocturna por rango horario con estado en background.
- **Reportes:** reporte diario de pendientes (habilitado a las 14:30) y reporte completo
  (deshabilitado), envío de prueba y envío retroactivo de una fecha.

Plantillas: **20 archivos HTML** (layout, header, CSS/JS embebidos, modales de ayuda,
historial, mantenimiento, reportes, settings y entrada manual).

---

## 3. Loop de vigilancia automática (`background.py`)

Se ejecuta al iniciar la app en segundo plano y repite cada **10 segundos**:

### 3.1 Scheduler de reportes diarios

- Lee `dashboard/config/daily_report.json`.
- Envía (si `enabled` y no se envió hoy) el reporte a la hora configurada:
  - **`pending_report`** → actividad del día: tabla de **pendientes** (salieron/conducen
    con escalera y no volvieron ese día).
  - **`full_report`** → pendientes + finalizados (retornaron).
- El correo incluye tablas HTML por patente, hora, estado de escalera y foto en miniatura.
- Guarda `last_run` para no duplicar el envío.

### 3.2 Alertas: vehículo que sale con escalera y vuelve sin escalera

La consulta SQL busca eventos `IN` con `has_escalera = false` cuyo evento previo de la misma
patente (en las últimas 24 h) fue `OUT` con `has_escalera = true`, y que aún no tengan
alerta enviada (`sent_alerts`). Considera los overrides manuales/IA (`events_user_override`).

Flujo de decisión:

```text
                       evento candidato (IN sin escalera, antes OUT con escalera)
                                        │
                       ┌────────────────▼─────────────────┐
                       │ ¿Patente con patrón LL000LL?     │──Sí (si toggle activo)──►
                       │ (corrector auto)                 │  corrige a LL000L?, silencia
                       └────────────────┬─────────────────┘  alerta y envía mail informativo
                                        │ No
                                        ▼
                  JUEZ 1 · qwen3-vl-30b (imagen OUT vs IN)
                  prompt de auditor de seguridad: ¿es falso positivo?
                          │                              │
                 falso positivo (sí ve escalera)    no es falso positivo / no concluye
                          │                              │
             corrige has_escalera=true,                  ▼
             guarda imagen para reentrenar,     JUEZ 2 · GLM-4.6v (si toggle activo)
             envía mail de corrección           ¿ve escalera en la imagen IN?
                                                          │                      │
                                             es falso positivo             confirma (o juez 2 off)
                                                          │                      │
                                             corrige + reentrenar           ALERTA REAL:
                                             + mail de corrección           descarga clips OUT/IN,
                                                                            arma PDF de historial,
                                                                            envía mail con fotos+PDF
```

- **Juez 1** (`consult_llm_judge`): compara imagen de referencia (salida) vs actual (entrada)
  con `qwen3-vl-30b`, temperatura 0, salida JSON (`is_false_positive`, `reason`).
- **Juez 2** (`audit_glm4_analysis`): auditoría externa con `z-ai/glm-4.6v` (toggle
  `glm4_config.json`).
- **Auditor estricto** (`audit_image_analysis`): mismo modelo multimodal con prompt
  anti-falso-positivo; se usa además en limpiezas y en `agent_auditor.py`.
- **Correcciones:** se escriben en `events_user_override` y actualizan `events`; las
  imágenes corregidas se guardan en el directorio de reentrenamiento
  (`CON_ESCALERA` / `SIN_ESCALERA`).
- **Deduplicación:** `sent_alerts` evita alertas repetidas; `sent_alerts` también silencia
  el corredor LL000LL.
- **Evidencia:** los clips forenses se descargan en threads con un semáforo de 2 descargas
  concurrentes; los PDFs se arman con ReportLab.

### 3.3 Correcciones y entrenamiento continuo

- `save_for_retraining(img, has_ladder, plate)` escribe `PLATE_TIMESTAMP.jpg` en
  `/srv/reentrenamiento/CON_ESCALERA` o `SIN_ESCALERA`.
- Es un **ciclo de mejora de modelo**: falsos positivos corregidos se convierten en datos
  etiquetados para reentrenar YOLO/el clasificador de escalera.

---

## 4. KPIs y lógica de negocio

`GET /api/kpis` devuelve:

| KPI | Definición |
|---|---|
| `total_eventos` | Total de eventos en el rango/filtros |
| `count_con` / `count_sin` | Eventos con/sin escalera (aplicando override) |
| `by_dir_estado` | Matriz Entra/Sale × CON/SIN |
| `wl_hits` | Eventos cuya patente es válida o autorizada en whitelist |
| `diferencia_escaleras` | `in_con − out_con` (balance de escaleras dentro del predio) |

Filtros de limpieza: se excluyen de ciertas vistas las patentes con `?` (OCR incompleto) y
se prioriza el override del usuario/IA sobre el dato crudo.

---

## 5. Herramientas de mantenimiento

| Herramienta | Qué hace |
|---|---|
| `clean_no_ladder` / `deep_clean_ladders` | Revisa eventos por rango de fechas y corrige escalera usando el auditor IA; registra en `ai_deep_clean_log` |
| `external_audit_glm4` | Auditoría externa con GLM-4 sobre un rango, con mail de resultados sugeridos |
| `fix_ll000ll_manual` | Corrige patentes con patrón `LL000LL` en un rango |
| `run_llm_judge_retro` | Dispara revisión retroactiva del juez LLM |
| `prune_evidence_endpoint` | Limpia evidencias huérfanas en disco |
| `manual_event_entry` | Inserta un evento manual (con imágenes en base64) |
| `api_esc_update` / `api_ocr_update` | Corrige escalera o patente de un evento |
| `start_night_audit` + `status/{id}` | Auditoría nocturna asíncrona por rango de fechas y horario, con tareas en background |
| `config/night-detection` | Activa/desactiva detección nocturna y franja horaria |

---

## 6. Notificaciones y reportes

- **SMTP** (`email_sender.py`) con HTML + imágenes embebidas (CID) y adjuntos PDF.
- **Mail de alerta real:** historial de patente en PDF + fotos de salida y entrada.
- **Mail de corrección:** imagen comparada OUT/IN y motivo del juez.
- **Restauración/reporte diario:** tabla de pendientes y finalizados con fotos.
- **Alerta nocturna:** correo desde `objects` cuando detecta un vehículo de noche.
- Los destinatarios se configuran por entorno/archivo de configuración (no se exponen aquí).

---

## 7. Dashboard legado (`dashboard/main.py`)

- Monolito FastAPI anterior con endpoints `/api/kpis`, `/api/events`,
  `/api/latest-event-id`, `/api/ocr/update`, `/api/direction/update`,
  `/api/escalera/update`, whitelist y borrado de eventos.
- Comparte helpers con `dashboard/app/utils.py`.
- Se mantiene por compatibilidad; el **camino activo** es `app.main:app` (scripts
  `start_cliente.sh` y `start_client_remote.sh`).
- Riesgo conocido: duplicación de lógica y endpoints en dos implementaciones.
