# ATAM – Fase 1, Paso 2.

## 1. Requisitos de calidad reformulados

| ID      | Texto original del cliente                                                                                                                                     | Requisito reformulado                                                                                                                                                        | Motivación (según el cliente)                         |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **QA1** | "Me gustaría que el acceso al apartado de estadísticas tenga un control para que no pueda acceder cualquier otro usuario a las estadísticas."                  | El sistema debe permitir el acceso al módulo de estadísticas únicamente a los usuarios autorizados (administradores/redactores), denegándolo a cualquier otro usuario.       | Evitar que usuarios no autorizados vean las métricas. |
| **QA2** | "Me gustaría que el acceso a la base de datos requiera una clave segura para que nadie pueda modificar la base de datos sin permiso."                          | El sistema debe garantizar que solo entidades autenticadas y con permiso puedan modificar los datos de las bases de datos.                                                   | Evitar modificaciones no autorizadas de los datos.    |
| **QA3** | "Me gustaría que al hacer consultas a la base de datos, las consultas sean rápidas y eficientes .                                                              | El sistema debe resolver las consultas a la base de datos con un tiempo de respuesta y un consumo de recursos que permitan atender la carga esperada sin llegar a saturarse. | Evitar la saturación del sistema.                     |
| **QA4** | "Quiero que a la hora de darse de alta o darse de baja el sistema, en caso de fallo en el módulo de suscripciones, no pierda esas solicitudes de alta o baja." | El sistema debe conservar toda solicitud de alta o baja recibida aunque el módulo de suscripciones falle, de modo que pueda procesarse cuando el módulo se restablezca.      | Evitar la pérdida de solicitudes de alta y baja.      |

## 2. Clasificación

| ID      | Característica ISO 25010 | Subcaracterística principal<br>(No obligatorio) |
| ------- | ------------------------ | ----------------------------------------------- |
| **QA1** | Security                 | Confidentiality                                 |
| **QA2** | Security                 | Integrity                                       |
| **QA3** | Performance efficiency   | Time behaviour                                  |
| **QA4** | Reliability              | Fault tolerance                                 |
