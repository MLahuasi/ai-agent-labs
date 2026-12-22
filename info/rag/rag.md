# 🔎 RAG

RAG (generación aumentada mediante recuperación) combina búsqueda de información con generación. La aplicación recupera contenido relacionado con una consulta y lo incorpora al contexto de una solicitud al LLM. RAG es una estrategia de diseño, no una base de datos ni una solución única.

```mermaid
flowchart LR
    D[Documentos] --> I[Indexación]
    Q[Consulta] --> S[Recuperación]
    I --> S
    S --> C[Contexto recuperado]
    C --> L[LLM]
    Q --> L
```

Un flujo suele separar la preparación de documentos de la recuperación por consulta. El diseño debe considerar calidad y permisos del corpus, fragmentación, relevancia de resultados, citas, privacidad y tratamiento de contenido no confiable. Los embeddings son una opción habitual para la búsqueda semántica; no definen por sí solos todo RAG.

## 🧪 Ejemplo

[Agentic Loop with RAG](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/agentic-loop-rag/README.md) consulta un corpus Markdown de muestra, recupera fragmentos y los agrega a una petición de chat. Corpus, proveedor de embeddings e índice local son decisiones de ese ejemplo.

## 🧭 Conceptos relacionados

- [Embeddings](./embedding.md)
- [Modelo de embeddings](./modelo-embedding.md)
- [Chunking](./chunking.md)
- [Chunking en otros formatos](./chunking-otros-formatos.md), ampliación conceptual no implementada en el ejemplo enlazado.

[← Índice de RAG](./README.md)