# Escenarios de calidad – ATAM Fase 1, Paso 5

# Parte 1: Escenarios de uso por rQA

#### QA1 – Acceso autenticado y autorizado a la base de datos

*Requisito:* el sistema debe garantizar que solo entidades autenticadas y con permiso puedan modificar los datos de las bases de datos.

| QA | Parte del sistema afectada | Prioridad | Escenarios |
| --- | --- | --- | --- |
| Security | Base de datos | (H, L) | **SC1.1:** Cuando una entidad autenticada con permiso de modificación solicita modificar datos en condiciones normales, la base de datos acepta y persiste la modificación. La verificación de credenciales y permisos tarda **≤ 100 ms** y se aceptan el **100 %** de las operaciones legítimas. |
| | | (H, L) | **SC1.2:** Cuando una entidad que no presenta credenciales intenta modificar datos, la base de datos rechaza la operación. Se modifican **0** registros y se rechaza el **100 %** de los intentos. |
| | | (H, M) | **SC1.3:** Cuando una entidad autenticada, pero sin permiso de modificación, intenta modificar datos, la base de datos rechaza la operación. Se modifican **0** registros y se rechaza el **100 %** de los intentos. |
| | | (H, M) | **SC1.4:** Cuando una misma entidad realiza **5 intentos consecutivos** con clave incorrecta en **1 min**, la base de datos bloquea nuevos intentos de esa entidad durante **15 min**. Hay **0** accesos con éxito y **0** registros modificados durante el ataque. |
| | | (M, M) | **SC1.5:** Cuando se configura una clave de acceso de **menos de 12 caracteres**, el sistema la rechaza y exige una que cumpla la política de clave segura. Se rechaza el **100 %** de las claves que no cumplan la política. |

---

#### QA2 – Consultas rápidas y eficientes a la base de datos

*Requisito:* el sistema debe resolver las consultas a la base de datos con un tiempo de respuesta y un consumo de recursos que permitan atender la carga esperada sin llegar a saturarse.

| QA                     | Parte del sistema afectada | Prioridad | Escenarios                                                                                                                                                                                                                                                                                                             |
| ---------------------- | -------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Performance efficiency | Base de datos              | (H, M)    | **SC2.1:** Cuando los usuarios del sistema lanzan **100 consultas por segundo** (carga esperada de referencia) en operación normal, la base de datos las resuelve con una latencia media **≤ 200 ms** y un percentil 95 **≤ 500 ms**.                                                                                  |
|                        |                            | (H, H)    | **SC2.2:** Cuando la carga sube a **300 consultas por segundo** (3 × la referencia) durante **10 min**, la base de datos mantiene un percentil 95 de latencia **≤ 1 s**, con **0 %** de consultas rechazadas o con error por saturación.                                                                               |
|                        |                            | (M, M)    | **SC2.3:** Cuando se ejecuta una consulta de mayor coste (por ejemplo, con agregación sobre gran volumen de datos) en operación normal, la base de datos la completa en **≤ 2 s**. La latencia media del resto de consultas aumenta **≤ 20 %** durante su ejecución.                                                   |
|                        |                            | (H, M)    | **SC2.4:** Cuando la base de datos atiende la carga de referencia de forma sostenida durante **1 h**, el uso medio de CPU del servidor es **≤ 70 %** y el de memoria **≤ 80 %**, sin crecimiento sostenido de ninguno de los dos.                                                                                      |
|                        |                            | (H, H)    | **SC2.5:** Cuando la carga alcanza **1.000 consultas por segundo** (10 × la referencia) durante **5 min**, la base de datos no se satura (**0** caídas del servicio) y responde o rechaza peticiones de forma controlada. Recupera una latencia media **≤ 200 ms** en **≤ 60 s** tras volver a la carga de referencia. |

---

#### QA3 – No pérdida de solicitudes de alta/baja ante fallo del módulo de suscripciones

*Requisito:* el sistema debe conservar toda solicitud de alta o baja recibida aunque el módulo de suscripciones falle, de modo que pueda procesarse cuando el módulo se restablezca.

| QA                            | Parte del sistema afectada | Prioridad | Escenarios                                                                                                                                                                                                                                                                                |
| ----------------------------- | -------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reliability (Fault tolerance) | Módulo de suscripciones    | (H, M)    | **SC3.1:** Cuando un usuario envía una solicitud de **alta o de baja** mientras el módulo de suscripciones está caído, el sistema la conserva en estado pendiente hasta que el módulo se restablezca. Se pierden **0** solicitudes (retención del **100 %** de las altas y de las bajas). |
|                               |                            | (H, M)    | **SC3.2:** Cuando el módulo de suscripciones se restablece tras un fallo de **30 min** durante el cual se recibieron **100 solicitudes** (altas y bajas), el sistema procesa el **100 %** de las pendientes en **≤ 5 min** desde el restablecimiento.                                     |
|                               |                            | (H, H)    | **SC3.3:** Cuando el módulo de suscripciones falla **mientras procesa** una solicitud de alta o baja, la solicitud no se pierde ni queda a medias. Vuelve a estado pendiente y se procesa tras el restablecimiento (**0** solicitudes perdidas, **0** en estado inconsistente).           |
|                               |                            | (M, H)    | **SC3.4:** Cuando el módulo permanece caído **24 h** y se reciben **1.000 solicitudes** en ese periodo, el sistema conserva el **100 %** de ellas (**0** pérdidas) y las procesa todas tras el restablecimiento.                                                                          |
|                               |                            | (M, M)    | **SC3.5:** Cuando un mismo usuario envía una solicitud de alta y después una de baja mientras el módulo está caído, el sistema conserva ambas (**0** pérdidas) y las procesa tras el restablecimiento (**100 %** procesadas). *El requisito no define el orden de procesamiento.*         |

---

# Parte 2: Documentación y trazabilidad del uso de Inteligencia Artificial

## 1. IA utilizada

- **Modelo:** Claude Sonnet 5.5
- **Proveedor:** Anthropic

## 2. Prompt utilizado


```text
<rol>
Eres un analista funcional y especialista en Aseguramiento de la Calidad (QA) con amplia experiencia en ingeniería de requisitos, diseño de casos de prueba y trazabilidad documental.
</rol>

<tarea>
Analiza exhaustivamente todos los documentos de rQA adjuntos en esta conversación y extrae todos los posibles escenarios para cada uno de ellos, sin omitir ningún rQA proporcionado.
</tarea>

<instrucciones>
1. **Análisis individual por rQA:** Procesa cada documento o ítem de rQA adjunto de forma independiente y ordenada, identificándolo claramente por su código, título o nombre de archivo.
2. **Extracción de escenarios:** Para cada rQA, identifica y detalla todos los escenarios de uso posibles.
3. **Campos obligatorios por escenario:** Documenta cada QA con sus escenarios de la siguiente manera (Siguiendo el paso 4):

- QA
- Parte del sistema a la que afecta
- Prioridad
- Los distintos escenarios del QA.

4. **Rigor documental:** Basa todos los escenarios estrictamente en la información contenida en los rQA adjuntos. Si un rQA presenta ambigüedades o vacíos que afecten un escenario, señálalo explícitamente como una nota de aclaración en lugar de asumir reglas no documentadas. La tabla debe verse como las presentadas en las diapositivas 30 y 31.
</instrucciones>

<formato_salida>
Genera un documento estructurado en Markdown que contenga la tabla de los QA con los posibles escenarios.
</formato_salida>

```

## 3. Documentos adjuntos al prompt

| Nº  | Archivo              | Contenido                                                                        | Uso en este análisis                                                                                              |
| :-: | -------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
|  1  | `QA.md`              | rQA: QA1, QA2 y QA3 (requisitos reformulados y clasificación ISO 25010)          | **Fuente única** de los requisitos de los que se derivan los escenarios                                           |
|  2  | `DAS-P2-2026.pdf`    | Enunciado de la Práctica 2 (ATAM): roles, pasos, entrega, evaluación y uso de IA | Referencia metodológica: medibilidad, mínimo de 3 escenarios por QA y parte del sistema, restricción de uso de IA |
|  3  | `DAS-Tema4-2026.pdf` | Tema 4, Evaluación de Arquitecturas Software (42 diapositivas)                   | Referencia de formato: diapositivas 15, 29, 30 y 31                                                               |


## 4. Respuesta de la IA

**Resumen ejecutivo.** Se analizaron los **3 rQA** de `QA.md` (QA1–QA3), sin omitir ninguno. Se extrajeron **15 escenarios**.

El desarrollo completo de la respuesta (tablas de escenarios y notas de aclaración) está en la **Parte 1** de este mismo documento.

## 5. Revisiones realizadas a la respuesta de la IA

**Autor**: Héctor Moreno García
**Cambios**: Ha realizado la revisión de la respuesta de la inteligencia artificial. Muchos de los escenarios le han parecido correctos, aunque otros se han reescrito para mantenerlos más simples. 

Antiguo:
**SC3.1:** Cuando un usuario envía una solicitud de **alta** mientras el módulo de suscripciones está caído, el sistema la conserva en estado pendiente hasta que el módulo se restablezca. Se pierden **0** solicitudes de alta (retención del **100 %**).

Nuevo:
**SC3.1:** Cuando un usuario envía una solicitud de **alta o de baja** mientras el módulo de suscripciones está caído, el sistema la conserva en estado pendiente hasta que el módulo se restablezca. Se pierden **0** solicitudes (retención del **100 %** de las altas y de las bajas).

