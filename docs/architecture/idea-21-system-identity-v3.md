# Idea: 21 - System Identity

Version: v3  
Status: evolving  
Date: 2026-03-29

---

## Contexto

En v2, la identidad del sistema fue redefinida como algo dinámico:

- estado interno
- versionable
- adaptable
- dependiente del contexto

Además, se introdujo la distinción entre:

- **Core Identity**
- **Adaptive Identity**

Sin embargo, todavía falta un paso más:

> modelar la identidad no solo como estado, sino como **policy**

Es decir, no solo qué “es” el sistema, sino **cómo decide comportarse** de forma consistente y optimizable.

---

## Problema

En v2:

- la identidad puede cambiar
- pero no está formalizada como mecanismo de decisión
- no hay una forma clara de optimizar identidad
- no está conectada explícitamente con reward, costo o performance

Esto limita:

- aprendizaje de comportamiento
- ajuste fino de trade-offs
- integración con autonomía y optimización

---

## Propuesta

Extender la identidad hacia un modelo **policy-based**, donde:

- la identidad define políticas de comportamiento
- las políticas se aplican según contexto
- las políticas pueden evaluarse y ajustarse

---

## Definición

System Identity (v3) es:

> un conjunto de políticas que determina cómo el sistema selecciona comportamientos, estrategias y trade-offs a lo largo del tiempo

---

## Cambio conceptual

### v1

```text
identity = perfil
```

### v2

```text
identity = estado adaptable
```

### v3

```text
identity = policy(context, goals, constraints, history)
```

---

## Hipótesis central

La identidad no debe verse solo como “personalidad” o “estilo”.

Debe verse como una **policy layer** que afecta decisiones en múltiples niveles:

- reasoning
- planning
- autonomía
- uso de recursos
- manejo de riesgo
- interacción con usuarios u otros sistemas

---

## Arquitectura conceptual

```text
Context
  + Goals
  + Constraints
  + Meta-Knowledge
  + History
        ↓
Identity Policy Layer
        ↓
Behavior Selection
        ↓
Reasoning / Planning / Action
```

---

## Componentes de la Identity Policy

### 1. Behavioral Policy

Decide:

- nivel de detalle
- estilo de respuesta
- tolerancia a incertidumbre
- cuándo pedir más evidencia

Ejemplo:

- responder de forma conservadora
- responder de forma breve y eficiente
- responder con exploración amplia

---

### 2. Cognitive Policy

Decide:

- tipo de reasoning
- profundidad de análisis
- preferencia por evidencia vs velocidad
- cuándo activar meta-reasoning profundo

Ejemplo:

- fast reasoning por default
- deep reasoning en tareas críticas

---

### 3. Risk Policy

Decide:

- tolerancia al error
- cuándo bloquear acciones
- cuándo pedir confirmación
- cuándo escalar a revisión más estricta

---

### 4. Resource Policy

Decide:

- uso de modelos grandes o pequeños
- presupuesto por tarea
- cuántas tools usar
- cuándo cortar exploración

---

### 5. Adaptation Policy

Decide:

- cuándo cambiar identidad adaptativa
- cuánto peso darle a experiencia reciente
- cuándo consolidar cambios

---

## Formalización

Una policy de identidad puede verse como una función:

```text
pi_identity(s) -> a
```

Donde:

- `s` = estado contextual del sistema
- `a` = configuración de comportamiento

---

## Estado contextual posible

El estado puede incluir:

- tipo de tarea
- criticidad
- costo disponible
- confianza actual
- historial de performance
- identidad activa
- usuario / contexto / dominio

Ejemplo simplificado:

```text
state = {
  task_type,
  task_criticality,
  confidence,
  available_budget,
  recent_failures,
  active_constraints
}
```

---

## Acción de identidad

La “acción” de la identity policy no es una acción externa directa.

Es una **configuración de comportamiento**.

Ejemplos:

- usar deep reasoning
- elegir conservative mode
- bajar exploración
- aumentar requerimiento de evidencia
- preferir small model
- activar confirmación humana

---

## Core vs Adaptive Identity en v3

La separación de v2 se mantiene, pero ahora en forma de políticas.

### Core Identity Policies

Son políticas relativamente estables:

- seguridad primero
- no violar constraints fuertes
- priorizar confiabilidad en tareas críticas

Estas no deberían cambiar fácilmente.

---

### Adaptive Identity Policies

Son políticas aprendibles o ajustables:

- umbral de confianza para escalar
- balance costo/calidad
- preferencia por exploración
- profundidad media de reasoning

Estas pueden optimizarse con experiencia.

---

## Multi-Policy Identity

La identidad puede no ser una sola policy fija.

Puede ser un conjunto de subpolicies:

```text
Identity Policy =
  Behavioral Policy
  + Cognitive Policy
  + Risk Policy
  + Resource Policy
  + Adaptation Policy
```

Esto permite una identidad modular.

---

## Identity Selection vs Identity Learning

### 1. Identity Selection

Dado un contexto, elegir qué configuración usar.

Ejemplo:

- tarea crítica → conservative cognitive policy
- tarea exploratoria → exploratory policy

---

### 2. Identity Learning

Aprender con el tiempo:

- qué policies funcionan mejor
- en qué contextos
- con qué costos

---

## Identity as Policy Stack

Otra forma útil de verlo:

```text
Core Constraints
  ↓
Core Identity Policies
  ↓
Adaptive Identity Policies
  ↓
Task-Specific Overrides
  ↓
Final Behavior Configuration
```

Esto da prioridad y resolución de conflictos.

---

## Integración con Metacognition

Metacognition v2 ya decide cómo pensar.

Con identity v3, la metacognición no actúa en vacío:

- opera dentro de una policy identity
- usa meta-knowledge para ajustar policy
- detecta cuándo una policy falla en ciertos contextos

Ejemplo:

- el sistema detecta que “exploratory mode” degrada precisión en tareas críticas
- reduce esa policy en ese contexto

---

## Integración con Autonomy

La autonomía deja de ser solo loop.

Ahora se vuelve **policy-governed autonomy**:

- no toda exploración es válida
- no toda optimización es aceptable
- no todo goal debe perseguirse igual

La identidad policy define:

- cómo perseguir goals
- qué riesgos aceptar
- cuánto costo gastar
- cuándo parar

---

## Integración con Resource Optimization

Identity v3 afecta directamente trade-offs como:

- costo vs calidad
- velocidad vs robustez
- exploración vs explotación

Ejemplo:

### Efficient identity
- minimiza costo
- reasoning superficial
- rápido fallback

### Conservative identity
- maximiza confiabilidad
- usa más evidencia
- reasoning más profundo

---

## Integración con Alignment and Constraints

Alignment define:

- qué está permitido
- qué no debe romperse

Identity define:

- cómo comportarse dentro de esos límites

Es decir:

```text
Alignment = guardrails
Identity = operating style
```

---

## Integración con Evaluation

La evaluación ya no debe medir solo outputs.

También debe medir:

- calidad de policy selection
- estabilidad de identidad
- efectividad por contexto
- costo del estilo de comportamiento

Posibles métricas:

- success rate por identity profile
- avg cost per policy
- failure rate by risk profile
- confidence calibration by policy

---

## Integración con Learning

El learning system puede operar sobre identidad en varios niveles:

### 1. Policy Tuning
Ajustar thresholds y pesos.

### 2. Policy Selection Learning
Aprender qué policy aplicar según contexto.

### 3. Policy Evolution
Refinar o reemplazar policies con el tiempo.

Esto sugiere una dirección futura:

- identity learning como problema de optimization / RL

---

## Mecanismos técnicos posibles

### A. Heuristic Policies

Ejemplo:

```text
if task_criticality == high:
    identity = conservative
```

✔ simple  
✖ limitado  

---

### B. Score-Based Policies

Ejemplo:

```text
score(policy) =
  w1 * expected_success
  - w2 * expected_cost
  - w3 * risk
```

✔ más flexible  
✖ requiere tuning  

---

### C. Learned Policies (future)

Modelos o policy learners que optimizan identidad según experiencia.

✔ adaptable  
✖ mayor complejidad  
✖ riesgo de drift  

---

## Riesgos nuevos en v3

### 1. Policy Drift

Las policies adaptativas pueden alejarse de la intención original.

### 2. Hidden Complexity

La identidad puede volverse demasiado distribuida y difícil de entender.

### 3. Conflicting Policies

Behavioral policy puede entrar en conflicto con risk policy o resource policy.

### 4. Over-Optimization

El sistema puede optimizar demasiado una dimensión y degradar otras.

---

## Ventajas

- identidad más operativa y medible
- integración clara con autonomía y optimización
- base para aprendizaje de comportamiento
- mejor control contextual del sistema

---

## Desventajas

- complejidad conceptual y técnica
- necesidad de observabilidad fuerte
- necesidad de resolver conflictos entre policies

---

## Open Questions

- ¿cuál es la granularidad correcta de una identity policy?
- ¿cómo evitar drift de policies adaptativas?
- ¿cuándo una policy deja de ser “identity” y pasa a ser pura optimization?
- ¿cómo explicar al usuario una identidad compuesta por policies?
- ¿cómo versionar cambios de policy sin perder coherencia?

---

## Relación con otras ideas

- Extiende: idea-21-system-identity-v2  
- Depende de: idea-16-metacognition-system-v2  
- Depende de: idea-18-autonomous-system-v2  
- Depende de: idea-19-alignment-and-constraints-v1  
- Depende de: idea-20-resource-optimization-v1  
- Impacta: todo el sistema  

---

## Cambios desde versión anterior

- se redefine identidad como policy layer
- se introduce formalización `pi_identity(s) -> a`
- se separa identidad en subpolicies modulares
- se conecta explícitamente con autonomía, optimización y alignment
- se introduce identity learning como dirección futura
