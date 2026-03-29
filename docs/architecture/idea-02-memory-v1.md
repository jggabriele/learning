# Idea: 03 - Model Orchestration

Version: v1  
Status: draft  
Date: 2026-03-29

---

## Contexto

El sistema está diseñado como model-agnostic, donde el modelo es un componente reemplazable.

Sin embargo, distintos modelos tienen distintas características:

- calidad de respuesta
- latencia
- consumo de recursos
- tamaño de contexto

Esto abre la posibilidad de utilizar más de un modelo según el escenario.

---

## Problema

Utilizar un único modelo para todos los casos implica:

- uso ineficiente de recursos
- respuestas subóptimas en ciertos escenarios
- falta de flexibilidad

Ejemplos:

- tareas simples no requieren modelos grandes
- tareas complejas pueden necesitar mayor capacidad
- embeddings requieren modelos distintos

---

## Propuesta

Introducir una capa de **orquestación de modelos** que permita:

- seleccionar dinámicamente el modelo adecuado
- desacoplar la lógica del sistema del modelo específico
- habilitar evolución hacia sistemas multi-modelo

---

## Componentes

### 1. Model Router

Responsable de decidir qué modelo utilizar.

### 2. Model Adapters

Implementaciones concretas para cada modelo:

- Phi-3 Adapter
- Llama Adapter
- Mistral Adapter
- API Adapter

### 3. Orchestrator

Coordina:

- memoria
- retrieval
- construcción de prompt
- ejecución del modelo

---

## Flujo

1. Usuario envía input
2. Orchestrator construye contexto
3. Router evalúa la tarea
4. Se selecciona el modelo
5. Se ejecuta inferencia
6. Se devuelve respuesta

---

## Criterios de Selección (iniciales)

- tipo de tarea (QA, resumen, generación, etc.)
- longitud del input
- complejidad estimada
- latencia requerida
- disponibilidad de recursos

---

## Estrategias de Routing

### 1. Reglas estáticas

- if/else
- thresholds simples

✔ simple  
✖ poco flexible  

---

### 2. Heurísticas

- scoring basado en múltiples factores

✔ más flexible  
✖ requiere tuning  

---

### 3. Aprendizaje automático (futuro)

- modelo que decide qué modelo usar

✔ adaptable  
✖ mayor complejidad  

---

## Tipos de Modelos

- Generative models (chat)
- Embedding models
- Specialized models (resumen, clasificación, etc.)

---

## Ventajas

- optimización de recursos
- mayor calidad de respuestas
- escalabilidad
- independencia del modelo

---

## Desventajas

- mayor complejidad
- debugging más difícil
- necesidad de observabilidad

---

## Alternativas consideradas

- usar un único modelo
- cambiar modelo manualmente

---

## Open Questions

- ¿Cómo medir calidad vs costo?
- ¿Se puede automatizar el routing completamente?
- ¿Cómo manejar fallback?
- ¿Cómo versionar decisiones del router?

---

## Relación con otras ideas

- Depende de: idea-01-overview
- Depende de: idea-02-memory

---

## Cambios desde versión anterior

N/A