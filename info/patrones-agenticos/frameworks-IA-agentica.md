# 🧰 Frameworks de IA agéntica

> **Nota:** La siguiente clasificación propone una progresión educativa orientativa. No es oficial, no mide de forma objetiva la complejidad y no constituye una recomendación de uso.

## 🪜 Niveles orientativos

### Nivel 1: integración directa y protocolos

#### Sin frameworks de agentes

Integrar directamente las APIs de los proveedores es una alternativa a usar un framework de agentes:

1. **Clientes LLM configurados**

Algunos ejemplos:

| Proveedor | API / Registro | Configuración |
| --- | --- | --- |
| Anthropic | [Anthropic API](https://platform.claude.com/docs/en/api/sdks/typescript) | [Cliente de Anthropic](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/llm/anthropic/README.md) |
| OpenAI | [OpenAI Platform](https://platform.openai.com/home) | [Cliente de OpenAI](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/llm/openai/README.md) |
| Gemini | [Google AI Studio](https://aistudio.google.com/api-keys) | [Cliente de Gemini](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/llm/gemini/README.md) |
| Groq | [Groq Console](https://console.groq.com/keys) | [Cliente de Groq](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/llm/groq/README.md) |
| Ollama | [Descargar Ollama](https://ollama.com/download/windows) | [Cliente de Ollama](https://github.com/MLahuasi/custom-llm-agent/blob/main/src/infrastructure/adapters/llm/ollama/README.md) |

---

2. **Protocolos de integración**

##### MCP (`Model Context Protocol`)

Protocolo abierto para conectar aplicaciones de IA con herramientas, recursos y fuentes de datos mediante una interfaz compartida. MCP es un protocolo, no un framework de agentes ni un modelo.

---

### Nivel 2: frameworks de agentes

#### Frameworks de agentes

Los siguientes nombres son ejemplos de frameworks. La facilidad de aprendizaje depende de la experiencia, el caso de uso y los cambios de cada proyecto; la tabla no establece un orden de preferencia.

| Framework         | Tipo                  | Enfoque                                           |
| ----------------- | --------------------- | ------------------------------------------------- |
| OpenAI Agents SDK | Framework de agentes  | Agentes con herramientas, handoffs y trazabilidad |
| CrewAI            | Framework multiagente | Equipos de agentes con roles y colaboración       |

---

### Nivel 3: herramientas de orquestación y ecosistemas

#### Ecosistemas

LangGraph y AutoGen son ejemplos de herramientas para diseñar y coordinar sistemas con LLMs. No forman una categoría universalmente más avanzada que las anteriores; su adecuación depende de los requisitos y del estado actual de cada proyecto.

| Framework | Tipo                  | Enfoque                      |
| --------- | --------------------- | ---------------------------- |
| LangGraph | Framework de agentes  | Flujos y grafos de estados   |
| AutoGen   | Framework multiagente | Conversaciones entre agentes |

> **Estado de AutoGen:** el proyecto está archivado y ya no recibe mantenimiento activo. Se conserva aquí como referencia conceptual e histórica, no como recomendación para proyectos nuevos.

---

## 📚 Recursos y herramientas

### [Recursos](./ia-agentes-recursos.md)

Se pueden proporcionar recursos a un LLM para añadir contexto pertinente a una solicitud. En un caso sencillo, el programa incluye datos relevantes en el contexto; RAG permite recuperar contenido pertinente desde una colección de fuentes. El resultado depende de la calidad y pertinencia de lo recuperado.

### Herramientas

Las herramientas permiten que un LLM solicite operaciones que la aplicación haya registrado, como consultar una base de datos o enviar una solicitud a otro servicio. El modelo no ejecuta la operación directamente: la aplicación valida la llamada y decide si la realiza.

Representación conceptual:

![](./assets/07-llm-tools.png)

En una aplicación, el flujo requiere que el programa valide la solicitud y gestione la ejecución y la respuesta:

![](./assets/08-llm-tools-real-implementation.png)

[REGRESAR](./README.md)
