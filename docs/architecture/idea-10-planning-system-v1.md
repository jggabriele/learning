# Idea: 10 - Planning System

Version: v1\
Status: draft\
Date: 2026-03-29

------------------------------------------------------------------------

## Contexto

El sistema ya cuenta con:

-   agentes (loop iterativo)
-   tools (capacidad de acción)
-   memoria (contexto)
-   orquestación (decisiones)

Sin embargo, los agentes actuales operan de forma principalmente
reactiva:

-   responden paso a paso
-   no siempre tienen una estrategia global
-   pueden tomar decisiones subóptimas

------------------------------------------------------------------------

## Problema

Sin un sistema de planificación:

-   los agentes pueden tomar caminos ineficientes
-   pueden repetir acciones innecesarias
-   no optimizan el uso de tools
-   no tienen una visión de objetivo global

Esto limita:

-   eficiencia
-   calidad de resultados
-   capacidad de resolver tareas complejas

------------------------------------------------------------------------

## Propuesta

Introducir un **Planning System** que permita:

-   generar planes antes de ejecutar
-   estructurar tareas en pasos
-   guiar la ejecución del agente

------------------------------------------------------------------------

## Definición de Planning

Planning es el proceso de:

-   analizar un objetivo
-   descomponerlo en pasos
-   definir una secuencia de acciones

------------------------------------------------------------------------

## Componentes

### 1. Planner

Responsable de:

-   interpretar el objetivo
-   generar un plan

------------------------------------------------------------------------

### 2. Plan Representation

Formato estructurado del plan.

------------------------------------------------------------------------

### 3. Plan Executor

Ejecuta el plan:

-   paso a paso
-   usando tools y modelos

------------------------------------------------------------------------

### 4. Plan Monitor

Supervisa ejecución:

-   detecta fallos
-   permite replanificación

------------------------------------------------------------------------

## Tipos de Planning

### Static Planning

Plan fijo desde el inicio

### Dynamic Planning

Plan que se adapta

### Replanning

Recalcular cuando falla

------------------------------------------------------------------------

## Flujo

1.  Usuario define objetivo\
2.  Planner genera plan\
3.  Plan se ejecuta\
4.  Se monitorean resultados\
5.  Si falla → replanning\
6.  Se alcanza objetivo

------------------------------------------------------------------------

## Integración

-   Agents → ejecutan planes\
-   Tools → acciones dentro del plan\
-   Memory → contexto para planificar\
-   Evaluation → medir calidad del plan\
-   Learning → mejorar planificación

------------------------------------------------------------------------

## Ventajas

-   mayor eficiencia\
-   mejor resolución de tareas complejas

------------------------------------------------------------------------

## Desventajas

-   mayor complejidad

------------------------------------------------------------------------

## Open Questions

-   ¿nivel de detalle del plan?\
-   ¿cuándo planificar?

------------------------------------------------------------------------

## Cambios desde versión anterior

N/A
