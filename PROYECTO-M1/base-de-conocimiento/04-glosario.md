# Glosario (15 términos)

Marcas: [CONFIRMADO] / [SIN CONFIRMAR] / [DESACTUALIZADO]. Fuentes: F1 a F7 (ver 00-indice.md).

| # | Término | Significado | Fuente | Estado |
|---|---|---|---|---|
| 1 | Turno | Cita de un paciente con un profesional, en un horario y consultorio. Lo da siempre la recepción. | F1 §4, §9 | [CONFIRMADO] |
| 2 | Reservado | Turno dado que todavía no ocurrió. | F1 §7 | [CONFIRMADO] |
| 3 | Atendido | La recepción o el profesional registraron que el paciente fue atendido. | F1 §7 | [CONFIRMADO] |
| 4 | Cancelado | Turno cancelado antes de su horario; el horario queda libre. | F1 §7 | [CONFIRMADO] |
| 5 | Ausente | Turno sin registro de atención al cierre del día. Incluye avisos que no se pudieron cancelar. | F1 §7, F5 nota, F2 BUG-57 | [CONFIRMADO] la definición; [SIN CONFIRMAR] cuántos avisaron (ver C-04) |
| 6 | Sobreturno | Turno extra en el mismo horario que otro ya reservado. Se cuenta como turno dado. | F1 §5, F5 nota | [CONFIRMADO] |
| 7 | Franja | Bloque de horario de atención de un profesional, con consultorio. | F1 §3, F2 HU-18 | [CONFIRMADO] |
| 8 | Anticipación máxima | Con cuántos días se pueden dar turnos; parámetro general de la clínica, 60 días por defecto. | F1 §3, §9 | [CONFIRMADO] |
| 9 | Regla de 24 h | Con menos de 24 h el botón Cancelar queda deshabilitado para recepción (decisión D-04). | F2 HU-32, T-33 | [CONFIRMADO] (ver C-02) |
| 10 | Cierre del día | Proceso automático que pasa a Ausente los turnos que siguen en Reservado. | F1 §7, F2 BUG-57 | [CONFIRMADO] |
| 11 | Ausentismo | Turnos en estado Ausente sobre turnos dados en el período, sobreturnos incluidos. | F5 nota, F1 §8 | [CONFIRMADO] el cálculo; [SIN CONFIRMAR] que equivalga a "faltó" (C-04) |
| 12 | Mail de confirmación | Mail automático al dar el turno, si hay mail cargado. Hoy es el único aviso al paciente. | F1 §6, §9 | [CONFIRMADO] que existe |
| 13 | Link de cancelación | Link en el mail para que el paciente cancele solo. El manual lo describe; el tablero lo descartó. | F1 §6, F2 HU-31 | [SIN CONFIRMAR] si existe en producción (C-01) |
| 14 | Recordatorio | Aviso antes del turno. TurnoClaro no lo tiene; está pedido como HU-58, sin estimar. | F1 §9, F2 HU-58, F7 | [CONFIRMADO] que no existe |
| 15 | Cuentas | Área que atiende la relación con las clínicas clientes; a cargo de Carla Ríos. | F3, F7 | [CONFIRMADO] |

Abreviaturas del tablero (no cuentan como términos): HU = historia de usuario, T = tarea, BUG = error (F2).
