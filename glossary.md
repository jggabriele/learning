# Glosario

Este documento define términos clave utilizados en el proyecto.

Sirve para:

* mantener consistencia conceptual
* evitar ambigüedad
* facilitar evolución del sistema

---

## LLM (Large Language Model)

Modelo capaz de generar texto basado en contexto.

Ejemplos:

* Phi-3
* Llama
* Mistral

---

## Model-Agnostic

Diseño donde el sistema no depende de un modelo específico.

Permite:

* cambiar modelos sin reescribir el sistema

---

## Orchestrator

Componente central que coordina:

* memoria
* retrieval
* selección de modelo
* ejecución

---

## Memory System

Sistema externo al modelo que gestiona información persistente.

---

## Working Memory

Contexto activo actual enviado al modelo.

* corto plazo
* limitado por tokens

---

## Episodic Memory

Eventos pasados:

* conversaciones
* acciones
* decisiones

---

## Semantic Memory

Conocimiento abstracto:

* hechos
* reglas
* preferencias

---

## Procedural Memory

Conocimiento sobre cómo ejecutar tareas.

* workflows
* uso de herramientas

---

## RAG (Retrieval-Augmented Generation)

Técnica que:

* recupera información relevante
* la inyecta en el prompt

---

## Embeddings

Representación vectorial de texto.

Permite:

* búsqueda semántica

---

## Vector Store

Base de datos para almacenar embeddings.

Ejemplos:

* FAISS
* Chroma
* Qdrant

---

## Model Router

Componente que decide qué modelo usar.

---

## Model Adapter

Capa que adapta el sistema a un modelo específico.

---

## Agent

Sistema que:

* planifica
* ejecuta acciones
* itera

---

## Agent Loop

Ciclo típico:

* plan → act → observe → repeat

---

## Tool

Función externa que el sistema puede usar.

Ejemplo:

* API
* base de datos
* script

---

## Learning System

Sistema que permite mejorar con el tiempo.

---

## Fine-tuning

Entrenamiento adicional del modelo.

---

## LoRA

Técnica eficiente para adaptar modelos sin modificar todos los pesos.

---

## Prompt

Input estructurado enviado al modelo.

---

## Context Window

Cantidad máxima de tokens que el modelo puede procesar.

---

## Token

Unidad mínima de texto procesada por el modelo.

---

## MCP (Model Context Protocol)

Protocolo para estructurar interacción entre modelos, herramientas y contexto.

---

## Observabilidad

Capacidad de inspeccionar:

* decisiones del sistema
* uso de memoria
* performance

---

## Nota

Este glosario debe evolucionar junto al sistema.

Agregar nuevos términos a medida que aparecen.
