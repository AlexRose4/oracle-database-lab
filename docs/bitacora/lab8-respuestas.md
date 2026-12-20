# Laboratorio 8 · Respuestas · E013

## Parte B · C01 · La sesión bloqueadora

1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

En el diagnóstico se identificó la sesión 214 como bloqueadora de las sesiones 44, 58 y 215. Estaba en estado `INACTIVE` y llevaba 15 segundos sin actividad, pero mantenía una transacción abierta. Las tres sesiones esperaban por el evento `enq: TX - row lock contention`, porque necesitaban acceder a una fila bloqueada. Esto demuestra que una sesión inactiva puede seguir reteniendo bloqueos mientras no confirme o revierta su transacción.

Evidencia: `C01_diagnosticar.txt`.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Aumentar el aislamiento no solucionaría el problema, porque la transacción seguiría abierta y conservaría sus bloqueos. Reiniciar Oracle sería una medida desproporcionada, ya que afectaría al resto de sesiones. En el laboratorio se terminó la sesión bloqueadora y se configuró `MAX_IDLE_BLOCKER_TIME = 5`, para limitar a cinco minutos el tiempo que una sesión inactiva puede bloquear a otras. La validación terminó sin sesiones esperando y con el saldo correcto de 1.015.

Evidencias: `C01_validar.txt` y `C01_observar.txt`.

## Parte B · C02 · El interbloqueo (ORA-00060)

1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

En el diagnóstico aparecieron dos sesiones, la 231 y la 44, que estaban bloqueándose mutuamente. La sesión 231 tenía un bloqueo exclusivo `X` sobre un recurso TX que necesitaba la sesión 44. Al mismo tiempo, la sesión 44 mantenía otro bloqueo exclusivo que necesitaba la 231. Esto generó una espera circular que ninguna podía resolver por sí sola, por lo que Oracle detectó el interbloqueo y devolvió `ORA-00060`.

Las dos filas del grafo fueron:

```
TX-00030013-000004E1-CE55E246-00000000  process 87 session 231 holds X / process 90 session 44 waits X
TX-0006001A-000004AD-CE55E246-00000000  process 90 session 44 holds X / process 87 session 231 waits X
```

Evidencia: `C02_diagnosticar.txt`.

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshizo la sentencia seleccionada como víctima del interbloqueo, pero no necesariamente toda la transacción. Esto permite romper la espera circular, aunque la aplicación debe gestionar el error y decidir qué hacer con la operación. Para solucionarlo, se estableció un orden fijo al bloquear las cuentas utilizando `FOR UPDATE` con una ordenación común. De esta manera, ambas sesiones solicitan los recursos en el mismo orden y se evita el ciclo. La validación terminó con dos transferencias correctas y saldos de 1.010 y 990 para las cuentas 201 y 202.

Evidencias: `C02_observar.txt` y `C02_validar.txt`.

## Parte B · C03 · La clave ajena sin índice

1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

En el diagnóstico se observó que la sesión 44, correspondiente a la operación de bajas, estaba esperando a la sesión 206, identificada como `cafeteria`. El evento registrado era `enq: TX - row lock contention`, con una petición de bloqueo `S(4)`. Aunque la operación intentaba borrar una cuenta de la tabla padre, `ROW_WAIT_OBJ#` apuntaba a la tabla `MOVIMIENTO`. El motivo era que la clave foránea `FK_MOV_CUENTA`, sobre `MOVIMIENTO(ID_CUENTA)`, no tenía un índice de apoyo.

Evidencias: `C03_entender.txt` y `C03_diagnosticar.txt`.

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes de crear el índice, el `DELETE` permanecía bloqueado y en la evidencia se observó una espera de al menos 4 segundos. No se registró el tiempo total de ejecución porque la sentencia todavía estaba esperando. Después de crear el índice, el borrado se completó prácticamente al instante, con un tiempo registrado de `00:00:00.00`. Se utilizó `CREATE INDEX ... ONLINE` para reducir las interrupciones sobre las operaciones concurrentes de la tabla, aunque esta opción también puede necesitar esperar a que finalicen determinadas transacciones.

Evidencia: `C03_validar.txt`.

## Parte B · C04 · La actualización perdida

1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

En la prueba se partió de un saldo inicial de 1.000 y se realizaron tres ingresos simultáneos de 100. El saldo esperado era 1.300, pero inicialmente se obtuvo 1.100. Esto ocurrió porque varias sesiones leyeron el mismo saldo anterior y después escribieron el resultado calculado, sobrescribiendo los cambios realizados por otras sesiones.

La secuencia que explica el problema es:

- Sesión 1: lee 1.000 y calcula 1.100.
- Sesión 2: lee 1.000 y calcula 1.100.
- Sesión 3: lee 1.000 y calcula 1.100.
- Las sesiones escriben 1.100, por lo que se pierden dos ingresos.

Evidencia: `C04_entender.txt`.

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

`SELECT ... FOR UPDATE` bloquea la fila antes de leerla y evita que otra sesión la modifique mientras se realiza la operación, aunque puede aumentar las esperas. El `UPDATE` atómico modifica directamente el saldo, por ejemplo con `saldo = saldo + 100`, evitando trabajar con valores antiguos. Por su parte, el control optimista utiliza una versión del registro para detectar si otra sesión lo ha cambiado; reduce el tiempo que se mantienen bloqueos, pero obliga a comprobar conflictos y repetir operaciones cuando sea necesario. Tras corregir el problema, la validación mostró un saldo de 1.300 y cero errores.

Evidencia: `C04_validar.txt`.

## Parte B · C09 · ORA-00054 y la cola de pagos

1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

El diagnóstico identificó la sesión 206, con `MODULE = L8-C09` y `ACTION = cobros`, que mantenía un bloqueo `RX(3)` sobre la tabla `PAGO_PENDIENTE`. La sesión estaba en estado `INACTIVE` y llevaba 4 segundos sin actividad. Inicialmente, `DDL_LOCK_TIMEOUT` tenía el valor 0, por lo que el `ALTER TABLE` no esperaba a que se liberase el bloqueo y devolvía directamente el error `ORA-00054`.

Evidencia: `C09_diagnosticar.txt`.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

Utilizando `SKIP LOCKED`, el segundo cobrador obtuvo los pagos 3, 4, 5 y 6, con importes de 30, 40, 50 y 60, sin quedarse esperando por las filas ocupadas por el primer trabajador. Posteriormente, al configurar `DDL_LOCK_TIMEOUT = 60`, el `ALTER TABLE` consiguió ejecutarse tras esperar 5,16 segundos. `NOWAIT` intenta obtener el bloqueo inmediatamente y falla si no puede; `WAIT n` permite esperar un número determinado de segundos; y `SKIP LOCKED` omite las filas bloqueadas para poder continuar con las disponibles.

Evidencias: `C09_solucionar.txt` y `C09_validar.txt`.

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes de corregir el procedimiento, las cuentas 501, 502 y 503 terminaban con saldos de 1.000, 1.000 y 0, respectivamente, porque el `ROLLBACK` deshacía toda la operación cuando fallaba la comisión. Después del arreglo, los saldos fueron 900, 1.100 y 0, quedando una comisión pendiente. `ROLLBACK TO SAVEPOINT` permite deshacer únicamente los cambios posteriores al punto de guardado, manteniendo los anteriores. La transacción sigue abierta hasta ejecutar un `COMMIT` o un `ROLLBACK` completo.

Evidencias: `C13_entender.txt` y `C13_validar.txt`.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

En el diagnóstico, la sesión S2, con SID 214, ya estaba esperando por la fila 502, bloqueada por la sesión 49. Después de ejecutar `ROLLBACK TO SAVEPOINT`, S2 continuó esperando, mientras que S3 pudo obtener esa misma fila. Esto demuestra que liberar un bloqueo no garantiza que una sesión que ya estaba esperando sea la primera en conseguirlo. La tabla mantenía un bloqueo TM de tipo `RX(3)`, incompatible con `LOCK TABLE ... IN SHARE MODE NOWAIT`, que devolvió `ORA-00054`, pero compatible con `ROW SHARE`.

Evidencia: `C13_diagnosticar.txt`.

## Parte B · C14 · Lectura consistente del cuadre

1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

En la prueba con `READ COMMITTED`, la diferencia del cuadre fue de 500, porque entre las dos consultas se confirmó una operación de ese importe. Esto ocurre porque cada sentencia consulta una versión consistente de los datos en un momento distinto. En cambio, con `SERIALIZABLE` y `READ ONLY`, la diferencia fue 0, ya que las consultas de una misma transacción utilizan la misma instantánea de los datos. Por tanto, aunque cada consulta sea consistente individualmente, el resultado puede cambiar dependiendo del aislamiento utilizado.

Evidencias: `C14_entender.txt` y `C14_validar.txt`.

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

Al intentar ejecutar un `UPDATE` dentro de una transacción `READ ONLY`, Oracle devolvió el error `ORA-01456`, porque este tipo de transacción no permite modificar los datos. Mantener una transacción de lectura abierta durante demasiado tiempo también tiene inconvenientes, ya que Oracle necesita conservar o reconstruir versiones anteriores de los registros utilizando el undo. Si esas versiones dejan de estar disponibles, puede producirse el error `ORA-01555`. Por eso conviene que estas operaciones duren únicamente lo necesario.

Evidencias: `C14_diagnosticar.txt` y `C14_validar.txt`.

## Parte C · C05 · ORA-01555

1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

En la prueba se utilizó el tablespace `UNDO_L8`, que tenía 10 MB y no permitía la autoextensión. El parámetro `UNDO_RETENTION` estaba configurado en 900 segundos y el informe falló aproximadamente a los 20,39 segundos, devolviendo `ORA-01555`. Al consultar `V$UNDOSTAT`, se observó `MAXQUERYLEN = 0` y `SSOLDERRCNT = 1`, lo que confirma que se había registrado un error de lectura consistente. El valor cero de `MAXQUERYLEN` no significa que el informe no se hubiera ejecutado, sino que esa duración no quedó reflejada en la estadística consultada.

Evidencias: `C05_entender.txt` y `C05_diagnosticar.txt`.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

El error lo sufre la sesión que ejecuta el informe, porque necesita consultar versiones anteriores de los registros que ya no están disponibles en el undo. Sin embargo, las sesiones que modifican continuamente los datos contribuyen al problema al generar nuevas versiones y favorecer la reutilización del espacio. `RETENTION GUARANTEE` permite proteger las versiones antiguas durante el periodo establecido, pero puede provocar que fallen nuevas operaciones de escritura cuando no queda espacio disponible. Tras ampliar el undo y configurar `UNDO_RETENTION = 1800`, el informe pudo procesar las 200.000 filas correctamente.

Evidencia: `C05_validar.txt`.

## Parte C · C06 · ORA-30036

1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

En la prueba se realizó una actualización masiva de 200.000 registros de la tabla `MOVIMIENTO`. Inicialmente, el tablespace `UNDO_L8` tenía 10 MB y la autoextensión desactivada, por lo que la operación falló con `ORA-30036` al quedarse sin espacio. Después de ampliar el fichero a 200 MB y activar `AUTOEXTEND`, la carga se completó correctamente y utilizó aproximadamente 44,1 MB de undo. Las evidencias guardadas no contienen el valor exacto de `V$TRANSACTION.USED_UBLK` para esa transacción, por lo que no se puede indicar un número de bloques comprobado. El valor `UNDOBLKS = 11904` registrado en `V$UNDOSTAT` corresponde al intervalo estadístico y no debe confundirse con los bloques utilizados exclusivamente por la carga.

Evidencias: `C06_diagnosticar.txt`, `C06_entender.txt` y `C06_validar.txt`.

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Si se divide la actualización en lotes y se hace `COMMIT` después de cada uno, se reduce la cantidad de undo que necesita mantener una única transacción. Sin embargo, se pierde la atomicidad de la operación completa, porque los lotes confirmados no se desharían automáticamente si uno posterior fallara. Esta solución sería aceptable en procesos que puedan reanudarse, donde cada lote sea independiente o exista algún mecanismo para controlar qué registros se han procesado. Si todas las modificaciones deben realizarse juntas o no realizarse, sería mejor mantener una única transacción.

Evidencia: `C06_validar.txt`.

## Parte C · C12 · Recuperación de la instancia

1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Después de provocar la caída con `SHUTDOWN ABORT` y volver a iniciar Oracle, se comprobó que la cuenta 1 tenía un saldo de 1.111, mientras que la cuenta 2 conservaba su saldo de 1.000. Esto ocurrió porque la modificación de la primera cuenta se había confirmado mediante `COMMIT`, pero la segunda seguía pendiente. Durante la recuperación, Oracle conservó los cambios confirmados y deshizo los que no habían terminado correctamente.

En el *alert log* se registraron estas líneas:

```
10:35:42 *** 2026-12-20T10:35:42.543095+00:00
Crash Recovery excluding pdb 2 which was cleanly closed.
10:35:43 Started redo application at
10:35:43 Completed redo application of 59.28MB
10:35:43 Completed crash recovery at
```

Evidencias: `C12_solucionar.txt` y `C12_validar.txt`.

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El proceso de *roll forward* utiliza la información del redo para volver a aplicar los cambios registrados antes de la caída, incluyendo los que todavía no estaban confirmados. Después, el *rollback* utiliza el undo para deshacer las transacciones que quedaron pendientes, manteniendo únicamente los cambios confirmados. En este ejercicio no fue necesario restaurar ninguna copia de seguridad porque los archivos de la base de datos seguían disponibles y Oracle pudo recuperar automáticamente un estado consistente utilizando redo y undo.

Evidencia: `C12_solucionar.txt`.

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

En la prueba se anotó el SCN `7094314` antes de eliminar los movimientos de la cuenta 77. Inicialmente había 20 registros y, después de ejecutar el `DELETE`, quedaron 0. Utilizando `AS OF SCN` se pudieron consultar los datos anteriores al borrado y recuperar los 20 movimientos correctamente. Esta recuperación es posible mientras Oracle conserve las versiones necesarias en el undo. El parámetro `UNDO_RETENTION` estaba configurado en 900 segundos, aunque ese tiempo no garantiza la disponibilidad de los datos si el espacio se reutiliza antes.

Evidencias: `C15_provocar.txt` y `C15_validar.txt`.

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Al insertar 20.000 filas en una tabla temporal con `TEMP_UNDO_ENABLED = FALSE`, se generaron 124.776 bytes de redo. Al activar `TEMP_UNDO_ENABLED = TRUE`, el redo se redujo a 280 bytes, demostrando la ventaja de utilizar undo temporal para estas operaciones. Después de cambiar el tablespace activo a `UNDO_L8B`, los 10 segmentos del antiguo `UNDOTBS1` aparecieron en estado `OFFLINE`, mientras que los 10 segmentos del nuevo estaban `ONLINE`. En esta prueba no quedaron segmentos en estado `PENDING OFFLINE`.

Evidencias: `C15_diagnosticar.txt` y `C15_validar.txt`.

## Parte D · Incidente 1 · INC-807

- Síntoma (con números):

  Al intentar ampliar la columna `ESTADO` de la tabla `U8.PAGO_PENDIENTE` a `VARCHAR2(15)`, la operación fallaba con `ORA-00054`. La columna seguía teniendo una longitud de 10 caracteres y había una sesión que mantenía bloqueada la tabla.

- Pasos del PB-8 seguidos (herramientas y vistas):

  Primero se reprodujo el incidente y se comprobó el fallo con `incidente8 INC-807 verificar`. Después se utilizaron `t8 locks PAGO_PENDIENTE` y una consulta a `V$SESSION` para identificar la sesión que mantenía el bloqueo. Se encontró el SID 226, SERIAL# 19982, módulo `INC-807`, en estado `INACTIVE` durante 140 segundos.

- Causa raíz:

  Una sesión había dejado una transacción abierta y mantenía un bloqueo `TM RX(3)` sobre `PAGO_PENDIENTE`. Aunque estaba inactiva, ese bloqueo impedía ejecutar el cambio de estructura de la tabla.

- Arreglo aplicado (órdenes exactas) y por qué ese:

  Se finalizó la sesión bloqueadora con `ALTER SYSTEM KILL SESSION '226,19982' IMMEDIATE`. Después se ejecutaron `ALTER SESSION SET DDL_LOCK_TIMEOUT = 60` y `ALTER TABLE u8.pago_pendiente MODIFY (estado VARCHAR2(15))`. Esta solución permitió liberar el bloqueo y completar el mantenimiento sin reiniciar la base de datos.

- Verificación (archivo de evidencia con todo OK):

  Después de ejecutar `incidente8 INC-807 verificar`, las comprobaciones terminaron correctamente. La columna pasó a tener una longitud de 15 caracteres y el número de sesiones que bloqueaban la tabla fue 0.

  Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261220T104202Z_INC-807_verificar.txt`.

- Prevención (qué evitaría que se repita) y qué precio aceptas:

  Para prevenirlo, convendría controlar que las aplicaciones no mantengan transacciones abiertas innecesariamente y programar los cambios de estructura en periodos de menor actividad. También sería recomendable revisar las sesiones antes del mantenimiento. El inconveniente es que estas medidas requieren coordinación y, en ocasiones, aceptar esperas o interrupciones breves del servicio.

## Parte D · Incidente 2 · INC-805

- Síntoma (con números):

  Al ejecutar una actualización masiva sobre la tabla `MOVIMIENTO`, Oracle devolvió el error `ORA-30036`, porque no había suficiente espacio disponible en el undo. El tablespace `UNDO_L8` tenía inicialmente 10 MB y la autoextensión desactivada, por lo que la operación no podía completarse.

- Pasos del PB-8 seguidos (herramientas y vistas):

  Primero se reprodujo el incidente mediante `incidente8 INC-805 romper` y se comprobó el fallo con `incidente8 INC-805 verificar`. Después se consultó el estado del undo utilizando `t8 undo` y `t8 parametros`. Estas comprobaciones permitieron identificar el tamaño del tablespace y confirmar que no podía crecer automáticamente.

- Causa raíz:

  El problema se debía a que el tablespace de undo tenía un tamaño fijo de 10 MB, insuficiente para almacenar la información necesaria durante la actualización masiva. Al tener `AUTOEXTENSIBLE = NO`, Oracle no podía ampliar el fichero y terminaba la operación con `ORA-30036`.

- Arreglo aplicado (órdenes exactas) y por qué ese:

  Se ejecutó `bash scripts/t8/8.5/C06_ora30036/solucionar.sh`, que amplió el fichero de undo mediante las órdenes `ALTER DATABASE DATAFILE ... RESIZE 200M` y `ALTER DATABASE DATAFILE ... AUTOEXTEND ON NEXT 50M MAXSIZE 2G`. Se aplicó esta solución para disponer de espacio suficiente sin dividir la actualización en varias transacciones.

- Verificación (archivo de evidencia con todo OK):

  Después de aplicar la corrección, se ejecutó `incidente8 INC-805 verificar`. La carga masiva terminó correctamente y Oracle confirmó que el undo podía crecer automáticamente, con `AUTOEXTENSIBLE = YES`.

  Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261220T104128Z_INC-805_verificar.txt`.

- Prevención (qué evitaría que se repita) y qué precio aceptas:

  Para evitar que vuelva a ocurrir, sería recomendable revisar periódicamente el espacio disponible en los tablespaces de undo y calcular las necesidades de las operaciones masivas antes de ejecutarlas. Mantener la autoextensión activada con un límite controlado también ayudaría a prevenir el problema. El inconveniente es que se necesita reservar más espacio de almacenamiento y supervisar su crecimiento para evitar que afecte al resto de la base de datos.

## Parte E · Reflexión

1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El caso C01 se puede relacionar con aplicaciones de gestión como Odoo, donde varias operaciones pueden acceder a los mismos registros. Una sesión que deja una transacción abierta puede provocar que otras operaciones se queden esperando aunque la base de datos siga funcionando. Después de estudiar este caso, lo más adecuado sería comprobar las sesiones, los bloqueos y las transacciones pendientes antes de intentar reiniciar un servicio. También sería importante evitar que las aplicaciones mantengan transacciones abiertas más tiempo del necesario.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No se ha realizado ninguno de los casos opcionales C07, C08, C10 o C11. El trabajo se ha centrado en completar los once casos obligatorios y los dos incidentes personalizados, comprobando sus resultados y guardando las evidencias correspondientes.