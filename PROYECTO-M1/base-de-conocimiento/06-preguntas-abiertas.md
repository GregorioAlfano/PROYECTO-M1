# Contradicciones y preguntas abiertas

Marcas: [CONFIRMADO] / [SIN CONFIRMAR] / [DESACTUALIZADO] / [SIMULADO]. Fuentes en 00-indice.md.

## Contradicciones entre fuentes

### C-01 · Link de cancelación en el mail
- Manual (01-manual, §6 y nota de la v1.2): el mail de confirmación trae "un link para que el paciente cancele el turno".
- Tablero (HU-31, sprint 2): "Link de cancelación en el mail de confirmación", estado Descartado; Carla: las clínicas no quieren que el paciente cancele solo.
- Estado: SIN CONFIRMAR si el mail en producción trae el link. El manual dice que sí y el tablero que se descartó; ninguna fuente dice si el que estaba se quitó.
- Pasa a preguntas abiertas como PA-01 (a quién preguntar: líder técnico).

### C-02 · Cancelación por recepción
- Manual (01-manual, §7): la recepción puede cancelar un turno "en cualquier momento antes de su horario".
- Tablero (HU-32, sprint 2, "Hecho"; T-33): con menos de 24 h el botón Cancelar queda deshabilitado.
- Estado: la regla de 24 h está en producción según F2, F4 (Vale [01:36]) y F5 (nota). Manual [DESACTUALIZADO].
- Se mantiene como contradicción registrada; no hay pregunta abierta.

### C-03 · Reporte de ausentismo
- Manual (01-manual, §8): se consulta en pantalla y por mes; exportar es "Próximamente".
- Tablero (HU-44 y HU-45, sprint 3, "Hecho"): exporta por clínica y especialidad, con rango de fechas libre.
- Estado: vigente el tablero (Carla ya usó el export, F3 [02:29]; F5 es un export). Manual [DESACTUALIZADO].

### C-04 · Qué significa "Ausente"
- Reunión trimestral (03-reunion, [02:29] y mail 07): "uno de cada cinco turnos vacío"; el resumen del notetaker dice que "los pacientes olvidan sus turnos".
- Reporte (05-reporte, nota) y tablero (BUG-57): Ausente incluye a quienes avisaron con menos de 24 h y no se pudieron cancelar. Refinamiento (04-reunion, Vale [01:36]) lo confirma.
- Estado: SIN CONFIRMAR qué parte de los 2.800 Ausentes avisó. Nadie la midió: no hay dónde registrar el aviso (04-reunion, Nico [02:12]).
- Pasa a preguntas abiertas como PA-02 (a quién preguntar: líder técnico y recepción de Los Aromos).

### C-05 · Plazo de los recordatorios
- Reunión trimestral (03-reunion, [07:16]): Andrés: "Armemos recordatorios para fin de trimestre; que lo tome el PO nuevo."
- Mail (07-mail-pedido): Andrés al PO nuevo: "Antes de ponernos a construir quiero que entiendas bien el producto y que investigues esto... Nos vemos en cuatro semanas."
- Estado: SIN CONFIRMAR si el compromiso con fecha para Los Aromos sigue en pie.
- Pasa a preguntas abiertas como PA-03 (a quién preguntar: Head of Product).

### C-06 · Causa del ausentismo
- Resumen del notetaker (03-reunion): "Problema identificado: los pacientes olvidan sus turnos."
- Mismo documento, [05:54], Carla: "Con pacientes no"; refinamiento (04-reunion, [05:24]), Andrés: "Todavía no" habló nadie con pacientes.
- Estado: SIN CONFIRMAR. El olvido es un supuesto que no viene de pacientes.
- Pasa a preguntas abiertas como PA-04 (a quién preguntar: pacientes que no fueron a un turno).

### C-07 · Cuándo avisa AvisaTurno
- Reunión trimestral (03-reunion, [03:12]): Carla: manda recordatorios "el día anterior".
- Folleto (06-folleto): "48 h y 24 h antes del turno".
- Estado: lo que dice el folleto es lo que promete el competidor; SIN CONFIRMAR que lo cumpla.

### C-08 · Alcance del dato de ausentismo
- Reunión trimestral (03-reunion, [02:29]): cinco clínicas le trajeron el tema este trimestre.
- Reporte (05-reporte): incluye solo tres clínicas (Los Aromos, Plaza Norte, Instituto Kinésico del Oeste).
- Estado: SIN CONFIRMAR el ausentismo de las otras clínicas.
- Pasa a preguntas abiertas como PA-05 (a quién preguntar: Cuentas).

## Lo que el manual omite (no son contradicciones)
Consultorio por franja (HU-18, HU-19), límite de sobreturnos (HU-22), permiso de solo lectura para sedes (HU-26), historial de cambios (HU-29), regla de 24 h (HU-32), sedes (facturación por sede, 03-reunion [01:56]).

## Preguntas abiertas

| ID | Pregunta | Vinculada a | A quién preguntar |
|---|---|---|---|
| PA-01 | ¿El mail de producción trae el link de cancelación? | C-01 | Líder técnico (Nico Ferrari) |
| PA-02 | ¿Cuántos de los 2.800 Ausentes avisaron? ¿Cómo medirlo si no hay dónde registrarlo? | C-04 | Líder técnico y recepción de Los Aromos |
| PA-03 | ¿Sigue en pie la fecha de recordatorios para fin de trimestre? | C-05 | Head of Product (Andrés Molina) y Cuentas |
| PA-04 | ¿Por qué faltan los pacientes? | C-06 | Pacientes con turnos en estado Ausente |
| PA-05 | ¿Cuál es el ausentismo de las otras clínicas? | C-08 | Cuentas (Carla Ríos) |
| PA-06 | ¿Quién pidió la regla de 24 h (D-04) y con qué datos? | C-02 | Head of Product y líder técnico |
| PA-07 | ¿Canal, costo y quién paga los recordatorios? | F4 [04:30] | Head of Product y líder técnico |
| PA-08 | ¿Qué se hace si el paciente responde un mensaje? Hoy nada recibe mensajes. | F4 [05:15] | Líder técnico |
| PA-09 | ¿De dónde sale el "hasta 80%" de AvisaTurno? ¿Es cierto que todos los competidores tienen recordatorios? | F6, F3 [04:44] | Cuentas y fuentes externas |
| PA-10 | ¿Cuál es el plazo exacto prometido a Los Aromos y qué más los hace mirar a la competencia (huecos, teléfono)? | F3 [04:19], F7 | Cuentas y dirección de Los Aromos |
| PA-11 | ¿La regla de 24 h aplica también al administrador? | F2 HU-32 | Líder técnico |

## Indicios de las entrevistas [SIMULADO]
Salen de agentes-persona, no son hechos del producto. Detalle y citas en `sintesis-rastreable.md` (HZ-01 a HZ-12).
- Avisar por teléfono: la línea da ocupado y la recepción no llega a atender (HZ-02, HZ-04).
- Hay "Ausentes" que avisaron y no se pudieron cancelar (HZ-03).
- La lista de espera de los huecos está en un cuaderno, fuera de la plataforma (HZ-04).
- Los dos pacientes entrevistados no faltaron por olvido reciente (HZ-07).
