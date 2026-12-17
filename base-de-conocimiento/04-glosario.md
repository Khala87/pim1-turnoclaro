# 04 · Glosario

> 18 términos. Los que tienen definición discutida o no documentada quedan marcados y pasan a `06-preguntas-abiertas.md`.

| # | Término | Definición | Cómo se mide / detalle | Fuente | Estado |
|---|---|---|---|---|---|
| 1 | **Turno** | Reserva de un horario con un profesional para un paciente. | Duración default 20 min, configurable por especialidad. | F1 §3, §4 | Confirmado |
| 2 | **Agenda** | Conjunto de franjas horarias de un profesional. Se configura por profesional, no por consultorio. | Puede tener varias franjas por día y consultorio asignado. | F1 §3, F2 HU-18 | Confirmado |
| 3 | **Franja** | Bloque de horario dentro de la agenda de un profesional, con día, horario, especialidad y consultorio. | — | F1 §3 | Confirmado |
| 4 | **Anticipación máxima** | Cuántos días hacia adelante se pueden dar turnos. | Default **60 días**. Parámetro **general de la clínica**, no por especialidad. | F1 §3, §9 | Confirmado |
| 5 | **Anticipación mínima** | Ventana antes del turno en la que ya no se puede cancelar. | **24 h.** El término aparece en la nota al pie del reporte; el manual no lo nombra. | F5, F2 HU-32 | **Ver C-02** |
| 6 | **Sobreturno** | Turno extra dado en el mismo horario que otro ya reservado, cuando la agenda está completa. | Mismos estados y mismo mail que un turno común. Límite diario configurable; default sin límite. **Cuenta como turno dado en el reporte.** | F1 §5, F2 HU-22, F5 | Confirmado |
| 7 | **Reservado** | Turno dado que todavía no ocurrió. | Estado inicial de todo turno. | F1 §7 | Confirmado |
| 8 | **Atendido** | La recepción o el profesional registraron que el paciente fue atendido. | Corregible el mismo día; después, por el administrador. 🔬 En la práctica, la profesional entrevistada **no lo marca nunca**. | F1 §7, §9 | **Ver C-04** |
| 9 | **Cancelado** | Turno cancelado antes de su horario. El horario vuelve a quedar libre. | Puede cancelarlo recepción; el paciente, solo por el link del mail (**C-01**). | F1 §7 | **Ver C-01, C-02** |
| 10 | **Ausente** | Turno sin registro de atención al cierre del día. | Asignado **automáticamente** por el proceso de cierre a todo lo que siga en Reservado. **Incluye los turnos que no pudieron cancelarse por la regla de 24 h.** | F1 §7, F5 | ⚠️ Definición contaminada — **BUG-57** |
| 11 | **Ausentismo** | % de turnos en estado Ausente sobre el total de turnos dados en el período. | Jul–sep, 3 clínicas: **18,9%**. Los Aromos 20,4%. | F1 §8, F5 | ⚠️ Ver reparos en `01-producto-y-negocio.md` |
| 12 | **Turnos dados** | Denominador del reporte: todos los turnos creados en el período. | **Incluye sobreturnos.** Nombre de columna pedido por Carla. | F5, F2 T-46 | Confirmado |
| 13 | **Hueco** | Horario que quedó sin atender. Término de negocio, no del producto. | No es una métrica del sistema. Andrés: *"para la clínica el hueco es el hueco"*. | F3 (04:19), F4 (02:32) | No documentado en producto |
| 14 | **Mail de confirmación** | Único mensaje automático al paciente, enviado al dar el turno. | Solo si hay mail cargado (opcional). | F1 §4, §6 | **Ver C-01** |
| 15 | **Recordatorio** | Mensaje al paciente **antes** del turno. | **No existe en TurnoClaro.** HU-58, Por hacer, sin estimar. | F1 §9, F2 HU-58 | No existe |
| 16 | **Bloquear días** | Marcar fechas sin atención (feriados, ausencias del profesional). | Si había turnos dados, lista los afectados para que **recepción avise**. | F1 §3 | Confirmado |
| 17 | **Clínica** | Cliente de TurnoClaro. Unidad de facturación y de configuración. | Puede tener sedes; la facturación es por clínica, no por sede. | F1 §2, F3 (01:56) | Confirmado |
| 18 | **Plantilla de mensaje** | Texto preaprobado por el proveedor de mensajería instantánea. | Cada cambio de texto exige una nueva aprobación. Relevante solo si se elige ese canal. | F4 (04:30) | Confirmado |
