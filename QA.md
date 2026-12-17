# ATAM – Fase 1, Paso 2

## 1. Requisitos de calidad reformulados

| ID      | Texto original del cliente | Requisito reformulado | Motivación (según el cliente) |
| ------- | -------------------------- | --------------------- | ----------------------------- |
| **QA1** | "Me gustaría que el acceso a la base de datos requiera una clave segura para que nadie pueda modificar la base de datos sin permiso." | El sistema debe garantizar que solo entidades autenticadas y con permiso puedan modificar los datos de la base de datos. | Evitar modificaciones no autorizadas de los datos. |
| **QA2** | "Me gustaría que al hacer consultas a la base de datos, las consultas sean rápidas y eficientes." | El sistema debe resolver las consultas a la base de datos con un tiempo de respuesta y un consumo de recursos que permitan atender la carga esperada sin llegar a saturarse. | Evitar la saturación del sistema. |
| **QA3** | "Quiero que a la hora de darse de alta o darse de baja en el sistema, en caso de fallo en el módulo de suscripciones, no pierda esas solicitudes de alta o baja." | El sistema debe conservar toda solicitud de alta o baja recibida aunque el módulo de suscripciones falle, de modo que pueda procesarse cuando el módulo se restablezca. | Evitar la pérdida de solicitudes de alta y baja. |

*Tabla 1: Requisitos de calidad reformulados a partir de las necesidades del cliente.*

## 2. Clasificación

| ID      | Característica ISO/IEC 25010:2023 |
| ------- | --------------------------------- |
| **QA1** | Security                          |
| **QA2** | Performance efficiency            |
| **QA3** | Reliability                       |

*Tabla 2: Clasificación de los requisitos de calidad según ISO/IEC 25010:2023.*

## 3. Discusión cliente–equipo ATAM

**Participantes:** Daniel (Cliente), Ivo (Consultor), Raúl (Consultor) y Héctor (Redactor).

* **Daniel (Cliente):** Presentó las tres necesidades prioritarias para el sistema diseñado en la Práctica 1: exigir una clave segura en la base de datos para impedir modificaciones sin permiso, conseguir consultas rápidas y eficientes que eviten la saturación, y no perder solicitudes de alta o baja si falla el módulo de suscripciones.
* **Ivo (Consultor):** Señaló que conviene traducir esas peticiones a requisitos verificables en los siguientes pasos de ATAM. Propuso enfocar la «clave segura» en autenticación y control de permisos sobre la base de datos (`Security`), y concretar la «rapidez y eficiencia» en tiempo de respuesta y consumo de recursos ante la carga esperada (`Performance efficiency`).
* **Raúl (Consultor):** Indicó que, para las altas y bajas, no basta con evitar su pérdida durante un fallo del módulo de suscripciones, sino que deben poder procesarse al restablecerse el servicio (`Reliability`). También recomendó limitarse a estos tres atributos para mantener un alcance evaluable, descartando otros más difíciles de medir objetivamente.
* **Héctor (Redactor):** Consolidó lo acordado en los requisitos reformulados de la Tabla 1 y registró su clasificación bajo el estándar ISO/IEC 25010:2023 en la Tabla 2, dejando preparado el punto de partida para definir los escenarios medibles en el Paso 5.

### Justificación de la elección de los atributos de calidad

* **QA1 (`Security`):** Es crítico porque el sistema utiliza una única base de datos PostgreSQL compartida, de modo que cualquier modificación no autorizada comprometería la integridad de los datos.
* **QA2 (`Performance efficiency`):** Resulta necesario para garantizar tiempos de respuesta y un consumo de recursos adecuados bajo la carga esperada, evitando la degradación o saturación del sistema.
* **QA3 (`Reliability`):** Tiene un impacto directo en el servicio: perder una solicitud de alta o baja ante un fallo en el módulo de suscripciones afecta a los usuarios y deja inconsistencias en las suscripciones.
