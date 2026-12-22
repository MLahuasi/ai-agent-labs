# ⚖️ Evaluación de respuestas con un LLM

En un patrón de evaluación, un componente revisa una respuesta según criterios explícitos. Puede aceptarla, rechazarla o producir feedback para otra etapa. La evaluación automatizada es una señal, no una garantía de verdad, seguridad o calidad.

Separar la generación de la evaluación, definir qué evidencia necesita el evaluador y decidir de forma explícita qué ocurre ante rechazo, salida inválida o error del proveedor. Limitar los reintentos para evitar ciclos costosos.

## 🧪 Ejemplo

[Automatic Evaluation](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/orchestrate-llms/examples/evaluation.md) usa un escenario fijo de Bilbo, sin historial entre preguntas, y permite como máximo una corrección que no se reevalúa. Ese límite pertenece al ejemplo.

## 🧭 Navegación

- [← Orquestación](../README.md)
- [Comparación de modelos](./comparacion-de-modelos.md)