# Manual de Usuario — Sentinel

**Sentinel** es un co-piloto de IA para ingenieros DevOps/SRE. Detecta incidentes automáticamente, los analiza con un agente de inteligencia artificial, propone una acción correctiva y te pide aprobación antes de ejecutar cualquier cosa. Tú siempre tienes el control.

> **Público objetivo:** Ingeniero DevOps o SRE responsable de responder incidentes en producción.

---

## Tabla de contenido

1. [Acceso al sistema](#1-acceso-al-sistema)
2. [Configuración y verificación del sistema](#2-configuración-y-verificación-del-sistema)
3. [Dashboard — Vista principal](#3-dashboard--vista-principal)
4. [Entender un incidente](#4-entender-un-incidente)
5. [Aprobar, rechazar o posponer una acción](#5-aprobar-rechazar-o-posponer-una-acción)
6. [Crear un incidente manualmente](#6-crear-un-incidente-manualmente)
7. [Runbooks e incidentes similares](#7-runbooks-e-incidentes-similares)
8. [Exportar el post-mortem](#8-exportar-el-post-mortem)
9. [Referencia rápida](#9-referencia-rápida)

---

## 1. Acceso al sistema

<img width="640" height="763" alt="2026-05-20_09-16-17" src="https://github.com/user-attachments/assets/af76cd5c-18c2-4fa8-a58c-dea1d06263bd" />

Al abrir Sentinel verás la pantalla de inicio de sesión.

**Pasos:**
1. Ingresa tu **email** institucional en el campo superior.
2. Ingresa tu **contraseña** en el campo inferior.
3. Haz clic en **"Iniciar sesión"**.

> Si es tu primera vez usando Sentinel, haz clic en el enlace **"Ver guía de configuración"** al pie de la pantalla. Te llevará a la página de configuración donde puedes verificar que todos los servicios estén activos antes de comenzar.

> El logo de **SoftServe** confirma que estás en la instancia correcta del sistema.

---

## 2. Configuración y verificación del sistema

La página de configuración (`/setup`) tiene cuatro pestañas. Accede a ella desde cualquier pantalla haciendo clic en **"Sistema"** en la barra superior del Dashboard.

### 2.1 Pestaña Integraciones

<img width="1465" height="824" alt="image" src="https://github.com/user-attachments/assets/90ed8b14-118c-4a51-b882-6f8b55dd1fe6" />

Esta pestaña muestra el estado de todos los servicios que Sentinel necesita para funcionar.

| Indicador | Significado |
|---|---|
| ● Verde + "Conectado Xms" | El servicio responde correctamente |
| ● Rojo + mensaje de error | El servicio está caído o inaccesible |

**Servicios monitoreados:**
- **Prometheus** — recolecta métricas de los contenedores
- **Loki** — almacena y sirve los logs
- **ChromaDB** — base de conocimiento del agente (runbooks)
- **Alertmanager** — recibe y enruta las alertas automáticas
- **LangFuse** — registra las trazas del agente IA
- **Supabase** — base de datos y autenticación

> Si algún indicador aparece en rojo, Sentinel puede seguir funcionando en modo degradado, pero algunas funciones estarán limitadas. Soluciona el problema antes de una sesión crítica.

> La barra superior del header muestra el estado global en tiempo real sin necesidad de abrir esta pestaña.

### 2.2 Pestaña Labs del Agente

<img width="1458" height="839" alt="image" src="https://github.com/user-attachments/assets/fb68e80e-2be9-4d3e-a811-86a5c9a8b4a2" />

Muestra los 5 pasos que sigue el agente IA para procesar cada incidente en secuencia.

| Lab | Función | Duración aprox. |
|---|---|---|
| 1 — Alert Intake | Clasifica el tipo de incidente con el LLM | ~5s |
| 2 — Investigation | El agente especializado recopila evidencia con herramientas read-only | ~15–30s |
| 3 — Decision & Planning | Propone la acción correctiva validada contra la lista blanca | ~5s |
| 4 — Action & Verification | Ejecuta la acción aprobada y verifica el resultado | ~10–20s |
| 5 — Post-Incident | Genera el post-mortem y actualiza la memoria episódica | ~5s |

> Esta vista es especialmente útil para explicar al equipo cómo funciona el sistema por dentro.

### 2.3 Pestaña Métricas

<img width="1462" height="599" alt="image" src="https://github.com/user-attachments/assets/3bc86c48-4285-40e5-8910-177c41f407c9" />

Resumen histórico del desempeño del sistema sobre los últimos 200 incidentes.

- **Total incidentes** — cuántos ha procesado Sentinel
- **Resueltos** — cantidad y porcentaje de tasa de resolución
- **MTTR promedio** — tiempo medio desde la detección hasta la ejecución de la solución
- **Activos ahora** — incidentes en curso y cuántos fallaron
- **Por severidad** — distribución visual de incidentes por nivel
- **Tipo más frecuente** — el tipo de fallo más recurrente en el sistema

### 2.4 Pestaña Guía de inicio

<img width="1461" height="653" alt="image" src="https://github.com/user-attachments/assets/ecba97d7-4cab-483a-8995-e72635ea6998" />

Checklist para poner Sentinel en funcionamiento por primera vez:

1. Ejecutar `docker compose up -d` para levantar todo el stack
2. Verificar que todos los indicadores en la pestaña **Integraciones** estén verdes
3. Cargar los runbooks en ChromaDB ejecutando `python Backend/scripts/seed_chromadb.py` (solo una vez)
4. Ir al Dashboard — Sentinel comenzará a detectar incidentes automáticamente

---

## 3. Dashboard — Vista principal

<img width="1466" height="836" alt="image" src="https://github.com/user-attachments/assets/b9d504ea-f646-40e3-b088-cc8541b556c8" />

El Dashboard es la pantalla central de operación. Se divide en dos paneles:

**Panel izquierdo — Lista de incidentes:**

| Elemento | Descripción |
|---|---|
| **Activos / Todos / Resueltos** | Filtros para ver solo lo que importa ahora |
| Punto de color | Severidad del incidente (rojo = crítico, naranja = alto, amarillo = medio, verde = bajo) |
| Badge de severidad | `Crítico`, `Alto`, `Medio`, `Bajo` |
| Badge de estado | Estado actual del incidente en el ciclo de vida |
| Badge **⚡ Aprobar** | El agente ya terminó su análisis y espera tu decisión |
| Contador en el header | `253 activos · 2 críticos` — resumen en tiempo real |

**Panel derecho — Detalle del incidente:**
- Aparece al seleccionar cualquier incidente de la lista
- Si no hay incidente seleccionado, muestra "Selecciona un incidente"

> **Tip:** Usa el buscador (atajo `⌘K`) para encontrar incidentes por nombre, target o tipo sin hacer scroll.

> Los incidentes con badge **⚡ Aprobar** requieren tu atención inmediata — el agente está esperando tu decisión para ejecutar la corrección.

---

## 4. Entender un incidente

Al hacer clic en un incidente de la lista, el panel derecho muestra toda la información necesaria para tomar una decisión.

### 4.1 Cabecera del incidente

<img width="1467" height="834" alt="image" src="https://github.com/user-attachments/assets/8042dff7-b24b-4b61-ad06-b57331fc9cf3" />

La parte superior del panel muestra:

1. **Título** del incidente y **recurso afectado** (target)
2. **Badges de severidad y estado** — el color del estado cambia conforme el agente avanza
3. **Barra de progreso** — muestra en qué paso del ciclo de vida está el incidente: `Detectado → Investigando → Analizado → Aprobación → Ejecutando → Verificando → Resuelto`
4. **Botón "Exportar incidente"** — disponible en cualquier momento para descargar los datos del incidente
5. **Fecha y hora** de creación del incidente

### 4.2 Panel del Agente (pestaña Agente)

El panel derecho muestra el análisis del agente IA:

- **Identidad del agente** — qué especialista procesó el incidente (`Docker Agent`, `PostgreSQL Agent`, etc.) y su estado (`listo`)
- **Tipo clasificado** — la categoría del incidente detectada por el LLM (`app_crash`, `oom`, `config_error`, etc.)
- **Incidentes similares** — cuántos casos parecidos encontró en memoria histórica
- **Tools usadas** — qué herramientas ejecutó el agente para recopilar evidencia (`docker_inspect`, `docker_logs`, `docker_stats`, etc.)
- **Causa raíz** — el análisis detallado del agente explicando qué pasó y por qué
- **Timeline de estados** — el progreso actual en el ciclo de vida del incidente

### 4.3 Pestaña Métricas

<img width="1468" height="839" alt="image" src="https://github.com/user-attachments/assets/68228a2b-e9fc-48d5-9038-26c5f80b9965" />

Muestra las métricas del contenedor o base de datos afectada en el momento del incidente:
- **Memoria**: uso actual vs. límite configurado, con barra de progreso (verde → amarillo → rojo)
- **CPU**: porcentaje de uso
- **Red**: tráfico de entrada y salida en KB/s
- **Reinicios**: número de reinicios en la última hora

> Si las métricas en tiempo real no están disponibles (Prometheus sin datos), Sentinel muestra un **snapshot histórico** tomado en el momento de la detección, identificado con la etiqueta "datos históricos".

---

## 5. Aprobar, rechazar o posponer una acción

Este es el momento más importante del flujo. Cuando el agente termina su análisis y propone una acción, aparece un banner prominente en el panel central.

<img width="794" height="422" alt="2026-05-20_09-23-16" src="https://github.com/user-attachments/assets/03809983-5050-47ea-9c54-743a2a2fe702" />

### Qué muestra el banner:

1. **"ACCIÓN PROPUESTA POR EL AGENTE"** — encabezado que indica que se requiere tu decisión
2. **Comando exacto** en formato monospace — por ejemplo: `docker restart test-e2e-container`
3. **Tres opciones de respuesta:**

| Botón | Qué hace |
|---|---|
| ✗ **Rechazar** | Descarta la acción. El incidente pasa a estado `failed`. Deberás intervenir manualmente. |
| ⏱ **Posponer 30min** | Retrasa la ejecución 30 minutos. Útil si hay un cambio en curso. |
| ✓ **Aprobar y ejecutar** | El sistema ejecuta el comando de inmediato y verifica el resultado. |

> **Antes de aprobar:** lee el comando completo. Asegúrate de que el contenedor o recurso objetivo (`test-e2e-container`) es el correcto. Sentinel solo propone comandos de la lista blanca aprobada (`docker restart`, `docker logs`, `podman restart`, `kubectl rollout restart`, `pg_cancel_backend`, etc.) — nunca comandos destructivos.

> Al hacer clic en **"Aprobar y ejecutar"**, el estado cambia a `Ejecutando solución` y en segundos verás el resultado de la ejecución y si el servicio se recuperó.

---

## 6. Crear un incidente manualmente

Si detectas un problema que Prometheus aún no ha alertado, puedes crear un incidente manualmente.

<img width="493" height="661" alt="image" src="https://github.com/user-attachments/assets/14a78e9f-0622-4af0-b521-95528d9b00bb" />

**Pasos:**
1. Haz clic en el botón **"+ Nuevo"** en la parte superior del panel izquierdo.
2. Completa el formulario:
   - **Título** — describe brevemente qué está pasando (ej. `Servicio de pagos no responde`)
   - **Tipo de recurso** — selecciona `Manual`, `Contenedor` o `Base de datos`
   - **Recurso** — el nombre exacto del contenedor o servicio afectado (ej. `nginx-prod`, `api-gateway`)
   - **Severidad** — `Crítico`, `Alto`, `Medio` o `Bajo`
   - **Descripción / Contexto** — (opcional) pega logs relevantes o describe el comportamiento observado
3. Haz clic en **"Crear incidente"**.

> El agente IA comenzará a analizar el incidente automáticamente en segundos. Verás el estado cambiar de `Detectado` a `Investigando` en tiempo real.

---

## 7. Runbooks e incidentes similares

La pestaña **Runbooks** del panel derecho muestra el conocimiento histórico relevante para el incidente actual.

<img width="386" height="781" alt="image" src="https://github.com/user-attachments/assets/9c044303-2945-4401-97d8-1448fcd67b49" />

**Runbooks relevantes:**
- El agente busca en ChromaDB los runbooks más similares al tipo de incidente detectado
- Cada runbook muestra: nombre, tipo, señales en logs a buscar y pasos de resolución
- Puedes buscar runbooks adicionales usando el buscador integrado en la pestaña

**Incidentes similares:**
- Debajo de los runbooks aparecen casos históricos con el mismo patrón de fallo
- Muestran qué solución se aplicó y si fue exitosa
- Útil para confirmar que la acción propuesta por el agente coincide con lo que funcionó antes

> La pestaña **Historial** muestra el timeline completo de todos los cambios de estado del incidente con timestamps exactos.

---

## 8. Exportar el post-mortem

<img width="530" height="316" alt="image" src="https://github.com/user-attachments/assets/c381af57-4266-4aba-9c1b-9ddc6e66bd01" />

Cuando un incidente llega a estado **Resuelto**, Sentinel genera automáticamente un documento de post-mortem.

**Para exportarlo:**
1. Selecciona el incidente resuelto de la lista (filtra por la pestaña **Resueltos**).
2. En el panel derecho, haz clic en la pestaña **Post-Mortem**.
3. Revisa el contenido generado — puedes editarlo directamente en el editor de texto.
4. Haz clic en **"Exportar .md"** para descargar el documento en formato Markdown.
5. Opcionalmente haz clic en **"Guardar"** para conservar los cambios en el sistema.

> El post-mortem incluye: causa raíz identificada, evidencia recopilada, acción ejecutada, resultado de la verificación y MTTR (tiempo de resolución).

> También puedes exportar cualquier incidente (resuelto o no) haciendo clic en **"Exportar incidente"** en la cabecera del panel — esto descarga los datos crudos en formato JSON o Markdown.

---

## 9. Referencia rápida

### Estados del incidente

| Estado | Color | Significado |
|---|---|---|
| `detected` | Azul | Sentinel recibió la alerta |
| `investigating` | Púrpura | El agente está recopilando evidencia |
| `analyzed` | Ámbar | El análisis está completo |
| `awaiting_approval` | Cian | El agente espera tu aprobación para ejecutar |
| `executing_solution` | Índigo | El comando está siendo ejecutado |
| `verifying` | Verde azulado | Sentinel verifica que el servicio se recuperó |
| `resolved` | Esmeralda | El servicio está operativo y el incidente cerrado |
| `failed` | Rojo | La acción falló o fue rechazada |

### Severidades

| Nivel | Color | Cuándo usarlo |
|---|---|---|
| `critical` | Rojo | Servicio de producción completamente caído |
| `high` | Naranja | Degradación severa que afecta a usuarios |
| `medium` | Amarillo | Problema detectado sin impacto inmediato al usuario |
| `low` | Verde | Alerta preventiva o incidente menor |

### Acciones disponibles para el agente

| Runtime | Acciones permitidas |
|---|---|
| Docker | `docker restart <contenedor>`, `docker logs <contenedor>` |
| Podman | `podman restart <contenedor>`, `podman logs <contenedor>` |
| Kubernetes | `kubectl rollout restart deployment/<nombre>`, `kubectl delete pod <nombre>`, `kubectl scale deployment/<nombre> --replicas=N` |
| PostgreSQL | `pg_cancel_backend <db>`, `pg_terminate_backend <db>`, `pg_stat_activity <db>` |

> Sentinel nunca ejecutará comandos fuera de esta lista. Los guardrails del sistema bloquean cualquier acción no autorizada antes de que llegue a tu pantalla de aprobación.

---

*Manual generado para Sentinel v2 — Sprint 3 · Cliente: SoftServe*
