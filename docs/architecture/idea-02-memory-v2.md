# Idea: 02 - Memory System

Version: v2  
Status: evolving  
Date: 2026-03-29

---

## Contexto

En v1, la memoria fue definida como un sistema de almacenamiento y recuperación de información relevante.

Sin embargo, esa visión es limitada:
- mezcla distintos tipos de memoria
- no refleja cómo realmente se usa el contexto
- no permite evolucionar hacia agentes

Se requiere una conceptualización más estructurada.

---

## Problema

La memoria no es un bloque único.

En v1:

- short-term, long-term y RAG están mezclados conceptualmente
- no hay separación clara entre tipos de uso
- no se distingue entre:
  - estado actual
  - experiencias pasadas
  - conocimiento general

Esto dificulta:
- reasoning más complejo
- planificación
- evolución hacia agentes

---

## Propuesta

Replantear la memoria como un sistema compuesto por **tipos de memoria diferenciados**, inspirados en modelos cognitivos.

---

## Tipos de Memoria (v2)

### 1. Working Memory

Equivalente al “contexto activo”.

Incluye:
- últimos mensajes
- contexto inmediato
- instrucciones actuales

Características:
- efímera
- limitada por tokens
- siempre enviada al modelo

---

### 2. Episodic Memory

Eventos pasados:

- conversaciones previas
- acciones realizadas
- decisiones tomadas

Características:
- temporal
- secuencial
- puede resumirse

Ejemplo:
> “En la sesión anterior se decidió usar SQLite”

---

### 3. Semantic Memory

Conocimiento abstraído:

- hechos
- reglas
- preferencias
- conceptos

No depende del tiempo.

Ejemplo:
> “El usuario prefiere respuestas cortas”

---

### 4. Procedural Memory (futuro)

Cómo hacer cosas:

- workflows
- herramientas
- capacidades del sistema

Ejemplo:
> “Para responder X, primero buscar en memoria, luego consultar modelo”

---

## Nueva Estructura Conceptual
```
Memory System
│
├── Working Memory
├── Episodic Memory
├── Semantic Memory
└── Procedural Memory (future)
```

---

## Cambios clave respecto a v1

| v1                     | v2                         |
|----------------------|---------------------------|
| Short-term           | Working Memory            |
| Long-term            | Episodic + Semantic       |
| RAG                  | Parte de Semantic Memory  |
| Sin distinción clara | Modelo cognitivo explícito|

---

## Flujo (v2)

1. Usuario envía input
2. Working memory se actualiza
3. Se consulta:
   - Semantic memory (hechos relevantes)
   - Episodic memory (eventos relevantes)
4. Se construye contexto
5. Se ejecuta modelo
6. Se evalúa si:
   - guardar episodio
   - extraer conocimiento semántico

---

## Extracción de Memoria

### Episodic

Guardar:
- eventos completos
- con timestamp
- potencialmente resumidos

---

### Semantic

Extraer:
- hechos duraderos
- preferencias
- reglas

Puede requerir:
- validación
- deduplicación

---

## Problemas abiertos

- ¿Cuándo un episodio se convierte en conocimiento semántico?
- ¿Cómo evitar “memoria falsa”?
- ¿Cómo actualizar conocimiento sin duplicar?
- ¿Qué nivel de abstracción usar?

---

## Implicaciones

Este modelo permite:

- mejor reasoning
- base para agentes
- separación clara de responsabilidades
- mejor control del contexto

---

## Riesgos

- sobreingeniería temprana
- complejidad conceptual
- dificultad de implementación inicial

---

## Relación con otras ideas

- Depende de: idea-01-overview
- Evoluciona: idea-02-memory-v1
- Impacta: idea-03-model-orchestration

---

## Open Questions

- ¿Se necesita realmente procedural memory?
- ¿Cómo versionar la memoria?
- ¿Cómo evaluar calidad de memoria?

---

## Cambios desde versión anterior

- Se introduce modelo cognitivo (working / episodic / semantic)
- Se elimina distinción simple short vs long term
- Se redefine RAG como parte de memoria semántica
- Se prepara el sistema para agentes