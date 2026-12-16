# QA1 - Security (Integrity): base de datos

| ID | Escenario | Decisión |
| :--- | :--- | :--- |
| **SC1.1** | Una entidad con permiso modifica datos en condiciones normales. Verificación $\le 100\text{ ms}$ y $100\%$ de operaciones legítimas aceptadas. | Rechazado |
| **SC1.2** | Una entidad sin credenciales intenta modificar datos. $0$ registros modificados y $100\%$ de rechazos. | Rechazado |
| **SC1.3** | Una entidad autenticada sin permiso de modificación intenta modificar datos. $0$ registros modificados y $100\%$ de rechazos. | Aceptado |
| **SC1.4** | Desde un origen distinto del servidor de aplicación se realizan $5$ intentos consecutivos con clave incorrecta en $1\text{ min}$. Se bloquea ese origen $15\text{ min}$, sin bloquear el rol de la aplicación; $0$ accesos con éxito y $0$ registros modificados. | Aceptado |
| **SC1.5** | Se intenta establecer para un rol de la base de datos una clave de menos de $12$ caracteres. Se rechaza el $100\%$ de las claves que incumplen la política. | Aceptado |

*Tabla 1: Selección de escenarios de QA1.*

* **SC1.1, rechazado:** describe el funcionamiento normal y no expone ningún riesgo de integridad. La verificación de privilegios cuesta pocos milisegundos en ambas alternativas, muy por debajo del límite.
* **SC1.2, rechazado:** PostgreSQL ya lo cumple si no hay reglas `trust` (no-riesgo del paso 6). Queda como restricción de configuración; SC1.4 prueba los accesos sin credenciales válidas.
* **SC1.3, aceptado:** comprueba el mínimo privilegio por repositorio y distingue la alternativa A de la B, que depende de ejecutar siempre `SET LOCAL ROLE` (T4).
* **SC1.4, aceptado:** se bloquea el origen y no el usuario, para que un ataque no detenga las altas y bajas (T3). Queda un riesgo residual: con `pg_hba.conf` restringido al servidor, los demás orígenes ya se rechazan, y un atacante que controle el servidor usaría su mismo origen.
* **SC1.5, aceptado:** responde a la clave segura que pidió el cliente. Exige revisar el mecanismo, porque `passwordcheck` no controla la longitud de claves preencriptadas.

---

# QA2 - Performance efficiency (Time behaviour): base de datos

| ID | Escenario | Decisión |
| :--- | :--- | :--- |
| **SC2.1** | $100\text{ consultas/s}$ en operación normal. Latencia media $\le 200\text{ ms}$ y percentil 95 $\le 500\text{ ms}$. | Aceptado |
| **SC2.2** | $300\text{ consultas/s}$ durante $10\text{ min}$. Percentil 95 $\le 1\text{ s}$ y $0\%$ de consultas rechazadas o con error por saturación. | Aceptado |
| **SC2.3** | Consulta costosa con agregación sobre gran volumen de datos. Finaliza en $\le 2\text{ s}$ y la latencia media del resto aumenta $\le 20\%$. | Rechazado |
| **SC2.4** | Carga de referencia, incluidas las consultas con agregaciones, durante $1\text{ h}$. CPU media $\le 70\%$ y memoria $\le 80\%$, sin crecimiento sostenido. | Aceptado |
| **SC2.5** | $1.000\text{ consultas/s}$ durante $5\text{ min}$. $0$ caídas, respuesta o rechazo controlado y latencia media $\le 200\text{ ms}$ en $\le 60\text{ s}$ tras volver a la carga de referencia. | Aceptado |

*Tabla 2: Selección de escenarios de QA2.*

* **SC2.1, aceptado:** es la línea base de rendimiento contra la que se miden los demás escenarios de carga.
* **SC2.2, aceptado:** representa un pico de tres veces la carga esperada y pone a prueba el *pool*, los índices y el umbral del limitador.
* **SC2.3, rechazado:** no define el volumen de datos ni la consulta, por lo que no permite comparar resultados. Las agregaciones pasan a medirse dentro de SC2.4.
* **SC2.4, aceptado:** cubre el consumo de recursos que menciona el requisito. Su incumplimiento sería la señal para reconsiderar la réplica de lectura (T7).
* **SC2.5, aceptado:** evalúa la saturación que el cliente quiere evitar y el *trade-off* T2: el limitador no debe descartar altas ni bajas.

---

# QA3 - Reliability (Fault tolerance): módulo de suscripciones

| ID | Escenario | Decisión |
| :--- | :--- | :--- |
| **SC3.1** | Un usuario solicita un alta o una baja con el módulo caído. La solicitud queda pendiente hasta su restablecimiento: $0$ pérdidas (retención del $100\%$). | Aceptado |
| **SC3.2** | Tras $30\text{ min}$ de caída con $100$ solicitudes recibidas, se procesa el $100\%$ en $\le 5\text{ min}$ desde el restablecimiento. | Aceptado |
| **SC3.3** | El módulo falla mientras procesa un alta o una baja. La solicitud vuelve a pendiente y se procesa al restablecerse: $0$ pérdidas y $0$ en estado inconsistente. | Aceptado |
| **SC3.4** | Tras $24\text{ h}$ de caída con $1.000$ solicitudes, se conservan y procesan todas ($0$ pérdidas). | Rechazado |
| **SC3.5** | Un usuario pide un alta y después una baja con el módulo caído. Al restablecerse se procesa el $100\%$, sin pérdidas y en orden de recepción (FIFO por suscriptor). | Aceptado |

*Tabla 3: Selección de escenarios de QA3.*

* **SC3.1, aceptado:** es el núcleo del requisito, cubre altas y bajas y obliga a persistir la solicitud antes de responder (T1).
* **SC3.2, aceptado:** conservar las solicitudes no basta si no se procesan. Añade un plazo medible que condiciona el número de *workers* (T5).
* **SC3.3, aceptado:** es el caso más difícil, con transacciones, idempotencia y cobro externo (T6). El identificador local evita depender de claves de Stripe que pueden purgarse a las $24\text{ h}$.
* **SC3.4, rechazado:** no fija un plazo de procesamiento. La retención ya se comprueba en SC3.1 y la recuperación en SC3.2; $1.000$ solicitudes no plantean una decisión arquitectónica nueva.
* **SC3.5, aceptado:** se define el orden que faltaba. Su importancia sube de M a H porque procesar la baja antes que el alta podría dejar suscrito, y cobrar, a quien pidió darse de baja.