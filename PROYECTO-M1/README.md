# TurnoClaro · Proyecto integrador, Módulo 1

## Quién soy y qué contiene esta carpeta

Soy Gregorio Ignacio Alfano, estudiante de AI Product Builder (PI M1). Esta carpeta junta la base de conocimiento del caso TurnoClaro, el agente que la usa, la investigación con cuatro entrevistas y la página de oportunidad.

```
base-de-conocimiento/   00-indice, 01 a 06, instrucciones-agente
evidencia-agente.md     pruebas del agente (5 preguntas de control + 1 fuera de la base)
investigacion/          hipotesis-y-plan.md, guion.md, entrevistas/
sintesis-rastreable.md  12 hallazgos con cita, fuente, confianza y evidencia
pagina-oportunidad.html journeys, árbol de oportunidades, respuesta al pedido
registro-revision-ia.md correcciones hechas a lo que propuso la IA
```

## Cómo se conecta el agente a la base

Herramienta: un Proyecto de claude.ai (Claude), con la base de conocimiento cargada como conocimiento del proyecto y las instrucciones del agente como instrucciones del proyecto.

1. En claude.ai, crear un Proyecto nuevo (distinto del proyecto del curso).
2. Cargar los siete archivos de `base-de-conocimiento/` (de `00-indice.md` a `06-preguntas-abiertas.md`) como conocimiento.
3. Pegar el contenido de `instrucciones-agente.md` en las instrucciones del proyecto.
4. Abrir un chat dentro del proyecto y hacer las preguntas de `evidencia-agente.md`; hacer la pregunta fuera de la base también en un chat nuevo sin contexto, y pegar las respuestas.

## Problema priorizado

Quien no va a poder ir a un turno no tiene una forma fácil de avisar a tiempo, así que el turno queda ocupado hasta el cierre del día y cuenta como "Ausente".
El pedido de recordatorios cubre solo una parte; en lo entrevistado el olvido casi no aparece.

## Decisiones principales y por qué

- **Contradicciones del kit sin resolver por mi cuenta.** Se registraron C-01 a C-08 y quedaron como SIN CONFIRMAR o DESACTUALIZADO, con la pregunta abierta y a quién hacérsela. Ejemplo: el link de cancelación (manual vs. HU-31).
- **Cuatro entrevistas:** Lucía y Héctor (pacientes), Marta (recepción) y Carla (Cuentas), para cubrir el lado del paciente, de la clínica y del negocio. No se entrevistó a la profesional (Silvia Paz); es un límite de la investigación.
- **Evidencia simulada.** Las entrevistas fueron con agentes-persona; todo lo que sale de ellas está marcado así y con confianza Baja o Media.
- **Se cuestiona la regla de 24 h (D-04).** Deja turnos con aviso contados como Ausente y no se sabe quién la pidió.
- **Se cuestiona el pedido.** No se propone construir solo recordatorios, sino medir primero, revisar la regla y probar un recordatorio que permita avisar.
- **Identificadores propios:** hipótesis H1 a H8, hallazgos HZ-01 a HZ-12, contradicciones C-xx, preguntas abiertas PA-xx, registro R-xx.

## Herramientas de IA usadas en cada paso

| Paso | Herramienta | Uso |
|---|---|---|
| 1 Base de conocimiento | Claude (chat) | Armar y ordenar los archivos de la base y las instrucciones del agente. |
| 2 Hipótesis y guion | Claude (chat y Claude Docs) | Proponer hipótesis y guiones inicial y corregido; revisar contra la lista de preguntas a evitar. |
| 3 Entrevistas | Sala de entrevistas (agentes-persona) | Hacer las cuatro entrevistas y recibir devolución sobre las preguntas. |
| 4 Síntesis | Claude (chat) | Extraer hallazgos y citas de las respuestas; las citas se cotejaron contra las transcripciones completas. |
| 5 Página de oportunidad | Claude (chat) | Redactar la página a partir de la síntesis y del kit. |
