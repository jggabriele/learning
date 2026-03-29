# Idea: 02 - Memory System

Version: v3  
Status: evolving  
Date: 2026-03-29

---

## Contexto

En v2 se definieron tipos de memoria (working, episodic, semantic).

El problema pendiente es **cómo gestionar el ciclo de vida de la memoria**:
- qué guardar
- cuándo actualizar
- cuándo olvidar

---

## Problema

Sin políticas claras:

- se acumula ruido
- crece indefinidamente
- aparecen inconsistencias
- baja la calidad del contexto

---

## Propuesta

Introducir **Memory Policies**:

- Write Policy (cuándo guardar)
- Update Policy (cuándo modificar)
- Forget Policy (cuándo eliminar)
- Retrieval Policy (qué recuperar)

---

## Write Policy

Guardar solo si:

- es relevante a futuro
- no es trivial
- agrega información nueva

Ejemplos:
✔ decisiones  
✔ preferencias  
✔ contexto de proyectos  
✖ small talk  

---

## Update Policy

Casos:

- corrección de información previa
- cambio de preferencia
- evolución de contexto

Estrategias:
- overwrite
- versionado
- merge semántico

---

## Forget Policy

Opciones:

### TTL (time-based)
- eliminar después de X tiempo

### Relevancia
- eliminar lo que no se usa

### Importancia
- mantener solo lo crítico

---

## Retrieval Policy

No todo se recupera.

Criterios:

- similitud semántica
- recencia
- importancia

Score ejemplo:

score = similarity * 0.6 + importance * 0.25 + recency * 0.15


---

## Memory Lifecycle

1. Input
2. Evaluación
3. Escritura (opcional)
4. Uso en retrieval
5. Actualización / olvido

---

## Riesgos

- overfitting a memoria incorrecta
- crecimiento descontrolado
- pérdida de información útil

---

## Open Questions

- ¿cómo medir importancia?
- ¿cómo detectar duplicados?
- ¿cuándo promover episodic → semantic?

---

## Cambios desde v2

- se introducen políticas explícitas
- se define ciclo de vida de memoria