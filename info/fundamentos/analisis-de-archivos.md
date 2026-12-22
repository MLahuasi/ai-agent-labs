# 📄 Análisis de archivos con un LLM

El análisis de archivos consiste en seleccionar contenido, incorporarlo a una solicitud y pedir al modelo una tarea concreta. El LLM procesa el texto que recibe; no obtiene acceso al sistema de archivos por sí mismo.

```mermaid
flowchart TD
    A["Seleccionar<br/>contenido"] --> B["Validar y preparar<br/>el contexto"]
    B --> C["Enviar la solicitud<br/>al LLM"]
    C --> D["Revisar<br/>la respuesta"]
```

La validación, los límites de tamaño, la privacidad y el formato dependen de la aplicación. Un prompt no sustituye los permisos del sistema ni convierte una respuesta del modelo en una revisión verificada.

## 🧪 Ejemplo

[Read File and call LLM](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/read-file/README.md) ilustra un caso acotado: lee un archivo fijo, valida el prompt con Guardrails y transmite una única respuesta. No recibe rutas del usuario, no habilita tools ni historial y rechaza contenido que excede el límite, sin truncarlo.

## 🧭 Navegación

- [← Fundamentos](./README.md)
- [Análisis de archivos en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/read-file/README.md)
