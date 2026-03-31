# Decision: 001 - External Memory over Model-based Memory

Date: 2026-03-29  
Status: accepted  

---

## Context

El sistema necesita persistencia entre sesiones.

---

## Decision

Se utilizará memoria externa basada en:

- SQLite (estructura)
- embeddings (búsqueda)
- RAG (inyección de contexto)

---

## Alternatives

- fine-tuning continuo
- solo historial reciente

---

## Trade-offs

+ control total  
+ portable entre modelos  
+ escalable  
- mayor complejidad  

---

## Consequences

- necesidad de retrieval engine
- necesidad de memory policies
- integración con reasoning

---

## Related Experiments

- experiment-001-memory-vs-no-memory