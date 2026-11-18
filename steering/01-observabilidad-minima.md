---
inclusion: always
---

# Observabilidad mínima de servicios

Detalle de la **Regla 19** de `amx-core-dev-standard`. Aplica a todo microservicio (Java, Python, Node u otro) y, en lo que corresponda, a los fronts.

> **Nuevo vs existente:** en proyectos **NUEVOS** estos mínimos son obligatorios. En proyectos **EXISTENTES** el asistente solo los **sugiere** (nunca los impone sin aprobación, Regla 2 del core).

## 1. Herramientas del área

| Herramienta | Uso |
|---|---|
| Graylog | Centralización y consulta de logs |
| Prometheus | Salud (`/healthz`) y métricas |
| Instana | Supervisión de pods k8s en producción |
| Dynatrace | APM (algunos proyectos) |
| Gravitee | API gateway (algunos proyectos) |

El asistente **no accede** directamente a estas herramientas (Regla 14.4 del core); trabaja con lo que el usuario le proporcione.

## 2. Mínimos

| Mínimo | Criterio de cumplimiento |
|---|---|
| Logs estructurados en JSON | Una línea JSON por evento, con al menos `timestamp` (ISO-8601), `level`, `service`, `message`; consumible por Graylog |
| Niveles de log definidos | `ERROR`, `WARN`, `INFO`, `DEBUG`. `DEBUG` desactivado por defecto en producción. Nivel configurable por variable de entorno |
| Sin datos sensibles | Nunca registrar contraseñas, tokens, llaves, cadenas de conexión ni datos personales completos. Enmascarar cuando sea imprescindible referirlos |
| Métricas de latencia, errores y tráfico | Por endpoint: duración de respuesta, conteo por código HTTP, total de solicitudes. Expuestas para Prometheus o la herramienta del proyecto |
| Consumo de tokens (si el servicio usa IA) | Por invocación a un modelo: modelo, tokens de entrada, tokens de salida y servicio/operación que lo originó, como log y como métrica |
| Errores esperados | Llamadas a servicios de terceros y procesos con escenarios de error conocidos: registrar con nivel adecuado, código/causa y servicio externo involucrado, sin exponer el payload sensible |

## 3. Ejemplo de log

```json
{"timestamp":"2026-01-15T10:32:11.045Z","level":"WARN","service":"pddc-backend","message":"Servicio de terceros no disponible","external":"sat-validacion","status":503,"durationMs":1200}
```

```json
{"timestamp":"2026-01-15T10:33:02.310Z","level":"INFO","service":"asistente-api","message":"Invocación a modelo","model":"<modelo>","inputTokens":812,"outputTokens":240,"operation":"resumen-ticket"}
```

## 4. Comportamiento del asistente

1. **Servicio nuevo:** incluye los mínimos en el plan (Regla 2) y los implementa con la librería idiomática del stack (p. ej. Logback/Log4j2 con encoder JSON y Micrometer en Spring Boot; `structlog`/`python-json-logger` y `prometheus-client` en Python; `pino`/`winston` y `prom-client` en Node), salvo que el proyecto ya tenga una configurada.
2. **Servicio existente:** si detecta que falta algún mínimo, lo sugiere al cerrar la tarea; no lo implementa sin aprobación.
3. **Revisión de código:** al modificar código que registra logs, verifica que no se agreguen datos sensibles.
4. Si hay conocimiento nuevo sobre la configuración de observabilidad del proyecto, lo promueve al steering de arquitectura (Regla 3 del core), sección Infraestructura.
