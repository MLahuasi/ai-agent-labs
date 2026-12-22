# 🛠️ Tools para LLMs

Una tool permite que un modelo solicite una operación descrita por la aplicación. El modelo propone una llamada; la aplicación valida la solicitud, decide si está registrada y ejecuta la acción. No equivale a permitir que el modelo ejecute código arbitrario.

## 📚 Conceptos y ejemplos

- [Uso de herramientas](./uso-de-herramientas.md): ciclo conceptual de solicitud, ejecución y devolución de resultados.
- [Tools en clientes LLM](./herramientas-en-clientes-llm.md): diferencias entre formatos de proveedores y enlaces a las páginas locales relacionadas.

## 🧪 Ejemplos en GitHub

- [Agentic Loop with tools](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/agentic-loop/README.md): ciclo conversacional con tools de lectura.
- [Dev Assistant](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/dev-assistant/README.md): búsqueda documental y registro de issues con confirmación, además de herramientas de lectura.
- [Composición de tools](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/tools/README.md): composición explícita de catálogos en esa aplicación.

Estos casos muestran decisiones de diseño particulares. Consulta sus guías para conocer sus permisos, límites y capacidades; no los generalices a todas las herramientas o agentes.

## 🧭 Navegación

- [← Recorrido de documentación](../README.md)
- [README principal](../../README.md)
