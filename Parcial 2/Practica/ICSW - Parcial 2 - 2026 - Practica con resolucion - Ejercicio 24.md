# Ejercicio 24 – Cotización de productos

El siguiente proceso se utiliza para realizar una **«Cotización de productos»** en un cierto sistema:

## Proceso: Generar Cotización

1. **Proceso:** Generar Cotización.

2. **Repetir:**
   - 2.1. Ingresar identificación-cliente.
   - 2.2. Verificar exista Cliente para identificación-cliente.
   - 2.3. Si Cliente existe:
     - 2.3.1. Mensaje «El cliente se encuentra Registrado».
     - 2.3.2. Mostrar datos-cliente.
   - 2.4. Sino:
     - 2.4.1. Mensaje «El cliente NO se encuentra Registrado».
   - 2.5. Fin-Si.

3. **Fin-Repetir** – Hasta-Que «El cliente se encuentra Registrado» o «Cancelar».

4. **Repetir:**
   - 4.1. Ingresar un producto a cotizar.
   - 4.2. Verificar existe producto.
   - 4.3. Si existe producto:
     - 4.3.1. Ingresar cantidad a cotizar.
     - 4.3.2. Cotizar producto.
     - 4.3.3. Agregar a lista de cotización.
   - 4.4. Sino:
     - 4.4.1. Mensaje «Producto inexistente».
   - 4.5. Fin-Si.

5. **Fin-Repetir** – Hasta-Que «Finalizada Carga Productos» o «Cancelar».

6. **Para cada producto en lista de cotización:**
   - 6.1. Mostrar detalle de producto y cotización.
   - 6.2. Acumular total-de-cotización.

7. **Fin-para.**

8. Mostrar total-de-cotización.

9. **Fin-Proceso.**

### Nota

«Cancelar» en cualquier punto finaliza el proceso.

## Consignas

a. Represente (en forma clara y completa) el Grafo del Programa.

b. Determine la Complejidad Ciclomática (V(G)) del programa al menos de 2 (dos maneras diferentes).

c. Explicite uno de los caminos independientes del programa (uno de los caminos que hay que recorrer).

d. ¿Es un programa «simple» o «complejo»? Justifique.

e. ¿Cuántos Casos de Prueba necesita para realizar una «Prueba de Cobertura» para el programa?

f. Presente un «Caso de Prueba» para el camino explicitado en c).

g. Realice una «inspección» al proceso presentado en búsqueda de defectos. Registre el resultado revisión.


---

# Resolución

## a. Grafo del programa

**Asumo que solo se puede presionar Cancelar cuando el sistema permite ingresar datos**

**Nodos**
- N0: Inicia el proceso
- N1: Ingresar identificación del cliente
- N2: {¿Existe cliente?}
- N3: [Mensaje: Cliente registrado]
- N4: [Mostrar datos del cliente]
- N5: [Mensaje: Cliente no registrado]
- N6: {¿Cliente Registrado?}
- N6.1: {¿Cancelar?}
- N7: Ingresar producto a cotizar
- N8: {¿Existe producto?}
- N9: Ingresar cantidad
- N10: Cotizar producto
- N11: Agregar a lista de cotización
- N12: [Mensaje: Producto inexistente]
- N13: {¿Finalizada carga?}
- N13.1: {¿Cancelar?}
- N14: {¿Quedan productos?}
- N15: [Mostrar detalle del producto]
- N16: [Acumular total de cotización]
- N17: [Mostrar total de cotización]
- N18: Fin

**Identificación de decisiones**

En el proceso encontramos cinco decisiones:

| N° Decision | Nodo predicado	| Estructura | Condición                       |
| ----------- | --------------- | ---------- | ------------------------------- |
| 1           | N2	            | IF         | ¿Existe el cliente?             |
| 2           | N6            	| DoWhile    | ¿Cliente registrado?            |
| 3           | N6.1          	| IF	       | ¿Cancelar?                      |
| 4           | N8	            | IF         | ¿Existe el producto?            |
| 5           | N13	            | While      | ¿Finalizada carga de productos? |
| 6           | N13.1           | If         | ¿Cancelar?                      |
| 7           | N14           	| DoWhile    | ¿Quedan productos por procesar? |

```mermaid
flowchart TD
    N0((0)) --> N1((1))
    N1((1)) --> N2((2))

    N2((2)) -->|true| N3((3))
    N3((3)) --> N4((4))
    N2((2)) -->|false| N5((5))

    N4((4)) --> N6((6))
    N5((5)) --> N6((6))

    N6((6)) -->|true| N7((7))
    N6((6)) -->|false| N6.1((6.1))
    N6.1((6.1)) -->|false| N1((1))

    N7((7)) --> N8((8))
    N8((8)) -->|true| N9((9))
    N9((9)) --> N10((10))
    N10((10)) --> N11((11))
    N8((8)) -->|false| N12((12))

    N11((11)) --> N13((13))
    N12((12)) --> N13((13))

    N13((13)) -->|false| N13.1((13.1))
    N13.1((13.1)) -->|false| N7((7))
    N13((13)) -->|true| N14((14))

    N14((14)) -->|Sí| N15((15))
    N15((15)) --> N16((16))
    N16((16)) --> N14((14))

    N14((14)) -->|No| N17((17))
    N17((17)) --> N18((18))

    N6.1((6.1)) -..->|true| N18((18))
    N13.1((13.1)) -..->|true| N18((18))

    style N14 fill:#e8f5e9,stroke:#43a047
    style N13 fill:#e8f5e9,stroke:#43a047
    style N13.1 fill:#e8f5e9,stroke:#43a047
    style N6 fill:#e8f5e9,stroke:#43a047
    style N6.1 fill:#e8f5e9,stroke:#43a047
    style N2 fill:#e8f5e9,stroke:#43a047

```
## b. Complejidad Ciclomática V(G)

1) V(G) = A - N + 2 = 27 - 21 + 2 = 8

2) V(G) = NP + 1 = 7 + 1 = 8

3) V(G) = N° regiones = 8

## c. Un camino independiente del programa

Camino recorrido:
> 0, 1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 13, 14, 15, 16, 14, 17, 18

Este camino representa una ejecución exitosa, sin errores ni cancelaciones, con un cliente registrado y un producto existente.

## d. ¿Es un programa simple o complejo? Justifique.

**Clasificación de Complejidad ciclomática según McCabe:**	
- 1 a 10	Simple
- 11 a 20	Moderado
- 21 a 50	Complejo
- Más de 50	Muy complejo

V(G)=8, por ende es un programa simple, ya que su complejidad ciclomática es menor o igual a 10.

## e. ¿Cuántos casos de prueba necesita?

Necesitamos como mínimo tantos casos de prueba como indique la complejidad ciclomática.
Como V(G)=8, Necesitamos 8 casos de prueba, uno para cada camino independiente.
Esto no significa que alcancen para probar todas las combinaciones de entradas.

## f. Presentar un caso de prueba para el camino explicitado en c)

**Objetivo:** Ejecución con un cliente registrado y un producto existente, sin errores ni cancelaciones

**Entradas:** identificación cliente: identificación valida, productos: un (1) producto existente, cantidad: numero entero positivo 

**Salidas:** Total de cotización

**Afirmación:** Ejecución exitosa

## g. Inspección del proceso en búsqueda de defectos

### Registro de la inspección

| N° | Paso  | Tipo           | Defecto                                        | Severidad |
|----|-------|----------------|------------------------------------------------|-----------|
| 1  | 2.1   | Datos          | No se valida el formato de la identificación   | Menor     |
| 2  | 4.1   | Datos          | No se valida el formato del producto           | Menor     |
| 3  | 4.3.1 | Datos / Excepciones | No se valida la cantidad (entero positivo, máximo) ni se define cómo se maneja una inválida | Mayor     |
| 4  | 5     | Datos          | Cantidad máxima de productos no definida (posible overflow) | Mayor     |
| 5  | 6.2   | Datos          | Variable de acumulación sin inicializar        | Mayor     |
| 6  | 6     | Control        | No se contempla la cotización sin productos (posible tras 4.4) | Menor     |
| 7  | 4.3.2 | Interfaz       | "Cotizar producto" no define qué recibe ni qué devuelve (precio, cantidad, moneda) | Menor     |
| 8  | 9     | Almacenamiento | No se libera la memoria antes de finalizar     | Menor     |
| 9  | 2.1   | Excepciones    | Identificador vacío no contemplado             | Menor     |
| 10 | 2.2   | Excepciones    | No se maneja la falla al consultar el cliente  | Mayor     |
| 11 | 4.3   | Excepciones    | No se maneja la falla al consultar el producto | Mayor     |

**Métricas de la Revisión**

- Err_major = 5, Err_minor = 6, Err_tot = 11.
- TPT = 28 (9 principales más 19 subpasos), Err_Dens = 11 / 28 ≈ 0,39 defectos por paso.
- Conclusión: aceptar provisoriamente (se corrigen los defectos, no hace falta nueva revisión).