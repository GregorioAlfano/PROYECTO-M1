# Hipótesis y plan de investigación

Fuentes del kit: F1 manual, F2 tablero, F3 reunión trimestral, F4 refinamiento sprint 3, F5 reporte de ausentismo, F6 folleto AvisaTurno, F7 mail del pedido (ver `base-de-conocimiento/00-indice.md`).

## 1. El pedido y el problema

**Pedido (F7, F3):** Carla Ríos pide "recordatorios por mensaje antes de fin de trimestre" para retener a Los Aromos.

**Problema reformulado**
- **Quién:** las clínicas clientes, en especial Los Aromos (el cliente más grande), con su recepción, sus profesionales y sus pacientes; y Cuentas, que tiene que retenerlas.
- **Qué le pasa:** una parte de los turnos termina en estado Ausente: 18,9% de 14.850 turnos dados entre julio y septiembre en tres clínicas, 20,4% en Los Aromos (F5). El horario queda sin usar ("el médico se queda mirando la pared", F3 [02:54]).
- **Cuándo:** en cada trimestre; las quejas llegaron a Cuentas de cinco clínicas (F3 [02:29]). Las especialidades más altas en Los Aromos son traumatología (24%) y clínica médica (23%) (F5).
- **Qué consecuencia tiene:** huecos en la agenda y riesgo de perder a Los Aromos, que evalúa a AvisaTurno (F3 [03:12], F7).
- **Cómo se sabe y con qué límite:** por el reporte de ausentismo. Pero "Ausente" también incluye a quien avisó con menos de 24 h y no se pudo cancelar (F5 nota, F2 BUG-57), y nadie habló con pacientes (F3 [05:54], F4 [05:24]). Se sabe cuánto es "Ausente", no por qué.

**Pregunta de investigación:** ¿por qué terminan vacíos los turnos y qué parte de eso se resuelve con un recordatorio?

## 2. Hipótesis

Cada hipótesis dice cómo sabríamos que es falsa, qué pistas hay en el kit y a quién preguntar. Los números de la columna "Guion" remiten a la numeración de cada entrevista en `guion.md` (P = pacientes, R = recepción, CR = Cuentas).

### H1 · Olvido
Creemos que una parte de los pacientes falta porque se olvida del turno.
- Es falsa si: los pacientes que no fueron cuentan que se acordaban de la fecha y la tenían agendada.
- Pistas en el kit: F3 [03:30] ("la gente se olvida", opinión de Carla); F3 [05:54] y F4 [05:24] (nadie habló con pacientes); F2 HU-58.
- A quién preguntar: pacientes con un turno reciente al que no fueron.
- Guion: P1.

### H2 · Anticipación
Creemos que con turnos dados con mucha anticipación cambia la necesidad del paciente o su disponibilidad antes de la fecha.
- Es falsa si: quienes faltan a turnos dados con poca anticipación son tantos como quienes faltan a turnos dados con mucha.
- Pistas en el kit: F1 §3 (60 días por defecto); F3 [03:30] (turno "para dentro de un mes y medio"); F3 [06:29] (Plaza Norte, traumatología con agenda llena a dos meses); F5 (traumatología 24%, clínica médica 23%).
- A quién preguntar: pacientes y profesionales.
- Guion: P2, R5.

### H3 · Dificultad para avisar
Creemos que muchos pacientes saben que no van a ir, pero no logran avisar o avisar les cuesta.
- Es falsa si: los pacientes que no fueron cuentan que avisaron sin problemas, o que nunca lo intentaron.
- Pistas en el kit: F3 [04:19] (una sola línea y la recepción "no da abasto"); F2 HU-31 (sin link de cancelación para el paciente); F1 §6 (el link figura en el manual).
- A quién preguntar: pacientes y recepción.
- Guion: P3, R2.

### H4 · Regla de 24 horas
Creemos que parte de los "Ausentes" sí avisó, pero llegó tarde y no se pudo cancelar.
- Es falsa si: al revisar una muestra de Ausentes con la recepción, casi ninguno había avisado.
- Pistas en el kit: F2 HU-32 y BUG-57; F4 [01:36] y [02:12] (no hay dónde registrar el aviso); F5 (nota al pie).
- A quién preguntar: recepción y líder técnico.
- Guion: P4, R1, CR1.

### H5 · Canal
Creemos que el mail de confirmación no se ve o no se usa.
- Es falsa si: los pacientes cuentan que leyeron el mail y lo usaron.
- Pistas en el kit: F1 §6 y §9; F3 [03:51] (Carla: "el mail no lo lee nadie"); F4 [04:30] (el mail ya existe y es barato).
- A quién preguntar: pacientes, en especial mayores.
- Guion: P5.

### H6 · Huecos
Creemos que cuando se libera un horario cuesta dárselo a otro paciente.
- Es falsa si: la recepción cuenta que reocupa casi todos los horarios que se liberan.
- Pistas en el kit: F1 §9 (la plataforma no avisa a otros pacientes); F3 [04:19] (la directora habla de huecos).
- A quién preguntar: recepción.
- Guion: R3.

### H7 · Registro de atención
Creemos que algunos "Ausentes" sí se atendieron, pero no se registró la atención.
- Es falsa si: la recepción cuenta que registra a todos los pacientes atendidos antes del cierre.
- Pistas en el kit: F1 §7 ("es importante que la recepción registre la atención"); F5 (definición de Ausente).
- A quién preguntar: recepción y profesionales.
- Guion: R4.

### H8 · Retención
Creemos que Los Aromos evalúa irse por más motivos que la falta de recordatorios.
- Es falsa si: la dirección de Los Aromos dice que los recordatorios son el único motivo.
- Pistas en el kit: F3 [04:19] (huecos y teléfono); F6 (el folleto); F7.
- A quién preguntar: Cuentas y la dirección de Los Aromos.
- Guion: CR3.

**Hipótesis de Cuentas que no tienen entrevista propia en esta tabla:** CR2 (la causa no viene de hablar con pacientes), CR4 (el rechazo a que el paciente cancele no es igual en todas las clínicas) y CR5 (el problema varía según clínica y especialidad). CR2 queda cubierta por el hecho de entrevistar pacientes; CR4 y CR5 quedan sin evidencia.

## 3. Plan de investigación

**Qué queremos saber**
1. Qué pasa entre que el paciente saca el turno y el día de la consulta (H1, H2, H5).
2. Qué pasa cuando el paciente quiere avisar o cambiar (H3, H4).
3. Qué pasa en la recepción con los avisos, los huecos y el registro (H4, H6, H7).
4. Qué dijeron las clínicas y qué es interpretación de Cuentas (H8).

**A quién entrevistar y por qué** (cuatro entrevistas)
| Orden | Persona | Por qué |
|---|---|---|
| E1 | Lucía Ferreyra, paciente | Primera mirada del paciente, sobre cómo se organiza con los turnos. |
| E2 | Marta Gómez, recepción de Los Aromos | Ve avisos, ausencias y huecos desde adentro; Cuentas dijo que sabe poco de recepción. |
| E3 | Carla Ríos, Cuentas | Origen del pedido: separar lo que dijeron las clínicas de lo que ella interpreta. |
| E4 | Héctor Benítez, paciente | Segunda mirada de paciente, para comparar con Lucía y ver si lo que contó ella se repite. |

**A quién no se entrevistó:** la doctora Silvia Paz (profesional). Queda como límite: falta la mirada del consultorio sobre las ausencias.

**Qué fuentes del kit ya dan pistas:** F5 (qué especialidades faltan más), F2 BUG-57 y F4 [01:36] (avisos tardíos), F3 [04:19] (huecos y teléfono), F3 [05:54] (nadie habló con pacientes).

**Cómo se trata lo que salga:** todo lo que digan los agentes-persona es evidencia simulada y se valida con personas reales antes de decidir (ver `pagina-oportunidad.html`).
