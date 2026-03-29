# Learning

Repositorio de exploración sobre arquitecturas de LLMs locales, memoria persistente, RAG, agentes y orquestación multi-modelo.

---

## 🎯 Objetivo

Documentar la evolución de ideas sobre sistemas basados en LLM sin forzar una implementación temprana.

Este proyecto:

* No busca una arquitectura final inmediata
* Prioriza exploración y aprendizaje
* Versiona ideas en lugar de sobrescribirlas
* Trata al modelo como componente reemplazable

---

## 🧠 Filosofía

* No borrar versiones anteriores
* No buscar perfección
* Separar pensar de decidir
* Diseñar antes de implementar
* Los datos y las ideas son el activo principal

---

## 📂 Estructura del Proyecto

```
docs/
  architecture/   → ideas versionadas del sistema
  decisions/      → decisiones tomadas (más estables)
  experiments/    → pruebas concretas
  notes/          → pensamiento sin filtrar
  glossary.md     → términos comunes

templates/        → plantillas para nuevos documentos
```

---

## 🧩 Cómo se organiza el conocimiento

El sistema se documenta en **dos dimensiones**:

### 1. Horizontal (Ideas)

Cada idea representa un aspecto del sistema:

* Idea 01 → Overview
* Idea 02 → Memory
* Idea 03 → Model Orchestration
* Idea 04 → Agents
* Idea 05 → Learning

Estas viven en:

```
docs/architecture/
```

---

### 2. Vertical (Versiones)

Cada idea evoluciona en el tiempo:

```
idea-02-memory-v1.md
idea-02-memory-v2.md
idea-02-memory-v3.md
```

* v1 → concepto inicial
* v2 → refinamiento
* v3 → mayor profundidad / correcciones

Nunca se sobrescriben versiones anteriores.

---

## 🗺️ Mapa del Sistema

El documento:

```
docs/architecture/idea-00-map.md
```

funciona como:

* índice global
* mapa conceptual
* punto de entrada al sistema

---

## 🔗 Cómo leer el sistema

Orden recomendado:

1. `idea-00-map.md` → visión global
2. `idea-01-overview-v1.md` → base conceptual
3. `idea-02-memory-*` → sistema de memoria
4. `idea-03-model-orchestration-*`
5. `idea-04-agents-*`
6. `idea-05-learning-*`

---

## 🔄 Cómo trabajar con las ideas

### Crear una nueva idea

1. Copiar template desde `/templates`
2. Crear archivo en `docs/architecture/`
3. Nombrar:

```
idea-XX-nombre-v1.md
```

---

### Evolucionar una idea

NO editar la versión anterior.

Crear una nueva:

```
idea-02-memory-v2.md
```

Y agregar:

```md
## Cambios desde versión anterior
- ...
```

---

### Actualizar el mapa

Cada vez que:

* agregás una idea
* agregás una nueva versión
* cambia la relación entre ideas

👉 actualizar:

```
idea-00-map.md
```

---

## 🧠 Cómo pensar el sistema

Este repo no es solo documentación.

Es:

* un sistema de pensamiento
* un laboratorio de arquitectura
* un registro de evolución conceptual

---

## 🔥 Insight clave

El sistema crece en dos ejes:

### Eje 1: Profundidad

Versiones (v1 → v2 → v3)

### Eje 2: Expansión

Nuevas ideas (01 → 02 → 03 → …)

---

## ⚠️ Reglas importantes

* No borrar ideas viejas
* No mezclar ideas con decisiones
* No implementar demasiado pronto
* No optimizar antes de entender

---

## 🚀 Futuro

Este repositorio está preparado para evolucionar hacia:

* agentes
* multi-model orchestration
* MCP (Model Context Protocol)
* sistemas de aprendizaje continuo

---

## 🧭 Nota final

El objetivo no es tener razón desde el inicio.

Es construir un sistema que:

* permita pensar mejor
* capture la evolución
* escale con el tiempo

---
