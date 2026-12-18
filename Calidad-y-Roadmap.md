# Calidad, Seguridad y Roadmap

Sección honesta sobre el estado del proyecto: qué está bien resuelto, qué riesgos existen
y qué conviene hacer primero. No se exponen valores sensibles: solo tipos de hallazgo y
archivos afectados.

---

## 1. Protocolo de QA funcional (`qa_rules.md`)

El repositorio incluye un protocolo de pruebas funcionales del dashboard. Resumen
(las credenciales de prueba y los correos se omiten deliberadamente):

| Fase | Qué verifica |
|---|---|
| **A. Autenticación** | `/` redirige a login; credenciales inválidas fallan; credenciales válidas entran |
| **B. Dashboard principal** | KPIs no vacíos/NaN, gráfico renderizado, tabla con paginación, modal de imagen, filtros de dirección y fecha |
| **C. APIs críticas** | `GET /api/kpis`, `GET /api/events`, `GET /api/latest-event-id` (polling 10 s) devuelven 200 |
| **D. Configuración (modales)** | Pestañas de whitelist, reportes y mantenimiento; **prohibido** ejecutar limpieza masiva o borrado de evidencias en QA |
| **Reporte** | `qa_result.md` con estados HTTP, errores JS y render de imágenes base64 |

Reglas destacadas: el auditor QA **no puede borrar ni modificar** la base; ante un falso
positivo/negativo debe reportarlo; todo se documenta en `qa_result.md`.

> Hay que actualizar el protocolo: el dashboard modular actual expone varias rutas bajo
> `/api/v2/...` además de las rutas legacy (`/api/...`) que menciona el documento.

---

## 2. Riesgos de seguridad detectados (revisar y sanear)

El repositorio es **público** y contiene material que debería tratarse como sensible. No se
reproducen valores aquí, pero sí las ubicaciones y el tipo de problema:

| # | Hallazgo | Ubicación típica | Acción recomendada |
|---|---|---|---|
| 1 | Credenciales de acceso/DB/NVR con **valores por defecto embebidos** en código | `capture/main.py`, `ocr/main.py`, `dashboard/app/config.py`, scripts de prueba | Rotar credenciales y eliminar defaults; exigir variables de entorno |
| 2 | **Contraseña remota en texto plano** en script de despliegue | `deploy_to_test.sh` | Sacar del repo, rotar, migrar a llaves SSH / gestor de secretos |
| 3 | **Credenciales de prueba** y correos de contacto en protocolo QA | `qa_rules.md` | Quitar credenciales, parametrizar por entorno |
| 4 | **Correos y destinatarios reales** en configuración versionada | `dashboard/config/daily_report.json`, `night_detection.json`, `routes_maintenance.py`, `agent_auditor.py` | Mover a variables de entorno; no versionar destinatarios |
| 5 | **Clave de firma de sesión** embebida en código | `dashboard/app/main.py` | Usar variable de entorno y rotarla |
| 6 | **IPs internas/públicas y hostnames** en código y docs | varios archivos | Parametrizar por entorno; no publicar infraestructura |
| 7 | **PDFs de auditoría** versionados en `static/reports/` | `dashboard/static/reports/*.pdf` | Revisar si contienen patentes/evidencias reales; sacar del repo |
| 8 | `/docs` y `/openapi.json` **excluidos de autenticación** | middleware de `app/main.py` | Proteger o deshabilitar en producción |
| 9 | Cookie de sesión sin `Secure` (`https_only=False`) | `app/main.py` | Servir tras TLS y activar cookie segura |
| 10 | `generarprompt.py` incluye extensión `.env` | `generarprompt.py` | Excluir `.env` y archivos de configuración sensibles |

**Historial git:** si algunos de estos valores existieron en commits anteriores, rotarlos no
alcanza: hay que **reescribir el historial** (p. ej. `git filter-repo`) y forzar el push, o
considerar el repo como expuesto.

---

## 3. Deuda técnica y calidad de código

| Tema | Estado | Mejora propuesta |
|---|---|---|
| **README** | Ausente en la raíz | Agregar README con arquitectura, setup y diagramas (esta wiki sirve de base) |
| **Tests automatizados** | No hay suite de tests | Tests unitarios de formato de patente/fuzzy, integración de eventos y parsing de ROIs |
| **Dos dashboards** | `dashboard/app` (modular) y `dashboard/main.py` (legado) duplican endpoints | Unificar en `app/`, dejar solo redirects compatibles |
| **Rutas hardcodeadas** | `/srv/...` y canal 16 en `background.py` | Parametrizar por entorno y hacer el canal dinámico |
| **Configuración de DB** | `init_db.sql` solo crea 4 tablas; las auxiliares se crean en runtime o se asumen | Migraciones versionadas para todas las tablas |
| **Manejo de errores** | En imágenes/LLM a veces devuelve valores neutros (`False`) | Distinguir error de "sin escalera" para no ocultar fallas |
| **Observabilidad** | Logs en archivos y pantalla; sin métricas agregadas | Métricas de latencia, tasa de acierto OCR, falsos positivos y alertas por panel |
| **Retención** | `cleanup` y poda manual de PDFs/evidencias | Política de retención configurable por tabla/archivo |
| **Seguridad** | Hallazgos de la sección 2 | Endurecimiento inmediato + rotación de secretos |
| **Modelos** | Pesos `.pt` fuera de git | Versionar/registrar modelos y métricas de evaluación |
| **Concurrencia** | `capture` mantiene manifiesto Parquet con lock | Validar integridad ante caídas abruptas y archive histórico |
| **Documentación** | Sólo `qa_rules.md` | Mantener esta wiki y referenciarla desde README |

---

## 4. Mejoras ya implementadas que suman calidad

- **Formato forzado de patente** + corrección difusa contra whitelist.
- **Doble juez IA** con prompts específicos y salida JSON; corrección trazable en
  `events_user_override`.
- **Deduplicación de alertas** (`sent_alerts`) y auditoría de borrados (`events_deleted`).
- **Backlog y reconexión** en los consumidores de `LISTEN/NOTIFY`.
- **Validación de ROIs** con polígonos include/exclude y línea verde dibujable para revisar.
- **Evidencia enriquecida**: imágenes + thumbnails + PDFs con historial de patente.
- **Ciclo de reentrenamiento** a partir de correcciones.
- **Operación automatizada**: script de despliegue, chequeo de disco y poda de evidencias.

---

## 5. Roadmap sugerido

1. **Seguridad primero:** rotar credenciales, reescribir historial si aplica, sacar
   `static/reports/*.pdf` y archivos de QA/config del repo, pasar todo a `.env`/secret manager.
2. **README + CI:** documentación mínima y workflow que corra lint/tests.
3. **Tests críticos:** formato de patente, whitelist fuzzy, transiciones `objects→tracking→events`,
   reglas de alerta y overrides.
4. **Migrar y deprecar el dashboard legado.**
5. **Observabilidad:** tablero de métricas (eventos/día, tasa OCR válida, latencia de
   captura→evento, falsos positivos, alertas enviadas) y alertas al operador técnico.
6. **Mejora de modelo:** evaluación periódica en el set de reentrenamiento y versionado.
7. **Escalado a nuevas cámaras:** ROIs por YAML, clips por cámara y canal forense dinámico.
8. **Retención y costos:** políticas de guardado de videos/evidencias y compresión.
9. **Medición de impacto real** para reemplazar las estimaciones de
   [Ahorro de Tiempo](Ahorro-de-Tiempo).
