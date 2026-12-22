# 🧩 Patrones de diseño agéntico

## 🔎 Patrón

Un patrón es una regularidad reconocible en la forma de resolver problemas.

![](./assets/09-agentic-patterns-pattern.png)

## 🧩 Patrón de diseño

Un patrón de diseño describe una solución reutilizable para un problema recurrente dentro de un contexto determinado.

## 🤖 Patrón de diseño agéntico

Un patrón de diseño agéntico describe una forma reutilizable de organizar la interacción de un sistema con LLMs, herramientas y el entorno para abordar una clase de tareas. No garantiza por sí solo que el resultado sea correcto.

### 💬 Ejemplo

```text
Prompt: Dame mis cinco mejores productos y calcula cuánto sería un descuento del 20 %.
```

Para responder sobre los productos de una persona, el modelo necesita que la aplicación le proporcione datos pertinentes o una capacidad para consultarlos. Los patrones ayudan a organizar esas capacidades; por ejemplo:

- **`Tool Use Pattern`**: permite que el modelo solicite herramientas que la aplicación haya puesto a su disposición. La aplicación valida la llamada y decide si ejecutarla.

- **`ReAct`**: organiza un ciclo en el que el sistema razona sobre el siguiente paso, actúa, observa el resultado y vuelve a evaluar qué hacer.

![](./assets/10-agentic-patterns-pattern-ReAct.png)

- **`Circuit Breaker`**: puede complementar un ciclo como ReAct al interrumpir operaciones repetidamente fallidas o degradadas. No sustituye los límites de iteraciones ni garantiza por sí solo que el ciclo termine.

- **`Human-in-the-loop`**: incorpora puntos de revisión o aprobación humana, por ejemplo antes de acciones de alto impacto o difíciles de revertir.

Hay numerosos patrones agénticos y pueden formularse otros para necesidades concretas. Conviene evaluar si un patrón aporta valor para la tarea y sus restricciones.

## 🔁 Ciclo de aprendizaje

1. Plantear una tarea a un sistema con IA.
2. Observar y evaluar el resultado; puede ser correcto o requerir mejoras.
3. Identificar qué estructura de coordinación, contexto o capacidad hace falta.
4. Aplicar o adaptar un patrón y volver a evaluar el resultado.

> **Importante:** aprender patrones ayuda a razonar sobre distintos sistemas, pero no vuelve innecesario aprender herramientas o modelos. Las tecnologías cambian; también evolucionan los patrones y su aplicación depende del contexto.

## 🧭 Navegación

- [← Patrones agénticos](./README.md)
- [Sistemas agénticos](./arquitectura-agentica.md)
