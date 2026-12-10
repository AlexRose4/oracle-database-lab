He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E013

## Entrada 1

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

```text
vamos a empezar. Si en elagun momento tengo que poner un numero, me lo dices, ya que lo tengo (auqneue puedes saber cual es en el anterior char) creo que era el 13 pero habia que pone algo delante. Dime como empezamos, que voy poniendo en el word, con enunciados , capturs y demas
```

- **Código recibido:**

```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
cd ~/oracle-database-lab
git status
git tag -l lab6-final
grep ESTUDIANTE config/.env
df -h ~
```

- **Dónde lo usé:** Parte A. Requisitos previos.
- **Propósito:** Comprobar el estado inicial del entorno.
- **Qué hace:** Comprueba el estado del contenedor Oracle, la rama actual del repositorio, la existencia de la etiqueta lab6-final, el código de alumno y el espacio disponible en disco.
- **Evidencia de ejecución:** Captura de Terminal de la comprobación de los requisitos previos.

## Entrada 2

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

```text
la ruta del zip es esta: /Users/alexrose/Desktop/UCAM/Ingeniería Informática/Cuarto Curso/Admon BBDD/Tareas/Práctica 8/P2_Lab7_v1.0_Estudiante.zip
```

- **Código recibido:**

```bash
cd ~
unzip -o "/Users/alexrose/Desktop/UCAM/Ingeniería Informática/Cuarto Curso/Admon BBDD/Tareas/Práctica 8/P2_Lab7_v1.0_Estudiante.zip" -d ~/lab7-entrega
cd ~/oracle-database-lab
git switch main
git pull
cp -r ~/lab7-entrega/repo-kit/. .
ls scripts/t6 scripts/lab7
```

- **Dónde lo usé:** Parte A.1.
- **Propósito:** Adaptar las rutas del guion del profesor a macOS.
- **Qué hace:** Descomprime el archivo ZIP, actualiza la rama main e incorpora los archivos del kit al repositorio, comprobando posteriormente su contenido.
- **Evidencia de ejecución:** Captura de Terminal de la incorporación del kit.

## Entrada 3

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

```text
antes de seguir, quiero que todo me lo vayas indicando tu, lo que poner el terminaql, lo que poner en word con las captura, solo quiero ir copiando y pegando, ya que no tengo tiempo; usa siempre un lenguaje similar al mio
```

- **Código recibido:** No aplica a la asistencia de redacción.
- **Dónde lo usé:** Documentación complementaria del laboratorio.
- **Propósito:** Organización de los apartados, selección de capturas y propuestas de redacción.
- **Qué hace:** Proporciona instrucciones, explicaciones técnicas y borradores de texto basados en los resultados obtenidos durante la ejecución de los comandos.
- **Evidencia de ejecución:** No aplica.

## Entrada 4

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

```text
seguimos, vamos vamos
```

- **Código recibido:**

```bash
grep ESTUDIANTE config/.env
ESTUDIANTE=$(grep -o 'E[0-9]\{3\}' config/.env)
echo "$ESTUDIANTE"
bash scripts/ops/alumno.sh
```

- **Dónde lo usé:** Parte A.4.
- **Propósito:** Comprobar el código de alumno y la configuración de las evidencias.
- **Qué hace:** Comprueba el código E013 almacenado en el archivo de configuración y ejecuta el script alumno.sh, encargado de configurar SQLcl, SQL*Plus y las cabeceras de las evidencias.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261209T164704Z_00_preparar.txt

## Entrada 5

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

```text
dame lo stexto es castellano
```

- **Código recibido:** No aplica.
- **Dónde lo usé:** Parte A.6. Issue #13.
- **Propósito:** Traducir al castellano el modelo de Issue facilitado por el profesor.
- **Qué hace:** Traduce la descripción y los criterios de aceptación del guion del laboratorio.
- **Evidencia de ejecución:** No aplica.

## Entrada 6

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

```text
sobre la captura 12, me sale todo esto:
```

- **Código recibido:**

```bash
git branch --show-current
git status --short --untracked-files=normal
ls docs/bitacora/lab7*.md
git diff --stat
```

- **Dónde lo usé:** Parte A.6.
- **Propósito:** Revisar el estado del repositorio después de crear la rama.
- **Qué hace:** Muestra la rama actual, los archivos nuevos y modificados, las plantillas del laboratorio y un resumen de los cambios.
- **Evidencia de ejecución:** Captura de Terminal de la rama perf/13-optimizacion.

## Adaptaciones adicionales a macOS

Durante la preparación del laboratorio se ha utilizado ChatGPT para adaptar la sintaxis de sed al sistema operativo macOS.

```bash
sed -i '' "s/E0NN/$ESTUDIANTE/g" docs/bitacora/lab7-ia.md
sed -i '' "s/E0NN/E013/g" docs/bitacora/lab7-respuestas.md
```

Estos comandos sustituyen el código de alumno de las plantillas por el código E013.

## Consideraciones sobre el uso de IA

ChatGPT se ha utilizado como apoyo técnico, para adaptar comandos, interpretar resultados, organizar la documentación y proponer textos.

Las ejecuciones en Terminal, la obtención de evidencias, la creación del Issue y las operaciones realizadas hasta este momento en GitHub se han efectuado personalmente desde mi entorno de trabajo.

## Parte B · C01 · Asistencia recibida

- Herramienta: ChatGPT.
- Prompt literal: "sobre lo que se hace en nano, dame todo lo que tengo que poner en un copia y pega, ya sabes que quiero que me lo des tu como si fuera yo, no puedo tocar nada, esto es lo que veo:"
- Código recibido: script Python para localizar y sustituir el apartado C01 del archivo lab7-respuestas.md.
- Dónde se utilizó: Parte B, caso C01.
- Propósito: Interpretación de resultados, asistencia de redacción y actualización de las respuestas.
- Qué hace: Lee el archivo Markdown, sustituye el apartado C01 y conserva los restantes apartados de la plantilla.
- Evidencia: docs/bitacora/lab7-respuestas.md y evidencias del C01 en docs/bitacora/lab7/evidencia/casos/.

Se ha utilizado ChatGPT para redactar las respuestas y el texto complementario de Word a partir de las cifras obtenidas en las ejecuciones reales del laboratorio.

## Parte C · C03 y C04 · Asistencia recibida

- Herramienta: ChatGPT.
- Prompt literal: "lo tengo, seguimos"
- Código recibido: scripts Python para incorporar las respuestas de los casos C03 y C04 al archivo lab7-respuestas.md.
- Dónde se utilizó: Parte C, procesamiento de operaciones.
- Propósito: Interpretación de resultados, asistencia de redacción y actualización de las respuestas.
- Qué hace: Localiza los apartados C03 y C04 del archivo Markdown, incorpora las respuestas y conserva los restantes apartados.
- Evidencias:
  - docs/bitacora/lab7-respuestas.md
  - docs/bitacora/lab7/evidencia/casos/*_C03_*.txt
  - docs/bitacora/lab7/evidencia/casos/*_C04_*.txt

Se ha utilizado ChatGPT para interpretar los resultados, redactar las respuestas y preparar el texto complementario de Word a partir de las ejecuciones reales del laboratorio.

## Parte D · C07 y C08 · Asistencia recibida

- Herramienta: ChatGPT.
- Prompts literales: "seguimos" y "lo tengo, seguimos".
- Código recibido: scripts Python para incorporar las respuestas de los casos C07 y C08 al archivo lab7-respuestas.md.
- Dónde se utilizó: Parte D, optimización y planes de ejecución.
- Propósito: Interpretación de planes de ejecución, asistencia de redacción y actualización de las respuestas.
- Qué hace: Localiza los apartados C07 y C08 del archivo Markdown, incorpora las respuestas y conserva los restantes apartados.
- Evidencias:
  - docs/bitacora/lab7-respuestas.md
  - docs/bitacora/lab7/evidencia/casos/*_C07_*.txt
  - docs/bitacora/lab7/evidencia/casos/*_C08_*.txt

Se ha utilizado ChatGPT para interpretar los planes de ejecución, analizar las diferencias entre las filas estimadas y reales, redactar las respuestas y preparar el texto complementario de Word a partir de las ejecuciones reales del laboratorio.

## Parte E · C12, C13 y C14 · Asistencia recibida

- Herramienta: ChatGPT.
- Prompts literales: "lo tengo, seguimos" y "seguimos, que tiempo nos queda para terminar en horasa?".
- Código recibido: scripts Python para incorporar las respuestas de los casos C12, C13 y C14 al archivo lab7-respuestas.md.
- Dónde se utilizó: Parte E, índices, estadísticas y selectividad.
- Propósito: Interpretación de resultados, asistencia de redacción y actualización de las respuestas.
- Qué hace: Localiza los apartados C12, C13 y C14 del archivo Markdown, incorpora las respuestas y conserva los restantes apartados.
- Evidencias:
  - docs/bitacora/lab7-respuestas.md
  - docs/bitacora/lab7/evidencia/casos/*_C12_*.txt
  - docs/bitacora/lab7/evidencia/casos/*_C13_*.txt
  - docs/bitacora/lab7/evidencia/casos/*_C14_*.txt

Se ha utilizado ChatGPT para interpretar las estadísticas, analizar los planes de ejecución, comparar las lecturas lógicas y la generación de redo, redactar las respuestas y preparar el texto complementario de Word a partir de las ejecuciones reales del laboratorio.

## Parte F · C17 y C18 · Asistencia recibida

- Herramienta: ChatGPT.
- Prompt literal: "lo tengo".
- Código recibido: scripts Python para incorporar las respuestas de C17 y C18 y completar las referencias de las instantáneas AWR.
- Dónde se utilizó: Parte F, diagnóstico avanzado del rendimiento.
- Propósito: Interpretación de resultados, asistencia de redacción y actualización de las respuestas.
- Qué hace: Actualiza los apartados C17 y C18 conservando el resto de la plantilla. También se ha utilizado una consulta SQL para recuperar los identificadores de las instantáneas AWR.
- Evidencias:
  - docs/bitacora/lab7-respuestas.md
  - docs/bitacora/lab7/evidencia/casos/*_C17_*.txt
  - docs/bitacora/lab7/evidencia/casos/*_C18_*.txt
  - docs/bitacora/lab7/evidencia/casos/C17_instantaneas_AWR_E013.txt

Se ha utilizado ChatGPT para interpretar los resultados de AWR, ASH, ADDM y SQL Plan Management, comparar las métricas de rendimiento, redactar las respuestas y preparar el texto complementario de Word a partir de las ejecuciones reales del laboratorio.
