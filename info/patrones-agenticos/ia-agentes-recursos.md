# 📚 Recursos y herramientas

Un recurso aporta información al contexto de una solicitud; una herramienta representa una operación que la aplicación puede ejecutar cuando una llamada del modelo la solicita y supera las validaciones.

```mermaid
flowchart LR
    R[Recurso] --> C[Contexto de solicitud]
    T[Tool registrada] --> V[Validar llamada]
    V --> A[Acción de aplicación]
    C --> L[LLM]
    A --> L
```

Un documento incluido en el prompt no ejecuta acciones. Una tool no debe tratarse como texto de referencia: requiere un contrato, validación, permisos y límites. RAG es una estrategia para recuperar recursos relevantes, no sinónimo de tool calling.

## 🧭 Ejemplos y conceptos

- [RAG](../rag/README.md): recuperación de fragmentos como contexto.
- [Tools](../tools/README.md): operaciones registradas para un caso de uso.
- [Dev Assistant](../ejemplos/asistente-de-desarrollo.md): ejemplo que combina búsqueda documental y tools acotadas.

[← Patrones agénticos](./README.md)