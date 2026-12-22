# 🤖 Llamada simple a un LLM

Una llamada simple envía una solicitud a un modelo y recibe una respuesta sin conservar historial conversacional ni habilitar herramientas. Es una forma de observar la interacción básica entre una aplicación y un LLM.

## 🧪 Ejemplo

El caso [Simple Call de `custom-llm-agent`](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/simple-call/README.md) permite seleccionar un proveedor y modelo, valida la entrada con Guardrails y realiza una llamada. El ejemplo no usa prompt de sistema especializado, streaming, historial ni tools.

Ese flujo es una instancia concreta. Otras aplicaciones pueden agregar prompts, contexto, streaming o políticas según sus necesidades.

## 🧭 Navegación

- [← Fundamentos](./README.md)
- [Siguiente: prompt de sistema](./prompt-de-sistema.md)
