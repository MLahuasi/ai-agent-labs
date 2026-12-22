# 🧩 Patrones de diseño agéntico

Un patrón de diseño resume una forma de organizar componentes que aparece en distintos problemas. En sistemas con LLMs, los patrones sirven como vocabulario para razonar sobre coordinación; no son recetas que deban aplicarse siempre.

| Patrón | Idea general |
| --- | --- |
| Encadenamiento | Pasar la salida de una etapa como entrada de otra. |
| Routing | Clasificar una solicitud y enviarla a un flujo elegido. |
| Paralelización | Ejecutar tareas independientes y reunir resultados. |
| Evaluador-optimizador | Revisar una salida y, si se decide, generar una revisión. |
| Tool use | Permitir que el modelo solicite una acción registrada por la aplicación. |

```mermaid
flowchart LR
    I[Solicitud] --> P[Elegir patrón]
    P --> W[Etapas o acciones controladas]
    W --> R[Resultado revisable]
```

Elegir según la tarea, los límites y el costo. Mantener validaciones y límites en código; el patrón por sí solo no controla permisos ni elimina errores.

## 🧭 Navegación

- [← Patrones agénticos](./README.md)
- [Arquitectura agéntica](./arquitectura-agentica.md)
- [Tools](../tools/README.md)