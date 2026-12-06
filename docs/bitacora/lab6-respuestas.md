# Respuestas de comprobación - Lab 6 - E013

## Partes A-C. Rol operativo, parámetros y estados

### 1. Errores ORA del alert log

Se registraron 2 errores durante las últimas 24 horas, sin sesiones bloqueadas ni alertas pendientes. Este número no indica necesariamente una alarma, ya que hay que analizar la causa, frecuencia e impacto de los errores. La salida del turno no identifica la causa concreta de estos dos errores.

Evidencia: 20261205T134946Z_01-turno.script.log

### 2. Ventana de mantenimiento

La ventana del miércoles comienza a las 22:00 y tiene una duración de 4 horas. Las tareas automáticas habilitadas son la recopilación de estadísticas, Segment Advisor y SQL Tuning Advisor.

Evidencia: 20261205T135446Z_01-automatizacion.spool.log

### 3. Diferencia entre V$SPPARAMETER y V$PARAMETER

V$PARAMETER mostraba un valor de 200 para db_files, mientras que V$SPPARAMETER mostraba 250 tras utilizar SCOPE=SPFILE. Sin ejecutar RESET, el nuevo valor se habría aplicado en el siguiente arranque.

Evidencia: 20261205T140029Z_02-parametros.script.log

### 4. RESET de db_files frente a processes

RESET permite eliminar el valor establecido explícitamente en el SPFILE. En db_files era correcto porque inicialmente no tenía un valor propio. En processes no habría sido correcto porque tenía establecido un valor de 200.

En la línea 31 del PFILE generado desde el SPFILE aparece:

`*.processes=200`

Por tanto, habría que recuperar el valor anterior de processes en lugar de eliminarlo mediante RESET.

Evidencias:
- 20261205T140130Z_02-init_desde_spfile.ora
- 20261205T140029Z_02-parametros.script.log

### 5. Reinicio sin estado guardado

Se obtuvo el error ORA-01109 porque FREEPDB1 permanecía en estado MOUNTED. La instancia y la CDB estaban abiertas, pero la PDB no tenía guardado su estado de apertura.

Evidencia: 20261205T140709Z_02-estados-pdb.script.log

## Partes D-E. Servicios, sesiones y diccionario

### 6. Identificación de la sesión

La sesión tenía SID 62, SERIAL# 51204, SPID 3975 y el evento PL/SQL lock timer.

El módulo era matriculas, la acción cierre-periodo y el identificador del cliente ana.garcia@ucam.

MODULE, ACTION y CLIENT_IDENTIFIER permiten identificar qué parte de la aplicación realiza una operación y quién la está utilizando, algo que USERNAME por sí solo no permite conocer cuando se utiliza una cuenta compartida de aplicación.

Evidencia: 20261205T142501Z_03-sesiones.script.log

### 7. CANCEL SQL frente a KILL SESSION

Tras CANCEL SQL permanecía una transacción abierta. Después de KILL SESSION no quedaban sesiones de la prueba ni transacciones abiertas de esa sesión. El estudiante 101 quedó en estado ACTIVO al deshacerse la modificación no confirmada.

Evidencia: 20261205T142501Z_03-sesiones.script.log

### 8. Prefijo de usuarios comunes

El parámetro common_user_prefix tiene el valor C##, por lo que las cuentas comunes creadas por el usuario deben utilizar este prefijo en esta configuración.

Evidencia: 20261205T142207Z_03-cuenta-app.script.log

### 9. Las tres miradas del diccionario de datos

| Vista | C##OPS_RO ROOT | C##OPS_RO PDB | APP_ACADEMIA |
|---|---:|---:|---:|
| ALL_TABLES de ADMIN_ACADEMIA | 0 | 0 | 1 |
| DBA_USERS | 37 | 47 | ORA-00942 |
| CDB_USERS | 84 (37 + 47) | 47 | ORA-00942 |
| V$DATAFILE | 17 | 10 | ORA-00942 |

Los resultados varían dependiendo del contenedor desde el que se realiza la consulta y de los privilegios asignados al usuario. Desde ROOT se puede obtener información de diferentes contenedores, mientras que desde la PDB la información queda limitada a su ámbito.

Evidencia: 20261205T143034Z_04-tres-miradas.script.log

### 10. Lecturas lógicas y rendimiento

Se realizaron 53.676 lecturas lógicas en diez recorridos, aproximadamente 5.368 por recorrido. El DB time fue de 0,35 segundos y el DB CPU de 0,28 segundos. Aproximadamente el 80 % del tiempo correspondió al consumo de CPU, por lo que predominó el procesamiento frente a las esperas.

Evidencia: 20261205T144003Z_04-deltas.script.log

## Partes F-G. Espacio y acceso

### 11. Medidas del tablespace

TBS_ACADEMIA_HIST tenía 10 MB asignados, 3,9 MB libres y un máximo de 40 MB. Utilizaría la ocupación respecto al tamaño máximo para establecer alertas, con umbrales del 80 % y 95 %, sin dejar de controlar el espacio libre actualmente asignado.

Evidencia: 20261205T144525Z_05-almacenamiento.script.log

### 12. Cuotas de almacenamiento

La inserción inicial se ejecutó como administrador, pero la cuota correspondía a CARGA_HIST por ser el propietario del segmento. Ampliar el tablespace no habría solucionado el error ORA-01536 porque el límite estaba en la cuota de 2 MB del usuario.

Evidencia: 20261205T144525Z_05-almacenamiento.script.log

### 13. Asignación reanudable

La carga comenzó a las 14:49:36 y terminó a las 14:49:51 UTC, con una duración total de 15 segundos.

La operación tenía configurado un timeout de 180 segundos y quedó suspendida por el error ORA-01536 al superar la cuota disponible.

El DBA comprobó que la sentencia seguía suspendida y amplió la cuota de CARGA_HIST de 2 MB a 30 MB. La carga continuó correctamente, insertando 20.000 registros y consumiendo 23 MB.

El alert log registró los siguientes mensajes:

- statement in resumable session 'carga-historico' was suspended due to
- statement in resumable session 'carga-historico' was resumed

Estos mensajes confirman que Oracle suspendió y reanudó la operación sin necesidad de ejecutarla nuevamente. La duración total fue de 15 segundos, aunque la salida no permite determinar por separado el instante exacto de reanudación.

Evidencia: 20261205T144936Z_05-resumable.script.log

### 14. DELETE y SHRINK SPACE

| Operación | Filas | Bloques | Espacio |
|---|---:|---:|---:|
| Antes del DELETE | 20000 | 2944 | 23 MB |
| Después del DELETE | 2000 | 2944 | 23 MB |
| Después del SHRINK | 2000 | 304 | 2,4 MB |

DELETE elimina registros, pero no reduce automáticamente la marca de agua alta ni libera el espacio asignado al segmento. SHRINK SPACE permite compactarlo y recuperar espacio.

Evidencia: 20261205T145420Z_05-hwm-shrink.script.log

### 15. Perfil DEFAULT y PRF_PERSONAS

Los valores obtenidos del perfil DEFAULT fueron los siguientes:

| Parámetro DEFAULT | Valor |
|---|---|
| FAILED_LOGIN_ATTEMPTS | 10 |
| INACTIVE_ACCOUNT_TIME | 365 |
| PASSWORD_GRACE_TIME | 7 |
| PASSWORD_LIFE_TIME | 180 |
| PASSWORD_LOCK_TIME | 1 |
| PASSWORD_REUSE_MAX | UNLIMITED |
| PASSWORD_REUSE_TIME | UNLIMITED |
| PASSWORD_ROLLOVER_TIME | 0 |
| PASSWORD_VERIFY_FUNCTION | NULL |

PRF_PERSONAS reduce el límite de intentos fallidos de 10 a 3 para dificultar los accesos no autorizados.

También establece requisitos de complejidad de contraseña. En la prueba se rechazó una contraseña inferior a ocho caracteres, obteniendo los errores ORA-28003 y ORA-20000.

El bloqueo temporal de un minuto se configuró específicamente para facilitar las comprobaciones del laboratorio.

Evidencia: 20261205T150308Z_06-gobierno-acceso.script.log

### 16. Privilegios de ANA_GARCIA

ANA_GARCIA puede consultar ACA_MATRICULAS porque el rol ROL_SECRETARIA_ACADEMIA incluye ROL_LECTURA_ACADEMIA, que dispone del privilegio SELECT ANY TABLE sobre el esquema ADMIN_ACADEMIA.

Al intentar modificar el nombre de un estudiante obtuvo el error ORA-41900, porque únicamente tenía permiso UPDATE sobre la columna ESTADO.

Evidencias:
- 20261205T150308Z_06-gobierno-acceso.script.log
- 20261205T150621Z_06-probar-acceso.script.log

## Partes H-I. Objetos, diagnóstico y guardia

### 17. Invalidación de objetos

- Columna nueva: ningún objeto invalidado.
- Modificación de email_institucional: invalidación de la vista de contacto.
- Modificación de nombres: invalidación de los objetos dependientes de dicha columna, incluida la vista de alumnos activos y la función correspondiente.

La dependencia de grano fino permite invalidar únicamente los objetos afectados por las modificaciones realizadas. La incorporación de una columna nueva no afecta a los objetos que no dependen de ella.

Evidencia: 20261205T151627Z_07-objetos.script.log

### 18. Asesores de memoria

Los resultados obtenidos del asesor de SGA fueron los siguientes:

| SGA (MB) | Factor DB time | Lecturas físicas estimadas |
|---:|---:|---:|
| 768 | 1,0357 | 54987 |
| 1152 | 1 | 36636 |
| 1536 | 1 | 36636 |
| 1920 | 1 | 36636 |
| 2304 | 1 | 36636 |
| 2688 | 1 | 36636 |
| 3072 | 1 | 36636 |

Duplicar la SGA de 1536 MB a 3072 MB no aportaría una mejora estimada del DB time, ya que el factor permanece en 1 y las lecturas físicas estimadas no disminuyen.

Los resultados del asesor de PGA fueron los siguientes:

| PGA (MB) | Porcentaje de aciertos | Sobreasignaciones |
|---:|---:|---:|
| 128 | 99 % | 5 |
| 256 | 99 % | 5 |
| 384 | 100 % | 0 |
| 512 | 100 % | 0 |
| 1024 | 100 % | 0 |

Los tamaños probados de 128 MB y 256 MB presentan cinco sobreasignaciones. A partir de 384 MB, entre los tamaños evaluados, no se estiman sobreasignaciones y el porcentaje de aciertos es del 100 %.

Por tanto, mantendría la configuración actual de PGA de 512 MB, ya que no presenta problemas de sobreasignación.

Evidencia: 20261205T151936Z_07-memoria.spool.log

### 19. Traza de la aplicación

La consulta necesitó 247 lecturas lógicas y ninguna lectura física. En TKPROF aparece el valor 247 en la columna query. El tiempo de CPU y el tiempo transcurrido fueron aproximadamente de 0,01 segundos.

Evidencia: 20261205T152702Z_07-adr-trazas.script.log

### 20. Incidentes de la guardia

- INC-601: SID 226 bloqueado por SID 61. Se terminó la sesión bloqueadora y se comprobó que no quedaban sesiones bloqueadas y que el estudiante 101 permanecía ACTIVO. El incidente se reprodujo manualmente con ayuda de IA tras los fallos del simulador.

  Evidencias:
  - 20261206T174019Z_08-diagnostico.script.log
  - 20261206T174117Z_08-incidente1-validacion.script.log

- INC-602: Servicio academia_app detenido. Se arrancó y registró nuevamente el servicio, comprobando su estado READY y la consulta de 20.000 estudiantes.

  Evidencias:
  - 20261206T174503Z_08-diagnostico.script.log
  - 20261206T174548Z_08-incidente2-validacion.script.log

- INC-603: APP_ACADEMIA en estado LOCKED. Se desbloqueó la cuenta sin cambiar su contraseña y se comprobó su estado OPEN y la recuperación de la conexión de la aplicación.

  Evidencias:
  - 20261206T175030Z_08-diagnostico.script.log
  - 20261206T175132Z_08-incidente3-validacion.script.log

Los postmortems completos se encuentran en docs/bitacora/lab6-guardia.md.

## Localización de las evidencias

Las evidencias oficiales se encuentran en:

docs/bitacora/lab6/evidencia/

Las salidas originales de las intervenciones de resolución de los tres incidentes se conservan en:

docs/bitacora/lab6/auxiliar/

Estas últimas se mantienen como documentación auxiliar porque no contienen la cabecera obligatoria. No se han modificado sus contenidos ni se han añadido cabeceras posteriormente.

## Simulacro de examen 1Z0-182

| Pregunta | Respuesta | Parte del laboratorio |
|---|---|---|
| S1 | B | B - Alertas y tareas automáticas |
| S2 | C | C - Parámetros de inicialización |
| S3 | B | C - PFILE y SPFILE |
| S4 | B y C | C - Estados de la PDB |
| S5 | C | C - Estado guardado de la PDB |
| S6 | B | C - Modo restringido |
| S7 | A | D - Servicios |
| S8 | B | D - Sesiones y procesos |
| S9 | C | D - CANCEL SQL |
| S10 | C | D - SYSOPER |
| S11 | B | E - Diccionario y métricas |
| S12 | A y C | E - DB time y DB CPU |
| S13 | B | F - Cuotas de almacenamiento |
| S14 | A y C | F - Tipos de tablespace |
| S15 | A y C | F - RESUMABLE |
| S16 | B | F - HWM y SHRINK SPACE |
| S17 | B | G - Perfiles y bloqueo |
| S18 | B | G - Revocación de privilegios |
| S19 | A y B | H - Mantenimiento de índices |
| S20 | B | H - Trazas de sesiones |
| S21 | C | H - ADR |
| S22 | C | I - Guardia nocturna |
