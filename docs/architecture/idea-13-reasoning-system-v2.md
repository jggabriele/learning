# Idea: 13 - Reasoning System

Version: v2  
Status: evolving  
Date: 2026-03-29

---

## Contexto

En v1 se definió reasoning como una capacidad separada de planning.

Sin embargo, esa definición es aún abstracta.

Esta versión busca profundizar en **cómo razona el sistema** y qué modelos de reasoning existen.

---

## Problema

En v1:

- reasoning está definido conceptualmente
- pero no hay estructura clara de ejecución
- no se diferencian tipos de reasoning

Esto dificulta implementación y evaluación.

---

## Propuesta

Refinar reasoning en **modos explícitos de razonamiento** y **estructuras de ejecución**.

---

## Tipos de Reasoning

### 1. Chain-of-Thought (CoT)

- secuencia paso a paso
- lineal

✔ simple  
✖ puede ser superficial  

---

### 2. Tree-of-Thought (ToT)

- múltiples caminos posibles
- exploración de alternativas

✔ más robusto  
✖ más costoso  

---

### 3. Hypothesis-driven

- genera hipótesis
- busca evidencia
- valida o descarta

✔ muy potente  
✖ complejo  

---

### 4. Constraint-based

- razona bajo reglas o restricciones

---

## Estructura del Reasoning

Un reasoning step puede incluir:

- hipótesis
- evidencia
- evaluación
- confianza

---

## Flujo (v2)

1. Input  
2. Detectar necesidad de reasoning  
3. Seleccionar tipo de reasoning  
4. Generar hipótesis  
5. Evaluar evidencia  
6. Comparar alternativas  
7. Seleccionar resultado  
8. Pasar a planning  

---

## Modos de ejecución

### Fast Mode
- reasoning mínimo

### Deep Mode
- reasoning completo

---

## Integración

- Planning depende del resultado del reasoning  
- Memory provee evidencia  
- Evaluation mide calidad del reasoning  

---

## Cambios vs v1

- se agregan tipos de reasoning
- se estructura el flujo
- se define ejecución

---

## Open Questions

- ¿cuándo usar cada tipo?
- ¿cómo medir calidad?
