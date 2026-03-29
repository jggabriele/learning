# Idea: 13 - Reasoning System

Version: v1  
Status: draft  
Date: 2026-03-29

---

## Contexto

El sistema ya incluye:

- goals
- planning
- agents
- multi-agent
- memoria
- evaluación
- aprendizaje

Sin embargo, todavía falta separar con claridad un concepto importante: **reasoning** no es lo mismo que **planning**.

Un sistema puede planificar pasos sin necesariamente razonar bien sobre:
- ambigüedad
- contradicciones
- hipótesis
- evidencia insuficiente
- trade-offs

---

## Problema

Sin una capa explícita de reasoning:

- el sistema puede ejecutar planes incorrectos
- puede usar memoria o tools sin validar supuestos
- puede resolver tareas simples, pero fallar en tareas que requieren análisis
- no queda claro cómo maneja incertidumbre o conflicto entre fuentes

Esto limita:

- calidad de decisiones
- robustez del sistema
- capacidad de adaptación ante escenarios no triviales

---

## Propuesta

Introducir un **Reasoning System** como capacidad separada de:

- planning
- execution
- retrieval

El objetivo es que el sistema pueda:

- analizar situaciones
- generar hipótesis
- comparar alternativas
- detectar inconsistencias
- justificar decisiones

---

## Distinción conceptual

### Planning

Responde a:

> ¿Qué pasos conviene ejecutar?

Ejemplo:
- buscar en memoria
- consultar una API
- generar una respuesta

---

### Reasoning

Responde a:

> ¿Qué parece cierto?
> ¿Qué no sabemos todavía?
> ¿Qué hipótesis compiten?
> ¿Qué evidencia sostiene una decisión?

---

## Hipótesis central

El sistema no debería actuar directamente sobre todo input.

En ciertos casos, primero debería razonar sobre:

- el problema
- la calidad de la información
- la necesidad de más evidencia
- el riesgo de actuar prematuramente

---

## Capacidades esperadas

### 1. Hypothesis Generation

Generar posibles explicaciones o caminos de interpretación.

Ejemplo:
- el usuario pide X, pero podría querer Y
- dos memorias parecen entrar en conflicto
- una tool devuelve datos ambiguos

---

### 2. Evidence Evaluation

Evaluar qué evidencia existe y qué tan confiable es.

Fuentes posibles:
- memoria
- tools
- documentos
- outputs previos de agentes

---

### 3. Contradiction Detection

Detectar conflictos entre:

- recuerdos
- resultados
- planes
- goals

---

### 4. Uncertainty Handling

Representar explícitamente que algo no es seguro.

Ejemplos:
- baja confianza
- evidencia insuficiente
- múltiples interpretaciones válidas

---

### 5. Alternative Comparison

Comparar distintas estrategias, hipótesis o respuestas antes de actuar.

---

## Componentes

### 1. Reasoner

Componente encargado de analizar problemas y producir estructura razonada.

Outputs posibles:

- hipótesis
- supuestos
- dudas abiertas
- alternativas
- confianza estimada

---

### 2. Evidence Collector

Recopila información relevante para el reasoning.

Puede consultar:

- semantic memory
- episodic memory
- tools
- traces previos

---

### 3. Consistency Checker

Evalúa si hay contradicciones o huecos lógicos.

---

### 4. Confidence Estimator

Asigna un nivel de confianza a una interpretación o decisión.

---

## Flujo conceptual

1. Usuario define objetivo o consulta  
2. El sistema evalúa si requiere reasoning explícito  
3. Se recopila evidencia  
4. Se generan hipótesis o interpretaciones  
5. Se comparan alternativas  
6. Se estima confianza  
7. Recién entonces se pasa a planning o execution  

---

## Cuándo activar reasoning

No todo requiere reasoning profundo.

Casos típicos:

- inputs ambiguos
- tareas multi-step complejas
- conflicto entre fuentes
- decisiones costosas o irreversibles
- necesidad de justificar respuesta

---

## Modos posibles

### 1. Lightweight Reasoning

- validaciones básicas
- checks rápidos
- bajo costo

---

### 2. Deliberative Reasoning

- análisis más profundo
- comparación de hipótesis
- mayor costo, mejor calidad

---

### 3. Collaborative Reasoning (future)

- múltiples agentes razonan sobre el mismo problema
- comparación de perspectivas

---

## Integración con Planning

Reasoning debería preceder a planning cuando:

- el problema no está claro
- hay múltiples caminos posibles
- se requiere validar supuestos

Planning decide pasos.

Reasoning decide sobre qué base conceptual se va a planificar.

---

## Integración con Memory

El reasoning consume memoria, pero también puede mejorarla.

Ejemplos:

- detectar memoria inconsistente
- promover hechos confirmados a semantic memory
- marcar recuerdos con baja confianza

---

## Integración con Tools

El reasoning puede decidir:

- si vale la pena usar una tool
- qué tool puede reducir incertidumbre
- cuándo hace falta evidencia externa

---

## Integración con Evaluation

El evaluation system puede medir:

- calidad del reasoning
- cantidad de contradicciones detectadas
- calidad de decisiones derivadas

---

## Integración con Learning

El learning system puede usar trazas de reasoning para:

- mejorar políticas
- entrenar mejores planners
- seleccionar casos difíciles

---

## Ventajas

- decisiones más robustas
- mejor manejo de ambigüedad
- menor acción prematura
- mejor justificación de outputs

---

## Desventajas

- más complejidad
- mayor latencia
- riesgo de sobre-razonamiento

---

## Riesgos

- reasoning excesivo en tareas simples
- loops de análisis sin acción
- falsa sensación de confiabilidad

---

## Alternativas consideradas

- tratar reasoning como parte implícita del LLM
- resolver todo con planning
- delegar reasoning solo a agentes especializados

---

## Open Questions

- ¿cómo decidir cuándo activar reasoning?
- ¿cómo representar hipótesis y evidencia?
- ¿cómo medir “buen reasoning”?
- ¿qué relación exacta hay entre reasoning y planning?

---

## Relación con otras ideas

- Depende de: idea-10-planning-system  
- Depende de: idea-02-memory  
- Impacta: idea-08-evaluation-system  
- Impacta: idea-15-self-improvement-loop  
- Puede extender: idea-11-multi-agent  

---

## Cambios desde versión anterior

N/A
