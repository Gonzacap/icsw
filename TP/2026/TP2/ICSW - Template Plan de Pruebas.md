# **Plan de Pruebas**

## **Plataforma de Gestión de Depósitos (WMS) y Gestión de Envíos (TMS) para e-Commerce**

Ingeniería y Calidad del Software – UTN FRSF – 2026

---

## **Índice**

1. Identificador del plan  
2. Propósito  
3. Alcance  
   * 3.1 Ítems que serán probados  
   * 3.2 Ítems que no serán probados  
   * 3.3 Definiciones, acrónimos, abreviaturas y glosario  
   * 3.4 Referencias  
4. Estrategia del plan de pruebas  
   * 4.1 Cronograma (Roadmap)  
   * 4.2 Tipos de prueba por fase  
   * 4.3 Pruebas específicas a nivel sistema  
   * 4.4 Detalle de tipos de prueba seleccionados  
5. Recursos humanos, roles y responsabilidades  
6. Criterios de la etapa UAT  
   * 6.1 Criterio de inicio  
   * 6.2 Criterio de suspensión  
   * 6.3 Criterio de finalización  
   * 6.4 Criterio de aceptación  
7. Ciclo de vida de los incidentes  
8. Métricas del plan de pruebas (GQM)  
9. Ambientes y condiciones de prueba  
10. Entregables de prueba  
11. Riesgos y contingencias  
12. Aprobaciones  
13. Anexos

---

## **Versionado**

| Versión | Autor | Tarea | Fecha |
| ----- | ----- | ----- | ----- |
| 1.0 |  | Creación del documento |  |

## **1\. Identificador del plan**

`PP-WMSTMS-2026-v1.0`

## **2\. Propósito**

Este documento establece el plan de pruebas de la plataforma de Gestión de Depósitos (WMS) y Gestión de Envíos (TMS) a implementar en una empresa de e-Commerce. Define el alcance, la estrategia, los tipos de prueba, los recursos, los criterios de la etapa de pruebas de usuario (UAT), el manejo de incidentes y las métricas (GQM) con el fin de asegurar la calidad del software construido y minimizar los errores funcionales originados en especificaciones, toma de requerimientos y análisis/diseño.

## **3\. Alcance**

### **3.1 Ítems que serán probados**

**WMS**

| ID | Función | Casos principales |
| ----- | ----- | ----- |
| WMS-REC | Recepción | Completa, parcial, con diferencias vs. orden de compra, producto no registrado |
| WMS-SLT | Slotting | Asignación por tamaño, peso y rotación; ubicación sin capacidad |
| WMS-INV | Control de inventario | Conteo cíclico, ajuste por diferencia, stock negativo |
| WMS-PCK | Picking | Secuencia de recolección, asignación de operario, faltante en ubicación |
| WMS-RUT | Recorrido interno | Optimización de ruta de picking |
| WMS-PAK | Packing | Embalaje, rotulado, estación asignada |
| WMS-DSP | Despacho | Paquete listo para despacho, notificación al TMS |
| WMS-REP | Reposición | Disparo por stock mínimo |
| WMS-DEV | Devoluciones | Devolución válida, producto dañado, reingreso al stock |

**TMS**

| ID | Función | Casos principales |
| ----- | ----- | ----- |
| TMS-CON | Consolidación de envíos | Agrupar por zona, capacidad excedida |
| TMS-CAR | Asignación de carrier | Selección por costo, SLA y disponibilidad |
| TMS-CRG | Planificación de carga | Volumen y peso del vehículo |
| TMS-RUT | Optimización de rutas | Orden de visita, reruteo |
| TMS-TRK | Tracking | Eventos "en tránsito", "entregado", "reprogramado" |
| TMS-ENT | Gestión de entregas | Exitosa, fallida, reprogramación |
| TMS-COS | Costos logísticos | Cálculo de flete |
| TMS-SLA | Medición de SLA | Entregas a tiempo, incumplimientos |
| TMS-INC | Incidencias de transporte | Retraso, daño, falla mecánica |

**Integración y flujos transversales**

| ID | Interfaz / Flujo |
| ----- | ----- |
| INT-1 | OMS → WMS (orden de pedido) |
| INT-2 | WMS → TMS (paquetes listos) |
| INT-3 | TMS → OMS (estado de entrega) |
| INT-4 | IMS ↔ WMS (stock entre depósitos y canales) |
| E2E | Flujo completo: recepción → picking → packing → despacho → ruteo → entrega, incluyendo devolución |

### **3.2 Ítems que no serán probados**

\[COMPLETAR: indicar qué módulos o sistemas quedan fuera (por ejemplo OMS, IMS, YMS, LMS como sistemas complementarios) y justificar cada exclusión.\]

### **3.3 Definiciones, acrónimos, abreviaturas y glosario**

| Término | Definición |
| ----- | ----- |
| WMS | Warehouse Management System: gestión de depósitos |
| TMS | Transportation Management System: gestión de envíos |
| OMS | Order Management System: gestión de pedidos |
| IMS | Inventory Management System: gestión de inventario |
| YMS | Yard Management System: gestión de playas, docks y turnos de camiones |
| LMS | Labor Management System: gestión del personal del depósito |
| SLA | Service Level Agreement: acuerdo de nivel de servicio |
| UAT | User Acceptance Testing: pruebas de aceptación de usuario |
| GQM | Goal-Question-Metric |
| Slotting | Asignación de la ubicación ideal de un producto en el depósito |
| Picking | Búsqueda y recolección de productos en el depósito |
| Packing | Empaquetado y rotulado para el transporte |
| Carrier | Transportista asignado al envío |
| KU | Key User: usuario clave del negocio |
| REQ | Requerimiento |
| TC | Test Case (caso de prueba) |
| INC | Incidente |

### **3.4 Referencias**

* Caso de estudio: Implementación de una plataforma de Gestión de Depósitos y de Gestión de Envíos en una empresa dedicada a e-Commerce (2026).  
* ANSI/IEEE 829-1983, Software Test Documentation.  
* Enunciado del TP Integrador "GQM en un Plan de Pruebas".  
* Plan de Pruebas del Negocio – UAT (documento de ejemplo de la cátedra).  
* \[COMPLETAR: plan de proyecto, plan de gestión de la configuración, otros documentos relevantes.\]

## **4\. Estrategia del plan de pruebas**

### **4.1 Cronograma (Roadmap)**

\[COMPLETAR: Gantt resumido con las etapas del plan, por ejemplo: revisión estática de requerimientos y diseño → pruebas unitarias → pruebas de integración → pruebas de sistema → UAT (2 ciclos) → regresión y smoke test → go live.\]

### **4.2 Tipos de prueba por fase**

| Fase | Tipo de prueba |
| ----- | ----- |
| Revisión estática | Inspección de requerimientos y diseño, revisiones por pares, walkthroughs |
| Pruebas unitarias | Funciones y componentes de WMS y TMS |
| Pruebas de integración | INT-1 a INT-4 (OMS/WMS/TMS/IMS) |
| Pruebas de sistema | Funcionales, carga, recuperación ante caídas, usabilidad, seguridad y permisos |
| UAT | Pruebas de aceptación end-to-end ejecutadas por el negocio |
| Regresión / Smoke | Tras cada corrección de incidentes y antes de pasar a producción |

### **4.3 Pruebas específicas a nivel sistema**

| Tipo | Escenario |
| ----- | ----- |
| Carga | Picos tipo Black Friday / Hot Sale (ej. 2.000+ paquetes simultáneos) |
| Recuperación ante caídas | Caída del WMS durante picking; pérdida de conexión con el TMS |
| Usabilidad | Pantallas del operario (terminal de mano) y del despachante |
| Seguridad y permisos | Roles de operario, supervisor y administrador |
| Criticidad de módulos | Mayor profundidad en picking, despacho, consolidación y tracking |

### **4.4 Detalle de tipos de prueba seleccionados**

\[COMPLETAR para cada una de las 3 pruebas elegidas (sugeridas: integración WMS↔TMS, carga, UAT end-to-end): objetivo y descripción, entradas, actividades/tareas/técnicas e interdependencias con otras áreas, manual o automatizada, condiciones del entorno, herramientas requeridas.\]

## **5\. Recursos humanos, roles y responsabilidades**

\[COMPLETAR: tabla de roles (coordinador de pruebas IT, coordinador de pruebas del negocio, incident manager, analistas de prueba, líderes de aplicación, key users, desarrolladores, etc.) indicando qué tipos de prueba ejecuta cada uno.\]

## **6\. Criterios de la etapa UAT**

### **6.1 Criterio de inicio**

* Pruebas de sistema cerradas satisfactoriamente.  
* Ambiente de prueba disponible con la última versión de cada aplicación y datos cargados.  
* Aplicaciones integradas y smoke test de IT e infraestructura realizado.  
* Casos de prueba seleccionados, validados por el negocio y cargados en la herramienta de testing.

### **6.2 Criterio de suspensión**

* Incidente crítico que bloquea el flujo de ejecución.  
* Caída del ambiente de pruebas.  
* Datos de prueba corruptos o inconsistentes.

### **6.3 Criterio de finalización**

* Se ejecutó el 100% de los casos de prueba, o  
* se agotó el tiempo previsto, o  
* se agotó el presupuesto destinado a la etapa.

### **6.4 Criterio de aceptación**

* 100% de los casos ejecutados (excluyendo los No Aplica).  
* 95% o más de los casos en estado Passed.  
* Sin incidentes críticos abiertos.  
* Los incidentes no críticos abiertos se resuelven en reunión consensuada entre IT y negocio (corrección previa o aceptación posterior al go live).

## **7\. Ciclo de vida de los incidentes**

### **7.1 Estados**

| Estado | Descripción |
| ----- | ----- |
| Nuevo | Incidente recién creado, pendiente de asignación |
| Asignado | Asignado a un responsable para tipificar o resolver |
| En curso | En tareas de resolución |
| Resuelto | Solucionado por el responsable |
| Aplicado | Corrección aplicada en el ambiente, lista para probar |
| Cerrado | Verificado y caso de prueba pasado |
| Falta información | Falta evidencia para resolverlo |
| No reproducible | No pudo reproducirse |
| Duplicado | Ya existe un incidente equivalente |
| Rechazado / No aplica | No es válido para el proyecto |
| Reabierto | La corrección no fue satisfactoria |

### **7.2 Diagrama de estados**

\[COMPLETAR: diagrama con las transiciones. Flujo normal: Nuevo → Asignado → En curso → Resuelto → Aplicado → Cerrado.\]

### **7.3 Severidad**

| Severidad | Criterio |
| ----- | ----- |
| Crítico | Bloquea casos de prueba o afecta una función crítica sin workaround |
| Alto | Afecta una función crítica con workaround |
| Medio | Afecta una función secundaria (impacto operacional) |
| Bajo | Afecta usabilidad o look & feel |

### **7.4 Tipificación**

* Error de especificación  
* Error de toma de requerimientos  
* Error de análisis/diseño  
* Defecto de codificación  
* Configuración  
* Datos  
* Infraestructura  
* Integración  
* Mejora

## **8\. Métricas del plan de pruebas (GQM)**

\[COMPLETAR: Goal genérico "Aumentar la eficiencia del proceso de pruebas"; goal específico "Minimizar la cantidad de errores funcionales por malas especificaciones, errores en la toma de requerimientos o errores en el análisis/diseño del producto". Preguntas, entidades y atributos, 4 métricas con indicadores, y clasificación (proceso/proyecto/producto) con justificación.\]

## **9\. Ambientes y condiciones de prueba**

\[COMPLETAR: ambientes (desarrollo, integración, QA/UAT), datos, accesos, hardware (terminales de mano), conectividad con carriers.\]

## **10\. Entregables de prueba**

* Plan de pruebas  
* Casos de prueba y matriz de trazabilidad  
* Registro de ejecución  
* Informe de incidentes  
* Informe final de resultados y métricas

## **11\. Riesgos y contingencias**

\[COMPLETAR: riesgos (ambiente no disponible, datos insuficientes, ausencia de roles, cambios de requerimientos tardíos) y su contingencia.\]

## **12\. Aprobaciones**

| Rol | Nombre | Firma | Fecha |
| ----- | ----- | ----- | ----- |
|  |  |  |  |

## **13\. Anexos**

### **Anexo A – Estándares de identificación**

| Elemento | Formato | Ejemplo |
| ----- | ----- | ----- |
| Plan | `PP-WMSTMS-2026-vX.Y` | `PP-WMSTMS-2026-v1.0` |
| Caso de prueba | `TC-<MÓDULO>-<FUNCIÓN>-<NNN>` | `TC-WMS-PCK-003` |
| Incidente | `INC-<NNNN>` | `INC-0012` |
| Requerimiento | `REQ-<MÓDULO>-<NNN>` | `REQ-WMS-014` |

### 

### **Anexo B – Reglas de generación de casos de prueba**

* Como mínimo, un caso por requerimiento.  
* Un caso por cada combinación relevante de variables.  
* Un caso por la negativa cuando hay condiciones preexistentes.  
* Cada caso tiene precondición y postcondición; la postcondición de uno puede ser la precondición del siguiente, formando el roadmap de escenarios.  
* Cada caso referencia al menos un requerimiento (trazabilidad).

### 

### **Anexo C – Plantilla de caso de prueba**

### 

| ID | Nombre | Descripción | Precondición | Pasos | Datos | Resultado esperado / Postcondición | Prioridad | Tipo de  prueba | Owner | REQ asociado |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
|  |  |  |  |  |  |  |  |  |  |  |

### 

### **Anexo D – Estados de los casos de prueba**

| Estado | Descripción |
| ----- | ----- |
| Not Run | Aún no ejecutado |
| Passed | Cumple los criterios, sin defectos |
| Failed | Se detectó un defecto (genera incidente) |
| Blocked | Depende de un caso que falló |
| Caution | No puede ejecutarse por falta de datos |
| No Aplica | No se va a ejecutar |

