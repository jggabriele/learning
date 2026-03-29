# Idea: 12 - Goal System

Version: v1\
Status: draft\
Date: 2026-03-29

------------------------------------------------------------------------

## Contexto

El sistema ya incluye:

-   planificación
-   agentes
-   multi-agent
-   memoria
-   evaluación
-   aprendizaje

Sin embargo, falta una capa explícita que defina **qué quiere lograr el
sistema**.

------------------------------------------------------------------------

## Problema

Sin un sistema de objetivos:

-   los agentes reaccionan pero no tienen dirección clara
-   no hay priorización de tareas
-   difícil alinear comportamiento a largo plazo
-   difícil evaluar éxito real

------------------------------------------------------------------------

## Propuesta

Introducir un **Goal System** que permita:

-   definir objetivos explícitos
-   priorizar acciones
-   guiar planificación y ejecución

------------------------------------------------------------------------

## Tipos de Goals

### 1. Short-term Goals

-   tareas inmediatas
-   derivados del input del usuario

------------------------------------------------------------------------

### 2. Long-term Goals

-   objetivos persistentes
-   evolución del sistema

------------------------------------------------------------------------

### 3. System Goals

-   reglas globales
-   comportamiento esperado

Ej: - minimizar errores - optimizar recursos

------------------------------------------------------------------------

## Componentes

### 1. Goal Definition

Representación estructurada de objetivos.

------------------------------------------------------------------------

### 2. Goal Manager

Responsable de:

-   priorizar goals
-   activar/desactivar
-   resolver conflictos

------------------------------------------------------------------------

### 3. Goal Evaluator

Evalúa si un goal fue cumplido.

------------------------------------------------------------------------

## Flujo

1.  Se define objetivo\
2.  Se descompone en subgoals\
3.  Planner genera plan\
4.  Agents ejecutan\
5.  Evaluation mide éxito\
6.  Learning ajusta futuros goals

------------------------------------------------------------------------

## Integración

-   Planning → usa goals como input\
-   Agents → ejecutan goals\
-   Evaluation → mide cumplimiento\
-   Learning → mejora definición de goals

------------------------------------------------------------------------

## Ventajas

-   dirección clara\
-   mejor planificación\
-   alineación del sistema

------------------------------------------------------------------------

## Desventajas

-   complejidad adicional\
-   necesidad de definir prioridades

------------------------------------------------------------------------

## Open Questions

-   ¿cómo representar goals complejos?
-   ¿cómo resolver conflictos?
-   ¿qué nivel de autonomía dar?

------------------------------------------------------------------------

## Relación con otras ideas

-   Depende de: idea-10-planning-system\
-   Depende de: idea-11-multi-agent\
-   Impacta: idea-05-learning-system\
-   Impacta: idea-08-evaluation-system

------------------------------------------------------------------------

## Cambios desde versión anterior

N/A
