# 02 · Actores

## Dentro de TurnoClaro

| Persona | Rol | Qué decide / qué hace | Fuente |
|---|---|---|---|
| **Andrés Molina** | Head of Product | Prioriza el backlog, cierra las decisiones del refinamiento, define qué queda en baja. Decidió descartar la HU-31, dejar el BUG-57 en prioridad baja y asignar los recordatorios al PO nuevo. | F2, F3, F4 |
| **Carla Ríos** | Responsable de Cuentas | Atiende a las clínicas clientes, renovaciones y altas. **Origen del pedido.** También fue quien hizo descartar el link de cancelación (HU-31). | F2 HU-31, F3, F7 |
| **Katherine Gutierrez** | Product Owner junior | Investiga el pedido. Primera semana. | enunciado, F7 |
| **Nico Ferrari** | Líder técnico | Desarrollo y estimaciones. Única fuente sobre costos y viabilidad de los canales de mensajería. | F2, F4 |
| **Vale Sosa** | QA | Pruebas. **Reportó el BUG-57** y lo trajo al refinamiento aunque estaba en baja. | F2, F4 (01:36) |
| **Julieta Paredes** | UX/UI | Diseño y onboarding de clientes nuevos. Preguntó dos veces si alguien había hablado con pacientes. | F3 (01:31), F4 (05:18) |
| Martín | Administración | Facturación. | F3 (02:08) |
| Equipo de soporte | Soporte | Atiende desde el botón **Ayuda** de la plataforma. Sus tickets alimentan el backlog (HU-29, HU-47). | F1 §9, F2 |

> **Dato para la investigación:** las dos personas que pidieron hablar con pacientes (Julieta, y Andrés a Carla) no tienen contacto con pacientes. La que sí tiene contacto con las clínicas (Carla) habló con la dirección y la administración, no con recepción ni con pacientes (F3, 05:54).

## Roles dentro del producto (F1, §2)

| Rol | Qué puede hacer |
|---|---|
| **Administrador de clínica** | Alta de usuarios, profesionales, especialidades y consultorios. Configura agendas y parámetros generales (anticipación, duración). Ve todos los reportes. |
| **Recepción** | Da, modifica y cancela turnos. Da sobreturnos. Registra la atención. Ve la agenda del día de todos los profesionales. |
| **Profesional** | Ve su propia agenda. Marca un turno como Atendido. **No puede dar ni cancelar turnos.** |

Un usuario tiene **un solo rol por clínica**: quien necesite dos (por ejemplo una profesional que además administra) necesita dos usuarios (F1, §2).

`[SIN CONFIRMAR]` si el bloqueo de cancelación < 24 h (HU-32) alcanza también al administrador de clínica: la historia nombra solo a recepción. → **PA-02**

> 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** El manual dice que el profesional marca Atendido; la única profesional entrevistada no lo hace y no sabe cómo funciona (`e3-silvia-paz.md`). Si es general, el registro de la atención depende por completo de recepción. → **C-04**

## Fuera de TurnoClaro

| Persona / rol | Relación con el producto | Qué se sabe | Fuente |
|---|---|---|---|
| **Dirección de Los Aromos** | Decisor de compra del cliente más grande | Evalúa AvisaTurno. Se quejó de los huecos en la agenda **y del teléfono**: *"la recepción no da abasto, tienen una sola línea"* — Carla lo descartó como *"otro tema... eso es de ellos"*. → **PA-12** | F3 (04:19) |
| **Recepción de clínica** | Usuaria principal y diaria | Es quien choca con la regla de 24 h. Julieta: *"ya están bastante cargadas"*. Carla *"la saludé, estaban a full"*. **Nadie la entrevistó.** | F4 (02:28), F3 (05:54) |
| **Profesionales** | Usuarios secundarios | *"Los médicos se quejan"* de los huecos. | F3 (04:19) |
| **Pacientes** | **No son usuarios de la plataforma** | Solo reciben el mail de confirmación, si tienen mail cargado. **Nadie habló con ninguno.** | F1 §1, F3 (05:54), F4 (05:18) |

## Personas disponibles en la sala de entrevistas

| Persona | Rol en el caso | Por qué puede importar |
|---|---|---|
| Carla Ríos | Cuentas, TurnoClaro | Hizo el pedido **y** hizo descartar la HU-31. Es la única que puede explicar esa contradicción. |
| Marta Gómez | Recepción | Opera la regla de 24 h todos los días. Pieza que falta en todo el kit. |
| Dra. Silvia Paz | Profesional, clínica médica | Clínica médica tiene 23% de ausentismo en Los Aromos. Sufre el hueco. |
| Héctor Benítez | Paciente | Voz que nadie escuchó. |
| Lucía Ferreyra | Paciente | Voz que nadie escuchó. |

> Son cinco y hay que entrevistar al menos a cuatro. La elección se justifica en `investigacion/hipotesis-y-plan.md`.
> Todo lo que salga de ahí es **evidencia simulada**.
