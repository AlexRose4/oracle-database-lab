# Guardia nocturna - Lab 6 - E013

## INC-601 · La pantalla de secretaría se queda colgada

- Detección: Ticket de secretaría a las 11:53 UTC. Reproducción manual a las 17:39 UTC.
- Impacto: Imposibilidad de modificar la ficha del estudiante 101 debido al bloqueo de la fila.
- Diagnóstico: SID 226 bloqueado por SID 61, con evento TX row lock contention. Tras varios intentos fallidos con el simulador y el uso del comando de limpieza, se reprodujo manualmente el bloqueo con ayuda de IA.
- Causa raíz: Transacción sin confirmar de APP_ACADEMIA. No se pudo determinar la causa del fallo del simulador.
- Intervención: ALTER SYSTEM KILL SESSION '61,21194' IMMEDIATE; Se terminó únicamente la sesión bloqueadora, que tenía un registro de UNDO.
- Validación: Desaparición del bloqueo y estudiante 101 en estado ACTIVO.
- Acción preventiva: Control de transacciones y alertas de bloqueos prolongados.

## INC-602 · La aplicación no conecta: ORA-12514

- Detección: Ticket del equipo de matrículas a las 17:45 UTC.
- Impacto: Aplicación sin conexión durante aproximadamente un minuto.
- Diagnóstico: Servicio academia_app detenido y ausente del listener.
- Causa raíz: Servicio detenido. Motivo previo no confirmado.
- Intervención: DBMS_SERVICE.START_SERVICE('academia_app'), SAVE STATE y REGISTER. No fue necesario reiniciar la base de datos.
- Validación: Servicio READY y consulta correcta de 20.000 estudiantes mediante APP_ACADEMIA.
- Acción preventiva: Monitorización y comprobación de los servicios tras cada arranque.

## INC-603 · La aplicación no entra: ORA-28000

- Detección: Ticket del equipo de matrículas a las 17:50 UTC.
- Impacto: Aplicación sin acceso durante aproximadamente un minuto.
- Diagnóstico: APP_ACADEMIA en estado LOCKED con perfil DEFAULT.
- Causa raíz: Bloqueo administrativo, posiblemente provocado por el script de bajas mencionado en el ticket.
- Intervención: ALTER USER APP_ACADEMIA ACCOUNT UNLOCK; No fue necesario modificar la contraseña ni los permisos.
- Validación: Cuenta OPEN y consulta correcta de 20.000 estudiantes mediante APP_ACADEMIA.
- Acción preventiva: Excluir las cuentas de aplicación del procedimiento de bajas.
