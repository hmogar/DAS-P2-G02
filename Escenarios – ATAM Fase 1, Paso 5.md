

## Parte 1: Utility tree y escenarios de calidad por rQA

**Leyenda de prioridades:** cada escenario se prioriza con un par `(Importancia para el negocio, Dificultad/riesgo técnico)` usando los valores **H** (alta), **M** (media) y **L** (baja).

---

### QA1 – Acceso autenticado y autorizado a la base de datos

*Requisito:* el sistema debe garantizar que solo entidades autenticadas y con permiso puedan modificar los datos de la base de datos.

| QA       | Parte del sistema afectada | Prioridad | Escenarios |
| -------- | -------------------------- | --------- | ---------- |
| Security | Base de datos              | (H, L)    | **SC1.1:** Cuando una entidad autenticada con permiso de modificación solicita insertar o actualizar un registro de suscripción en condiciones normales, la base de datos acepta y persiste la modificación. La verificación de credenciales y permisos tarda **≤ 100 ms** y se aceptan el **100 %** de las operaciones legítimas. |
|          |                            | (H, L)    | **SC1.2:** Cuando una entidad que no presenta credenciales intenta modificar datos en la base de datos, esta rechaza la operación. Se modifican **0** registros y se rechaza el **100 %** de los intentos. |
|          |                            | (H, M)    | **SC1.3:** Cuando una entidad autenticada únicamente con permiso de lectura intenta modificar datos (`INSERT`, `UPDATE` o `DELETE`), la base de datos rechaza la operación. Se modifican **0** registros y se rechaza el **100 %** de los intentos. |
|          |                            | (H, M)    | **SC1.4:** Cuando desde una misma dirección IP (origen) distinta del servidor de aplicación se realizan **5 intentos consecutivos** de autenticación con clave incorrecta en **1 min**, el sistema bloquea nuevos intentos desde ese origen durante **15 min**, sin bloquear el rol de la aplicación [1]. Hay **0** accesos con éxito y **0** registros modificados durante el bloqueo. |
|          |                            | (M, M)    | **SC1.5:** Cuando se intenta configurar o actualizar la clave de acceso de un **rol de la base de datos** con **menos de 12 caracteres** o sin incluir al menos una mayúscula, una minúscula y un dígito, el sistema la rechaza y exige una que cumpla la política de clave segura [1]. Se rechaza el **100 %** de las claves que incumplan la política. |

*Tabla 1: Escenarios del utility tree para QA1 (Security).*


---

### QA2 – Consultas rápidas y eficientes a la base de datos

*Requisito:* el sistema debe resolver las consultas a la base de datos con un tiempo de respuesta y un consumo de recursos que permitan atender la carga esperada sin llegar a saturarse.

| QA                     | Parte del sistema afectada | Prioridad | Escenarios |
| ---------------------- | -------------------------- | --------- | ---------- |
| Performance efficiency | Base de datos              | (H, M)    | **SC2.1:** Con una carga esperada de referencia de **100 consultas por segundo** (**80 %** lecturas indexadas y **20 %** escrituras simples sobre **100.000 registros**), la base de datos las resuelve con una latencia media **≤ 200 ms**, un percentil 95 **≤ 500 ms** y un **0 %** de errores. |
|                        |                            | (H, H)    | **SC2.2:** Cuando la carga sube a **300 consultas por segundo** (3 × la referencia, mix **80/20** sobre **100.000 registros**) durante **10 min**, la base de datos mantiene un percentil 95 de latencia **≤ 1 s**, con **0 %** de consultas rechazadas o con error por saturación (sin agotar el límite de conexiones disponibles [2]). |
|                        |                            | (M, M)    | **SC2.3:** Mientras se ejecuta la carga de referencia (100 consultas/s, mix 80/20), se lanza una consulta analítica de agregación (`COUNT`/`SUM` con `GROUP BY` por periodo y estado sobre **100.000 registros**). La consulta finaliza en **≤ 2 s** y la latencia media del resto de consultas aumenta **≤ 20 %** durante su ejecución. |
|                        |                            | (H, M)    | **SC2.4:** Cuando la base de datos atiende la carga de referencia de forma sostenida (**100 consultas/s**, mix 80/20 sobre **100.000 registros**, incluyendo **1 consulta de agregación por minuto** como la de SC2.3) durante **1 h**, el uso medio de CPU del servidor es **≤ 70 %** y el de memoria **≤ 80 %**, sin crecimiento sostenido (**≤ 5 %** de variación entre la segunda y la cuarta parte de la prueba). |
|                        |                            | (H, H)    | **SC2.5:** Cuando la carga alcanza **1.000 consultas por segundo** (10 × la referencia, mix 80/20 sobre **100.000 registros**) durante **5 min**, la base de datos no se cae (**0** caídas del servicio) y el exceso de consultas de lectura no críticas por encima de la capacidad admitida ([2]) se rechaza de forma controlada (**HTTP 429** o error controlado de saturación, sin descartar solicitudes de alta ni baja). El **100 %** de las peticiones obtiene respuesta o rechazo controlado en **≤ 2 s** y la latencia media vuelve a **≤ 200 ms** en **≤ 60 s** tras regresar a 100 consultas/s. |

*Tabla 2: Escenarios del utility tree para QA2 (Performance efficiency).*

---

### QA3 – No pérdida de solicitudes de alta/baja ante fallo del módulo de suscripciones

*Requisito:* el sistema debe conservar toda solicitud de alta o baja recibida aunque el módulo de suscripciones falle, de modo que pueda procesarse cuando el módulo se restablezca.

| QA          | Parte del sistema afectada | Prioridad | Escenarios |
| ----------- | -------------------------- | --------- | ---------- |
| Reliability | Módulo de suscripciones    | (H, M)    | **SC3.1:** Cuando un usuario envía una solicitud de **alta o de baja** mientras el módulo de suscripciones está caído, el sistema la persiste en estado pendiente hasta que el módulo se restablezca. Se pierden **0** solicitudes (retención del **100 %** de las altas y de las bajas). |
|             |                            | (H, M)    | **SC3.2:** Cuando el módulo de suscripciones se restablece tras un fallo de **30 min** durante el cual se recibieron **100 solicitudes** (**50 % altas y 50 % bajas**, de suscriptores distintos), el sistema procesa el **100 %** de las pendientes en **≤ 5 min** desde el restablecimiento, sin pérdidas ni duplicados y en orden de llegada. |
|             |                            | (H, H)    | **SC3.3:** Cuando el módulo de suscripciones falla **mientras procesa** una solicitud de alta o baja (incluida la comunicación con la pasarela de pago), la solicitud no se pierde, no se duplica (control de idempotencia [3]) ni queda a medias. Vuelve a estado pendiente y se procesa al restablecerse (**0** solicitudes perdidas, **0** duplicadas y **0** en estado inconsistente). |
|             |                            | (M, H)    | **SC3.4:** Cuando el módulo permanece caído **24 h** y se reciben **1.000 solicitudes** (**50 % altas y 50 % bajas**) en ese periodo, el sistema conserva el **100 %** de ellas (**0** pérdidas) y las procesa todas en **≤ 30 min** tras el restablecimiento (**0** solicitudes perdidas y **0** duplicadas). |
|             |                            | (M, M)    | **SC3.5:** Cuando un mismo usuario envía una solicitud de **alta** y después una de **baja** mientras el módulo está caído, el sistema conserva ambas (**0** pérdidas) y, al restablecerse, procesa el **100 %** respetando estrictamente el orden de recepción (**FIFO por suscriptor**), dejando el estado final como dado de baja (**0** suscripciones activas erróneas). |

*Tabla 3: Escenarios del utility tree para QA3 (Reliability).*

---

### Referencias

[1] HexaCluster. *credcheck* (extensión de PostgreSQL). https://github.com/HexaCluster/credcheck

[2] PostgreSQL Global Development Group. *Connections and Authentication* (`max_connections`). https://www.postgresql.org/docs/current/runtime-config-connection.html

[3] Stripe. *Idempotent requests*. https://docs.stripe.com/api/idempotent_requests

---

## Parte 2: Documentación y trazabilidad del uso de Inteligencia Artificial

### 1. IA utilizada

- **Modelo:** Claude Sonnet 5.5
- **Proveedor:** Anthropic
- **Cumplimiento de la restricción de uso de IA:** la IA generativa se utilizó **exclusivamente para generar escenarios** (ATAM Fase 1, Paso 5) y **nunca para evaluarlos** (ATAM Fase 1, Paso 6).

### 2. Prompt utilizado

```text
<rol>
Eres un analista funcional y especialista en Aseguramiento de la Calidad (QA) con amplia experiencia en ingeniería de requisitos, diseño de casos de prueba y trazabilidad documental.
</rol>

<tarea>
Analiza exhaustivamente todos los documentos de rQA adjuntos en esta conversación y extrae todos los posibles escenarios para cada uno de ellos, sin omitir ningún rQA proporcionado.
</tarea>

<instrucciones>
1. **Análisis individual por rQA:** Procesa cada documento o ítem de rQA adjunto de forma independiente y ordenada, identificándolo claramente por su código, título o nombre de archivo.
2. **Extracción de escenarios:** Para cada rQA, identifica y detalla todos los escenarios posibles.
3. **Campos obligatorios por escenario:** Documenta cada QA con sus escenarios de la siguiente manera (Siguiendo el paso 5):

- QA (sin subtipos ni subcaracterísticas)
- Parte del sistema afectada
- Prioridad (par H/M/L)
- Escenarios

4. **Rigor documental:** Basa el alcance de todos los escenarios en los rQA adjuntos. Si un rQA presenta ambigüedades, vacíos o ausencia de valores cuantitativos necesarios para hacer medible y comparable el escenario, propón criterios verificables y señálalos explícitamente como una **Nota de aclaración** en lugar de darlos por documentados en el rQA. Las tablas deben verse como las presentadas en las diapositivas 30 y 31.
</instrucciones>

<formato_salida>
Genera un documento estructurado en Markdown que contenga una tabla por cada QA con sus posibles escenarios. Las tablas deben de tener un pie de tabla con la numeracion correspondiente.
</formato_salida>
```

### 3. Documentos adjuntos al prompt

| Nº  | Archivo              | Contenido                                                                            | Uso en este análisis                                                                                              |
| :-: | -------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
|  1  | `QA.md`              | rQA: QA1, QA2 y QA3 (requisitos reformulados y clasificación ISO/IEC 25010:2023)     | **Fuente única** de los requisitos de los que se derivan los escenarios                                           |
|  2  | `DAS-P2-2026.pdf`    | Enunciado de la Práctica 2 (ATAM): roles, pasos, entrega, evaluación y uso de IA     | Referencia metodológica: medibilidad, mínimo de 3 escenarios por QA y parte del sistema, restricción de uso de IA |
|  3  | `DAS-Tema4-2026.pdf` | Tema 4, Evaluación de Arquitecturas Software (42 diapositivas)                       | Referencia de formato: diapositivas 15, 29, 30 y 31                                                               |

*Tabla 4: Documentos adjuntos al prompt.*

### 4. Respuesta de la IA

**Resumen ejecutivo.** Se analizaron los **3 rQA** de `QA.md` (QA1–QA3), sin omitir ninguno. Se extrajeron **15 escenarios**.

La **respuesta literal de la IA** es el propio contenido de la **Parte 1** de este documento, **exceptuando**:

- Los cambios realizados sobre esa salida (registrados en la sección 5).
- La tabla de documentos adjuntos al prompt (sección 3).
- El propio registro de revisión (sección 5).

### 5. Revisiones realizadas a la respuesta de la IA

**Autor:** Héctor Moreno García
**Cambios:** Ha realizado la revisión de la respuesta de la inteligencia artificial. Muchos de los escenarios le han parecido correctos, mientras que otros se han reescrito para ajustarlos y completarlos o simplificar su redacción.

| Escenario | Antiguo | Nuevo |
| :---: | --- | --- |
| **SC3.1** | Cuando un usuario envía una solicitud de **alta** mientras el módulo de suscripciones está caído, el sistema la conserva en estado pendiente hasta que el módulo se restablezca. Se pierden **0** solicitudes de alta (retención del **100 %**). | Cuando un usuario envía una solicitud de **alta o de baja** mientras el módulo de suscripciones está caído, el sistema la conserva en estado pendiente hasta que el módulo se restablezca. Se pierden **0** solicitudes (retención del **100 %** de las altas y de las bajas). |

*Tabla 5: Registro de revisiones humanas realizadas sobre la respuesta de la IA.*