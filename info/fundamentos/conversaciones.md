# 💬 Conversaciones con un LLM

Una conversación combina el turno actual con parte del historial para aportar continuidad. La aplicación decide qué mensajes conservar, cómo construir el contexto y cuándo confirmar un turno.

```mermaid
flowchart TD
    U["Entrada<br/>del usuario"] --> V["Validar<br/>la entrada"]
    V --> C["Preparar contexto<br/>e historial"]
    C --> L["Enviar al<br/>LLM"]
    L --> R["Recibir<br/>respuesta"]
    R --> H["Confirmar<br/>el turno"]
```

El historial no equivale a memoria ilimitada: consume contexto y puede requerir límites, resumen o persistencia. Conviene definir qué se guarda y evitar incluir datos sensibles innecesarios. Los comandos de interfaz también pueden resolverse localmente, sin enviarlos al modelo.

## 🧪 Ejemplo

[Chat](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/chat/README.md) mantiene una conversación temporal en memoria y confirma solo turnos completados. El ejemplo documenta sus comandos, streaming y tratamiento de errores.

## 🧭 Navegación

- [← Fundamentos](./README.md)
- [Chat en GitHub](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/application/use-cases/chat/README.md)
