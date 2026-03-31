# Experiment: 001 - Memory vs No Memory

Date: 2026-03-29  
Status: proposed  

---

## Hypothesis

Un sistema con memoria externa (RAG + resumen) mejora coherencia entre sesiones sin degradar calidad.

---

## Setup

Comparar 2 configuraciones:

### A. Sin memoria
- solo últimos mensajes
- sin contexto persistente

### B. Con memoria
- SQLite + embeddings
- top-k retrieval
- resumen de sesión

---

## Metrics

- coherencia entre sesiones
- relevancia de respuestas
- latencia
- uso de tokens

---

## Expected Results

- B mejora coherencia
- leve aumento en latencia
- mejor continuidad de contexto

---

## Risks

- memoria introduce ruido
- retrieval incorrecto

---

## Next Steps

- ajustar top-k
- probar filtros de relevancia