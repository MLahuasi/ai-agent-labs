# ✂️ Chunking

El chunking divide contenido en fragmentos que pueden procesarse e indexarse por separado. En RAG, fragmentos demasiado grandes pueden dificultar recuperar pasajes concretos; fragmentos demasiado pequeños pueden perder contexto.

```mermaid
flowchart LR
    D[Documento] --> S[Dividir según estructura]
    S --> C[Fragmentos con contexto]
    C --> E[Representar e indexar]
```

La división puede aprovechar encabezados, párrafos u otras unidades semánticas. Tamaño, solapamiento y metadatos se eligen según el contenido y la recuperación esperada; no hay valores universales. Revisar los fragmentos generados y medir resultados con consultas representativas.

## 🧪 Ejemplo

El caso [Agentic Loop with RAG](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/agentic-loop-rag/README.md) documenta chunking de un corpus de muestra Markdown. No procesa con ese caso PDF, Excel, Word ni TXT.

[Chunking para otros formatos](./chunking-otros-formatos.md) es una ampliación conceptual.

## 🧭 Navegación

- [← Índice de RAG](./README.md)
- [Embeddings](./embedding.md)