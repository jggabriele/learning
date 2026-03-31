# Experiment: 002 - Reasoning Depth Strategy

Date: 2026-03-29  
Status: proposed  

---

## Hypothesis

Aplicar reasoning profundo solo en tareas complejas mejora costo/quality trade-off.

---

## Setup

### A. Always Deep Reasoning
- siempre CoT / análisis completo

### B. Adaptive Reasoning
- simple → fast mode
- complejo → deep mode

---

## Metrics

- costo (tokens)
- latencia
- calidad de respuesta
- error rate

---

## Expected Results

- B reduce costo significativamente
- calidad similar en tareas simples
- mejora en tareas complejas

---

## Risks

- clasificación incorrecta de complejidad
- under-reasoning

---

## Next Steps

- integrar con metacognition