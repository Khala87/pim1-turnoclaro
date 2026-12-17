# Página de oportunidad · borrador de contenido

> Paso 5 · Este archivo es el **borrador**. La entrega final de esta carpeta es una **página HTML o un PDF**
> (`pagina-oportunidad/index.html` o `pagina-oportunidad/pagina-oportunidad.pdf`).

> Los `H1`…`H12` remiten a `sintesis-rastreable.md`. Los números y cifras del caso vienen de la base de conocimiento; **los valores objetivo son propuestas mías, no datos**, y están marcados como tales.

---

## 1. Journey

Dos recorridos: **paciente** y **recepción**. Cada dolor vinculado a un hallazgo.

### Journey del paciente

| Etapa | Acciones | Emociones | Dolores | Hallazgo |
|---|---|---|---|---|
| **Pide el turno** | Llama o va al mostrador. Le piden nombre, documento, teléfono y, opcionalmente, mail. | Resignación: *"se me hizo bastante lejos, pero qué le va a hacer, es lo que había"*. | Le dan fecha a 6 semanas para algo que le molesta hoy. No hay alternativa más cercana. | H4 |
| **Recibe la confirmación** | Le llega un mail, si dejó mail. | Indiferencia. | No lo lee (*"eso lo mira mi hija"*) o no lo necesita porque ya lo agendó solo. En ninguno de los dos casos el mensaje cumple función. | H5 |
| **Espera** | Pasan las semanas. El motivo de consulta sigue su curso. | Preocupación, y después alivio por otra vía. | El problema se agrava y se resuelve en una guardia. El turno queda sin sentido antes de la fecha. | H4, H11 |
| **Quiere avisar** | Llama a la clínica. | Frustración, y culpa. | Tres llamadas, las tres ocupado. O directamente no llama: *"me da fiaca y ansiedad"*. No hay otro canal. | H2, H3 |
| **No va** | No se presenta. | Culpa: *"me da cosa pensar que ese lugar lo podía haber usado otra persona"*. | Nadie lo contacta después. Para el sistema es un ausente igual que quien no avisó. | H1, H10, H11 |

### Journey de la recepción

| Etapa | Acciones | Emociones | Dolores | Hallazgo |
|---|---|---|---|---|
| **Abre el día** | Mira la agenda. Atiende mostrador y teléfono a la vez. | Tensión desde temprano: *"entre las 8 y las 11 no para"*. | Son tres personas a la mañana y dos a la tarde para ~3.000 turnos al mes. | H2 |
| **Recibe el aviso** | Atiende al paciente que llama para avisar. | Impotencia. | Con menos de 24 h el botón Cancelar está apagado. *"Lo anoté como pude y el turno quedó ahí."* | H1 |
| **Ve el hueco** | Sabe que hay gente esperando esa hora. | Lástima: *"la persona que estaba esperando se queda sin enterarse"*. | La lista de espera está en un cuaderno de papel y hay que llamar de a uno, a mano, justo cuando no da abasto. | H6, H7 |
| **Intenta recuperar** | Si hay un rato libre, llama. | Resignación: *"es casi nunca"*. | La recuperación depende de que sobre tiempo, y nunca sobra. | H7, H12 |
| **Cierra el día** | El sistema pasa a Ausente todo lo que siguió en Reservado. | Frustración acumulada. | *"Ahí están los que avisaron y los que de verdad no vinieron, todos mezclados."* Su trabajo de registrar el aviso no quedó en ningún lado. | H1, H9 |

---

## 2. Árbol de oportunidades

```
Resultado deseado: que una hora reservada que el paciente no va a usar se libere a tiempo
y la use otra persona.

  Métrica principal: % de turnos no utilizados que se reocupan.
    Hoy: no se mide. La plataforma no registra la reocupación (FL-08).
    Objetivo propuesto: poder medirlo en 1 sprint, y llegar a 30% en dos trimestres.

  Métrica de control: % de turnos en estado Ausente que corresponden a pacientes que avisaron.
    Hoy: desconocido (BUG-57, PA-05). Son parte de los 2.800 del trimestre.
    Objetivo propuesto: 0% mal clasificados.

├── O1 · Que el paciente pueda avisar sin depender del teléfono   (H1, H2, H3, H5; 3 de 4)
├── O2 · Que la hora liberada llegue a quien la está esperando     (H6, H7, H12; 2 de 4)
├── O3 · Que el turno se dé más cerca de cuando se necesita        (H4, H11; 2 de 4)
└── O4 · Que el reporte distinga al que avisó del que no vino      (H1, H8, H9; 2 de 4)
```

### Priorización

| Oportunidad | Impacto | Frecuencia | Evidencia | Prioridad |
|---|---|---|---|---|
| **O1** · Avisar sin teléfono | **Alto.** Sin esto, la hora no se libera nunca a tiempo y ninguna otra oportunidad tiene material sobre el cual operar. | **Alta.** Cuatro avisos en un solo lunes, solo los que lograron comunicarse. | **Alta.** 3 de 4, por tres caminos distintos: línea saturada, línea ocupada, rechazo del canal. | **1** |
| **O3** · Dar el turno más cerca | **Alto.** Ataca la causa, no el síntoma: si el turno no se da a seis semanas, el motivo no se resuelve antes. | **Media-Alta.** Traumatología 24% y clínica médica 23%, contra kinesiología 12%. | **Alta.** 2 de 4 independientes: la profesional lo predijo, el paciente lo vivió. | **2** |
| **O2** · Reasignar la hora liberada | **Alto**, pero **depende de O1**: sin avisos tempranos hay muy pocas horas que reasignar. | **Alta.** Hay demanda identificada y anotada todos los días. | **Media.** El cuaderno lo describe una sola persona; la profesional no sabe que existe. | **3** |
| **O4** · Separar avisó de no vino | **Bajo por sí solo** — no recupera ninguna hora. Pero sin esto no se puede saber si lo demás funcionó. | — | **Alta.** El bug está documentado y confirmado en operación. | **Paso 0** |

**Por qué O3 antes que O2.** O3 usa un parámetro que **ya existe** en el producto —la anticipación máxima, hoy general por clínica (D-02)— y no tiene costo por mensaje. O2 exige construir algo nuevo. A igual evidencia, primero lo que ya está.

**Por qué O4 es paso 0 y no última.** Hoy el 18,9% mezcla al menos tres comportamientos. Si se mide el éxito de O1, O2 u O3 con esa métrica, no se va a poder atribuir ninguna mejora.

---

## 3. Problema priorizado

> **Cuando un paciente no va a poder usar su turno, hoy no tiene cómo decirlo a tiempo: el único canal es un teléfono que la recepción no da abasto para atender y que una parte de los pacientes no va a usar. La clínica se entera al cierre del día, cuando la hora ya se perdió y no hay a quién ofrecérsela — aunque haya gente anotada esperándola.**

**Evidencia que lo sostiene:**

| Hallazgo | Cita | Fuente | Personas |
|---|---|---|---|
| H2 | "La verdad es que la mitad de las llamadas no las puedo atender." | `e2-marta-gomez.md` | 2 de 4 |
| H2 | "Llamé tres veces, pero daba ocupado, y después ya no insistí." | `e4-hector-benitez.md` | 2 de 4 |
| H3 | "Si tengo que cambiar o cancelar uno, lo voy postergando porque me da fiaca y ansiedad, y si pudiera hacerlo desde el celu sería genial." | `e5-lucia-ferreyra.md` | 3 de 4 |
| H1 | "Como faltaban menos de 24 horas, el sistema no me deja cancelar, el botón está apagado." | `e2-marta-gomez.md` | 1 de 4 |
| H7 | "Tenía gente esperando en el cuaderno y no llegué a llamar, porque en ese momento sonaba el teléfono y tenía el mostrador lleno." | `e2-marta-gomez.md` | 1 de 4 |

**Por qué este y no "los pacientes se olvidan".** En cuatro entrevistas no apareció **ningún** caso de ausencia causada por olvido (H10). El único paciente que faltó se acordó el día anterior y trató de avisar; la otra paciente no falta nunca porque se agenda sola. El cuello no está en la memoria del paciente: está en que no hay por dónde avisar.

---

## 4. Respuesta al pedido original

El pedido de Carla fue:

> *"Necesitamos recordatorios por mensaje antes de fin de trimestre. Si puedo ir a Los Aromos con una fecha concreta, los retenemos. Lo demás lo podemos ir mejorando después."* (F7)

**Qué haría con los recordatorios y por qué.**

**Sí a mandar un mensaje, no al recordatorio tal como está pedido.** La diferencia no es de forma: un recordatorio que solo avisa no habría evitado ni uno de los huecos que encontramos.

Tres razones, con evidencia:

1. **La causa que el pedido asume no apareció.** El pedido se apoya en *"la gente se olvida"*. Héctor **se acordó** —el día anterior— y aun así el turno quedó vacío, porque no pudo avisar. Un mensaje recordándole que tenía turno le habría dicho algo que ya sabía.

2. **El canal barato no llega.** Nico estimó que el mail *"es barato"* porque la infraestructura ya existe (F4, 04:30). Pero de los dos pacientes, uno no lo abre (*"eso lo mira mi hija"*) y a la otra le sobra porque ya se agendó sola. Un recordatorio por mail fallaría en los dos casos, por motivos opuestos.

3. **Lo que el paciente pide es lo que se descartó.** Héctor dijo: *"Si me hubiesen mandado un mensaje para avisar que no iba, lo hacía, yo no quiero que otro se quede sin turno."* No pide que le recuerden: pide **poder responder**. Eso es la HU-31 —el link de cancelación en el mail—, descartada en el sprint 2 a pedido de la misma persona que hoy pide recordatorios (D-03), en un producto donde *"hoy no tenemos nada que reciba mensajes, solo mandamos"* (F4, 05:00).

**Qué propongo llevar a Los Aromos, con fecha concreta.**

Un mensaje antes del turno **que incluya un modo de avisar que no se va a ir** — el mensaje y la vía de respuesta son una sola cosa, no dos entregas. Mandar sin recibir cuesta lo mismo y no recupera ninguna hora.

Y antes de eso, dos movimientos que no cuestan un centavo por envío:

- **Habilitar la anticipación por especialidad** (O3). El parámetro ya existe; hoy es un solo valor por clínica (D-02). La decisión de no hacerlo se tomó porque *"¿lo pidió alguien más?" — "que yo sepa, no"*. Ya son dos clínicas y dos especialidades.
- **Separar en el reporte al que avisó del que no vino** (O4, BUG-57). Hoy está en prioridad baja. Sin eso, no vamos a poder mostrarle a Los Aromos que algo mejoró.

**Lo que no haría:** comprometer la fecha de fin de trimestre para un recordatorio de una sola vía. Se puede cumplir, y no va a mover el número. Y el número con el que se va a medir el éxito, hoy, está contaminado.

---

## 5. Qué validaría con personas reales

Toda la evidencia de este proyecto es **simulada** (agentes-persona). Nada de lo anterior debería ejecutarse sin esto.

| Qué validaría | Por qué | A quién entrevistaría | Cómo |
|---|---|---|---|
| Qué porcentaje de pacientes tiene mail cargado y cuántos lo abren (**PA-04**) | H5 dice que el canal no llega, y está basado en 2 pacientes. Si la cobertura real es alta, el mail vuelve a ser una opción barata. | Nico Ferrari (dato), administrador de clínica | Consulta a la base de datos y tasa de apertura del mail de confirmación de un trimestre |
| Cuántos de los 2.800 turnos en Ausente son pacientes que avisaron (**PA-05**) | Es la cifra que sostiene todo el pedido y hoy mezcla tres comportamientos. | Vale Sosa, Nico Ferrari | Revisión de una muestra de días contra los registros de llamadas y las notas de recepción |
| Si existe el cuaderno y cómo se usa en otras clínicas (**H7**) | Lo describió una sola persona y la profesional ni sabe que existe. Si es general, O2 tiene demanda asegurada. | Recepción de Plaza Norte y del Instituto Kinésico | Observación en el mostrador, media jornada, más entrevista corta |
| Si un paciente real usaría un link para cancelar (**H3, O1**) | Lo que tenemos es una intención declarada y un intento de llamada, no una conducta observada frente a esa opción. | Pacientes reales de dos clínicas | Prototipo del mail con link, medido sobre turnos reales durante 4 semanas |
| Si la anticipación se relaciona con la ausencia (**PA-10**) | O3 está priorizada segunda a partir de dos testimonios. Con los datos se confirma o se cae. | Nico Ferrari (dato) | Cruce de ausentismo contra días entre la fecha en que se dio el turno y la fecha del turno |
| Qué pasa cuando un paciente llama y no lo atienden (**PA-12**) | Es el centro del problema priorizado y tenemos un solo caso. | Recepción de Los Aromos, dirección | Medición de llamadas perdidas en la central telefónica, una semana |
| Si los profesionales marcan Atendido (**H9, C-04**) | El manual dice que pueden; la única profesional entrevistada no lo hace. Si es general, el ausentismo está inflado además por esta vía. | Profesionales de tres clínicas | Comparación de turnos marcados contra registros de atención, una muestra de días |
