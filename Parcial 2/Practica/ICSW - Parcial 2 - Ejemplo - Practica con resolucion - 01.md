# Ejercicio – Estimación de esfuerzo de historias de usuario (GQM)

Suponga que uno de los objetivos perseguidos por el Scrum Team del proyecto `'X'` es: *"Maximizar la eficiencia del proceso de estimación de esfuerzo de las historias de usuario"*. Siguiendo el paradigma **GQM**:

- **a)** Identifique 3 entidades relacionadas al objetivo planteado.
- **b)** Defina dos preguntas asociadas a cada una de las entidades identificadas en el ítem anterior y relacionadas al objetivo planteado.
- **c)** Determine una métrica directa.
- **d)** Determine dos métricas indirectas.
- **e)** Para cada una de las métricas anteriores (directa e indirectas), indicar si las considera una métrica de proceso, de proyecto o de producto. Justifique.
- **f)** Determine un indicador para cada una de las métricas indirectas definidas en el punto previo, indicando para cada uno su tipo.


# Resolución

**Meta:** maximizar la eficiencia del proceso de estimación de esfuerzo de las historias de usuario.

## a. Entidades

1. Historia de usuario (artefacto).
2. Sesión de estimación, por ejemplo Planning Poker (actividad).
3. Estimación en puntos de historia (artefacto), que se contrasta con el esfuerzo real del sprint.

## b. Preguntas

- **Historia de usuario**
  - ¿Qué tan claras y completas están las historias al momento de estimar?
  - ¿Cuántas historias hay que re-estimar después de refinarlas?
- **Sesión de estimación**
  - ¿Cuánto tiempo insume estimar cada historia?
  - ¿Cuántas rondas se necesitan para llegar a consenso?
- **Estimación**
  - ¿Cuán exacta es la estimación respecto del esfuerzo real?
  - ¿Qué proporción de las historias comprometidas se completa en el sprint?

## c. Métrica directa

- **Horas-persona dedicadas a estimación por sprint** (#horas).
- No depende de otras métricas, se recolecta de la fuente.
- Unidad: hora. Escala: numérica. Método: objetivo.

## d. Métricas indirectas

1. **Tiempo medio de estimación por historia** = horas de estimación / #historias estimadas.
2. **Exactitud de la estimación (EEE)** = esfuerzo real / esfuerzo estimado, por sprint.

## e. Tipo de cada métrica

- **Horas de estimación (directa): de proyecto.** Se mide en el proyecto X y sirve para decidir en el corto plazo, como ajustar la duración de las sesiones.
- **Tiempo medio por historia: de proyecto.** Evalúa el estado actual del proyecto y permite tomar decisiones tácticas.
- **EEE: de proceso.**
  - Consolidada entre proyectos mide el proceso de estimación a largo plazo.
  - La exactitud de estimación es un ejemplo de métrica de proceso.
  - Si se mide solo en el sprint del proyecto X, es de proyecto.
- **Producto:** ninguna es de producto, porque no miden atributos del software.

## f. Indicadores

- **Tiempo medio por historia (indicador elemental):**
  - Tiempo ≤ 20 min por historia es aceptable. Si no, se analiza la dinámica de la sesión.
  - Es elemental porque interpreta una única métrica.
- **EEE (indicador elemental):**
  - 0,8 ≤ EEE ≤ 1,2 es aceptable. Fuera de ese rango se revisa el proceso de estimación.
  - Es elemental porque interpreta una única métrica.
- Los umbrales (20 min, 0,8 a 1,2) se definen según el histórico del equipo.