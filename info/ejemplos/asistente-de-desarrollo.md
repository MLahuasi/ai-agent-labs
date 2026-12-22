# 🧰 Dev Assistant: ejemplo integrador

Un asistente de desarrollo puede combinar un LLM con herramientas delimitadas para consultar código y documentación, y realizar operaciones que requieran confirmación. El alcance depende de las capacidades que la aplicación registre explícitamente.

## 🧪 Implementación en GitHub

El caso [Dev Assistant de `custom-llm-agent`](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/dev-assistant/README.md) documenta cuatro escenarios: exploración de código, búsqueda en documentación, tarea multi-tool y registro de issues. Incluye tools de lectura confinadas al código fuente, búsqueda RAG y creación local de issues con confirmación explícita. No habilita edición arbitraria, ejecución de comandos ni acceso de red mediante esas tools.

Consulta el repositorio de destino para sus escenarios, límites y detalles vigentes. Estas capacidades describen ese ejemplo, no una definición general de asistente de desarrollo.

## 🧭 Navegación

- [← Ejemplos](./README.md)
- [Tools](../tools/README.md)
- [RAG](../rag/README.md)
