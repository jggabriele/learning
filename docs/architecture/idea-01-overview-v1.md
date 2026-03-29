# Idea: 01 - System Overview

Version: v1  
Status: draft  
Date: 2026-03-29

---

## Contexto

El ecosistema de LLMs está en rápida evolución:
- modelos locales
- RAG
- agentes
- MCP

No existe aún una arquitectura estándar consolidada.

---

## Problema

Construir sistemas con LLMs hoy implica:

- decisiones tempranas que pueden quedar obsoletas
- acoplamiento fuerte al modelo elegido
- falta de claridad entre memoria, conocimiento y contexto
- dificultad para iterar sin rehacer todo

---

## Propuesta

Diseñar un sistema basado en:

- desacoplamiento del modelo
- memoria externa persistente
- recuperación selectiva (RAG)
- orquestación flexible

El sistema debe ser:

- evolutivo
- modular
- model-agnostic

---

## Componentes principales (alto nivel)

- Orchestrator
- Memory System
- Retrieval (RAG)
- Model Interface
- Embedding System

---

## Principios

1. El modelo es reemplazable
2. Los datos son el activo principal
3. La memoria vive fuera del modelo
4. No todo el contexto se envía al LLM
5. El sistema debe poder evolucionar

---

## Alcance inicial

- sistema local
- un solo usuario
- sin UI compleja
- sin agentes avanzados

---

## No objetivos (por ahora)

- entrenamiento distribuido
- sistemas multi-agente complejos
- automatización total del aprendizaje

---

## Open Questions

- ¿Dónde termina memoria y empieza conocimiento?
- ¿Qué debe vivir en pesos vs externo?
- ¿Cómo evoluciona hacia agentes?

---

## Cambios desde versión anterior

N/A