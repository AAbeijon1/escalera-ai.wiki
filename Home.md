# Escalera AI · Visión por Computadora para Control de Accesos

**Repositorio:** [AAbeijon1/escalera-ai](https://github.com/AAbeijon1/escalera-ai) · **Wiki actualizada:** 2026-12-18

![Radiografía técnica de escalera-ai](https://raw.githubusercontent.com/wiki/AAbeijon1/escalera-ai/images/radiografia-tecnica.png)

**Escalera AI** es un sistema de **visión por computadora de punta a punta** que detecta el
ingreso y egreso de vehículos por un portón, identifica si el vehículo **lleva o no escalera**
y lee la **patente** de forma automática. Todo el pipeline corre sobre **Python + PostgreSQL**
y se opera como un servicio 24/7 con interfaz web propia, alertas por correo, reportes diarios
y herramientas de auditoría asistidas por **IA (LLMs multimodales)**.

> **En una frase:** cámaras RTSP → recortes YOLO → OCR con LLM → eventos en PostgreSQL →
> dashboard + alertas cuando un vehículo **salía con escalera y vuelve sin escalera**.

---

## El sistema en números

| Métrica | Valor |
|---|---:|
| Módulos / servicios | **5** (`capture`, `objects`, `ocr`, `events`, `cleanup`) + `dashboard` |
| Archivos versionados | **105** |
| Código Python | **53 archivos · 7.125 líneas** |
| Plantillas HTML / UI | **20** (Jinja2 + JS/CSS, modales y vistas) |
| Scripts shell (despliegue/arranque) | **9** |
| Rutas API (dashboard actual + legado) | **~53** (26 GET · 24 POST · 3 DELETE) |
| Modelos de visión | **3** (YOLOv8n vehículos, YOLOv8m nocturno, `escaleras.pt` de partes/patentes) |
| Jueces IA en producción | **2** (multimodal `qwen3-vl-30b` + auditor GLM-4) |
| Cámaras configuradas | **2** (Canales 16 y 17; captura activa sobre canal 16) |
| Patentes en whitelist | **120** |
| Frecuencia de captura | clips de **1 minuto**, re-muestreados a **4 FPS** |
| Gap mínimo sin procesar | **4 minutos** respecto del tiempo real |
| Historial git | **4 commits** (2026-01-27) |
| Licencia de stack | 100 % open-source (Python, PostgreSQL, FFmpeg, FastAPI) |

---

## Flujo de datos

```text
  CÁMARA / NVR (RTSP)
        │  ffmpeg · clips de 1 min · 4 FPS · H.264 CRF 28
        ▼
  ┌──────────────┐     manifiesto      ┌──────────────┐
  │   capture    │──► capture.parquet ─►│   objects    │
  │ descarga     │                      │ YOLOv8 + ROI │
  └──────────────┘                      └──────┬───────┘
                                               │ objects (BYTEA) + NOTIFY objects_done
                                               ▼
                                        ┌──────────────┐
                                        │     ocr      │
                                        │ LLM visión   │
                                        │ + whitelist  │
                                        │ difusa       │
                                        └──────┬───────┘
                                               │ tracking + NOTIFY ocr_done
                                               ▼
                                        ┌──────────────┐
                                        │   events     │
                                        │ IN/OUT +     │
                                        │ ¿escalera?   │
                                        └──────┬───────┘
                                               │ events (PostgreSQL)
               ┌───────────────────────────────┼───────────────────────────────┐
               ▼                               ▼                               ▼
        ┌──────────────┐              ┌──────────────┐              ┌──────────────────┐
        │  cleanup     │              │  dashboard   │              │  Juez IA +       │
        │ purga objects│              │ FastAPI :8051│              │  alertas email   │
        └──────────────┘              └──────────────┘              └──────────────────┘
```

---

## Mapa de la wiki

| Página | Qué encontrás |
|---|---|
| **[Arquitectura](Arquitectura)** | Blueprint del repositorio, módulos, stack y flujo completo |
| **[Pipeline de Visión](Pipeline-de-Vision)** | `capture` → `objects` → `ocr` → `events` → `cleanup` en detalle, con el modelo de datos PostgreSQL |
| **[Dashboard](Dashboard)** | FastAPI + UI, KPIs, juez IA de alertas, reportes diarios, mantenimiento y forense |
| **[Skills y Competencias](Skills-y-Competencias)** | Habilidades demostradas (Computer Vision, Data/Backend, Prompt Engineering, QA, DevOps) con evidencia en código |
| **[Ahorro de Tiempo y Procesos](Ahorro-de-Tiempo)** | Impacto operativo: qué se automatizó, procesos evitados y estimación de horas/día |
| **[Despliegue y Operación](Despliegue-y-Operacion)** | Servicios, variables de entorno (sin valores), scripts, comandos, cron y configuración |
| **[Calidad y Roadmap](Calidad-y-Roadmap)** | Protocolo QA, riesgos de seguridad conocidos y plan de endurecimiento |

---

## Estructura del repositorio

```text
escalera-ai/
├── capture/            # Ingesta de video desde NVR (RTSP → mp4 4 FPS + parquet)
├── objects/            # Detección/tracking de vehículos, patentes y escalera (YOLO + ROI)
├── ocr/                # OCR multimodal (LLM visión) + whitelist con corrección difusa
├── events/             # Consolidación tracking → events (IN/OUT + has_escalera)
├── cleanup/            # Purga de objetos intermedios ya procesados
├── dashboard/          # App FastAPI modular (app/) + dashboard legado (main.py) + plantillas
├── config/             # Esquemas SQL (init_db.sql, clean_db.sql)
├── deploy_to_test.sh   # Despliegue a servidor de testing (rsync + systemd)
├── espacio.sh          # Reporte de uso de disco y tamaño de la base
├── visualize_rois.py   # Dibuja ROI include/exclude y línea verde sobre un frame
├── generarprompt.py    # Empaqueta el código fuente en un prompt de contexto para LLMs
├── start_client_remote.sh
└── qa_rules.md         # Protocolo de QA funcional del dashboard
```

---

## Punto de entrada por servicio

```bash
# 1) Captura de video (servicio persistente)
cd capture && python main.py

# 2) Detección de objetos y tracking
cd objects && python main.py

# 3) OCR de patentes (escucha NOTIFY objects_done)
cd ocr && python main.py

# 4) Consolidación de eventos (escucha NOTIFY ocr_done)
cd events && python main.py

# 5) Dashboard web (FastAPI)
cd dashboard && uvicorn app.main:app --host 0.0.0.0 --port 8051
```

> **Nota de seguridad:** esta wiki **no publica** credenciales, IPs internas, correos,
> hostnames ni usuarios de la empresa. Los valores reales viven en archivos `.env`
> fuera de git y en la configuración local de cada servidor.

📄 [Descargar la Radiografía Técnica en PDF](https://raw.githubusercontent.com/wiki/AAbeijon1/escalera-ai/assets/Radiografia-Tecnica-escalera-ai.pdf)
