# Decision: 002 - Adaptive Reasoning Strategy

Date: 2026-03-29  
Status: accepted  

---

## Context

El reasoning profundo es costoso y no siempre necesario.

---

## Decision

El sistema utilizará reasoning adaptativo:

- fast reasoning por defecto
- deep reasoning en tareas complejas

---

## Alternatives

- siempre reasoning profundo
- reasoning mínimo siempre

---

## Trade-offs

+ menor costo  
+ mejor latencia  
+ mantiene calidad  
- requiere metacognition  

---

## Consequences

- necesidad de clasificar complejidad
- integración con metacognition
- posible error de clasificación

---

## Related Experiments

- experiment-002-reasoning-depth