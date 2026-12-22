# 🔌 Tools y clientes LLM

Los proveedores pueden representar solicitudes y resultados de tools de forma distinta. El adaptador de un cliente traduce esas estructuras a los contratos que use la aplicación; el ciclo de validación y ejecución debe permanecer bajo control de la aplicación.

La diferencia entre formatos es un detalle de integración, no una diferencia en la responsabilidad: el modelo propone una llamada y la aplicación valida si puede ejecutarla.

## 📚 Recorrido local

- [Anthropic](./clientes/herramientas-anthropic.md)
- [Gemini](./clientes/herramientas-gemini.md)
- [Groq](./clientes/herramientas-groq.md)
- [Ollama](./clientes/herramientas-ollama.md)
- [OpenAI](./clientes/herramientas-openai.md)

Estas páginas locales orientan sobre el papel de un adaptador. Para comportamiento y código vigentes, consulta las [guías de clientes LLM en `custom-llm-agent`](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/llm/README.md) y su [guía de tools](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/tools/README.md).

[← Índice de tools](./README.md)
