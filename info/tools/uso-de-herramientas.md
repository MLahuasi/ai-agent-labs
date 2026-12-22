# 🛠️ Uso de herramientas por un LLM

En tool calling, el modelo puede solicitar una operación que la aplicación haya descrito y autorizado para esa interacción. La solicitud del modelo no ejecuta la operación por sí sola: el cliente y la aplicación deben validar y despachar una acción registrada.

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant L as LLM
    participant T as Tool registrada
    A->>L: Solicitud y tools permitidas
    L-->>A: Texto o solicitud de tool
    A->>A: Validar nombre y argumentos
    A->>T: Ejecutar si está permitida
    T-->>A: Resultado
    A->>L: Resultado de tool
```

Definir esquemas de argumentos, límites de iteración, tratamiento de errores y permisos en la aplicación. No exponer todas las operaciones disponibles ni confiar en el prompt como control de acceso.

## 🧪 Ejemplo

[Agentic Loop with tools](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/agentic-loop/README.md) ilustra un ciclo con herramientas de lectura; [Tools disponibles para LLMs](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/tools/README.md) describe la composición explícita de catálogos en esa aplicación.

[← Índice de tools](./README.md) · [Composición de tools en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/tools/README.md)