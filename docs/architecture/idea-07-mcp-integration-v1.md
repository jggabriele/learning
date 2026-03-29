# Idea: 07 - MCP Integration

Version: v1  
Status: draft  
Date: 2026-03-29

---

## Contexto

El sistema ya define:

- memoria
- orquestación de modelos
- agentes
- tools
- evaluación
- aprendizaje

Sin embargo, a medida que el sistema crece, aparece un problema de integración:

- cómo conectar modelos con herramientas
- cómo estructurar el contexto
- cómo exponer capacidades de forma consistente
- cómo evitar integraciones ad hoc entre componentes

---

## Problema

Sin un protocolo o contrato claro de integración:

- cada tool puede tener una interfaz distinta
- el acceso a contexto puede ser inconsistente
- los agentes pueden depender de implementaciones concretas
- la portabilidad del sistema disminuye

Esto genera:

- mayor acoplamiento
- menor interoperabilidad
- más dificultad para evolucionar el sistema

---

## Propuesta

Introducir una capa de diseño compatible con **MCP (Model Context Protocol)** como forma de estructurar la interacción entre:

- modelos
- herramientas
- contexto
- recursos externos

La idea no es implementar MCP inmediatamente, sino diseñar el sistema de manera que pueda evolucionar hacia ese esquema sin reescrituras profundas.

---

## Objetivo de MCP en este sistema

Usar MCP como marco conceptual para:

- estandarizar acceso a tools
- estructurar el contexto entregado a modelos
- desacoplar agentes de implementaciones concretas
- facilitar interoperabilidad futura

---

## Qué aporta MCP conceptualmente

### 1. Estandarización

Permite definir capacidades de manera uniforme:

- tools
- resources
- prompts
- contexto

---

### 2. Desacoplamiento

Los modelos y agentes no necesitan conocer detalles internos de cada integración.

---

### 3. Portabilidad

Facilita mover el sistema entre:

- distintos modelos
- distintos runtimes
- distintas fuentes de datos

---

### 4. Extensibilidad

Nuevas capacidades pueden incorporarse sin rediseñar toda la arquitectura.

---

## Componentes del sistema impactados por MCP

### 1. Tooling System

Las tools deberían describirse con metadata estructurada:

- nombre
- descripción
- input schema
- output schema
- restricciones

---

### 2. Memory System

La memoria puede exponerse como recurso estructurado, en lugar de ser solo contexto informal.

Ejemplos:

- recuerdos relevantes
- resúmenes de sesión
- contexto del usuario

---

### 3. Agent System

Los agentes pueden consumir tools y recursos a través de interfaces uniformes, en lugar de lógica acoplada.

---

### 4. Orchestration

La orquestación puede decidir:

- qué modelo usar
- qué recursos adjuntar
- qué tools exponer

según el escenario.

---

## Propuesta de evolución

### Fase 1 - MCP-aware design

Sin implementar MCP, pero diseñando con principios compatibles:

- interfaces uniformes
- schemas explícitos
- separación entre contexto, tools y ejecución

---

### Fase 2 - MCP-ready architecture

Definir componentes que puedan mapearse fácilmente a MCP:

- Tool Registry
- Resource Registry
- Prompt Templates
- Context Providers

---

### Fase 3 - MCP integration

Implementar un adaptador o servidor compatible con MCP.

---

## Elementos que deberían prepararse desde ahora

### Tools

Cada tool debería tener:

- identificador estable
- descripción clara
- esquema de entrada
- esquema de salida

---

### Resources

Definir qué recursos del sistema pueden exponerse:

- memoria semántica
- memoria episódica
- documentos
- configuraciones
- resultados de evaluación

---

### Context Providers

Separar claramente:

- qué contexto existe
- cómo se obtiene
- cómo se entrega al modelo

---

### Prompt Assets

Evitar prompts hardcodeados y empezar a tratarlos como artefactos versionables.

---

## Flujo conceptual con MCP

1. Usuario envía input  
2. Orchestrator analiza contexto  
3. Se seleccionan recursos relevantes  
4. Se exponen tools disponibles  
5. El modelo/agente interactúa con esas capacidades  
6. El sistema ejecuta y devuelve resultados  
7. La memoria y la evaluación pueden actualizarse  

---

## Beneficios esperados

- menor acoplamiento
- mejor organización del sistema
- facilidad para integrar herramientas y recursos
- base sólida para agentes más avanzados
- preparación para interoperabilidad futura

---

## Desventajas

- complejidad conceptual adicional
- riesgo de sobreingeniería temprana
- posibilidad de diseñar para un futuro que aún no está claro

---

## Riesgos

- adoptar abstracciones demasiado pronto
- confundir “MCP-compatible” con “resolver todo”
- convertir el sistema en algo difícil de mantener

---

## Alternativas consideradas

- integraciones directas entre componentes
- tools ad hoc sin contrato común
- posponer completamente cualquier estandarización

---

## Principio de implementación recomendado

Diseñar **como si MCP fuera a existir en el sistema**, sin obligarse a implementarlo todavía.

Es decir:

- contratos claros
- componentes desacoplados
- recursos explícitos
- tools versionables

---

## Open Questions

- ¿qué partes del sistema conviene mapear primero a MCP?
- ¿la memoria debe exponerse completa o por vistas?
- ¿cómo se relaciona MCP con agents multi-step?
- ¿qué nivel de granularidad deben tener tools y resources?

---

## Relación con otras ideas

- Depende de: idea-03-model-orchestration  
- Depende de: idea-04-agents  
- Depende de: idea-06-tooling-system  
- Impacta: idea-08-evaluation-system  
- Impacta: idea-05-learning-system  

---

## Cambios desde versión anterior

N/A