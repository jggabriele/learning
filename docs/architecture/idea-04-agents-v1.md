# Idea: 04 - Agents

Version: v1  
Status: draft  
Date: 2026-03-29

---

## Contexto

Con:
- memoria estructurada
- orquestación de modelos

el sistema puede evolucionar hacia agentes.

---

## Problema

Un LLM responde, pero no:

- planifica
- ejecuta múltiples pasos
- usa herramientas de forma autónoma

---

## Propuesta

Introducir un **Agent Loop**:

- plan → act → observe → repeat

---

## Componentes

### Planner
Decide qué hacer

### Executor
Ejecuta acciones (LLM o tools)

### Memory
Provee contexto

### Tools
Funciones externas

---

## Flujo

1. Input
2. Planner genera plan
3. Executor ejecuta
4. Se observa resultado
5. Se actualiza memoria
6. Iterar hasta completar

---

## Tipos de agentes (futuro)

- single-agent
- multi-agent
- tool-augmented agents

---

## Relación con memoria

- usa semantic memory (hechos)
- usa episodic memory (historia)
- actualiza memoria tras acciones

---

## Ventajas

- autonomía
- resolución de tareas complejas
- reutilización de conocimiento

---

## Desventajas

- complejidad
- loops infinitos
- difícil debugging

---

## Open Questions

- ¿cómo limitar iteraciones?
- ¿cómo evaluar éxito?
- ¿cuándo parar?

---

## Cambios desde versión anterior

N/A