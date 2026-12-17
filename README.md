# analisis_datos-sem2-3

# Análisis de asistencia – RIWI

## Descripción del proyecto

Este proyecto busca organizar y analizar la información de asistencia de los coders de RIWI, para visualizar los registros de participación, puntualidad, ausencias y retardos.

El trabajo parte de una base de datos en Excel que contiene información de los coders, clanes, sesiones y registros de asistencia. Posteriormente, los datos se preparan con Power Query y se utilizan para construir un informe visual en Google Data Studio (Looker Studio).

## Objetivo

Analizar los registros de asistencia para identificar patrones de participación y facilitar la consulta de información por coder, clan, jornada y sesión.

## Herramientas utilizadas

- **Microsoft Excel:** almacenamiento y revisión de los datos de origen.
- **Power Query:** importación, revisión y preparación de los datos.
- **Google Data Studio / Looker Studio:** creación del informe visual para explorar los indicadores de asistencia.

- Link de google sheets: https://docs.google.com/spreadsheets/d/131Ll7eCFKePNQtokFvYGzoLX0RZfxZ9mcF0dX2gIGCs/edit?usp=sharing
Link de google FORM: https://docs.google.com/forms/d/e/1FAIpQLSfXfUtQMtjxK7fh9EOXPZ9b8Div5TJXhrd2aNGU01K8c9LhmQ/viewform?usp=sharing&ouid=104129619405747907300
Link de DataStudio: https://datastudio.google.com/reporting/fce69a2d-ce7b-4c12-882b-38f95f9bcaf6

## Datos utilizados

La base de datos contiene información organizada en diferentes tablas:

| Tabla | Descripción |
|---|---|
| Coders | Identificación y datos generales de los participantes. |
| Clanes | Información relacionada con los grupos. |
| Sesiones | Fechas, jornadas y horarios de las sesiones. |
| Asistencias | Registros de asistencia, estado, hora de llegada y minutos de retraso. |
| Respuestas de formulario | Información capturada mediante el formulario de asistencia. |

La base de asistencia de referencia contiene 30 identificadores de coders, 12 sesiones y 360 registros de asistencia.

## Proceso de trabajo

### 1. Revisión de la información

Se revisó la estructura del archivo de Excel para identificar las tablas, los campos disponibles y la relación entre los registros de asistencia, los coders y las sesiones.

### 2. Preparación de los datos con Power Query

Se utilizó Power Query para importar y preparar la información.

Durante este proceso se revisaron aspectos como:

- Los nombres de las columnas.
- Los tipos de datos.
- Los formatos de fechas y horas.
- La codificación de caracteres.
- Los campos relacionados con el estado de asistencia y los minutos de retraso.

Esta etapa permite organizar la información antes de utilizarla en los análisis.

### 3. Análisis y visualización en Looker Studio

Con los datos preparados se trabajó en la construcción de un informe visual para consultar los indicadores de asistencia.

El análisis se enfoca en:

- Porcentaje de asistencia.
- Puntualidad.
- Minutos promedio de retraso.
- Registros según el estado de asistencia.
- Comparación de asistencia por grupo o clan.
- Comportamiento de la asistencia por sesión.

## Indicadores de análisis

| Indicador | ¿Qué permite analizar? |
|---|---|
| Porcentaje de asistencia | La participación registrada en las sesiones. |
| Puntualidad | El comportamiento de las llegadas a tiempo. |
| Minutos promedio de retraso | El tiempo promedio de llegada después del horario establecido. |
| Estado de asistencia | La distribución de registros entre presentes, tardanzas, ausencias y excusas. |
| Asistencia por clan | La comparación de los registros entre grupos. |

## Resultado esperado

Contar con una base de datos organizada y un informe visual que permita consultar los registros de asistencia, identificar comportamientos y comparar indicadores entre diferentes grupos y sesiones.

El uso de Power Query facilita la preparación de los datos, mientras que Looker Studio permite presentar la información de una manera más clara y sencilla de interpretar.

## Aprendizajes

Durante el desarrollo del proyecto trabajé en:

- Importación de datos desde Excel.
- Preparación y transformación de información con Power Query.
- Revisión de tipos de datos y formatos.
- Organización de datos relacionados mediante identificadores.
- Construcción e interpretación de indicadores.
- Visualización de información con Looker Studio.

## Herramientas

Excel · Power Query · Google Data Studio (Looker Studio)

