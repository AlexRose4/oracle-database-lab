He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E013

## Alcance de la asistencia

Herramienta utilizada: ChatGPT.

La asistencia recibida durante el laboratorio comprende:

- Adaptación del guion al entorno macOS y Docker.
- Orientación técnica sobre Oracle y sus herramientas.
- Interpretación de planes, estadísticas y métricas.
- Propuestas de comandos Bash, SQL y Python.
- Diagnóstico y resolución de incidencias.
- Generación de borradores y revisión de la documentación.

Las ejecuciones de los comandos, las pruebas en Oracle,
la recopilación de evidencias y las operaciones de Git
han sido realizadas por el alumno E013 en su propio entorno.

A continuación se documenta la asistencia recibida.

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

## Parte B · C01 · Asistencia recibida

- Herramienta: ChatGPT.
- Prompt literal: "sobre lo que se hace en nano, dame todo lo que tengo que poner en un copia y pega, ya sabes que quiero que me lo des tu como si fuera yo, no puedo tocar nada, esto es lo que veo:"
- Código recibido: script Python para localizar y sustituir el apartado C01 del archivo lab7-respuestas.md.
- Dónde se utilizó: Parte B, caso C01.
- Propósito: Interpretación de resultados, asistencia de redacción y actualización de las respuestas.
- Qué hace: Lee el archivo Markdown, sustituye el apartado C01 y conserva los restantes apartados de la plantilla.
- Evidencia: docs/bitacora/lab7-respuestas.md y evidencias del C01 en docs/bitacora/lab7/evidencia/casos/.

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


## Parte G · Resolución de incidentes E013

- Herramienta: ChatGPT.
- Propósito: asistencia en el diagnóstico, interpretación de resultados, elaboración de comandos SQL y documentación de los incidentes personalizados.
- Dónde se utilizó: INC-607, INC-608 e INC-609.

### INC-607 · SQL Plan Management

Código SQL utilizado para eliminar la línea base perjudicial:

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

Finalidad: retirar el plan fijado que impedía utilizar el índice.

Evidencia:
- docs/bitacora/lab7/evidencia/herramientas/20261210T231319Z_t6-plan.txt
- docs/bitacora/lab7/evidencia/incidentes/20261210T231446Z_INC-607_verificar.txt

### INC-608 · Estadísticas del optimizador

Código SQL utilizado:

    EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 254 ESTADO');

    EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO', no_invalidate => FALSE);

Finalidad: recuperar el histograma de ESTADO y conservarlo en futuras recogidas de estadísticas.

Evidencia:
- docs/bitacora/lab7/evidencia/herramientas/20261210T233103Z_t6-estad.txt
- docs/bitacora/lab7/evidencia/incidentes/20261210T233359Z_INC-608_verificar.txt

### INC-609 · PGA y memoria de trabajo

Código SQL utilizado:

    ALTER TRIGGER T6.TRG_SESION_APLICACION DISABLE;

Finalidad: desactivar la configuración heredada de memoria manual y recuperar la gestión automática de las áreas de trabajo.

Evidencia:
- docs/bitacora/lab7/evidencia/herramientas/20261211T103934Z_t6-memoria.txt
- docs/bitacora/lab7/evidencia/incidentes/20261211T104306Z_INC-609_verificar.txt

### Documentación complementaria

Se ha recibido asistencia para las consultas de diagnóstico, los scripts Python de actualización de los archivos Markdown y la redacción de las respuestas y la memoria complementaria.

Las operaciones SQL, las verificaciones y la obtención de resultados se han ejecutado personalmente en el entorno del alumno E013.

## Parte H · Verificación y cierre

- Herramienta: ChatGPT.
- Dónde se utilizó: verificación final y preparación de la entrega.
- Propósito: interpretar los fallos del verificador, corregir el formato de una evidencia y revisar la documentación.
- Código recibido: comandos Git, regeneración de la evidencia AWR mediante scripts/ops/cabecera.sh y scripts auxiliares Python.
- Asistencia adicional: revisión lingüística de la reflexión personal redactada por el alumno.
- Evidencias:
  - docs/bitacora/lab7/evidencia/casos/C17_instantaneas_AWR_E013.txt
  - docs/bitacora/lab7/evidencia/09-verificacion-final.txt
  - docs/bitacora/lab7-respuestas.md
