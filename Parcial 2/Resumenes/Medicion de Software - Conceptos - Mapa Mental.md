```mermaid
mindmap
  root((Medición de Software))
    1. Entidad
      Objeto a caracterizar midiendo sus atributos
      Tangible o intangible
      Recurso
      Proceso
      Producto
      Proyecto
      Servicio
      Documento
    2. Atributo
      Propiedad medible, física o abstracta
      Interno
        Se mide directo desde la entidad
        Ej LDC, páginas, acoplamiento
      Externo
        Relación con una necesidad del ambiente
        Ej comprensibilidad de un documento
      Se mide con métrica directa o indirecta
    3. Concepto calculable
      Relación abstracta entre atributos y una necesidad de información
      Calidad
      Mantenibilidad
      Seguridad
      Confiabilidad
    4. Modelo de conceptos o de calidad
      Subconceptos y relaciones para evaluar
      Característica, subcaracterística y atributos
      Fijo o estándar, ej ISO 25010
      Propio
      Mixto, ej Calidad Web de Olsina y Martín
    5. Métrica
      Método de medición y cálculo más escala sobre un atributo
      Directa o básica
        No depende de otras
        Ej LOC, módulos, esfuerzo
      Indirecta o derivada
        Función de métricas directas
        Ej productividad, densidad de defectos
      Medida
        Número o categoría asignada a un atributo
      Medición
        Actividad que aplica el método y produce la medida
      Método
        Objetivo, con cuentas y porcentajes
        Subjetivo, con juicio humano
      Escala
        Numérica, continua o discreta
        Categórica
      Unidad
        LOC, enlaces, clicks, casos de prueba
    6. Indicador
      Método de cálculo, escala, modelo y criterios de decisión
      Elemental
        Interpreta una única métrica
        Modelo elemental, ej Preferencia = Xmax menos X sobre Xmax
      Global
        Integra varios indicadores elementales
        Modelo global aditivo, IG = suma de Peso por IE
        Ej IG mayor a 0,7 es aceptable
```

Cómo se encadenan los conceptos (la relación que suelen preguntar):

Una entidad tiene atributos.
Cada atributo se mide con una métrica. La medición aplica esa métrica y produce una medida.
Los indicadores interpretan las métricas.
Los indicadores globales evalúan el concepto calculable, siguiendo el modelo de conceptos.
