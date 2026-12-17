# 01 · Producto y negocio

## Qué es TurnoClaro

Plataforma **web** para organizar los turnos de clínicas y consultorios. Desde el navegador, la clínica carga profesionales, especialidades y consultorios, arma la agenda de cada profesional, y **la recepción da los turnos** a los pacientes que llaman por teléfono o se acercan al mostrador (F1, §1).

No requiere instalación: alcanza con una computadora con internet y un usuario habilitado por el administrador de la clínica (F1, §1).

> **Restricción fundacional:** *"TurnoClaro está pensado para que la clínica administre su agenda. **Los pacientes no tienen usuario en la plataforma**."* (F1, §1). Ver `05-decisiones.md`, D-01.

Empresa de unas 25 personas; la usan 40 clínicas clientes (enunciado del caso; no figura en el kit).

## A quién le vende

| Cliente | Qué se sabe | Fuente |
|---|---|---|
| **Centro Médico Los Aromos** | Cliente más grande. 12 consultorios, *"como el doble que el segundo"*. ~3.000 turnos/mes. *"La mitad de los clientes de zona oeste llegaron por ellos."* | F3 (02:54, 04:02) |
| Consultorios Plaza Norte | Pidió anticipación configurable por especialidad: *"los traumatólogos tienen la agenda llena hasta dentro de dos meses"*. | F3 (06:29), F5 |
| Instituto Kinésico del Oeste | El de menor ausentismo del reporte (13,3%). | F5 |
| Odontología del Parque | No renovó todavía: pidió un mes más por cambio de dueño. *"No creo que sea precio."* | F3 (00:12, 00:46) |
| Centro de diagnóstico por imágenes | Cliente nuevo, 4 equipos. Turnos de duración muy distinta según el estudio; se resuelve con *"una especialidad por estudio"* — *"no es lindo pero funciona"*. | F3 (01:05, 01:31) |
| Consultorio de salud mental | Cliente nuevo, 6 profesionales. Turnos fijos semana a semana. | F3 (01:05, 01:45) |

## Modelo de negocio

- Abono que **escala con la cantidad de profesionales**: *"Dos pidieron sumar profesionales, así que el abono sube"* (F3, 00:12). `[SIN CONFIRMAR]` cómo está armado el precio exactamente.
- Existe un **descuento por pago anual** (F3, 00:46).
- Renovaciones del trimestre pasado: **6 de 7** renovaron (F3, 00:12).
- La facturación es **por clínica**, no por sede. Tres clínicas pidieron facturar por sede; Andrés lo derivó a Administración (Martín) por considerarlo *"más de administración que de producto"* (F3, 01:56–02:08).
- **Riesgo de churn concentrado:** Los Aromos no solo es el cliente más grande, también es la principal fuente de recomendaciones (F3, 04:02).

## Qué hace hoy la plataforma

| Función | Detalle | Fuente |
|---|---|---|
| Configurar agenda por profesional | Días, franjas horarias, duración de turno (default **20 min**, configurable por especialidad). | F1 §3 |
| Anticipación máxima | Con cuántos días de anticipación se pueden dar turnos. Default **60 días**. Parámetro **general de la clínica**. | F1 §3, §9 |
| Bloquear días | Feriados y ausencias. Si había turnos dados, muestra la lista para que recepción avise. | F1 §3 |
| Dar un turno | Búsqueda por especialidad o profesional; datos del paciente: nombre, documento, teléfono y **mail (opcional)**. | F1 §4 |
| Sobreturnos | Turno extra en el mismo horario que otro reservado. Indicador visual; límite diario configurable por profesional, **default sin límite**. | F1 §5, F2 HU-21, HU-22 |
| Mail de confirmación | Automático al dar el turno, si hay mail cargado. | F1 §6 |
| Estados del turno | Reservado · Atendido · Cancelado · Ausente. | F1 §7 |
| Paso automático a Ausente | Al cierre del día, todo lo que sigue en Reservado pasa a Ausente. | F1 §7 |
| Reporte de ausentismo | % de turnos Ausente sobre turnos dados, por clínica y por especialidad. v2 con export a planilla y rango de fechas libre. | F1 §8, F2 HU-44, HU-45 |
| Agenda por consultorio | Asignación de consultorio por franja y vista del día por consultorio. | F2 HU-18, HU-19 |
| Historial de cambios de un turno | Quién lo dio, modificó o canceló. Pedido de soporte. | F2 HU-29 |
| Permiso "solo lectura" | Para recepción de sede secundaria. | F2 HU-26 |
| Bloqueo de cancelación < 24 h | El botón Cancelar queda deshabilitado para recepción. | F2 HU-32 · **ver C-02** |

## Qué NO hace hoy

| No hace | Fuente |
|---|---|
| **Recordatorios antes del turno.** *"Por ahora, la plataforma envía solamente el mail de confirmación en el momento de dar el turno."* | F1 §9; F2 HU-58 (Por hacer, sin estimar) |
| **Avisar a otros pacientes cuando se libera un horario.** *"El horario vuelve a aparecer como libre en la agenda... La plataforma no envía avisos a otros pacientes."* No hay lista de espera. | F1 §9 |
| **Que el paciente saque un turno por su cuenta.** | F1 §9 |
| **Recibir mensajes del paciente.** *"Hoy no tenemos nada que reciba mensajes, solo mandamos."* | F4 (05:00) |
| **Anticipación por especialidad.** *"No en esta versión."* Pedido de Plaza Norte, dejado *"abajo en la lista"*. | F1 §9, F3 (06:29–07:02) |
| **Registrar que el paciente avisó.** *"El turno no tiene un estado intermedio, ni un campo de observación que se pueda filtrar."* | F4 (02:12) |
| Facturación por sede. | F3 (01:56) |

---

## Métricas que el negocio mira

### Ausentismo

**Definición según el producto:** porcentaje de turnos en estado **Ausente** sobre el **total de turnos dados** en el período (F1, §8).

**Definición según la nota al pie del export** (F5):
> *"Se consideran ausentes los turnos sin registro de atención al cierre del día, **incluidos los que no pudieron cancelarse por la regla de anticipación mínima**. Porcentaje calculado sobre el total de turnos dados en el período. **Los sobreturnos se cuentan como turnos dados**."*

### Los números del trimestre (julio–septiembre, F5)

| Clínica | Turnos dados | En estado Ausente | % |
|---|---|---|---|
| Centro Médico Los Aromos | 9.120 | 1.860 | 20,4% |
| Consultorios Plaza Norte | 3.480 | 640 | 18,4% |
| Instituto Kinésico del Oeste | 2.250 | 300 | 13,3% |
| **Total** | **14.850** | **2.800** | **18,9%** |

Por especialidad en Los Aromos: Traumatología 24% · Clínica médica 23% · Ginecología 17% · Pediatría 15% · Kinesiología 12%.

### ⚠️ Cuatro reparos sobre este número

El *"uno de cada cinco turnos queda vacío"* de F7 y F3 (02:29) es el dato que sostiene todo el pedido. Antes de usarlo:

1. **El numerador incluye pacientes que sí avisaron.** Es el **BUG-57** (F2, estado Abierto, prioridad baja): si el paciente avisa con menos de 24 h, recepción no puede cancelar por la regla de la HU-32, el turno queda en Reservado y al cierre del día pasa a Ausente. Vale Sosa lo planteó en el refinamiento: *"en el reporte cuenta igual que alguien que no vino y no avisó"* (F4, 01:36). `[SIN CONFIRMAR]` cuántos de los 2.800 son de este tipo. → **PA-05**
2. **El denominador incluye sobreturnos** (F5, nota al pie), que por definición son turnos extra sobre un horario ya ocupado (F1, §5). `[SIN CONFIRMAR]` cuántos hay y cómo mueven el porcentaje. → **PA-06**
   - 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** **El mismo hueco puede contarse dos veces.** La Dra. Paz tapa huecos con sobreturnos: *"dos de esos huecos se taparon porque me pedían sobreturnos y yo los metía ahí"* (`e3-silvia-paz.md`). El turno original suma al numerador como Ausente **y** el sobreturno suma al denominador. → **PA-06**
3. **La muestra son 3 clínicas.** El reporte cubre tres de las clientes; Carla dice que el ausentismo *"ya me lo trajeron cinco clínicas este trimestre"* (F3, 02:29). El promedio no es el de la base de clientes. → **PA-07**
4. **"Uno de cada cinco" es 20%; el total del reporte es 18,9%.** La cifra que circula es la de Los Aromos (20,4%), no el promedio.

> **Advertencia de método:** Andrés decidió dejar el BUG-57 en baja con el argumento *"el turno igual quedó vacío... para la clínica el hueco es el hueco"* (F4, 02:32). Como medida **operativa** del hueco, es válido. Como evidencia de que **los pacientes se olvidan**, no lo es: mezcla a quien no apareció con quien avisó y no pudo cancelar.

---

## Competencia

### AvisaTurno (F6)

Folleto comercial entregado **en mano** a la dirección de Los Aromos este trimestre.

- Recordatorio automático por **mensajería instantánea**, **48 h y 24 h antes** del turno.
- Mensajes personalizados con nombre del profesional y dirección.
- Panel de control con estadísticas en tiempo real.
- *"Se integra con tu agenda en minutos."* `[SIN CONFIRMAR]` si se integra con TurnoClaro o lo reemplaza. → **PA-08**
- Soporte humano de lunes a viernes. Prueba de 30 días.

**La promesa:** *"Reducí el ausentismo hasta un 80%."*

> ⚠️ **El 80% no tiene respaldo.** El folleto no da muestra, período, metodología ni definición de ausentismo. Los testimonios están firmados con inicial ("Laura M.", "Dr. Pablo R.", "Gabriela S.") y el volumen se enuncia como *"más de 500 profesionales"*. Andrés lo dice en la reunión: *"ochenta me parece mucho"* — y Carla responde *"bueno, aunque sea la mitad"* (F3, 03:28–03:30), que es negociar sobre un número sin fuente.

### Qué costaría igualarlo (F4, 04:30–05:15, Nico Ferrari)

| Canal | Qué implica |
|---|---|
| **Mail** | *"Agregar un proceso programado que corra todos los días y mande a los turnos del día siguiente. Eso es barato."* La infraestructura de mails ya existe. |
| **Mensajería instantánea / SMS** | **Costo por envío** (*"centavos por mensaje, pero multiplicalo"*; Los Aromos son ~3.000 turnos/mes). **Plantillas sujetas a aprobación del proveedor**, y cambiar el texto exige otra aprobación. |
| **Respuestas del paciente** | No hay nada que reciba mensajes. Andrés: *"eso por ahora no. Arranquemos por mandar."* |

`[SIN CONFIRMAR]` quién pagaría el costo por mensaje: TurnoClaro o la clínica. Nico lo deja planteado y nadie lo resuelve. → **PA-11**

---

## El pedido de negocio (F7)

Carla Ríos a Andrés, con copia al PO nuevo:

> *"Necesitamos recordatorios por mensaje antes de fin de trimestre. Si puedo ir a Los Aromos con una fecha concreta, los retenemos. Lo demás lo podemos ir mejorando después."*

Formulado como **solución**, no como problema. El problema que declara es: *"les faltan los pacientes"*, y la causa que asume es el olvido — *"la gente saca el turno, se lo dan para dentro de un mes y medio, y se olvida. A mí me pasa con el dentista."* (F3, 03:30).

**Nadie validó esa causa con un paciente.** Ver `06-preguntas-abiertas.md`, PA-09.
