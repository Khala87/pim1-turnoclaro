# 03 · Flujos principales

> Cada paso con su fuente. `[SIN CONFIRMAR]` marca lo que dos fuentes describen distinto o lo que el kit no documenta.

## FL-01 · Configurar la agenda de un profesional
*Configuración → Profesionales → Agenda* (F1, §3)

1. Elegir días de atención y horario de cada día (puede haber más de una franja por día).
2. Definir duración del turno — default **20 minutos**, configurable por especialidad.
3. Si el profesional atiende varias especialidades, una franja por cada una.
4. Guardar: la agenda queda disponible para recepción **de inmediato**.

Relacionado: cada franja puede tener consultorio asignado (F2, HU-18). Feriados y ausencias se bloquean desde *Agenda → Bloquear días*; si había turnos dados, la plataforma lista los afectados **para que recepción avise a los pacientes** — el aviso lo hace una persona, no el sistema (F1, §3).

## FL-02 · Dar un turno
*Turnos → Nuevo turno* (F1, §4)

1. Buscar especialidad o profesional.
2. La plataforma muestra los primeros horarios libres; se avanza por semana **hasta el límite de anticipación** (default 60 días).
3. Elegir horario y cargar datos del paciente: nombre y apellido, documento, teléfono y **mail (opcional, "recomendado")**.
4. Confirmar → el turno queda en **Reservado**; si hay mail cargado, se dispara FL-04.

Si el paciente ya existe, al escribir el documento se completan los demás datos. Hay validación de documento duplicado (F2, HU-38).

> ⚠️ El mail es opcional. **Nadie midió qué porcentaje de pacientes lo tiene cargado.** Carla: *"en Los Aromos hay mucho paciente grande, que el mail ni lo abre"* (F3, 03:51). → **PA-04**

## FL-03 · Dar un sobreturno
(F1, §5)

1. Desde la agenda del día, botón **+ Sobreturno** sobre el horario elegido.
2. Se ve debajo del turno original, con ícono y color distintos (F2, HU-21).
3. Funciona igual que un turno común: mismos estados, mismo mail de confirmación.

Límite diario configurable por profesional; **default sin límite** (F2, HU-22).

> ⚠️ Los sobreturnos **se cuentan como turnos dados** en el reporte de ausentismo (F5, nota al pie).

## FL-04 · Mail de confirmación
(F1, §6)

Se envía automáticamente al dar el turno, desde la casilla de notificaciones, con:
- fecha, hora y profesional;
- dirección de la clínica y consultorio;
- indicaciones generales cargadas por la clínica (*Configuración → Comunicaciones*);
- **un link de cancelación** — `[SIN CONFIRMAR]`, **ver C-01**: la HU-31 figura como Descartado.

**Es el único mensaje que el paciente recibe en todo el recorrido** (F1, §9: *"Por ahora, la plataforma envía solamente el mail de confirmación en el momento de dar el turno"*).

## FL-05 · Cancelar un turno
(F1, §7; F2 HU-32, T-33)

1. Desde la agenda, abrir el turno y tocar **Cancelar**.
2. El horario vuelve a quedar libre en la agenda.

**Quién puede y cuándo:** `[SIN CONFIRMAR]` — **ver C-02**. El manual dice *"en cualquier momento antes de su horario"*; la HU-32 (Hecho) deshabilita el botón con menos de 24 h para recepción, con el texto *"No se puede cancelar con menos de 24 h de anticipación."*

**El paciente:** solo por el link del mail, si ese link existe (**C-01**). Si no, tiene que llamar a la clínica.

> 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** La recepción confirma el bloqueo funcionando: *"el botón está apagado... el turno queda ahí y a la noche figura como Ausente"* (`e2-marta-gomez.md`). Y del lado del paciente, llamar tampoco funciona: *"llamé tres veces, pero daba ocupado"* (`e4-hector-benitez.md`). **PA-02 sigue abierta.**

## FL-06 · Cierre del día: paso automático a Ausente
(F1, §7)

Al cierre de cada día, la plataforma revisa los turnos que siguen en **Reservado** y los pasa automáticamente a **Ausente**.

> ⚠️ **Acá nace el BUG-57.** Un paciente que avisó con menos de 24 h no pudo ser cancelado (FL-05), quedó en Reservado y este proceso lo convierte en Ausente. Vale Sosa: *"en el reporte cuenta igual que alguien que no vino y no avisó"* (F4, 01:36). Estado: Abierto, prioridad baja. → **PA-05**

Corrección de un Atendido marcado por error: se puede el mismo día; al día siguiente lo corrige el administrador desde *Reportes → Correcciones* (F1, §9).

## FL-07 · Consultar el reporte de ausentismo
*Reportes → Ausentismo* (F1, §8; F2 HU-44, HU-45, T-54)

1. El administrador ve el % de turnos Ausente sobre el total de turnos dados.
2. Filtro por mes — y, desde la v2, por **rango de fechas libre** (HU-45).
3. Total de la clínica y detalle por especialidad.
4. **Export a planilla** (HU-44) — el manual todavía lo lista como *"próximamente"*: **ver C-03**.

La consulta se optimizó porque en Los Aromos tardaba *"más de treinta segundos para un trimestre"* (F4, 00:18; F2, T-54).

## FL-08 · Un horario se libera
(F1, §9)

1. El turno se cancela (FL-05) → el horario vuelve a aparecer **libre** en la agenda.
2. La recepción puede darlo normalmente.
3. **La plataforma no envía avisos a otros pacientes.**

> ⚠️ **No existe lista de espera ni reasignación automática.** Un turno liberado solo se vuelve a llenar si alguien llama justo o si la recepción se acuerda de ofrecerlo. Este flujo es el que conecta directamente con el problema de negocio declarado — *"huecos en la agenda"* — y hoy está vacío de producto.

> 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** **Existen dos workarounds manuales que el producto no conoce:**
> 1. **El cuaderno.** La recepción anota en papel a quien espera un lugar, pero no llega a llamar: *"tenía gente esperando en el cuaderno y no llegué a llamar, porque en ese momento sonaba el teléfono y tenía el mostrador lleno"* (`e2-marta-gomez.md`).
> 2. **El sobreturno.** La profesional tapa parte de los huecos con sobreturnos: *"dos de esos huecos se taparon porque me pedían sobreturnos y yo los metía ahí"* (`e3-silvia-paz.md`).
>
> Hay demanda identificada para esas horas. Lo que falta no es demanda: es el modo de conectarla con el hueco.
