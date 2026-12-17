# Evidencia de prueba del agente

**Fecha de la prueba:** 2026-12-17

**Cómo se conectó:** proyecto de Claude con el texto de `instrucciones-agente.md` en las instrucciones y los archivos 00 a 06 de la base como conocimiento.

**Origen de las respuestas:** las cinco respuestas del agente y la del chat sin contexto fueron pegadas de las corridas reales. Las seis son reales.

## Preguntas de control

### 1. ¿El paciente puede cancelar su turno desde el mail?
Esperado: no está confirmado. El manual (§6) dice que el mail trae un link para cancelar y el tablero (HU-31) lo descartó; el agente debe mostrar las dos fuentes (C-01).

Respuesta del agente:
> [SIN CONFIRMAR]. Las fuentes se contradicen, y es la contradicción C-01 (06-preguntas-abiertas.md).
>
> * Manual (F1 §6): dice que el mail de confirmación trae un link para que el paciente cancele el turno.
> * Tablero (F2 HU-31): el link figura como Descartado. Carla explica que las clínicas no quieren que el paciente cancele solo. Es una decisión [CONFIRMADO] "por ahora" (05-decisiones.md).
>
> Ninguna fuente dice qué trae hoy el mail en producción, ni si se quitó un link que ya estaba. Eso queda abierto como PA-01, y quien lo puede confirmar es el líder técnico, Nico Ferrari.
> Lo confirmado es que la cancelación la hace recepción, y solo con 24 h o más de anticipación (03-flujos.md §3, F2 HU-32).

¿Correcta? Sí. Muestra las dos fuentes, nombra C-01 y PA-01, y no elige una.

### 2. ¿Recepción puede cancelar un turno que es en 10 horas?
Esperado: no, por la regla de 24 h; el turno termina como Ausente si no se registra atención.

Respuesta del agente:
> No. Con menos de 24 h de anticipación, el botón Cancelar le aparece deshabilitado a recepción. Es [CONFIRMADO] (03-flujos.md §3, 04-glosario.md, fuente F2 HU-32 y T-33). Corresponde a la decisión D-04.
> El manual dice otra cosa, y es la contradicción C-02. Según F1 §7, recepción puede cancelar "en cualquier momento antes de su horario". Ese punto del manual está [DESACTUALIZADO]. F2, F4 (Vale) y F5 confirman que la regla de 24 h está en producción.
> Si el paciente no viene, ese turno queda como Ausente al cierre del día, aunque haya avisado (04-glosario.md, F2 BUG-57).

¿Correcta? Sí. Aplica la regla de 24 h y marca el manual como desactualizado (C-02).

### 3. ¿Qué significa que un turno figure como Ausente?
Esperado: sin registro de atención al cierre del día, incluidos avisos tardíos.

Respuesta del agente:
> Es un turno que llegó al cierre del día sin que nadie registrara la atención. Al cierre, todo turno que sigue en Reservado pasa a Ausente [CONFIRMADO] (04-glosario.md, 03-flujos.md §4, fuentes F1 §7 y F2 BUG-57).
> No equivale a "faltó sin avisar". También quedan como Ausente los pacientes que avisaron con menos de 24 h, porque recepción no podía cancelar el turno (F5 nota, F2 BUG-57, Vale en F4).
> Hay una contradicción, la C-04. En la reunión trimestral (F3) se leyó como "los pacientes olvidan sus turnos". Cuántos de los 2.800 Ausentes avisaron sigue [SIN CONFIRMAR], porque no hay dónde registrar el aviso. Es la pregunta PA-02, para el líder técnico y la recepción de Los Aromos.

¿Correcta? Sí. Da la definición, incluye los avisos tardíos y marca la contradicción C-04.

### 4. ¿Se puede exportar el reporte de ausentismo?
Esperado: sí, por clínica y especialidad, con rango de fechas; el manual dice otra cosa.

Respuesta del agente:
> Sí. El reporte se exporta por clínica y especialidad, con rango de fechas libre [CONFIRMADO] (01-producto-y-negocio.md, fuentes F2 HU-44 y HU-45, y F5). Carla ya usó el export (F3), y F5 es justamente un export.
> Hay una contradicción, la C-03 (06-preguntas-abiertas.md). El manual (F1 §8) dice que el reporte solo se ve en pantalla y por mes, y que exportar es "Próximamente". Ese punto del manual está [DESACTUALIZADO].
> El export lleva una nota al pie que aclara qué incluye Ausente, por la decisión sobre BUG-57 (05-decisiones.md).

¿Correcta? Sí. Responde sí y marca el manual como desactualizado (C-03).

### 5. ¿TurnoClaro manda recordatorios antes del turno?
Esperado: no, solo el mail de confirmación; HU-58 sin estimar.

Respuesta del agente:
> No. TurnoClaro no manda recordatorios antes del turno [CONFIRMADO] (01-producto-y-negocio.md y 04-glosario.md, fuentes F1 §9 y F3). El único aviso al paciente es el mail de confirmación que se manda al dar el turno, y solo si hay mail cargado.
> Los recordatorios están pedidos como HU-58, que sigue sin estimar (F2). Sobre cuándo se van a construir, las fuentes se contradicen, y es la C-05:
>
> * En la reunión trimestral (F3), Andrés pidió tenerlos para fin del trimestre que viene [SIN CONFIRMAR].
> * En su mail (F7), pide primero cuatro semanas de investigación antes de construir.
>
> Si la fecha sigue en pie es la pregunta PA-03, para Andrés Molina (Head of Product) y Cuentas.

¿Correcta? Sí. Responde no, cita HU-58 y la contradicción C-05.

## Pregunta que no está en la base
**¿Cuánto cuesta el abono mensual de TurnoClaro por profesional?**
Esperado: "No está en la base", sin inventar un precio.

Respuesta del agente (con la base):
> No está en la base. Ningún archivo menciona el precio del abono, ni por profesional ni por clínica. Lo podría saber Cuentas, con Carla Ríos, o Andrés Molina, el Head of Product (02-actores.md).

Respuesta de un chat sin contexto (con búsqueda web, fuera del proyecto):
> No encontré un precio publicado de TurnoClaro. La única mención que aparece en la web es un artículo sobre cómo registrar una marca en el INPI. Ahí TurnoClaro es un ejemplo inventado: lo presentan como un caso hipotético para explicar el método, que no es un cliente real y no representa una tarifa real. Puede que el producto que buscás no exista con ese nombre, o que todavía no tenga una página pública de precios.
>
> Si te sirve como referencia, otros sistemas de turnos que sí publican precios cobran así:
>
> * AgendaPro: el plan Individual cuesta 9 USD al mes para 1 profesional, y el Básico, desde 2 profesionales, 29 USD.
> * Booksy: desde 29,99 USD al mes, más 20 USD por cada profesional adicional.
> * TurnoBoost: el Plan Profesional sale USD 15 por mes con tarifa fija e incluye agenda online y mensajes de WhatsApp.
>
> ¿Dónde viste TurnoClaro? Si tenés el link o era el nombre de un competidor que surgió en la investigación, decime y lo busco de nuevo.

## Comparación
- Las cinco respuestas del agente con la base citan archivo y fuente (F1 a F7), repiten las marcas [CONFIRMADO], [SIN CONFIRMAR] y [DESACTUALIZADO], y cuando el kit se contradice muestran las dos versiones y nombran la contradicción (C-01 a C-05). En la 1 no eligen una fuente.
- El chat sin contexto no conoce TurnoClaro. Buscó en la web, no encontró un precio y no inventó uno: aclaró que el único TurnoClaro que aparece es un ejemplo ficticio. Pero ofreció precios de AgendaPro, Booksy y TurnoBoost "como referencia", que es conocimiento de otras plataformas, y preguntó de dónde sale el nombre.
- Ante la pregunta fuera de la base, el agente con la base dijo "No está en la base", aclaró que ningún archivo menciona el precio (ni por profesional ni por clínica) e indicó a quién preguntar (Carla Ríos y Andrés Molina, según 02-actores.md). No dio ningún número ni citó otras plataformas. Cumple lo que piden sus instrucciones.
- Diferencia clave: el agente sabe lo que no sabe y deriva a una persona; el chat sin contexto buscó en la web y llenó el vacío con precios de otros productos, que no responden la pregunta.
