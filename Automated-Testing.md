# Pruebas Automáticas de Software

Esta página documenta la estrategia de pruebas automáticas implementada durante el Sprint 2, los tipos de pruebas que se eligieron, por qué se eligieron y cómo se ejecutan.

## Resumen

En total tenemos 59 pruebas automáticas funcionando en verde: 48 en el backend con pytest y 11 en el frontend con vitest. Todas las funcionalidades entregadas en el sprint están cubiertas con al menos una prueba para el flujo principal (happy path) y otra para un flujo alternativo, tal como pide el documento maestro.

El coverage actual es del 85% en `services/alert_processor.py`, que es el módulo crítico de detección, y del 100% en `models/incident.py`, donde viven los contratos de datos del sistema.

## Estrategia y justificación por funcionalidad

Para definir qué tipo de prueba aplicar a cada funcionalidad, el equipo evaluó dos cosas: qué tan acoplada está la lógica a servicios externos, y qué tan crítico es el componente para el flujo del incidente.

| Funcionalidad | Tipo de prueba | Por qué este tipo |
|---|---|---|
| US-03: parser de alertas Alertmanager (`process_prometheus_alert`) | Unitarias | Es transformación pura de un payload JSON. Las unitarias son rápidas, deterministas y no requieren Supabase ni Loki corriendo. |
| Mapeo de severidad por nombre de alerta (`SEVERITY_MAP`) | Parametrizadas | Es una tabla de lookup con muchas combinaciones. Una sola prueba parametrizada cubre 13 alertas conocidas y un caso adicional para el default. |
| US-06: consulta de logs a Loki (`query_loki_logs`) | Integración con HTTP mock | Depende de un servicio externo (Loki). Mockeamos `requests.get` para validar el contrato y el parsing sin necesidad de levantar Loki. |
| US-04: enrutamiento de alertas al agente correcto | Escenarios | Cada agente tiene reglas para decidir si una alerta le corresponde. Probamos varios escenarios (Docker, Postgres, Kubernetes) para asegurar que el supervisor enruta al agente del dominio correcto. |
| US-01: listado de incidentes con filtros | Integración con FastAPI TestClient | Es un endpoint HTTP real con Supabase mockeado. Verifica composición de filtros y orden por fecha. |
| US-02: creación manual de incidente | Contrato Pydantic | Valida que el payload de entrada respeta el enum de severidades y los límites de longitud. |
| Frontend: función `getRisk()` | Unitarias | Función pura que decide nivel de riesgo. Se puede probar sin renderizar React. |
| Frontend: componente `<ApprovalModal />` | Componente con Testing Library | Es UI crítica del flujo de aprobación humana. Probamos render, interacción real del usuario y eventos de teclado. |

El criterio que aplicamos siempre fue el mismo: usar el tipo de prueba más simple que valide lo que necesitamos validar, y subir en complejidad solo cuando hace falta.

## Distribución del código de pruebas

En el backend, las pruebas viven en `Backend/tests/` y están organizadas por módulo:

`test_alert_processor.py` cubre las 7 pruebas de US-03 (detección automática). Aquí validamos que una alerta firing crea el incidente con la severidad correcta, que una alerta resolved cierra incidentes activos, que las alertas duplicadas se descartan, y que las alertas de Postgres construyen el target con el formato `postgres/<datname>`.

`test_severity_map.py` tiene 13 pruebas parametrizadas que recorren todas las alertas soportadas (Docker, Podman y Postgres), más dos pruebas adicionales: una para verificar que un alertname desconocido cae al default `medium`, y otra para confirmar que un label `severity` explícito en la alerta tiene precedencia sobre el mapa.

`test_loki_logs.py` cubre US-06 con 4 pruebas: el happy path donde Loki responde con líneas, el caso de container_id vacío, el caso de ConnectionError (Loki caído) y el caso de respuesta vacía. Lo importante aquí es que ninguna falla de Loki debe romper el flujo de creación del incidente.

`test_agent_routing.py` cubre US-04 y la separación de dominios. Tenemos 7 pruebas que verifican que el DockerAgent matchea cuando le toca, rechaza Kubernetes, rechaza targets de Postgres, y que el registro de agentes valida nombres no vacíos.

`test_models.py` tiene 17 pruebas de los contratos Pydantic, asegurando que todas las severidades válidas se aceptan, todas las inválidas se rechazan con ValidationError, y lo mismo para los estados del incidente.

En el frontend, las pruebas están en `Frontend/src/test/`. Son menos pero igual de relevantes:

`getRisk.test.js` tiene 6 pruebas para la función pura que decide el nivel de riesgo de una acción según el tipo de incidente y el comando que se va a ejecutar. La regla principal: cualquier comando que sea solo lectura (contiene "logs") se considera bajo riesgo.

`ApprovalModal.test.jsx` tiene 5 pruebas del componente de aprobación: que muestra el comando propuesto y los detalles del incidente, que el botón aprobar dispara onApprove con el comentario actual, que la tecla Escape cierra el modal, que el botón × también lo cierra, y que un comando de solo lectura muestra riesgo bajo en la UI.

## Configuración técnica

En el backend agregamos `pytest`, `pytest-mock` y `pytest-cov` en un nuevo archivo `Backend/requirements-dev.txt` para no contaminar las dependencias de producción. La configuración de pytest y de coverage está en `Backend/pyproject.toml` bajo las secciones `[tool.pytest.ini_options]` y `[tool.coverage.run]`.

El archivo más importante del setup es `Backend/tests/conftest.py`. Ahí mockeamos el cliente de Supabase y las variables de entorno antes de que cualquier módulo del backend se importe, lo que evita que un test accidentalmente toque la base de datos real. También definimos fixtures reutilizables como `mock_supabase`, `sample_firing_alert` y `sample_resolved_alert` para no duplicar setup en cada archivo.

En el frontend, agregamos vitest, Testing Library, jsdom y user-event como devDependencies en `Frontend/package.json`. La configuración va en `Frontend/vite.config.js` dentro de la sección `test`, con setup global, entorno jsdom y reporter de coverage v8. El archivo `Frontend/src/test/setup.js` mockea Supabase para todos los tests de componentes.

## Cómo correr las pruebas localmente

Para el backend, desde la carpeta `Backend`:
pip install -r requirements.txt -r requirements-dev.txt
pytest --cov=services --cov=routers --cov=models

Para el frontend, desde la carpeta `Frontend`:
npm install
npm run test

Si se quiere coverage detallado en frontend, `npm run test:coverage` genera el reporte HTML en `Frontend/coverage/`.
## Integración continua
Cada Pull Request a las ramas `main` y `develop` dispara automáticamente el workflow definido en `.github/workflows/tests.yml`. Este workflow corre dos jobs en paralelo:
El job de backend instala las dependencias, ejecuta ruff (análisis estático), corre la suite de pytest con coverage y sube el reporte XML como artifact.
El job de frontend instala las dependencias con `npm ci`, ejecuta eslint, corre vitest con coverage y sube el reporte HTML como artifact.
Si cualquiera de los dos falla, GitHub bloquea el botón de merge hasta que se corrija. Esto cumple directamente con el extra del documento maestro que pide ejecutar las pruebas automáticas en cada pull request y evitar el merge si fallan.
## Análisis estático del Sprint 1
Los hallazgos detectados por ruff durante el Sprint 1 ya fueron corregidos. Los pocos ignores que quedaron están explícitamente documentados en `Backend/pyproject.toml` con un comentario que explica por qué son intencionales (por ejemplo, `routers/alerts.py` usa nombres camelCase porque así llega el JSON de Alertmanager y no podemos cambiarlo).
## Coherencia con las historias de usuario
Cada criterio de aceptación del backlog del Sprint 2 está cubierto por al menos una prueba automática:
- US-03: cubierto por las 7 pruebas de `test_alert_processor.py` y las 13 de `test_severity_map.py`.
- US-06: cubierto por las 4 pruebas de `test_loki_logs.py`.
- US-04: cubierto por las 7 pruebas de `test_agent_routing.py`.
- US-01: cubierto por las pruebas del router de incidentes.
- US-02: cubierto por las 17 pruebas de modelos.
- HU-Aprobación: cubierto por las 11 pruebas del frontend.