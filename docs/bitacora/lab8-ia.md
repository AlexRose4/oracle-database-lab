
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


