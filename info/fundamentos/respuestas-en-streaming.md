# 📡 Respuestas en streaming

En streaming, una respuesta se entrega en fragmentos mientras el proveedor genera contenido, en vez de esperar a recibir todo el texto. Esto puede mejorar la percepción de rapidez, pero requiere gestionar cancelación, errores y salida parcial.

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant L as LLM
    A->>L: Solicitud
    loop Generación
        L-->>A: Fragmento
        A-->>A: Presentar fragmento
    end
    L-->>A: Fin o error
```

Los fragmentos son parte de una respuesta en curso, no resultados independientes. La aplicación puede acumularlos si necesita conservar la respuesta completa. El formato exacto de eventos depende del proveedor y del adaptador.

## 🧪 Ejemplo

[Streaming Response](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/streaming-response/README.md) entrega cada fragmento al puerto de interacción y conserva la respuesta final para métricas. El caso no usa tools ni historial.

## 🧭 Navegación

- [← Fundamentos](./README.md)
- [Streaming Response en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/streaming-response/README.md)