# Hipótesis y plan de investigación

> Paso 2 · Separar el pedido del problema.
> **Borrador para revisar.** Las hipótesis que se investigan las elige el PO; esta versión es material de discusión, no una conclusión.

---

## 1. El pedido original

Carla Ríos, responsable de Cuentas, por mail a Andrés Molina con copia al PO (F7):

> *"Necesitamos recordatorios por mensaje antes de fin de trimestre. Si puedo ir a Los Aromos con una fecha concreta, los retenemos. Lo demás lo podemos ir mejorando después."*

**Esto es una solución, no un problema.** Trae adentro, sin decirlo, una cadena causal completa:

```
los pacientes se olvidan  →  faltan al turno  →  el turno queda vacío
        ↓
un recordatorio evita el olvido  →  el paciente viene  →  el turno se llena
```

Ninguno de esos cuatro eslabones está verificado. El único dato duro es el último estado: hay turnos que quedan vacíos.

**Qué sí está establecido:**
- 18,9% de los turnos del trimestre quedaron en estado Ausente en tres clínicas (F5).
- Los Aromos, el cliente más grande, evalúa a AvisaTurno (F3, 03:12).
- Nadie habló con un paciente ni con una recepción (F3, 05:54; F4, 05:18).

**Qué se asumió sin verificar:** que la causa es el olvido. Y la secuencia completa de F3 (05:46–06:05) es peor que la cita suelta:

> **[05:46] Andrés Molina:** *"Una cosa: ¿hablaste con algún paciente de Los Aromos? O con la recepción."*
> **[05:54] Carla Ríos:** *"Con pacientes no. Con la directora y con la administradora. A la recepción la saludé, estaban a full. Pero bueno, es bastante obvio, la gente se olvida."*
> **[06:05] Andrés Molina:** *"Sí, yo también lo veo así."*

Andrés hizo **la pregunta correcta** — ¿hablaron con alguien? —, le contestaron que **no**, y en el turno siguiente aceptó la causa igual. No es que nadie dudara: alguien dudó, obtuvo la peor respuesta posible y la dio por buena. Es el momento exacto en que una suposición pasó a tratarse como un hecho.

En la misma intervención Andrés define para qué sirve este proyecto: *"el PO nuevo arranca la semana que viene y es un buen tema para que entre. Que se meta en el producto con algo concreto."* El pedido llega como ejercicio de incorporación, no como resultado de una investigación.

---

## 2. El pedido reformulado como problema

| | |
|---|---|
| **Quién** | Las clínicas clientes de TurnoClaro, y dentro de ellas los profesionales que pierden la hora y la recepción que gestiona la agenda. |
| **Qué le pasa** | Casi uno de cada cinco horarios reservados no se usa: el paciente no se presenta, o avisa y el turno igual no se vuelve a ocupar. |
| **Cuándo** | De forma sostenida durante todo el trimestre julio–septiembre. En **Los Aromos** varía mucho entre especialidades: Traumatología 24% y Clínica médica 23% contra Kinesiología 12% (F5). *Por qué* varía así no está en la base: la anticipación con que se dan los turnos en cada especialidad es **PA-10**, sin responder. |
| **Qué consecuencia tiene** | La clínica pierde la capacidad instalada de esa hora. Para TurnoClaro, riesgo de churn concentrado: Los Aromos es el cliente más grande, el doble que el segundo, y la mitad de los clientes de zona oeste llegaron por recomendación suya (F3, 04:02). |
| **Cómo se sabe** | Reporte de ausentismo v2 del trimestre, 3 clínicas, 14.850 turnos (F5). **Con cuatro reparos de método** — ver `base-de-conocimiento/01-producto-y-negocio.md`, *Cuatro reparos*. |

### Enunciado

> **El 18,9% de los turnos dados en el trimestre quedó en estado Ausente — 20,4% en Los Aromos — y hoy ni TurnoClaro ni la clínica saben por qué: nadie habló con un paciente ni con una recepción, y el propio indicador mezcla comportamientos distintos.**

**Qué cambió respecto del borrador, y por qué** *(objeción O-7)*:
- Decía *"una de cada cinco"*, que es 20% y es la cifra de **Los Aromos**, no el promedio de 18,9%. Repetir la cifra que circula es repetir el error del pedido.
- Decía *"horas reservadas"*, y el denominador del reporte son **turnos dados, sobreturnos incluidos** (F5, nota al pie). No es lo mismo una hora de agenda que un turno dado.
- Lo que venía después de los dos puntos eran **H2 y H3 escritas como hechos**. Un enunciado no puede contener su propia explicación: eso es lo que hace el pedido de Carla con el olvido.

Nótese que este enunciado **no nombra el olvido ni el recordatorio**. Esa es la diferencia con el pedido.

---

## 3. Hipótesis

Seis explicaciones alternativas del mismo dato. La **H1 es la del pedido** y está acá para poder refutarla, no para confirmarla.

> **H6 no estaba en el borrador.** Se sumó después del sparring de la sección 5, a partir de la objeción **O-6**, y antes de escribir los guiones. No es un agregado posterior a las entrevistas: las cuatro la trabajaron.

Las marcadas con 🔬 necesitan datos que no vas a conseguir entrevistando agentes-persona: quedan como *"qué validaría con personas reales / con datos"* en el Paso 5.

---

### H1 · Olvido *(la hipótesis del pedido)*

Creemos que **los pacientes faltan porque se olvidan del turno**, porque entre que lo sacan y la fecha pueden pasar hasta 60 días y el único aviso que reciben es un mail en el momento de reservar.

- **Es falsa si:** los pacientes que faltaron recuerdan perfectamente que tenían turno y no fueron por otro motivo (no pudieron, ya no lo necesitaban, no llegaron a avisar).
- **También es falsa si:** 🔬 el ausentismo no varía según los días transcurridos entre la fecha en que se dio el turno y la fecha del turno.
- **Pistas en el kit:** F3 (03:30) *"la gente saca el turno, se lo dan para dentro de un mes y medio, y se olvida"*; F1 §3 (anticipación máxima default 60 días); F1 §9 (*"Por ahora, la plataforma envía solamente el mail de confirmación"*).
- **A quién preguntar:** Héctor Benítez y Lucía Ferreyra (pacientes).

---

### H2 · El paciente avisa y el sistema no lo registra

Creemos que **una parte de los turnos contados como Ausente son de pacientes que sí avisaron**, pero que no pudieron ser cancelados: la recepción tiene el botón deshabilitado por la regla de 24 h, o el paciente no logró comunicarse con la clínica.

- **Es falsa si:** la recepción dice que prácticamente nadie llama para avisar, y los pacientes cuentan que cuando no pueden ir simplemente no van.
- **También es falsa si:** 🔬 los turnos bloqueados por la regla de 24 h son una fracción despreciable de los 2.800 en estado Ausente (**PA-05**).
- **Pistas en el kit:** BUG-57 (F2, Abierto, prioridad baja); Vale Sosa en F4 (01:36) *"en el reporte cuenta igual que alguien que no vino y no avisó"*; nota al pie de F5; HU-31 descartada (D-03), que le quitó al paciente el link de cancelación; F3 (04:19) la dirección de Los Aromos se queja de que *"la recepción no da abasto, tienen una sola línea"*.
- **A quién preguntar:** Marta Gómez (recepción) primero; después pacientes.
- **Por qué importa:** si esta es cierta, el recordatorio no sirve de nada por sí solo. Avisar que el turno es mañana, cuando cancelar ya está prohibido y el teléfono está ocupado, no libera ninguna hora.

---

### H3 · El problema no es la ausencia, es que la hora liberada no se vuelve a llenar

Creemos que **lo que las clínicas llaman "turnos vacíos" no se resuelve evitando ausencias**, porque incluso los turnos cancelados a tiempo quedan vacíos: la plataforma no avisa a nadie y no existe lista de espera.

- **Es falsa si:** la recepción cuenta que cuando se libera una hora la vuelve a llenar sin dificultad, porque siempre hay demanda esperando.
- **Pistas en el kit:** F1 §9 *"El horario vuelve a aparecer como libre en la agenda... La plataforma no envía avisos a otros pacientes"*; FL-08 (no hay lista de espera ni reasignación); F3 (04:19) **Carla**, reportando lo que le dijo la dirección de Los Aromos: *"tienen muchos huecos en la agenda, que los médicos se quejan"*. Es una cita **de segunda mano**: la directora no está en la reunión. Lo que sí se puede afirmar es que el cliente habla de huecos, no de pacientes olvidadizos. En la misma intervención Carla descarta el teléfono: *"eso es otro tema, eso es de ellos"* (→ PA-12); F1 §5 — **inferencia mía, no dato**: que existan sobreturnos prueba que alguien quiso ese horario, no que haya alguien esperando en el momento exacto en que una hora se libera. La sostengo igual porque el mecanismo es el mismo (hay demanda que la agenda no absorbe), pero la marco.
- **A quién preguntar:** Marta Gómez (recepción) y Dra. Silvia Paz (profesional).
- **Por qué importa:** cambia la unidad del problema. Si la hora se vuelve a llenar, un no-show no cuesta nada; si no, cada cancelación —avisada o no— cuesta lo mismo que un plantón.

---

### H4 · La anticipación, no el olvido

Creemos que **los turnos dados con mucha anticipación se pierden porque, cuando llega la fecha, el motivo de consulta ya cambió**: el paciente se mejoró, se agravó y fue a una guardia, o resolvió en otro lado.

- **Es falsa si:** los pacientes que faltaron a turnos lejanos cuentan que el día del turno seguían necesitando esa consulta.
- **También es falsa si:** 🔬 al cruzar ausentismo con días de anticipación la relación desaparece (**PA-10**).
- **Pistas en el kit:** F5 por especialidad — Traumatología 24% y Clínica médica 23% contra Kinesiología 12% (el kit **no dice** por qué kinesiología es más baja: que sean turnos cercanos y repetidos es un supuesto del rubro, no un dato — objeción O-2); F3 (06:29) Plaza Norte — **otra clínica**, no Los Aromos — pide bajar la anticipación *"porque los traumatólogos tienen la agenda llena hasta dentro de dos meses"*; D-02 (el pedido quedó *"abajo en la lista"* por falta de demanda, no por evidencia).
- **A quién preguntar:** pacientes; Dra. Silvia Paz.
- **Por qué importa:** si es cierta, la palanca es un parámetro de configuración que **ya existe** (anticipación máxima) y no cuesta un centavo por mensaje.

---

### H5 · Una parte del 18,9% es error de registro

Creemos que **parte de los turnos en estado Ausente son pacientes que sí fueron atendidos**, pero que nadie marcó como Atendido antes del cierre del día.

- **Es falsa si:** la recepción cuenta que registrar la atención es parte fija de su rutina y que no se le pasa.
- **También es falsa si:** 🔬 al comparar una muestra de días contra la planilla real de atención, los números coinciden.
- **Pistas en el kit:** FL-06 (el cierre pasa a Ausente **todo** lo que siga en Reservado); F1 §7 *"Por eso es importante que la recepción registre la atención de todos los pacientes durante el día"* — **verificada textual en el kit** (`01-manual-producto-v1.2.md`, línea 75), a continuación de la frase que describe el cierre automático del día. La advertencia existe porque el riesgo existe; F1 §9 (hay un flujo de *Correcciones* para arreglar un Atendido mal puesto) — que **no exista el camino inverso** es **inferencia del silencio**: el kit no dice que un Ausente no se pueda corregir, dice que no lo menciona. La sostengo porque encaja con BUG-57, y queda como **PA-05**; F4 (02:28) Julieta: *"ya están bastante cargadas"*.
- **A quién preguntar:** Marta Gómez.
- **Por qué importa:** si es cierta aunque sea en parte, el número que sostiene todo el pedido está inflado y la urgencia de fin de trimestre se apoya en aire.

---

### H6 · El canal no llega

Creemos que **el mail de confirmación no llega a una parte de los pacientes**, porque el mail es un dato **opcional** al cargar a un paciente y nunca se midió cuántos lo tienen cargado ni cuántos lo abren.

- **Es falsa si:** los pacientes cuentan que recibieron el mail de confirmación y lo leyeron.
- **También es falsa si:** 🔬 la cobertura del mail en la base de pacientes es alta y la tasa de apertura también (**PA-04**).
- **Pistas en la base:** `01-producto-y-negocio.md` y `03-flujos.md` — el mail del paciente es opcional y el de confirmación es el **único** mensaje que existe; **PA-04**, que registra que la cobertura nunca se midió.
- **A quién preguntar:** Héctor Benítez y Lucía Ferreyra. A Marta, por la vía indirecta de qué datos pide cuando carga a un paciente nuevo — preguntarle "¿pedís el mail?" invita a responder lo que corresponde, no lo que pasa.
- **Por qué importa:** condiciona cualquier recordatorio **antes** de discutir su contenido o su canal. Si el mensaje no llega, da igual qué diga. Y es la hipótesis más barata de verificar con datos: sale de una consulta a la base.

---

### Por qué estas seis y no otras

Son **mecanismos distintos**, no matices de la misma idea: olvido (H1), falla de registro de la intención del paciente (H2), falta de recuperación de la hora (H3), cambio en la necesidad (H4), error de medición (H5) y canal que no llega (H6). Pueden ser verdaderas varias a la vez, y la investigación tiene que poder decir **cuánto pesa cada una**, no solo cuál "gana".

H2, H3, H5 y H6 comparten algo incómodo: **si alguna es cierta, el recordatorio no resuelve el problema** — y ninguna sale de una intuición. Las tres primeras salen de contradicciones y bugs ya documentados en el propio kit; H6, de una pregunta abierta que la base ya tenía anotada y nadie fue a responder.

---

## 4. Plan de investigación

### Qué quiero saber

1. **Qué pasa de verdad entre que se da el turno y la fecha**, contado por el paciente: si se acuerda, si intentó avisar, qué hizo cuando no pudo ir.
2. **Qué hace la recepción** cuando alguien avisa fuera de las 24 h, y qué pasa después con esa hora.
3. **Cuánto del 18,9% es no-show puro** y cuánto es aviso no registrado, atención no marcada o sobreturno.

Las preguntas 1 y 2 se responden entrevistando. **La 3 no**: necesita datos y es para Nico Ferrari, que no está en la sala de entrevistas. Queda como pregunta abierta (PA-05, PA-06) y como parte de *"qué validaría con personas reales"* en el Paso 5.

### A quién entrevistar y por qué

| # | Persona | Por qué | Hipótesis que ayuda a refutar |
|---|---|---|---|
| 1 | **Marta Gómez** — recepción | Es la única que opera la regla de 24 h, el teléfono y el registro de atención todos los días. Es la pieza que no aparece en ningún documento del kit. | H2, H3, H5, H6 |
| 2 | **Héctor Benítez** — paciente | Voz que nadie escuchó. Única fuente posible sobre qué pasa del lado del paciente. | H1, H2, H4, H6 |
| 3 | **Lucía Ferreyra** — paciente | Segundo paciente para contrastar. Un solo caso no distingue una historia de un patrón. | H1, H2, H4, H6 |
| 4 | **Dra. Silvia Paz** — profesional, clínica médica | Clínica médica tiene 23% de ausentismo en Los Aromos. Es quien se queda con la hora vacía y ve si se vuelve a llenar. | H3, H4 |

**Orden sugerido:** Marta primero. Es quien más rápido puede tumbar o sostener H2, H3 y H5, y lo que diga cambia qué conviene preguntarles a los pacientes.

### A quién NO entrevistar, y por qué

**Carla Ríos** queda fuera de las cuatro. Razones:

- Su posición ya está documentada **completa** en dos fuentes (F3 entera y F7). Una entrevista agregaría poco que no esté escrito.
- El error frecuente que la consigna nombra explícitamente es *"entrevistar solo a quien hizo el pedido"*. Empezar por ella encuadra toda la investigación en su hipótesis.

**Pero hay una razón fuerte para entrevistarla igual, al final:** es la única que puede explicar por qué hizo descartar la HU-31 (D-03), es decir por qué le quitó al paciente la única vía de avisar — y ahora pide recordatorios para que no falten. Esa contradicción es suya y nadie más la puede explicar.

> **Recomendación:** hacerla **quinta, después de las otras cuatro**, si el uso de tu cuenta de Claude lo permite. Entrevistarla con los hallazgos ya en la mano es además un ensayo directo de la defensa del Paso 5.

### Qué fuentes del kit ya dan pistas

| Fuente | Qué pista da | Hipótesis |
|---|---|---|
| F5, nota al pie | "Ausente" incluye los no cancelables por la regla de 24 h; los sobreturnos van al denominador | H2, H5 |
| F5, por especialidad | 24% / 23% vs. 12% según cercanía y frecuencia del turno | H4 |
| F2, BUG-57 | El bug está reportado, abierto y en prioridad baja | H2 |
| F2, HU-31 descartada | El paciente no tiene canal propio para avisar | H2 |
| F2, HU-32 | Cancelar con menos de 24 h está bloqueado | H2 |
| F1 §9 | La plataforma no avisa a nadie cuando se libera una hora | H3 |
| F1 §7 | El cierre del día pasa a Ausente todo lo que siga en Reservado | H5 |
| F3 (04:19) | La directora de Los Aromos habla de huecos **y de una sola línea telefónica** | H2, H3 |
| F3 (06:29) | Plaza Norte quiere dar turnos menos lejanos | H4 |
| F4 (04:30) | Mail es barato; mensajería tiene costo por envío y plantillas a aprobar | *(restricción, no hipótesis)* |

### Lo que este plan NO va a poder cerrar

Las contradicciones **C-01, C-02 y C-03** se resuelven preguntándole al líder técnico, que no está en la sala de entrevistas. Siguen abiertas como PA-01, PA-02 y PA-03, y la entrega tiene que decirlo en lugar de disimularlo: **parte de lo que condiciona el diseño de un recordatorio está sin confirmar**, y eso es en sí mismo un hallazgo sobre el estado de la documentación del producto.

---

## 5. Sparring con el agente

Le pasé el borrador completo de hipótesis al agente de la base para que lo atacara. El encuadre importa para leer lo que sigue: **el agente solo puede ver `base-de-conocimiento/`, no el kit.** Cuando marca una cita como "no rastreable", no está diciendo que sea falsa — está diciendo que no se puede verificar con la fuente que esta entrega usa como oficial. En los tres casos que señaló, eso es un hallazgo sobre la base tanto como sobre el borrador.

Objetó ocho cosas. Las resumo acá; el detalle está en `registro-revision-ia.md`, entrada **R-02**.

| # | Qué objetó | Dónde | Decisión | Qué cambié |
|---|---|---|---|---|
| O-1 | Tres citas que no están en la base: la de Andrés *"sí, yo también lo veo así"*, la comilla *"muchos huecos en la agenda"* y la de F1 §7 sobre registrar la atención — esta última es la pista principal de H5 | §1, H3, H5 | **Rechazada, salvo en un punto que el agente no vio** | Fui al kit y busqué las tres. **Las tres existen textuales**: F1 §7 línea 75, y F3 en 06:05 y 04:19. "No rastreable desde la base" no quiere decir falsa, y si las sacaba, H5 perdía su pista principal por una cita correcta. **Dos cosas más que salió de verificar:** (a) la de 04:19 la dice **Carla**, no la directora — corregida en H3 como cita de segunda mano; (b) el agente afirmó que *"nunca se ve a Andrés suscribiendo la causa del olvido"*, y **es falso**: le dice que sí justo después de *"es bastante obvio, la gente se olvida"*. La secuencia completa quedó en §1 y es más fuerte que la cita suelta |
| O-2 | *"Kinesiología, turnos cercanos y frecuentes"* es conocimiento general del rubro: la base solo tiene el 12% | §2, H4 | **Aceptada** | Saqué la explicación de §2 y en H4 la dejé marcada como supuesto del rubro, no como dato |
| O-3 | El eje anticipación cruza dos clínicas — los % por especialidad son de Los Aromos, el dato de los dos meses es de Plaza Norte — y está escrito como hecho establecido | §2, H4 | **Aceptada** | §2 dice ahora de qué clínica es cada cifra y que el *porqué* es PA-10; en H4 se aclara que Plaza Norte es otra clínica |
| O-4 | Dos inferencias presentadas como pista: los sobreturnos como prueba de demanda esperando, y que un Ausente no se pueda corregir a Atendido | H3, H5 | **Descartada, con reparo** | El agente tiene razón en que son inferencias y se equivoca en el remedio: sacarlas deja H3 y H5 sin mecanismo, y una inferencia declarada no engaña a nadie. Las dos quedan, **marcadas como inferencias mías** en las pistas de H3 y H5. La de los sobreturnos la respaldó después la Dra. Paz, que mete pacientes en los huecos; la del Ausente queda atada a PA-05 |
| O-5 | Criterios de refutación inservibles: H5 pide a la recepción que se autoincrimine, H1 y H4 presuponen que los dos pacientes faltaron a un turno, H2 encadena dos condiciones con "y" | H1, H2, H4, H5 | **Aceptada** | Resuelta en el Paso 3: H5 pasa a preguntar *cuándo* se registra en vez de *si se te pasa*, y el guion B lleva plan B escrito por si el paciente nunca faltó (que es lo que pasó con Lucía) |
| O-6 | Falta una hipótesis que la base sostiene: la **cobertura del mail** (PA-04), opcional y nunca medida | §3 | **Aceptada** | Agregada como **H6**, antes de escribir los guiones. Terminó siendo la hipótesis con mejor respaldo de las seis |
| O-7 | El enunciado del problema contiene H2 y H3 como hechos, repite *"una de cada cinco"* (la cifra de Los Aromos, no el promedio) y llama "horas" a un denominador que incluye sobreturnos | §2 | **Aceptada** | Enunciado reescrito: cifra correcta con su fuente, "turnos dados" en vez de "horas", y sin H2 ni H3 adentro. El detalle quedó debajo del enunciado |
| O-8 | Tres huecos del plan: no se sabe de qué clínica son Marta, Héctor y Lucía; la Dra. Paz también marca Atendido y no está asignada a H5; prometer *"cuánto pesa cada una"* no es alcanzable con cuatro entrevistas | §4 | **Aceptada** | La Dra. Paz quedó como segunda fuente de H5 en el guion C, y ahí apareció que no marca Atendido (→ C-04). La clínica de cada entrevistado se preguntó en la entrevista: los cuatro son de Los Aromos. *"Cuánto pesa cada una"* salió del plan: son datos (PA-05, PA-06, PA-10) |

> **Las ocho están decididas: seis aceptadas, dos rechazadas.** O-1 la rechacé después de ir al kit y comprobar que las tres citas existían — y de paso encontré dos errores que el agente no podía ver. O-4 la rechacé por el remedio, no por el diagnóstico: las inferencias quedan declaradas como tales.

**Lo que el agente aportó a favor:** H5 tiene en la base un respaldo mejor que el que yo estaba usando — `06-preguntas-abiertas.md`, *Lo que el kit no dice en absoluto*: *"un turno atendido que nadie marcó como Atendido también cae en Ausente, por FL-06"*.

**Qué acepté:** seis de las ocho. La que más cambió el trabajo fue **O-6**: agregué **H6** antes de escribir los guiones, y terminó siendo la hipótesis con mejor respaldo de las seis. La que más me costó fue **O-7**, porque mi enunciado del problema tenía adentro su propia explicación — exactamente lo que le critico al pedido de Carla. **O-2 y O-3** eran errores de rigor: una explicación del rubro que la base no sostiene, y dos clínicas mezcladas en un solo eje. **O-5 y O-8** quedaron resueltas al escribir los guiones del Paso 3.

**Qué descarté, y por qué:** **O-1 y O-4**, y las dos por el mismo motivo de fondo: el agente razona desde la ausencia. Trata *"no está en la base"* y *"no lo dice el kit"* como si fueran *"es falso"*.

En **O-1** fui al kit y las tres citas estaban textuales. Si le hacía caso, sacaba la pista principal de H5 por una cita correcta. Verificar sirvió igual, pero al revés de lo que el agente esperaba: encontré **dos errores que él no podía ver** — que la cita de los huecos la dice Carla y no la directora, y que su propia afirmación sobre Andrés era falsa.

En **O-4** acierta el diagnóstico y falla el remedio. Sí son inferencias; sacarlas deja H3 y H5 sin mecanismo. La respuesta a una inferencia no es borrarla, es declararla: quedan marcadas como inferencias mías en las pistas de las dos hipótesis.

**Lo que me llevo del sparring:** el agente es bueno encontrando dónde afirmo más de lo que puedo probar, y malo decidiendo qué hacer con eso. Las seis que acepté eran señalamientos; las dos que rechacé eran recomendaciones.
