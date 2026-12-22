# 🔎 RAG: recuperación aumentada por generación

RAG combina recuperación de información con generación: una aplicación busca contenido relacionado con una consulta y agrega fragmentos recuperados al contexto que recibe el LLM. Los embeddings y el chunking son técnicas posibles dentro del flujo; sus decisiones dependen del corpus y del uso.

## 📚 Conceptos

- [Flujo general de RAG](./rag.md)
- [Embeddings](./embedding.md)
- [Modelo de embeddings](./modelo-embedding.md)
- [Chunking](./chunking.md)
- [Chunking para otros formatos](./chunking-otros-formatos.md)

## 🧪 Ejemplo en GitHub

El caso [Agentic Loop with RAG](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/agentic-loop-rag/README.md) ilustra recuperación sobre un corpus de muestra Markdown fijo, con embeddings OpenAI e índice SQLite local. Son decisiones de ese ejemplo, no requisitos universales de RAG.

La página de chunking para PDF, Excel, Word y TXT es material conceptual complementario; no representa formatos procesados por el ejemplo enlazado.

## 🧭 Navegación

- [← Recorrido de documentación](../README.md)
- [README principal](../../README.md)
