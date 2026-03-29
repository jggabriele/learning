# Idea: 03 - Model Orchestration

Version: v1  
Status: draft  
Date: 2026-03-29

---

## Contexto

Actualmente el sistema utiliza un único modelo (ej: Phi-3).

Sin embargo, diferentes modelos tienen distintas fortalezas:
- calidad
- velocidad
- consumo de recursos

---

## Problema

Un solo modelo no es óptimo para todos los escenarios.

Ej:
- tareas simples → modelo chico
- tareas complejas → modelo grande
- embeddings → modelo distinto

---

## Propuesta

Introducir una capa de abstracción que permita seleccionar dinámicamente el modelo a utilizar.

El sistema no depende de un modelo específico.

---

## Componentes

- Model Router
- Model Adapters
- Orchestrator

---

## Flujo

1. Usuario envía input
2. Orchestrator analiza contexto
3. Router selecciona modelo
4. Se ejecuta inferencia
5. Se devuelve respuesta

---

## Posibles criterios de selección

- Tipo de tarea
- Longitud del input
- Latencia requerida
- Costo computacional
- Calidad esperada

---

## Ventajas

- Flexibilidad
- Optimización de recursos
- Escalabilidad futura

---

## Desventajas

- Mayor complejidad
- Necesidad de heurísticas o reglas
- Debug más difícil

---

## Alternativas consideradas

- Usar siempre el mismo modelo
- Cambiar modelo manualmente

---

## Open Questions

- ¿Cómo definir el router? (reglas vs ML)
- ¿Se puede aprender el routing automáticamente?
- ¿Cómo medir performance?

---

## Cambios desde versión anterior

N/A