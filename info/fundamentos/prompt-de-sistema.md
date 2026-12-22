# 🤖 Prompt de sistema

El prompt de sistema proporciona instrucciones de contexto para orientar una solicitud: por ejemplo, el rol esperado, el alcance de la tarea o el formato de salida. Su efecto depende del modelo y de la forma en que la aplicación construya la petición; no es un control de permisos ni garantiza resultados correctos.

```mermaid
flowchart TD
    S["Instrucciones<br/>del sistema"] --> C["Solicitud<br/>del usuario"]
    C --> L["Construir petición<br/>para el LLM"]
    L --> R["Respuesta<br/>orientada"]
```

Para instrucciones verificables, validar también la salida y aplicar controles en la aplicación. No incluir secretos en el prompt ni confiar en él para restringir acceso a recursos.

## 🧪 Ejemplo

[System Prompt](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/system-prompt/README.md) envía un prompt fijo de revisión de código en una llamada. La CLI no muestra el prompt; el caso lo valida con Guardrails antes de llamar al modelo.

## 🧭 Navegación

- [← Fundamentos](./README.md)
- [System Prompt en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/system-prompt/README.md)
