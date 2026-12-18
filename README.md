# Riwi Asistencia

Proyecto del área de Análisis de datos en Riwi. La idea es llevar el control de la asistencia de los coders: registrar quién llega, quién llega tarde y quién falta, y después ver esos datos en un tablero.

Los datos son ficticios.

## Semana 1: Google Sheets

Hice la base de datos de asistencia en Google Sheets. Tiene estas hojas:

- Coders: los 30 coders con su ID, nombre, usuario y correo.
- Clanes: Nakamoto, Tesla y Ubuntu, con su TL y jornada.
- Sesiones: las 12 sesiones de clase.
- Asistencias: los 360 registros de asistencia.
- Catalogos: las listas que uso para validar los datos, por ejemplo los estados de asistencia.
- KPIs: los indicadores y una tabla dinámica de asistencia por clan y día.
- Documentacion: el diccionario de datos.
- Respuestas de formulario 1: lo que llega del formulario de Google con el que se registra la asistencia.

Los indicadores que saqué son: % de asistencia, % de puntualidad, minutos promedio de retraso y total de ausencias. Mis dos indicadores propios son % de faltas con excusa y coders en seguimiento (los que tienen 3 o más ausencias).

## Semana 2: Looker Studio

Conecté la hoja a Looker Studio (antes Data Studio) y armé el tablero. Tiene dos páginas:

- Resumen: filtros por periodo, clan, ruta y jornada, las tarjetas de los KPIs, la tendencia por semana, la asistencia por clan y por día, y la tabla de coders.
- Coders en seguimiento: los coders con 3 o más ausencias.

Lo que más me llamó la atención es que Tesla tiene la asistencia más baja y los lunes baja a 66,7 %. Mi recomendación es hacerle seguimiento a ese clan los lunes.

## Enlaces

Los enlaces a la hoja y al tablero están en el archivo ENLACES.md.

## Autor

Simón Salvatierra Muñoz
Clan Nakamoto, jornada AM
