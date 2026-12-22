# 🧠 Fundamentos de IA Generativa

Este recorrido presenta conceptos básicos y señala dónde se ilustran en el repositorio de ejemplos. Las guías enlazadas describen una implementación concreta, no todas las formas posibles de integrar un LLM.

## 💬 [Llamada simple a un LLM](./llamada-simple.md)

Empezar por una solicitud y respuesta sin historial ni herramientas.

## 🤖 [Prompt de sistema](./prompt-de-sistema.md)

Qué es un `System Prompt`, cómo influye en el comportamiento del modelo y cómo puede utilizarse para controlar el formato, el nivel de detalle y la calidad de las respuestas generadas.

## 💬 [Chat con un LLM](./conversaciones.md)

Cómo mantener una conversación con un modelo utilizando historial, `System Prompt`, contexto y métricas de tokens.

## 📡 [Streaming de respuestas](./respuestas-en-streaming.md)

Cómo los modelos de IA generan contenido de forma incremental y cómo el streaming permite mostrar una respuesta en tiempo real mientras se produce.

Se explica el flujo de eventos, la recepción de fragmentos o `chunks` y la construcción progresiva de la respuesta dentro de la aplicación.

## 📄 [Análisis de archivos con un LLM](./analisis-de-archivos.md)

Cómo validar, leer y enviar el contenido de un archivo a un modelo de lenguaje para procesarlo según las instrucciones definidas en el `System Prompt`.

Se estudian aspectos como validación de rutas y extensiones, control del tamaño del contenido, construcción del prompt, streaming y métricas de tokens.

## 🧭 Otros temas

- [Tools](../tools/README.md): conceptos e implementaciones ilustrativas.
- [RAG](../rag/README.md): recuperación, embeddings y chunking.
- [Guardrails](../guardrails/README.md): controles ilustrativos y limitaciones.
- [Orquestación de modelos](../orquestacion/README.md): comparación, evaluación y selección dinámica.

---

[REGRESAR](../../README.md)
