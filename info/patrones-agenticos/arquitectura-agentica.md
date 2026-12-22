# 🏗️ Sistemas agénticos

## 🤖 ¿Qué es un agente de IA?

Un agente de IA es un sistema en el que la salida de uno o más LLM puede influir en los siguientes pasos del flujo de trabajo. La aplicación define el objetivo, el contexto y las acciones disponibles, y debe establecer límites para su ejecución.

### 📝 Nota: LLM

- Un `LLM` (`Large Language Model`, modelo de lenguaje grande) es un modelo entrenado con grandes cantidades de datos para procesar y generar lenguaje. Algunos ejemplos de familias de modelos y organizaciones asociadas:

  | Familia o ejemplo | Organización |
  | --- | --- |
  | GPT | [OpenAI](https://openai.com) |
  | Claude | [Anthropic](https://www.anthropic.com) |
  | Gemini | [Google](https://gemini.google.com) |
  | Llama | [Meta](https://ai.meta.com) |
  | Mistral | [Mistral AI](https://mistral.ai) |
  | Gemma | [Google](https://ai.google.dev/gemma) |
  | Qwen | [Alibaba Cloud](https://qwenlm.github.io) |

---

## ⚙️ Características posibles de un agente de IA

- Puede realizar una o varias llamadas a LLMs.
- Puede solicitar el uso de herramientas registradas por la aplicación; estas pueden integrarse con sistemas o plataformas de automatización como n8n.
- Opera dentro de un entorno que coordina modelos, herramientas y estado.
- Puede incluir un planificador que coordine actividades.
- Puede tener distintos grados de autonomía, siempre sujetos a los límites de la aplicación.

Una distinción habitual, presentada también por Anthropic, separa:

- **Flujos de trabajo** (`workflows`): sistemas en los que el programa coordina los LLMs y las herramientas mediante rutas de código predefinidas.

- **Agentes**: sistemas en los que el LLM participa dinámicamente en la elección de pasos o herramientas, dentro de las capacidades y restricciones definidas por la aplicación.

---

## 🔀 Patrones de diseño de flujos de trabajo

### 1. 🔗 Encadenamiento de Prompts (Prompt Chaining)

#### Objetivo

Dividir una tarea compleja en múltiples etapas secuenciales donde cada modelo o componente procesa la salida del paso anterior y la utiliza como entrada para el siguiente.

#### Funcionamiento

En este patrón, los modelos se ejecutan uno después de otro formando una cadena de procesamiento.

![](./assets/01-encadenamiento-prompts.png)

#### Componentes

- **LLM1** procesa la entrada inicial.
- **Puerta (Gate)** aplica lógica programable para validar, transformar o decidir cómo continúa el flujo.
- **LLM2** recibe el resultado procesado por las etapas anteriores y realiza una nueva tarea.
- **LLM3** genera el resultado final.
- **Salida** contiene la respuesta obtenida después de todas las transformaciones.

---

### 2. 🧭 Enrutamiento (Routing)

#### Objetivo

Seleccionar dinámicamente el modelo más adecuado para resolver una tarea específica.

#### Funcionamiento

Un componente especializado analiza la entrada y decide qué modelo debe ejecutarse.

![](./assets/02-enrutamiento.png)

#### Componentes

- **Entrada**: solicitud original.
- **Router**: componente programable encargado de clasificar la tarea.
- **LLM1, LLM2, LLM3**: modelos especializados en diferentes tipos de problemas.
- **Salida**: respuesta generada por el modelo seleccionado.

---

### 3. ⚡ Paralelización (Parallelization)

#### Objetivo

Dividir una tarea en múltiples subproblemas que pueden resolverse simultáneamente para reducir el tiempo de procesamiento o aumentar la cobertura del análisis.

#### Funcionamiento

Un coordinador divide la tarea y distribuye el trabajo entre varios modelos que se ejecutan en paralelo.

![](./assets/03-paralelizacion.png)

#### Componentes

- **Entrada**: solicitud original.
- **Coordinador**: componente programable que descompone la tarea en fragmentos independientes.
- **LLM1, LLM2, LLM3**: ejecutan tareas simultáneamente.
- **Agregador**: componente programable que recopila y combina las respuestas.
- **Salida**: resultado consolidado.

---

### 4. 🎼 Orquestador - Trabajador (Orchestrator - Workers)

#### Objetivo

Resolver tareas complejas mediante la colaboración de múltiples modelos especializados coordinados por un modelo principal denominado **Orquestador**.

#### Funcionamiento

En este patrón existe un modelo responsable de analizar la tarea completa, dividirla dinámicamente en subtareas y asignarlas a otros modelos para su ejecución.

![](./assets/04-orquestador-trabajador.png)

#### Componentes

- **Orquestador**: Es un LLM especializado que actúa como coordinador del flujo. Sus responsabilidades incluyen:
  - Analizar la solicitud original.
  - Determinar cómo dividir el problema.
  - Decidir cuántas subtareas son necesarias.
  - Asignar dinámicamente las subtareas.
  - Coordinar la ejecución de los trabajadores.

A diferencia de una paralelización con subtareas fijadas de antemano, el orquestador puede decidir durante la ejecución cómo dividir y asignar el trabajo. La aplicación sigue siendo responsable de definir y limitar las opciones disponibles.

- **Trabajadores**: Son LLMs encargados de resolver las subtareas asignadas. Cada trabajador:
  - Recibe una parte específica del problema.
  - Ejecuta una tarea especializada.
  - Devuelve un resultado parcial.

- **Sintetizador**: Es otro LLM responsable de combinar los resultados generados por los trabajadores. Sus funciones incluyen:
  - Analizar las respuestas parciales.
  - Resolver inconsistencias.
  - Integrar los resultados.
  - Construir una respuesta coherente y unificada.

---

### 5. 🔍 Evaluador - Optimizador (Evaluator - Optimizer)

#### Objetivo

Mejorar progresivamente la calidad de una respuesta mediante ciclos de evaluación y retroalimentación entre dos modelos.

#### Funcionamiento

Un modelo genera una solución y otro modelo la evalúa. Si la respuesta no cumple los criterios esperados, el evaluador proporciona retroalimentación para que la solución sea revisada y mejorada.

![](./assets/05-evaluador-optimizador.png)

#### Componentes

- **Generador**: Es un LLM encargado de producir una solución inicial. Sus responsabilidades incluyen:
  - Interpretar la solicitud.
  - Elaborar una respuesta.
  - Aplicar las correcciones sugeridas por el evaluador.
  - Refinar iterativamente el resultado.

- **Evaluador**: Es un LLM encargado de analizar la calidad de la respuesta generada. Sus responsabilidades incluyen:
  - Revisar la solución propuesta.
  - Detectar errores.
  - Identificar omisiones.
  - Verificar cumplimiento de criterios.
  - Aceptar o rechazar el resultado.
  - Proporcionar retroalimentación cuando sea necesario.

#### Ciclo de trabajo

1. **Generación**: El Generador produce una solución inicial.
2. **Evaluación**: El Evaluador analiza la solución.
3. **Decisión**: El Evaluador puede:
   - Aceptar la respuesta.
   - Rechazar la respuesta.
4. **Retroalimentación**: Si la respuesta es rechazada:
   - Se generan observaciones.
   - Se indican aspectos a mejorar.
   - El Generador revisa su trabajo.
5. **Optimización**:
   - El Generador ajusta la solución y vuelve a enviarla para evaluación.
   - El proceso puede repetirse varias veces hasta obtener un resultado satisfactorio.

---

## 🤖 Patrones de agentes (`Agent Design Patterns`)

### Objetivo

Permitir que un LLM interactúe con un entorno, tome decisiones, ejecute acciones y utilice retroalimentación para alcanzar un objetivo.

![](./assets/06-patron-agente.png)

### Funcionamiento

A diferencia de los **Patrones de Diseño de Flujos de Trabajo**, los **Patrones de Agentes** son mucho más abiertos y flexibles.

El agente puede:

- Tomar decisiones dinámicamente.
- Ejecutar múltiples acciones.
- Recibir feedback del entorno.
- Cambiar de estrategia.
- Repetir ciclos de razonamiento.

No existe un camino fijo de ejecución.

### Características

1. **Adaptables**: El flujo puede evolucionar durante la ejecución, pero debe estar sujeto a límites explícitos.

2. **Bucles de Feedback**: El agente utiliza la información recibida para decidir qué hacer a continuación.

3. **Recorrido variable**: Cada ejecución puede seguir un camino distinto, dentro de las restricciones y límites configurados por la aplicación.

---

### ⚠️ Riesgos de los sistemas agénticos

- **Camino impredecible**: No siempre es posible anticipar qué acciones ejecutará el agente.

- **Salida impredecible**: Dos ejecuciones similares pueden generar resultados distintos.

- **Costes impredecibles**: La cantidad de iteraciones, llamadas a modelos y consumo de tokens puede variar significativamente.

- **Riesgos de seguridad**: se requieren controles adicionales cuando un agente puede:
  - Acceder a herramientas externas.
  - Invocar APIs.
  - Consultar sistemas internos.
  - Ejecutar acciones no previstas.

---

### 🛡️ Mitigaciones

- **Monitorización**: Permite detectar comportamientos inesperados y facilitar auditorías. Además proporciona visibilidad sobre:
  - Qué decisiones toma el agente.
  - Qué herramientas utiliza.
  - Qué modelos intervienen.
  - Cuánto cuesta cada ejecución.

- **Guardarraíles (`Guardrails`)**: mecanismos que ayudan a aplicar límites definidos. Reducen riesgos, pero no garantizan por sí solos un comportamiento seguro, consistente o predecible. Ejemplos:
  - Restricciones de herramientas.
  - Validación de entradas y salidas.
  - Límites de iteraciones.
  - Reglas de seguridad.
  - Controles de acceso.

---

## 🧭 Navegación

- [← Patrones agénticos](./README.md)
- [Orquestación](../orquestacion/README.md)
