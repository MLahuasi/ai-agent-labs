# 🧭 Orquestación de LLMs

Orquestar LLMs consiste en coordinar una o más llamadas para completar una tarea. La aplicación puede comparar salidas, evaluar una respuesta o clasificar una solicitud y dirigirla a un modelo. El flujo puede ser fijo o incluir decisiones en ejecución.

```mermaid
flowchart LR
    I[Entrada] --> O[Coordinar llamadas]
    O --> M[Uno o más modelos]
    M --> O
    O --> R[Resultado]
```

La orquestación aumenta el control sobre el proceso, pero también puede introducir más latencia, costo y puntos de fallo. Definir condiciones de salida, manejar respuestas inválidas y evitar tratar la salida de un juez LLM como verdad absoluta.

## 🧪 Ejemplos

[Orchestrate LLMs](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/orchestrate-llms/README.md) documenta tres casos independientes:

- [Comparación](./aplicaciones/comparacion-de-modelos.md): misma pregunta para varios competidores y ranking de un juez.
- [Evaluación](./aplicaciones/evaluacion-de-respuestas.md): revisar una respuesta y, si corresponde, solicitar una corrección.
- [Selección dinámica](./aplicaciones/seleccion-de-modelos.md): clasificar una solicitud y llamar al respondedor elegido.

Son ejemplos concretos, no un catálogo de todas las estrategias de orquestación.

## 🧭 Navegación

- [← Recorrido de documentación](../README.md)
- [Orchestrate LLMs en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/orchestrate-llms/README.md)