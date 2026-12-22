# 🏗️ Arquitectura agéntica

Un sistema agéntico usa la salida del modelo para influir en el flujo de una aplicación. Una distinción útil es entre un **workflow**, donde el programa establece las etapas, y un **agente**, donde el modelo puede participar en la elección de acciones dentro de límites definidos por la aplicación. Son extremos de diseño, no categorías mutuamente excluyentes.

```mermaid
flowchart LR
    U[Solicitud] --> A[Aplicación]
    A --> L[LLM]
    L --> D{¿Respuesta o acción?}
    D -->|Respuesta| R[Validar y presentar]
    D -->|Acción permitida| T[Ejecutar tool registrada]
    T --> A
```

Mantener bajo control de la aplicación las herramientas disponibles, la validación de argumentos, los límites de iteración, los errores y las confirmaciones. Evitar conceder acceso por el solo hecho de que el modelo lo solicite.

## 🧭 Patrones relacionados

- [Encadenamiento, routing, paralelización y evaluación](./agentic-patterns.md)
- [Recursos y herramientas](./ia-agentes-recursos.md)
- [Ejemplos de orquestación](../orquestacion/README.md)
- [Tools para LLMs](../tools/README.md)