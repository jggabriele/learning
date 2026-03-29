# Idea: 00 - System Map

Version: v2
Status: evolving
Date: 2026-03-29

---

## Propósito

Proveer una vista global del sistema y de cómo se relacionan las ideas documentadas.

Este documento funciona como:

* índice navegable
* mapa conceptual
* guía de evolución

---

## Ideas Principales

### Idea 01 - Overview

Define:

* objetivo del sistema
* principios de diseño
* componentes de alto nivel

Archivo:

* `idea-01-overview-v1.md`

---

### Idea 02 - Memory System

Define cómo el sistema recuerda.

Versiones:

* v1: memoria básica (short / long / RAG)
* v2: modelo cognitivo (working / episodic / semantic)
* v3: políticas de memoria (write / update / forget / retrieve)

Archivos:

* `idea-02-memory-v1.md`
* `idea-02-memory-v2.md`
* `idea-02-memory-v3.md`

---

### Idea 03 - Model Orchestration

Define cómo el sistema elige qué modelo usar.

Incluye:

* routing
* adapters
* criterios de selección

Archivo:

* `idea-03-model-orchestration-v1.md`

---

### Idea 04 - Agents

Introduce comportamiento autónomo.

Incluye:

* planner
* executor
* loop iterativo

Archivo:

* `idea-04-agents-v1.md`

---

### Idea 05 - Learning System

Define cómo el sistema mejora con el tiempo.

Incluye:

* aprendizaje desde memoria
* dataset curation
* actualización de políticas

Archivo:

* `idea-05-learning-system-v1.md`

---

### Idea 06 - Tooling System

Define cómo el sistema interactúa con el mundo externo.

Incluye:

* tools
* ejecución de funciones externas
* integración con agentes

Archivo:

* `idea-06-tooling-system-v1.md`

---

### Idea 07 - MCP Integration

Define cómo estructurar el sistema para interoperabilidad y estandarización.

Incluye:

* tools como capacidades estructuradas
* recursos (memory, data)
* separación de contexto

Archivo:

* `idea-07-mcp-integration-v1.md`

---

### Idea 08 - Evaluation System

Define cómo medir el sistema.

Incluye:

* evaluación de outputs
* evaluación de decisiones
* métricas

Archivo:

* `idea-08-evaluation-system-v1.md`

---

## Relaciones entre Ideas

```
Idea 01 (Overview)
   ↓
Idea 02 (Memory) ───────────────┐
   ↓                            │
Idea 03 (Orchestration)         │
   ↓                            │
Idea 06 (Tooling)               │
   ↓                            │
Idea 04 (Agents)                │
   ↓                            │
Idea 07 (MCP Integration)       │
   ↓                            │
Idea 08 (Evaluation)            │
   ↓                            │
Idea 05 (Learning) ◄────────────┘
```

---

## Flujo del Sistema

```
Usuario
   ↓
Memory System (contexto)
   ↓
Orchestrator (decisión)
   ↓
Tools / Models / Agents (acción)
   ↓
Evaluation System (medición)
   ↓
Learning System (mejora)
```

---

## Estado Actual

| Idea | Estado   |
| ---- | -------- |
| 01   | draft    |
| 02   | evolving |
| 03   | draft    |
| 04   | draft    |
| 05   | draft    |
| 06   | draft    |
| 07   | draft    |
| 08   | draft    |

---

## Próximas Extensiones

Posibles futuras ideas:

* Idea 09 - Observability
* Idea 10 - Multi-Agent Coordination
* Idea 11 - Planning System

---

## Notas

* Este documento debe actualizarse al agregar nuevas ideas
* No reemplaza los documentos individuales
* Sirve como punto de entrada al sistema

---

## Cambios desde versión anterior

* Se agregan ideas 06 (Tooling), 07 (MCP) y 08 (Evaluation)
* Se actualiza el flujo del sistema
* Se reorganizan relaciones entre componentes
