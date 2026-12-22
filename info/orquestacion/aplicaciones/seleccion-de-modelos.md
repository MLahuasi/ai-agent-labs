# 🤖 Selección dinámica de modelos

La selección dinámica añade una etapa que clasifica una solicitud y la dirige a un modelo o flujo elegido. Puede adaptar el uso de recursos, pero depende de la calidad de la clasificación y de que la aplicación valide la categoría antes de actuar.

```mermaid
flowchart LR
    Q[Solicitud] --> C[Clasificar]
    C --> V{Categoría válida?}
    V -->|Sí| M[Respondedor elegido]
    V -->|No| E[Error controlado]
```

La clasificación puede equivocarse. Definir categorías acotadas, manejar resultados desconocidos y no invocar un destino cuando la decisión no sea válida.

## 🧪 Ejemplo

[Dynamic Selection](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/orchestrate-llms/examples/dynamic-selection.md) admite las categorías `general`, `code` y `reasoning`; los modelos se seleccionan durante la ejecución. Esa taxonomía es propia del caso.

## 🧭 Navegación

- [← Orquestación](../README.md)
- [Evaluación automática](./evaluacion-de-respuestas.md)