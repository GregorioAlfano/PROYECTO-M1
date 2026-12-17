# Registro de revisión de la IA

Cada entrada dice qué se le pidió al agente, qué produjo, qué se corrigió y por qué.

### R-01 · Paso 1 · Base de conocimiento, primera versión
- Pedido: armar los nueve archivos de la base con marcas para lo no confirmado y las contradicciones entre fuentes.
- Resultado: un glosario de 13 términos y las contradicciones en formato libre, sin identificador ni indicación de a quién preguntar.
- Corrección: glosario ampliado a 15 términos; contradicciones reescritas como C-01 a C-08 con las dos fuentes, el estado y la pregunta abierta (PA-xx) a la que pasan.
- Motivo: la consigna pide 15 términos y el formato de contradicción registrada con estado y pregunta abierta.

### R-02 · Paso 3 · Guion de entrevista a pacientes
- Pedido: aplicar al guion la lista de tipos de pregunta que inducen (futuro, sugerida, cerrada, generalización, terceros, idea propia, opciones elegidas, doble, jerga, monto).
- Resultado: una primera corrección que todavía dejaba generalizaciones y preguntas cerradas, como "Contame cómo te venís atendiendo", "¿Cada cuánto vas?" y "¿Hay algo que no te pregunté?".
- Corrección: se reescribieron doce preguntas y la tabla de revisión quedó con las columnas Pregunta inicial, Problema y Pregunta corregida.
- Motivo: contra la lista, esas preguntas traían lo que la persona cree que hace y no lo que hizo.

### R-03 · Paso 3 · Guion de recepción
- Pedido: guion inicial, guion corregido e hipótesis para una persona de recepción.
- Resultado: tablas que empezaban en "Antes de empezar" y no incluían los bloques Objetivo y A quién entrevistar.
- Corrección: se agregaron los dos bloques al guion inicial y al corregido.
- Motivo: la estructura pedida para el guion los incluye; lo detecté al revisar el guion bloque por bloque.

### R-04 · Paso 3 · A quién entrevistar
- Pedido: sugerir a quién entrevistar para que las entrevistas queden equilibradas.
- Resultado: una sugerencia condicional (Héctor o Silvia) basada en suponer qué entrevistas ya estaban hechas.
- Corrección: al aclarar que ya había entrevistado a una paciente, recepción y Cuentas, se eligió a Héctor y se dejó a la profesional como límite de la investigación.
- Motivo: con dos pacientes se puede comparar si lo que cuenta uno se repite; sin profesional falta la mirada del consultorio.

### R-05 · Paso 1 · Link de cancelación
- Pedido: releer el kit completo antes de ordenar las contradicciones.
- Resultado: la primera base marcaba el link de cancelación del manual como [DESACTUALIZADO].
- Corrección: C-01 pasó a SIN CONFIRMAR y se abrió PA-01 para el líder técnico.
- Motivo: el manual v1.2 dice que el mail trae el link y el tablero (HU-31) dice que se descartó, pero ninguna fuente dice si el que existía se quitó. La corrección la propuso el agente al releer; falta confirmarla.

### R-06 · Paso 4 · Primera síntesis
- Pedido: síntesis rastreable de las cuatro entrevistas.
- Resultado: doce hallazgos con cita, fuente y confianza; cuatro frases dejadas afuera por ser promedio elocuente.
- Corrección: se cotejaron las 14 citas contra las cuatro transcripciones completas. Todas figuraban textuales, así que no se cambió ninguna cita; se dejó constancia del cotejo en la sección Límites de la síntesis.
- Motivo: una síntesis hecha por la IA puede atribuir frases que nadie dijo; cada cita se verificó en su fuente antes de darla por buena.

### R-07 · Paso 5 · Página de oportunidad
- Pedido: página con journeys, árbol de oportunidades, problema priorizado, respuesta al pedido y qué validar.
- Resultado: la primera versión vinculaba el dolor "quien no agenda depende de acordarse" a HZ-08, pero HZ-08 dice lo contrario: quien agenda con alarma no falta. Además, la oportunidad O4 citaba HZ-06, 07 y 08 sin incluir HZ-11.
- Corrección: se reescribió el dolor como "quien lo agenda con alarma no falta; ahí un recordatorio suma poco (HZ-08)", y O4 pasó a citar HZ-06, 07, 08 y 11 (3 de 4 personas).
- Motivo: cada dolor tiene que decir lo que el hallazgo dice. Se detectó al releer la página contra la tabla de la síntesis.

### R-08 · Paso 1 · Evidencia del agente
- Pedido: completar `evidencia-agente.md` con las respuestas a las preguntas de control.
- Resultado: la IA redactó las respuestas del agente y del chat sin contexto sin haber corrido la prueba en la herramienta.
- Corrección: se reemplazaron por las respuestas reales del agente (Proyecto de claude.ai con la base cargada) y del chat sin contexto, pegadas por Gregorio. Las respuestas redactadas por la IA se descartaron.
- Motivo: la consigna pide hacerle las preguntas al agente; una respuesta escrita por la IA no prueba que el agente funcione.
