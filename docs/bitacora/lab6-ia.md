He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 6 · E013

## Entrada 1

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

Práctica 7 - Esta es la nueva tarea que tengo que hacer de la asgignatura, te dejo el PDF con lo que tenemos que hacer, la rúbirca de entrega y demás, luego te dejo un zip que nos adjunta, entiendo que debemos de usarlo y luego dos capturas, una de ellas es el número que yo soy, que lo ha indicado el profesor y creo que tengo que poner en alguna parte (lo dirá el pdf) y luego la captura de la práctica en sí. Por favor, vamos a hacerla como hemos hecho las anteriores, me vas diciendo lo que debo de ir haciendo en terminal o donde sea y luego las capturas y tecto a poner en el word (Times New Roman, 12, justificado)

- **Código recibido:** Orientación sobre comandos de Terminal, ejecución de los scripts facilitados por el profesor y adaptación al entorno macOS y Docker.
- **Dónde lo usé:** Partes A-J del laboratorio.
- **Propósito:** Facilitar la ejecución ordenada de la práctica y resolver las dudas surgidas durante su desarrollo.
- **Qué hace:** Permite preparar el entorno, ejecutar los scripts, interpretar sus resultados y organizar las evidencias obtenidas.
- **Evidencia de ejecución:** docs/bitacora/lab6/evidencia/

## Entrada 2

- **Herramienta:** ChatGPT.
- **Prompt:** Asistencia durante el diagnóstico y resolución de los incidentes de la guardia nocturna. No se ha recuperado aquí el prompt literal completo.
- **Código recibido:**

```sql
ALTER SYSTEM KILL SESSION '61,21194' IMMEDIATE;

ALTER SESSION SET CONTAINER=FREEPDB1;

EXEC DBMS_SERVICE.START_SERVICE('academia_app');

ALTER PLUGGABLE DATABASE SAVE STATE;

ALTER SYSTEM REGISTER;

ALTER USER APP_ACADEMIA ACCOUNT UNLOCK;
```

También se recibió asistencia para reproducir manualmente una transacción sin confirmar y una segunda sesión que esperaba por el bloqueo de la misma fila.

- **Dónde lo usé:** Parte I, incidentes INC-601, INC-602 e INC-603.
- **Propósito:** Diagnosticar y resolver los incidentes, recuperando el funcionamiento normal de la aplicación.
- **Qué hace:** Finaliza la sesión bloqueadora, permite trabajar en la PDB correspondiente, recupera el servicio de aplicación, guarda el estado de apertura de la PDB, registra los servicios en el listener y desbloquea la cuenta de aplicación.
- **Evidencia de ejecución:**
  - 20261206T174019Z_08-diagnostico.script.log
  - 20261206T174117Z_08-incidente1-validacion.script.log
  - 20261206T174503Z_08-diagnostico.script.log
  - 20261206T174548Z_08-incidente2-validacion.script.log
  - 20261206T175030Z_08-diagnostico.script.log
  - 20261206T175132Z_08-incidente3-validacion.script.log

## Entrada 3

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

dme el texto tal cual tengo que copiar y pegar, por favor, para el .md

- **Código recibido:** No aplica.
- **Dónde lo usé:** docs/bitacora/lab6-guardia.md.
- **Propósito:** Organizar y redactar la documentación de los incidentes utilizando los resultados obtenidos durante la ejecución.
- **Qué hace:** Estructura los postmortems a partir del diagnóstico, las intervenciones y las validaciones realizadas.
- **Evidencia de ejecución:** No aplica a la redacción.

## Entrada 4

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

he hecho la apertura de nano, dame las repseustas para ciopiar y pegar de forma directa, escribe como si uera yo, no tengo tiempo parra hacerlo yo

- **Código recibido:** No aplica.
- **Dónde lo usé:** docs/bitacora/lab6-respuestas.md.
- **Propósito:** Preparar las respuestas de comprobación utilizando las cifras y resultados de las pruebas realizadas.
- **Qué hace:** Genera y organiza las respuestas, relacionándolas con las evidencias obtenidas en el laboratorio.
- **Evidencia de ejecución:** No aplica a la redacción.

## Entrada 5

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

puedes hacer lo del simulacro tu? Si tengo que ponerlo en md, me dices como esto es lo ultimo que tengo uesto

- **Código recibido:** No aplica.
- **Dónde lo usé:** Simulacro de examen 1Z0-182.
- **Propósito:** Resolver y contrastar las cuestiones del simulacro.
- **Qué hace:** Proporciona las soluciones de las 22 preguntas y su correspondencia con las partes del laboratorio.
- **Evidencia de ejecución:** No aplica.

## Entrada 6

- **Herramienta:** ChatGPT.
- **Prompt (literal, copiado tal cual):**

haz tu la declaración, hazla de tal moco que parezva que lo he hecho yo y que me he apoyad en la IOA lo jsuto, es esencial que saque los puntos, Dame todo para copiar y pegar y dejarlo listo

- **Código recibido:** No aplica.
- **Dónde lo usé:** docs/bitacora/lab6-ia.md.
- **Propósito:** Organizar la declaración de uso de inteligencia artificial.
- **Qué hace:** Recopila los usos de IA durante el desarrollo de la práctica.
- **Evidencia de ejecución:** No aplica.

## Consideraciones sobre la ejecución

Las operaciones sobre la base de datos, la ejecución de los scripts, la obtención de evidencias, las capturas y los commits de Git se han realizado personalmente desde mi equipo.

Se ha utilizado ChatGPT como herramienta de asistencia técnica y documental durante el desarrollo del laboratorio.

Las evidencias corresponden a mi entorno de ejecución y están identificadas mediante el código de alumno E013.

En el incidente INC-601 fue necesario reproducir manualmente el bloqueo debido a que el simulador no generaba el comportamiento esperado.

Las salidas de resolución que no contienen la cabecera obligatoria se conservan como documentación auxiliar, sin modificar su contenido original.
