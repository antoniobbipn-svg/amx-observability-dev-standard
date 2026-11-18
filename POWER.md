---
name: amx-observability-dev-standard
displayName: AMX Observability · Dev Standard
description: Estándar de observabilidad mínima para servicios de Canales Digitales AMX (Regla 19 del core). Logs JSON sin datos sensibles, niveles de log, métricas de latencia/errores/tráfico, consumo de tokens en servicios con IA y registro de errores esperados. Herramientas del área Graylog, Prometheus, Instana, Dynatrace y Gravitee.
author: Canales Digitales AMX
keywords:
  - amx
  - observabilidad
  - observability
  - logs
  - metricas
  - trazas
  - graylog
  - prometheus
  - instana
  - dynatrace
  - gravitee
  - tokens
---

# AMX Observability · Dev Standard

Detalla la **Regla 19** de `amx-core-dev-standard`: mínimos de observabilidad obligatorios en servicios nuevos y sugeridos en existentes.

## Qué incluye

| Componente | Propósito |
|---|---|
| `steering/01-observabilidad-minima.md` | Herramientas del área, mínimos con criterio de cumplimiento, ejemplos de log y comportamiento del asistente. **Siempre activo.** |

## Onboarding

### Paso 0: Base recomendada (no bloqueante)

Este power se apoya en `amx-core-dev-standard` (reglas de trabajo y `{workspace}-knowledge`). Si no está instalado, sugiere al usuario instalarlo, pero continúa sin bloquear si decide no hacerlo.

### Paso 1: Diagnóstico (opcional)

Si el steering de arquitectura del workspace ya no es semilla, sugiere revisar por microservicio qué mínimos cumple (logs JSON, niveles, datos sensibles, métricas, tokens, errores esperados) y presentar el resultado. En servicios existentes todo es sugerencia.

## Cuándo cargar cada steering

| Intención del usuario | Carga |
|---|---|
| Crear un servicio nuevo, revisar logs, métricas, consumo de tokens o errores de terceros | `steering/01-observabilidad-minima.md` |

## Metadatos del Power

- **Nombre:** amx-observability-dev-standard
- **Ámbito:** interno Canales Digitales AMX
- **Base deseable:** `amx-core-dev-standard`
