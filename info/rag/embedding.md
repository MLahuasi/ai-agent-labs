# 🧮 Embeddings

Un embedding representa un fragmento de información como un vector numérico. Un modelo de embeddings transforma el texto en esa representación; una aplicación puede comparar vectores para buscar contenido semánticamente relacionado.

```mermaid
flowchart LR
    T[Texto] --> M[Modelo de embeddings]
    M --> V[Vector]
    V --> B[Búsqueda por similitud]
```

La similitud entre vectores es una señal de recuperación, no una prueba de que el contenido responda correctamente. La aplicación debe validar compatibilidad entre vectores, modelo e índice y revisar la calidad de los resultados.

En RAG suelen generarse embeddings para los fragmentos durante la ingesta y para la consulta al recuperar contenido. Consulta [RAG](./rag.md) para el flujo general.

## 🧪 Ejemplo

El caso [Agentic Loop with RAG](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/agentic-loop-rag/README.md) documenta cómo esta aplicación genera embeddings para corpus y consultas. Su elección de modelo no es requisito general.

[← Índice de RAG](./README.md)