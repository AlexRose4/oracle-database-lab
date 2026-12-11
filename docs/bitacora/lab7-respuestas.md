# Laboratorio 7 · Respuestas · E013

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento

1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

Con 1 sesión se obtienen 7,2 llamadas/s y un p95 de 152 ms. Con 2 sesiones se obtienen 14 llamadas/s y un p95 de 165 ms, mientras que con 8 sesiones se obtienen 13,7 llamadas/s y un p95 de 1.040,7 ms.
La configuración recomendada es de 2 sesiones, ya que proporciona un mayor rendimiento y reduce considerablemente el tiempo de respuesta respecto a 8 sesiones.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T095249Z_C01_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261210T095518Z_C01_validar.txt

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

El evento que predomina es resmgr:cpu quantum, con 243 muestras en espera, correspondientes al 75,9 %. Oracle Free dispone de 2 CPU y se obtiene un AAS de 7,9, lo que provoca que las sesiones tengan que esperar su turno para utilizar la CPU.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261210T095327Z_C01_diagnosticar.txt

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Con 1 sesión: N = 7,2 x 0,1362 = 0,98.
Con 2 sesiones: N = 14 x 0,1413 = 1,98.
Con 8 sesiones: N = 13,7 x 0,5754 = 7,88.
Los resultados obtenidos se aproximan al número de sesiones utilizadas en cada prueba, comprobando así la ley de Little.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261210T095548Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos

1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Con valores literales se obtienen 5.047 análisis completos y un tiempo total de 1.920 ms. Con variables de enlace se reducen a 28 análisis completos y 210 ms. Con CURSOR_SHARING = FORCE se obtienen 28 análisis completos y 270 ms. La mejor opción es utilizar variables de enlace, reduciendo el tiempo total un 89,06 % respecto a los literales.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T145417Z_C03_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T145523Z_C03_observar.txt

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

CURSOR_SHARING = FORCE es una solución temporal porque sustituye los valores literales por variables del sistema, pero no corrige el problema en la aplicación y puede afectar a la selectividad del optimizador.
En V$SQL se observan 2.207 SQL_ID distintos con la misma FORCE_MATCHING_SIGNATURE y 2.207 ejecuciones, lo que indica que las consultas tienen la misma estructura y utilizan diferentes valores literales. La solución definitiva consiste en utilizar variables de enlace en la aplicación.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T145338Z_C03_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T145523Z_C03_observar.txt

## Parte C · C04 · El informe que se desborda a TEMP

1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Antes de aplicar la solución, el informe tardaba 860 ms, escribía y leía 5.456 bloques en TEMP y realizaba una pasada (1 PASS). El disparador C04_LEGADO establecía la política de memoria en MANUAL y limitaba el área de ordenación a 1 MB.
Tras eliminar el disparador, el informe completo tarda 800 ms, no utiliza bloques de TEMP y la ordenación se realiza en memoria (OPTIMAL). El informe TOP 100 tarda 100 ms y tampoco utiliza TEMP.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T150240Z_C04_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T150307Z_C04_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T150735Z_C04_observar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

El TOP 100 necesita mantener únicamente las 100 filas mejor clasificadas durante la ordenación, reduciendo considerablemente la memoria necesaria. El informe completo debe ordenar un millón de filas, necesitando inicialmente 48 MB frente al límite de 1 MB establecido por el disparador.
Con la gestión automática de PGA, el informe completo también consigue ejecutarse en memoria. No obstante, el TOP 100 reduce el tiempo de ejecución a 100 ms frente a los 800 ms del informe completo.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T150240Z_C04_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T150735Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real

1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

El predicado que identifica el problema es filter(TO_NUMBER("CODIGO_POSTAL")=:B1).
La aplicación envía una variable de tipo NUMBER, mientras que la columna CODIGO_POSTAL es de tipo texto. Oracle realiza una conversión implícita sobre la columna, impidiendo el acceso mediante INDEX RANGE SCAN y provocando un recorrido completo de la tabla.
Al corregir el tipo de dato de la variable se recupera el uso del índice IX_T6_PED_CP.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T152159Z_C07_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T152238Z_C07_solucionar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

En V1 se obtienen 5.227 lecturas por búsqueda y un p95 de 50 ms. En V2 se reducen las lecturas a 95 y el p95 a 2 ms, consiguiendo una reducción del 98,18 % y del 96 %, respectivamente.
EXPLAIN PLAN no ejecuta la consulta ni conoce el tipo real de la variable utilizada por la aplicación. Mediante DBMS_XPLAN.DISPLAY_CURSOR se puede consultar el plan real e identificar la conversión implícita.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T152125Z_C07_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261210T152310Z_C07_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T152339Z_C07_observar.txt

## Parte D · C08 · E-Rows frente a A-Rows

1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

Antes de crear el grupo de columnas, el optimizador estima 3 clientes frente a los 56 reales. La primera diferencia significativa aparece en la línea 3 del plan, correspondiente a TABLE ACCESS BY INDEX ROWID BATCHED sobre CLIENTE.
Después de crear las estadísticas extendidas, la estimación aumenta a 50 clientes frente a los 56 reales. Se mantiene el mismo plan de ejecución y las 850 lecturas lógicas.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T153316Z_C08_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T153347Z_C08_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T153419Z_C08_validar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

El optimizador consideraba independientes las columnas CIUDAD y COMUNIDAD, multiplicando sus selectividades por separado. Sin embargo, ambas columnas están relacionadas, ya que cada ciudad pertenece a una única comunidad.
Mediante las estadísticas extendidas se tienen en cuenta las 2.000 combinaciones distintas de ambas columnas, mejorando la estimación de las filas.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T153246Z_C08_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261210T153450Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas

1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

Antes de actualizar las estadísticas, Oracle considera que la tabla CARRITO contiene 100 filas frente a las 200.100 reales, seleccionando NESTED LOOPS y realizando 212.373 lecturas lógicas.
Tras actualizar las estadísticas mediante DBMS_STATS.GATHER_TABLE_STATS, el optimizador utiliza HASH JOIN y reduce las lecturas lógicas a 5.907, consiguiendo una reducción del 97,22 %. Las estadísticas quedan actualizadas con STALE = NO.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T160950Z_C12_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261210T161016Z_C12_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T161055Z_C12_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T161131Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

La recogida automática de estadísticas está habilitada, pero se realiza durante las ventanas de mantenimiento. En este caso, la ventana comienza a las 22:00 y tiene una duración de cuatro horas, por lo que una carga realizada a las 03:00 queda fuera de ella.
El propio proceso de carga debe actualizar las estadísticas al finalizar mediante DBMS_STATS.GATHER_TABLE_STATS, evitando que el optimizador utilice información obsoleta en los informes posteriores.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261210T161157Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red

1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

Se establece PUBLISH = FALSE y se recogen las estadísticas pendientes, comprobándolas mediante DBA_TAB_PENDING_STATS.
Se prueban en una única sesión mediante OPTIMIZER_USE_PENDING_STATISTICS = TRUE y PLAN_TABLE, mejorando la estimación de 250.000 a 185.277 filas, coincidiendo con las reales.
Se publican mediante PUBLISH_PENDING_STATS y se comprueban en DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS.
Se consulta DBA_TAB_STATS_HISTORY, con una retención de 31 días, y se ejecuta RESTORE_TABLE_STATS, aunque el histograma continúa siendo FREQUENCY en ese momento.
Finalmente, se bloquean las estadísticas mediante LOCK_TABLE_STATS, comprobando STATTYPE_LOCKED = ALL en DBA_TAB_STATISTICS.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T161905Z_C13_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261210T162007Z_C13_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T162140Z_C13_validar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T162211Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

Se obtiene el error ORA-20005, indicando que las estadísticas del objeto están bloqueadas (STATTYPE = ALL).
Si es necesario recogerlas, se puede utilizar DBMS_STATS.GATHER_TABLE_STATS con FORCE => TRUE, o desbloquearlas previamente mediante UNLOCK_TABLE_STATS.
En la práctica se desbloquean las estadísticas, se recupera el estado inicial de los 135.277 pedidos modificados y se vuelven a recoger las estadísticas.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261210T162211Z_C13_observar.txt

## Parte E · C14 · El índice invisible

1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

Antes de crear el índice se realizan 5.266 lecturas lógicas por apertura del panel, con un tiempo de 16,2 ms. Tras crear el índice compuesto IX_T6_C14_PEND, las lecturas se reducen a 118 y el tiempo a 0,28 ms.
El índice se crea como INVISIBLE y se prueba en una única sesión mediante OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE. Una vez comprobado su funcionamiento, se restablece el parámetro y se publica el índice mediante ALTER INDEX VISIBLE.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T162839Z_C14_provocar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T163041Z_C14_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T163125Z_C14_validar.txt

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

Al modificar el canal de 20.000 pedidos, se generan 9.007 KB de redo sin mantener el índice, 10.403 KB con el índice INVISIBLE y 10.402 KB con el índice VISIBLE.
Estos resultados demuestran que un índice invisible tiene prácticamente el mismo coste de mantenimiento que uno visible. Aunque el optimizador no lo utiliza por defecto, Oracle continúa manteniéndolo durante las operaciones DML.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261210T163157Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM

1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

El SLI utilizado es la latencia P95 de las búsquedas y el SLO establece un tiempo inferior a 20 ms. Inicialmente se obtiene un p95 de 89,5 ms, incumpliendo el objetivo, y después de aplicar la solución se reduce a 1,17 ms.
Se utilizan las instantáneas AWR 58 y 59 para analizar la carga inicial (V1), y las instantáneas 60 y 61 para analizar la carga optimizada (V2). Al repetir la carga con 3 sesiones durante 120 segundos, las búsquedas aumentan de 4.550 a 28.914 y las lecturas por ejecución se reducen de 5.260 a 95.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T164151Z_C17_provocar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T165118Z_C17_entender.txt
- docs/bitacora/lab7/evidencia/casos/20261210T165508Z_C17_validar.txt
- docs/bitacora/lab7/evidencia/casos/C17_instantaneas_AWR_E013.txt

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

ASH identifica 3 muestras ON CPU asociadas al SQL_ID 0dbx7196jdajy. AWR registra 4.448 ejecuciones, 242,9 segundos acumulados y 5.260 lecturas por ejecución. ADDM identifica las sentencias SQL como principal problema, con un impacto del 85,71 %, y la limitación de CPU con un 20,52 %.
Estas herramientas permiten localizar y cuantificar el problema, pero la causa raíz se identifica al consultar el plan real, donde aparece TO_NUMBER sobre CODIGO_POSTAL.
El único cambio consiste en utilizar VARCHAR2 en lugar de NUMBER en el parámetro de búsqueda, recuperando el acceso mediante el índice IX_T6_PED_CP.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T165150Z_C17_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T165236Z_C17_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T165739Z_C17_observar.txt

## Parte F · C18 · SQL Plan Management

1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

El lunes se utiliza el plan 1767728868, con 194 lecturas por ejecución y un tiempo de 3,6 ms. El martes, tras eliminarse el histograma de ESTADO, se utiliza el plan 2571571058, aumentando las lecturas a 5.227 y el tiempo a 17,1 ms.
Mediante SQL Plan Management se recupera el plan del lunes desde las instantáneas AWR 66 y 67, reduciendo las lecturas a 188 y el tiempo a 9,5 ms, sin modificar las estadísticas del martes.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T223818Z_C18_provocar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T224030Z_C18_solucionar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T224122Z_C18_validar.txt

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

La evolución de planes compara el nuevo plan con el aceptado anteriormente. El nuevo plan no cumple el criterio de mejora, por lo que permanece como no aceptado y se conserva la línea base eficiente.
Queda pendiente corregir la preferencia METHOD_OPT de la tabla PEDIDO, recuperando el histograma de ESTADO y aplicando una política adecuada de recogida y validación de estadísticas. SPM protege el plan, pero no corrige la causa original del problema.

Evidencias:
- docs/bitacora/lab7/evidencia/casos/20261210T223930Z_C18_diagnosticar.txt
- docs/bitacora/lab7/evidencia/casos/20261210T224155Z_C18_observar.txt

## Parte G · Incidente 1 · INC-607

- **Síntoma (con números):**

El historial de pedidos del cliente 2261 presenta problemas de rendimiento. Durante la prueba realizada como SYS se obtienen 14 pedidos, con un tiempo de ejecución de 146,2 ms y 6.654 lecturas lógicas.

- **Playbook y pasos seguidos (herramientas y vistas):**

Se sigue el playbook PB-3 y el runbook RB-4. Se utiliza t6 spm lista inc607 para localizar la línea base fijada, V$SQL para identificar el SQL_ID 7xs9wx1ynqr39 y t6 plan para consultar el plan real. Las primeras búsquedas no devuelven resultados debido al vaciado de la caché de cursores, por lo que se reproduce la consulta.

- **Causa raíz:**

Existe una línea base SQL con FIXED = YES que obliga al optimizador a utilizar el plan 2571571058, realizando un TABLE ACCESS FULL sobre PEDIDO a pesar de disponer de un índice adecuado sobre ID_CLIENTE.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

Se elimina únicamente la línea base perjudicial, sin modificar los índices ni las estadísticas, mediante las siguientes órdenes:

    SET SERVEROUTPUT ON
    DECLARE
        n PLS_INTEGER;
    BEGIN
        n := DBMS_SPM.DROP_SQL_PLAN_BASELINE(
            sql_handle => 'SQL_68ec219200df8fe9',
            plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93'
        );
        DBMS_OUTPUT.PUT_LINE('Planes eliminados: ' || n);
    END;
    /

El resultado confirma la eliminación de un único plan.

- **Verificación (archivo de evidencia con todo OK):**

Se ejecuta incidente INC-607 verificar, obteniendo cuatro comprobaciones OK. La aplicación vuelve a utilizar el índice de ID_CLIENTE y se obtienen 360 lecturas lógicas de media en tres ejecuciones. La medición inicial se realizó como SYS, por lo que las condiciones de ambas mediciones no son exactamente iguales.

- **Prevención (qué evitaría que se repita):**

Comprobar el rendimiento de los planes antes de aceptarlos o fijarlos mediante SQL Plan Management. Utilizar la evolución de planes y revisar las líneas base fijadas para evitar mantener planes perjudiciales.

Evidencias:
- docs/bitacora/lab7/evidencia/incidentes/20261210T230439Z_INC-607_romper.txt
- docs/bitacora/lab7/evidencia/herramientas/20261210T230550Z_t6-spm.txt
- docs/bitacora/lab7/evidencia/herramientas/20261210T231319Z_t6-plan.txt
- docs/bitacora/lab7/evidencia/incidentes/20261210T231446Z_INC-607_verificar.txt

## Parte G · Incidente 2 · INC-608

- **Síntoma (con números):**

El informe de pedidos por estado presenta problemas de rendimiento tras el mantenimiento nocturno. Para el estado D, correspondiente a la semilla 13, el optimizador estima 250.000 filas frente a las 28.007 reales.

- **Playbook y pasos seguidos (herramientas y vistas):**

Se sigue el playbook PB-3 y el runbook RB-2. Mediante t6 estad PEDIDO se comprueban las estadísticas, los histogramas, el historial y las preferencias de recogida. Se consulta la distribución real de los pedidos y se realiza una verificación inicial, obteniendo tres comprobaciones con FALLO.

- **Causa raíz:**

La preferencia METHOD_OPT está configurada como FOR ALL COLUMNS SIZE 1, eliminando el histograma de ESTADO durante la recogida de estadísticas. El optimizador considera que los cuatro estados tienen una distribución uniforme, aunque realmente no es así.

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

Se modifica la preferencia de recogida para conservar el histograma de ESTADO y se actualizan las estadísticas mediante las siguientes órdenes:

    EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 254 ESTADO');

    EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO', no_invalidate => FALSE);

Se obtiene un histograma de tipo FREQUENCY y se corrige la configuración persistente sin modificar los índices.

- **Verificación (archivo de evidencia con todo OK):**

Se ejecuta incidente INC-608 verificar, obteniendo cuatro comprobaciones OK. La estimación pasa de 250.000 a 28.007 filas, coincidiendo con el número real. También se confirma que la próxima recogida conservará el histograma.

- **Prevención (qué evitaría que se repita):**

Mantener una preferencia METHOD_OPT adecuada para la distribución de los datos y comprobar los histogramas después de las recogidas de estadísticas. Probar las nuevas estadísticas antes de publicarlas cuando exista riesgo de regresión.

Evidencias:
- docs/bitacora/lab7/evidencia/incidentes/20261210T232956Z_INC-608_romper.txt
- docs/bitacora/lab7/evidencia/herramientas/20261210T233103Z_t6-estad.txt
- docs/bitacora/lab7/evidencia/incidentes/20261210T233226Z_INC-608_verificar.txt
- docs/bitacora/lab7/evidencia/incidentes/20261210T233359Z_INC-608_verificar.txt

## Parte G · Incidente 3 · INC-609

- **Síntoma (con números):**

Informe de ventas por cliente lento, con desbordamiento a TEMP según el ticket. PGA configurada en 512 MB, con 400 MB asignados y un acierto estimado del 100 % según el asesor.

- **Playbook y pasos seguidos (herramientas y vistas):**

    PB-4 y RB-1
    t6 memoria
    t6 sesiones
    DBA_TRIGGERS

- **Causa raíz:**

    Disparador: T6.TRG_SESION_APLICACION
    WORKAREA_SIZE_POLICY = MANUAL
    SORT_AREA_SIZE = 160 KB
    HASH_AREA_SIZE = 320 KB

- **Arreglo aplicado (órdenes exactas) y por qué ese:**

    ALTER TRIGGER T6.TRG_SESION_APLICACION DISABLE;

Cambio reversible, sin eliminar el disparador ni aumentar la PGA.

- **Verificación (archivo de evidencia con todo OK):**

    incidente INC-609 verificar

    Cuatro comprobaciones OK.
    WORKAREA_SIZE_POLICY = AUTO.
    Ejecuciones ONE PASS: 0.
    Ejecuciones MULTIPASS: 0.
    Sin disparadores de inicio de sesión activos que modifiquen la memoria de T6_APP.

- **Prevención (qué evitaría que se repita):**

Revisar las configuraciones heredadas y los disparadores de inicio de sesión antes de modificar la memoria global. Mantener la gestión automática de las áreas de trabajo.

Evidencias:
- docs/bitacora/lab7/evidencia/incidentes/20261211T103806Z_INC-609_romper.txt
- docs/bitacora/lab7/evidencia/herramientas/20261211T103934Z_t6-memoria.txt
- docs/bitacora/lab7/evidencia/herramientas/20261211T104019Z_t6-sesiones.txt
- docs/bitacora/lab7/evidencia/incidentes/20261211T104306Z_INC-609_verificar.txt

## Parte H · Reflexión

1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.

El caso que considero más interesante es el C17. Se ha tenido que sustituir NUMBER por VARCHAR2 en el parámetro de búsqueda. Gracias a esto, se ha conseguido una mejora, pasando de 89,5 ms a 1,17 ms y de 5.260 a 95 lecturas lógicas por ejecución, sin necesidad de crear nuevos índices ni aumentar los recursos de la base de datos. Me ha parecido un caso de gran interés, ya que se basa en identificar el problema real y darle una solución sin realizar cambios innecesarios.

Evidencia:
- docs/bitacora/lab7/evidencia/casos/20261210T165508Z_C17_validar.txt

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No realizado. Apartado opcional.
