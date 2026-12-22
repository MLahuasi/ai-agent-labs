# 🧠 Fundamentos de IA Generativa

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

## 🔎 [RAG — Retrieval-Augmented Generation](../rag/rag.md)

Cómo un sistema `RAG` indexa documentación, realiza búsquedas semánticas y utiliza el contexto recuperado para mejorar las respuestas del modelo.

Se introduce la relación entre documentos, fragmentos, embeddings, búsqueda vectorial y generación de respuestas basadas en información externa.

## 🛠️ [Uso de herramientas](../tools/uso-de-herramientas.md)

Cómo un modelo o agente puede utilizar herramientas externas para ampliar sus capacidades, consultar información o ejecutar acciones específicas.

Se introducen conceptos como `tool calling`, definición de herramientas, validación de parámetros y procesamiento de resultados.

## 🛡️ [Guardrails de seguridad](../guardrails/guardrails.md)

Cómo proteger aplicaciones que integran `LLMs` mediante capas de seguridad que validan y controlan las interacciones con el modelo.

Se introducen mecanismos como sanitización, detección de `Prompt Injection`, `Rate Limiting`, autorización de herramientas y validación de resultados.

---

[REGRESAR](../../README.md)
