# DAS P2 – Paso 6: Evaluación de escenarios

*Grupo \[XX\] · ATAM Fase 1, paso 6 · 9 de diciembre de 2026*

## 1. Objetivo y método

El paso 6 identifica riesgos, no-riesgos, sensitivity points y trade-offs de cada alternativa arquitectónica (Tema 4, diap. 32-38; ATAM \[10\], \[11\]; QA según ISO/IEC 25010 \[12\]). Cada QA se evalúa con dos alternativas sobre la arquitectura de la práctica 1 (diap. 27-28), y los 15 escenarios del paso 5 son los criterios de medida.

Las cifras marcadas (est.) son estimaciones de orden de magnitud basadas en la ley de Little (L = λ·W) \[13\]; hay que contrastarlas con `pgbench` \[5\] antes de entregar. Suposiciones: 100 consultas/s de referencia (SC2.1), consultas indexadas de 5-20 ms y cobro en Stripe de ≤ 1 s.

## 2. Arquitectura de partida

Cliente-servidor HTTP/REST: un único `ControladorHTTP` enruta a tres módulos que persisten en una sola base PostgreSQL mediante repositorios (ADR y UML de la semana 3).

| ID | Decisión | QA afectados |
| --- | --- | --- |
| D1 | Cliente-servidor HTTP/REST síncrono, sin broker (ADR-001) | QA1-QA3 |
| D2 | `ControladorHTTP` único como punto de entrada (ADR-001, ADR-004) | QA2, QA3 |
| D3 | `ModuloSuscripciones` y entidad `Suscripcion` (ADR-005) | QA1, QA3 |
| D4 | Una única BD PostgreSQL compartida (ADR-002-2) | QA1-QA3 |
| D5 | Repositorios `IAdminRedactorRepository` y `ISuscriptorRepository` | QA1, QA2 |
| D6 | `ModuloFacturacion` con Stripe y Strategy `CicloFacturacion` (ADR-003-2, ADR-006) | QA3 |

## 3. Evaluación por QA

### 3.1 QA1 – Security (Integrity) · Base de datos

Decisiones implicadas: D3, D4, D5.

**A. Un rol de BD por repositorio**

- **Descripción:** `rol_lectura` (solo SELECT) y `rol_suscripciones` (lectura y escritura de las tablas de suscripción), con autenticación `scram-sha-256`, TLS y `pg_hba.conf` abierto solo a la IP del servidor \[6\]. Un pool de 5-10 conexiones por rol.
- **Riesgo:** ADR-002 se canceló y no hay modelo de credenciales; con un usuario compartido con todos los permisos, `AdminRedactorRepository` podría modificar suscripciones (Security). `credcheck` banea al usuario: quien alcance la BD por red puede bloquear al rol de la aplicación y detener las altas (Reliability) \[2\].
- **No riesgo:** PostgreSQL rechaza conexiones sin credenciales si no hay reglas `trust` \[6\] y aplica los GRANT en el motor, no en la aplicación.
- **Sensitivity point:** orígenes permitidos en `pg_hba.conf`, privilegios de cada rol, umbral de fallos (5) y alcance del bloqueo.
- **Tradeoff:** si el bloqueo es por usuario, mejora Security (SC1.4) y empeora Reliability (SC3.1-SC3.5) (T3). Si hay un rol y un pool por repositorio, mejora Security (SC1.3) y empeora Performance (SC2.4): 10-20 conexiones de las 100 disponibles \[4\] (T4).

**B. Rol de login único con `SET LOCAL ROLE`**

- **Descripción:** un solo rol de login (NOINHERIT) y un pool compartido de 10-20 conexiones; cada repositorio ejecuta `SET LOCAL ROLE` con el rol de mínimo privilegio al abrir la transacción.
- **Riesgo:** si se compromete la cuenta de login, puede asumir ambos roles (Security). Olvidar `SET LOCAL ROLE` ejecuta con los privilegios del login (Security).
- **No riesgo:** un único pool reduce conexiones y memoria, y el motor sigue aplicando los privilegios mínimos de cada rol.
- **Sensitivity point:** privilegios del rol de login y un único helper que ejecute `SET LOCAL ROLE`.
- **Tradeoff:** si se comparte un único pool, mejora Performance (menos conexiones) y empeora Security (menos aislamiento) (T4).

| Escenario | Alt. A | Alt. B |
| --- | --- | --- |
| SC1.1 Verificación ≤ 100 ms | SCRAM solo al abrir la conexión; por operación, solo la comprobación de privilegios, ≈ ms (est.) | Igual, +≈ 1 ms por `SET LOCAL ROLE` (est.) |
| SC1.2 Sin credenciales: 0 registros modificados | `pg_hba.conf` sin `trust` y con origen restringido \[6\] | Igual |
| SC1.3 Sin permiso: 0 registros modificados | `rol_lectura` solo tiene SELECT | Depende de que `SET LOCAL ROLE` se ejecute siempre |
| SC1.4 5 fallos en 1 min: bloqueo de 15 min | `credcheck.max_auth_failure = 5` banea al usuario, sin caducidad de 15 min documentada \[2\]; se añade bloqueo por IP (fail2ban o cortafuegos, 15 min) | Igual |
| SC1.5 Clave < 12 caracteres rechazada | `passwordcheck.min_password_length = 12` \[1\] (sin efecto con claves preencriptadas) o `credcheck.password_min_length` \[2\]; o claves aleatorias de ≥ 32 caracteres desde un gestor de secretos | Igual |

### 3.2 QA2 – Performance efficiency (Time behaviour) · Base de datos

Decisiones implicadas: D1, D2, D4.

**A. Optimizar la BD única**

- **Descripción:** índices en las consultas frecuentes, pool de 10-20 conexiones (muy por debajo de `max_connections = 100` \[4\]), vistas materializadas para las agregaciones pesadas \[14\] y un limitador de carga en `ControladorHTTP` o en un proxy \[9\].
- **Riesgo:** en la práctica 1 hay una sola BD compartida sin índices, pool ni limitación de carga: a 300 consultas/s sin pool se superan las 100 conexiones y aparecen errores (Performance). Un limitador demasiado bajo rechazaría altas y bajas legítimas (Reliability).
- **No riesgo:** a 100 consultas/s con W = 10 ms hay L ≈ 1 conexión activa (est.) \[13\], una carga baja para PostgreSQL con índices.
- **Sensitivity point:** tamaño del pool, índices, umbral del limitador (≈ 300 peticiones/s sostenidas más ráfaga) y frecuencia de refresco de las vistas.
- **Tradeoff:** si el limitador es bajo, mejora Performance (SC2.5) y empeora Reliability (SC3.1) (T2).

**B. A más réplica de lectura y 2 instancias del servidor**

- **Descripción:** las consultas de solo lectura más costosas van a una réplica con streaming replication \[15\], y dos instancias del servidor trabajan tras un balanceador.
- **Riesgo:** la réplica añade credenciales y superficie de ataque (Security). Con dos instancias, el procesado concurrente rompe el orden por suscriptor si no se particiona (Reliability).
- **No riesgo:** las agregaciones de SC2.3 salen de la BD transaccional y la capacidad se duplica.
- **Sensitivity point:** número de instancias y retraso de replicación admisible.
- **Tradeoff:** si se añade una réplica de lectura, mejora Performance (SC2.3) y empeora Security (SC1.2, SC1.3) (T7).

| Escenario | Alt. A | Alt. B |
| --- | --- | --- |
| SC2.1 100 consultas/s: media ≤ 200 ms, p95 ≤ 500 ms | L ≈ 1 conexión activa con W = 10 ms (est.) | Igual |
| SC2.2 300 consultas/s durante 10 min: p95 ≤ 1 s | L ≈ 3 conexiones (est.); el cuello pasa a la CPU del servidor HTTP (a medir) | Carga repartida entre 2 instancias |
| SC2.3 Consulta costosa ≤ 2 s; resto ≤ +20 % | Vista materializada: lectura en ms; el refresco consume CPU y E/S (programarlo en horas valle) | La agregación corre en la réplica, aislada |
| SC2.4 1 h: CPU ≤ 70 %, memoria ≤ 80 % | Depende de un pool ≤ 20 y de ajustar `shared_buffers` y `work_mem` (medir) | Carga repartida |
| SC2.5 1.000 consultas/s durante 5 min | El limitador responde 429 al exceso y la cola es ≲ 1 s de tráfico: recuperación en segundos (est.) | Igual, con capacidad ×2 |

### 3.3 QA3 – Reliability (Fault tolerance) · Módulo de suscripciones

Decisiones implicadas: D1, D2, D3, D4, D6.

**A. Cola duradera con broker**

- **Descripción:** cola durable entre `ControladorHTTP` y `ModuloSuscripciones` (p. ej. RabbitMQ), con mensajes persistentes, publisher confirms y ack manual tras el commit \[8\]. El controlador responde 202.
- **Riesgo:** en la práctica 1 la llamada es síncrona (ADR-001 descartó el broker): con el módulo caído, la solicitud falla y no se guarda (Reliability). El broker es un componente nuevo y un punto único de fallo si no se agrupa en clúster, y obliga a un ADR que revise ADR-001.
- **No riesgo:** colas durables, mensajes persistentes y confirmaciones son prácticas estándar para no perder mensajes \[8\].
- **Sensitivity point:** durabilidad en disco, partición por suscriptor y tamaño del lote.
- **Tradeoff:** si se añade una cola duradera, mejora Reliability (SC3.1) y empeora Performance: la respuesta pasa a «recibida» y el estado se aplica después (T1).

**B. Tabla de pendientes en PostgreSQL (outbox)**

- **Descripción:** `ControladorHTTP` inserta la solicitud en `solicitud_pendiente` (id único, tipo, suscriptor, estado, fecha) y responde 202. Un worker de `ModuloSuscripciones` la procesa con `SELECT … FOR UPDATE SKIP LOCKED` \[7\].
- **Riesgo:** ADR-005 no define transacciones ni idempotencia, y el cobro de Stripe queda fuera de la transacción de BD: un fallo a mitad deja estados a medias (Reliability). La BD sigue siendo punto único de fallo.
- **No riesgo:** no hay infraestructura nueva; `SKIP LOCKED` permite varios workers sin doble procesado \[7\]; SC3.2 exige solo 0,33 solicitudes/s.
- **Sensitivity point:** intervalo de sondeo (≈ 1 s), número de workers e índice (estado, fecha).
- **Tradeoff:** si el orden por suscriptor es estricto, mejora Reliability (SC3.5) y empeora Performance (SC3.2, SC3.4): 1.000 solicitudes × 1 s tardan ≈ 17 min con 1 worker y ≈ 4 min con 4 particionados (T5). Si la transacción abarca el cobro, mejora Reliability (SC3.3) y empeora Performance por bloqueos de ≈ 1 s (T6).

| Escenario | Alt. A | Alt. B |
| --- | --- | --- |
| SC3.1 Alta o baja con módulo caído: 0 pérdidas | Publicación con confirmación en cola durable \[8\] | INSERT previo a responder, ≈ ms (est.) |
| SC3.2 30 min caído, 100 pendientes en ≤ 5 min | 100 × ≤ 1 s = 100 s frente a 300 s (est.) | Igual |
| SC3.3 Fallo a mitad: 0 perdidas, 0 inconsistentes | Ack tras el commit y reentrega idempotente; Stripe con `Idempotency-Key` \[3\], cuyas claves pueden purgarse a las 24 h, así que se guarda también un id único local | Cambio de estado y marca PROCESADA en una transacción; id único local; cobro fuera de la transacción con estado PAGO\_PENDIENTE |
| SC3.4 24 h caído, 1.000 solicitudes | Colas en disco; 1.000 × 1 s ≈ 17 min con 1 consumidor y ≈ 4 min con 4 (est.) | Filas en disco; mismo cálculo |
| SC3.5 Alta y baja del mismo usuario | FIFO por suscriptor: una partición por hash del id | `ORDER BY` fecha por suscriptor y un worker por partición |

Si se cae todo el servidor y no solo `ModuloSuscripciones`, ninguna alternativa recibe solicitudes (riesgo R3, resuelto con 2 instancias). SC3.5 deja el orden sin definir; aquí se asume FIFO por suscriptor y se propone fijarlo en el paso 7.

## 4. Análisis de trade-offs

| ID | Tradeoff | Escenarios | Decisión propuesta |
| --- | --- | --- | --- |
| T1 | Si se añade un almacén duradero de pendientes, mejora Reliability y empeora Performance: +1 INSERT de ≈ ms (est.) y estado aplicado de forma eventual. | SC3.1-SC3.5 / SC2.1 | Alt. B (outbox) y respuesta 202 |
| T2 | Si el limitador es bajo, mejora Performance y empeora Reliability: a 1.000 consultas/s con 300 admitidas se rechaza ≈ 70 %, también altas y bajas si no tienen clase prioritaria. | SC2.5 / SC3.1 | Altas y bajas van directas a la tabla de pendientes |
| T3 | Si el bloqueo por fallos de autenticación es por usuario, mejora Security y empeora Reliability: 5 fallos en 1 min detienen las altas. | SC1.4 / SC3.1-SC3.5 | Bloqueo por IP (15 min) y BD accesible solo desde el servidor |
| T4 | Si hay un rol y un pool por repositorio, mejora Security y empeora Performance (recursos): 10-20 conexiones de las 100 disponibles \[4\]. | SC1.3 / SC2.4 | Alt. A de QA1 |
| T5 | Si el orden por suscriptor es estricto, mejora Reliability y empeora Performance: ≈ 17 min con 1 worker frente a ≈ 4 min con 4 particionados (est.). | SC3.5 / SC3.2, SC3.4 | Particionar por hash del id |
| T6 | Si la transacción abarca el cobro, mejora Reliability y empeora Performance por bloqueos de ≈ 1 s. | SC3.3 / SC2.1, SC2.2 | Transacción corta, PAGO\_PENDIENTE, `Idempotency-Key` \[3\] e id local |
| T7 | Si se añade una réplica de lectura, mejora Performance y empeora Security: un rol de replicación y un servidor más con credenciales. | SC2.3 / SC1.2, SC1.3 | Aplazar; activarla solo si SC2.3 falla en la medición |

## 5. Resumen de riesgos

| ID | Riesgo | Escenarios | Gravedad | Mitigación |
| --- | --- | --- | --- | --- |
| R1 | BD sin credenciales, privilegios, política de claves ni bloqueo | SC1.1-SC1.5 | M | Un rol por repositorio, `pg_hba.conf` restringido y bloqueo por IP (T3, T4) |
| R2 | BD única sin índices, pool ni aislamiento de la carga analítica | SC2.1-SC2.4 | M | Índices, pool de 10-20 conexiones y vistas materializadas (T7) |
| R3 | Servidor único sin limitación de carga: saturación a 1.000 consultas/s o caída total | SC2.2, SC2.5, SC3.4 | H | Limitador con clase prioritaria (T2) y 2 instancias tras un balanceador |
| R4 | Comunicación síncrona sin almacén de pendientes: con el módulo caído se pierden altas y bajas | SC3.1, SC3.2, SC3.4, SC3.5 | H | Tabla de pendientes con worker (T1) y un ADR que revise ADR-001 |
| R5 | Alta y baja sin transacciones, idempotencia ni orden definido, con el cobro fuera de la transacción | SC3.3, SC3.5 | H | Transacción corta, id único local, `Idempotency-Key` y FIFO por suscriptor (T5, T6) |

Temas de riesgo: la seguridad de la BD no está diseñada (R1); un servidor y una BD son cuello de botella y punto único de fallo (R2, R3); y ADR-001 choca con QA3 (R4, R5), que es el cambio de mayor impacto para el paso 9.

## 6. Propuesta para el paso 7

| QA | Aceptar (verde) | Rechazar (rojo) | Motivo y escenarios a ajustar |
| --- | --- | --- | --- |
| QA1 | Alt. A | Alt. B | Mejor aislamiento por 10-20 conexiones (T4). Reformular SC1.4 (bloqueo por IP) y SC1.5 (`credcheck` o gestor de secretos). |
| QA2 | Alt. A | Alt. B (aplazada) | La B añade superficie de seguridad (T7). Reabrir si SC2.3 o SC2.4 fallan en la medición. |
| QA3 | Alt. B | Alt. A (aplazada) | Sin infraestructura nueva y sobre la misma BD. Definir FIFO en SC3.5. |

Cambios previstos para el paso 9: roles de BD por repositorio; limitador en `ControladorHTTP`; `solicitud_pendiente` con worker; segunda instancia del servidor tras un balanceador.

## 7. Uso de IA generativa (completar)

- **Modelo:** Claude Sonnet 5.5 (Anthropic), claude.ai. Configuración: \[completar\]. Prompts y respuestas: \[anexar\].
- **Autorización:** el enunciado limita la IA a generar o evaluar escenarios, no ambas; aquí se usó en las dos con autorización del profesor: \[adjuntar evidencia\].
- **Verificación:** datos técnicos contrastados con \[1\]-\[9\]; las cifras (est.) están por verificar.

## 8. Referencias

&#91;1\] PostgreSQL Global Development Group. *passwordcheck — verify password strength*. https://www.postgresql.org/docs/18/passwordcheck.html

&#91;2\] HexaCluster. *credcheck* (extensión de PostgreSQL) y anuncio de la v2.0.0. https://github.com/HexaCluster/credcheck · https://www.postgresql.org/about/news/credcheck-v200-released-2654

&#91;3\] Stripe. *Idempotent requests*. https://docs.stripe.com/api/idempotent\_requests

&#91;4\] PostgreSQL Global Development Group. *Connections and Authentication* (`max_connections`). https://www.postgresql.org/docs/current/runtime-config-connection.html

&#91;5\] PostgreSQL Global Development Group. *pgbench*. https://www.postgresql.org/docs/current/pgbench.html

&#91;6\] PostgreSQL Global Development Group. *The pg\_hba.conf File*. https://www.postgresql.org/docs/current/auth-pg-hba-conf.html

&#91;7\] PostgreSQL Global Development Group. *SELECT — The Locking Clause* (`SKIP LOCKED`). https://www.postgresql.org/docs/current/sql-select.html

&#91;8\] Broadcom. *RabbitMQ Reliability Guide*. https://www.rabbitmq.com/docs/reliability

&#91;9\] NGINX. *Module ngx\_http\_limit\_req\_module*. https://nginx.org/en/docs/http/ngx\_http\_limit\_req\_module.html

&#91;10\] Kazman, R., Klein, M. y Clements, P. (2000). *ATAM: Method for Architecture Evaluation* (CMU/SEI-2000-TR-004). Software Engineering Institute.

&#91;11\] Bass, L., Clements, P. y Kazman, R. (2021). *Software Architecture in Practice* (4.ª ed.). Addison-Wesley.

&#91;12\] ISO/IEC (2023). *ISO/IEC 25010:2023 Systems and software engineering — Product quality model*.

&#91;13\] Little, J. D. C. (1961). A proof for the queuing formula: L = λW. *Operations Research*, 9(3), 383-387.

&#91;14\] PostgreSQL Global Development Group. *Materialized Views*. https://www.postgresql.org/docs/current/rules-materializedviews.html

&#91;15\] PostgreSQL Global Development Group. *High Availability, Load Balancing, and Replication*. https://www.postgresql.org/docs/current/warm-standby.html
