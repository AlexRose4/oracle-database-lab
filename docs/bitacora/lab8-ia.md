
He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E013

## Entrada 1

- **Herramienta:** ChatGPT (OpenAI).

- **Prompt (resumen de las consultas; no transcripción literal):**

  Consulté cómo interpretar los requisitos del Laboratorio 8 y cómo preparar el entorno de trabajo en macOS, utilizando el repositorio y el contenedor Oracle del laboratorio anterior. También solicité ayuda para comprobar la configuración de Docker, incorporar el kit del profesor y verificar la creación del banco U8.

- **Código recibido:**

  Se utilizaron comandos de terminal para consultar el estado del repositorio, comprobar y arrancar Docker, extraer el material proporcionado, instalar el kit y preparar la base de pruebas.

  Entre los comandos utilizados:

  ```bash
  docker ps -a --format '{{.Names}} {{.Status}}'
  docker start oralab-26ai
  git pull --ff-only
  bash scripts/t8/instalar.sh
  caso8 --preparar
  caso8 --lista
  ```

- **Dónde lo usé (parte, script o pregunta):** Parte A, preparación del entorno.

- **Propósito (para qué lo necesitaba):** Comprobar que el entorno del laboratorio anterior seguía operativo y preparar los recursos necesarios para realizar el Laboratorio 8.

- **Qué hace (con mis palabras):** Antes del arranque lo unico que hice fue en la interfaz gráfica de docker mirar la columna de Actions. Tras esto, revise el estado del repositorio para asegurarme de que estaba actualizado antes de empezar con el uso del laboratorio  Tras esto, hice uso del instalador del profesor para comprobar la conexión con Oracle y configurar las herramientas necesarias  Y, por último, preparé el banco creando las tablas, los datos de prueba y demás elementos necesarios.

- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/casos/20261218T155439Z_00_preparar.txt

## Entrada 2

- Herramienta: ChatGPT (OpenAI).

- Prompt (consultas realizadas):

  Solicité ayuda para interpretar los resultados de los casos obligatorios del Laboratorio 8, identificar bloqueos, consultar el estado de Oracle y resolver los incidentes personalizados. También consulté cómo corregir el procedimiento inválido `U8.L8_PAGAR` y ejecutar el verificador final.

- Código recibido:

  Comandos SQL y de terminal utilizados para consultar `V$SESSION`, finalizar una sesión bloqueadora, modificar una columna, recompilar un procedimiento y comprobar los incidentes.

  Entre las órdenes utilizadas:

  ```sql
  ALTER SYSTEM KILL SESSION '226,19982' IMMEDIATE;
  ALTER SESSION SET DDL_LOCK_TIMEOUT = 60;
  ALTER TABLE u8.pago_pendiente MODIFY (estado VARCHAR2(15));
  ALTER PROCEDURE u8.l8_pagar COMPILE;
  ```

- Dónde lo usé (parte, script o pregunta): Partes B, C y D. Diagnóstico de los casos, resolución de los incidentes INC-807 e INC-805 y verificación final.

- Propósito (para qué lo necesitaba): Comprender los resultados de las pruebas, identificar las causas de los errores y comprobar que las soluciones se aplicaban correctamente.

- Qué hace (con mis palabras): Las consultas permiten comprobar qué sesiones mantienen bloqueos y localizar los problemas de concurrencia. Los comandos de corrección liberan el bloqueo del incidente INC-807 y permiten modificar la tabla. También se recompiló un procedimiento inválido para superar la verificación final.

- Evidencia de ejecución: `docs/bitacora/lab8/evidencia/incidentes/` y `docs/bitacora/lab8/evidencia/09-verificacion-final.txt`.


