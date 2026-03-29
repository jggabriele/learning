# Idea: 11 - Multi-Agent System

Version: v2\
Status: evolving\
Date: 2026-03-29

------------------------------------------------------------------------

## Contexto

En v1 se introdujo el concepto de múltiples agentes colaborando.

Sin embargo, la versión anterior no define claramente:

-   cómo se coordinan
-   cómo se comunican
-   cómo se evitan conflictos
-   qué arquitectura usar

------------------------------------------------------------------------

## Problema

El multi-agent system introduce complejidad significativa:

-   coordinación distribuida
-   duplicación de trabajo
-   conflictos de decisiones
-   falta de control global

------------------------------------------------------------------------

## Propuesta

Refinar el sistema multi-agent introduciendo:

-   modelos de coordinación explícitos
-   roles bien definidos
-   mecanismos de comunicación estructurados

------------------------------------------------------------------------

## Modelos de Coordinación

### 1. Centralized (Coordinator-based)

Un agente central controla todo.

✔ control claro\
✖ cuello de botella

------------------------------------------------------------------------

### 2. Decentralized

Agentes autónomos colaboran.

✔ flexible\
✖ difícil de controlar

------------------------------------------------------------------------

### 3. Hybrid

Combinación:

-   coordinator + autonomía local

✔ balance\
✖ complejidad

------------------------------------------------------------------------

## Comunicación

### Opciones:

-   mensajes estructurados (JSON)
-   memoria compartida
-   eventos

------------------------------------------------------------------------

## Roles de Agentes

-   Planner Agent
-   Execution Agents
-   Evaluation Agent
-   Memory Agent (opcional)

------------------------------------------------------------------------

## Flujo (v2)

1.  Goal definido\
2.  Planner crea plan global\
3.  Coordinator asigna tareas\
4.  Agentes ejecutan en paralelo\
5.  Resultados se agregan\
6.  Evaluación valida\
7.  Ajustes si es necesario

------------------------------------------------------------------------

## Cambios clave vs v1

-   se introducen modelos de coordinación
-   se definen roles explícitos
-   se estructura la comunicación
-   se reduce ambigüedad

------------------------------------------------------------------------

## Open Questions

-   ¿cuándo usar centralizado vs descentralizado?
-   ¿cómo evitar conflictos?
-   ¿cómo escalar?

------------------------------------------------------------------------

## Relación con otras ideas

-   Extiende: idea-11-multi-agent-v1\
-   Depende de: idea-10-planning-system\
-   Impacta: idea-05-learning-system

------------------------------------------------------------------------

## Cambios desde versión anterior

-   se agregan modelos de coordinación
-   se formalizan roles
-   se mejora el flujo
