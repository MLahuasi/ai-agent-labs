# 🛡️ Guardrails

Los guardrails son controles de aplicación que pueden validar, normalizar, limitar o rechazar entradas y salidas relacionadas con un LLM. No existe un conjunto único aplicable a todos los sistemas, y una heurística no garantiza detectar toda entrada dañina.

```mermaid
flowchart LR
    I[Entrada] --> G[Controles definidos por la aplicación]
    G -->|aceptar| L[LLM o caso de uso]
    G -->|rechazar| R[Respuesta controlada]
```

Separar estos controles de autorización, validación de negocio, permisos de tools y seguridad de infraestructura. Aplicar límites acordes al riesgo y verificar los resultados cuando sea necesario.

## 🧪 Ejemplo

[Security - Guardrails](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/security/README.md) muestra sanitización, detección heurística de patrones de prompt injection y rate limit local. La demostración no llama a un LLM; otros casos documentan la aplicación del servicio antes de sus solicitudes. Es un ejemplo acotado, no una solución de seguridad integral.

## 🧭 Navegación

- [← Índice de Guardrails](./README.md)
- [Security - Guardrails en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/security/README.md)