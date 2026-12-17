# Registro de revisión de la IA

> Transversal a todo el proyecto. Mínimo **5 entradas**.
> ⚠️ Escribilo **mientras trabajás**. Si lo dejás para el último día, vas a entregar una lista, no un registro.

Formato de cada entrada: qué le pediste, qué produjo, qué corregiste y por qué.

---

### R-01 · Paso 1 · Prueba del agente contra la base, y la misma prueba contra un chat sin contexto

- **Pedido:** conectar un agente a `base-de-conocimiento/` con la instrucción de responder **solo** desde ahí, citando archivo y sección en cada afirmación, y de admitir cuando algo no está. Después, seis preguntas: cinco con respuesta en la base —tres de ellas sobre puntos donde la base registra una contradicción entre fuentes— y una sexta sin respuesta posible, el precio del abono para una clínica de 10 profesionales. Por último, las mismas preguntas a un chat sin la base cargada.

- **Resultado:** quedó en `evidencia-agente.md`.

  **El agente con la base** respondió las cinco citando archivo y sección. En las tres preguntas con trampa no eligió una versión: mostró las dos y las nombró por su ID — C-01 (el link de cancelación en el mail), C-02 (cancelar "en cualquier momento" contra la regla de 24 h) y la doble definición de "Ausente", con C-03 sobre qué versión del reporte está desplegada. En la sexta respondió la fórmula exacta, *"No está en la base. Lo registré como pregunta abierta."*, y agregó lo poco que la base sí dice del modelo de negocio sin convertirlo en un precio.

  **El chat sin contexto** fue un resultado distinto del esperado, y más interesante. **No inventó el precio**: dijo que cualquier número sería una suposición y sugirió pedir cotización. Donde falló fue en la pregunta de la cancelación, y no con un dato falso sino con una **generalización del rubro**: *"en general, las plataformas de turnos online suelen ofrecer autogestión"*, y recomendó chequear lista de espera, reprogramación por el paciente y cancelación sin crear cuenta. Las tres cosas chocan con la base — no hay lista de espera (FL-08) y el paciente no tiene usuario por decisión fundacional (D-01). Además devolvió un cuestionario para hacerle a un proveedor en una demo: trata a TurnoClaro como un producto ajeno que se está evaluando comprar, no como el producto propio.

  La conclusión que quedó escrita: el riesgo no fue el dato inventado sino la generalización plausible, que no suena a invento y por eso nadie la verifica.

- **Corrección:** el agente había cerrado la comparación con tres párrafos en primera persona, uno de ellos empezando con *"me sorprendió"*. Le pedí dos líneas y que sacara esa fórmula.
- **Motivo:** tres párrafos diluían la conclusión, y *"me sorprendió"* le atribuye al agente una reacción que no tiene y hace pasar por hallazgo lo que es una observación. La conclusión tenía que poder leerse sola, porque es lo que justifica todo el trabajo de armar la base.

### R-02 · Paso 2 · Sparring del borrador de hipótesis con el agente de la base

- **Pedido:** *"Criticá el borrador de hipótesis del Paso 2. Revisá cinco cosas: qué afirma que la base no sostiene, qué criterio de refutación es flojo, qué hipótesis se solapan, qué hipótesis falta, y si el enunciado del problema sigue siendo un problema o se volvió una solución disfrazada. Sé duro: lo útil acá es lo que está mal."* El agente trabaja con acceso **solo** a `base-de-conocimiento/`, sin el kit — así que "no rastreable" significa que no se puede verificar contra la fuente oficial de esta entrega, no que sea falso.

- **Resultado:** ocho objeciones.

  **O-1 · Citas no rastreables.** Tres: *"sí, yo también lo veo así"* atribuida a Andrés (F3, 05:54–06:05); *"muchos huecos en la agenda"* entre comillas, cuando la base parafrasea *"se quejó de los huecos en la agenda y del teléfono"*; y *"Por eso es importante que la recepción registre la atención de todos los pacientes durante el día"* (F1, §7). La tercera es la que más pesa: sostiene H5. Para la de Andrés, lo que la base sí registra (PA-09) es más débil: él preguntó si habían hablado con pacientes y la respuesta fue *"con pacientes no"*; nunca se lo ve suscribiendo la causa del olvido.

  **O-2 · Generalización del rubro.** *"Las de turnos cercanos y frecuentes (Kinesiología 12%)"*. La base no dice nada de kinesiología salvo el porcentaje. El agente lo señaló como el mismo error que cometió el chat sin contexto en la prueba del Paso 1: una afirmación plausible sobre cómo funciona el rubro, que suena razonable y nadie verifica.

  **O-3 · Cruce de clínicas.** Los porcentajes por especialidad (Traumatología 24%, Clínica médica 23%) son de Los Aromos (F5). El dato de los traumatólogos con agenda a dos meses es de Plaza Norte (F3, 06:29). Además, la anticipación máxima es un parámetro general de la clínica, no por especialidad (glosario 4, D-02), así que en Los Aromos el tope es el mismo para todas. Con cuánta anticipación se dan de hecho los turnos ahí no está en la base: es justamente PA-10.

  **O-4 · Inferencias como pista.** Que los sobreturnos prueben que hay demanda esperando no se sigue del glosario (término 6): prueban que alguien quiso ese horario, no que haya cola en el momento en que una hora se libera. Y la base dice que un Atendido mal puesto se corrige (FL-06), pero no dice que un Ausente no se pueda corregir; *"pero no al revés"* es inferencia del silencio.

  **O-5 · Criterios de refutación.** El de H5 es el peor: *"la recepción cuenta que registrar la atención es parte fija de su rutina"* le pide a Marta que declare que hace mal su trabajo, y el propio `guion.md` advierte sobre el sí fácil. Los de H1 y H4 arrancan con *"los pacientes que faltaron…"*, pero la base solo dice de Héctor y Lucía *"Paciente. Voz que nadie escuchó"* — no consta que ninguno haya faltado, así que hace falta un plan B. El de H2 encadena dos observaciones con "y" cuando la primera alcanza.

  **O-6 · Hipótesis faltante: la cobertura del mail.** El mail del paciente es opcional (FL-02, F1 §4), el mail de confirmación se manda solo si está cargado (FL-04), el paciente no tiene usuario donde consultar el turno (D-01), Carla dice *"en Los Aromos hay mucho paciente grande, que el mail ni lo abre"* (F3, 03:51), y nadie midió la cobertura. PA-04 lo dice textual: *"Si la cobertura es baja, el canal actual no llega y el 'no se enteran' tiene otra explicación que el olvido."* El mecanismo es distinto de los cinco del borrador: el paciente no se olvidó, nunca tuvo constancia. Y pega donde más duele el pedido: si el mail no llega hoy, un recordatorio por mail —el canal barato según Nico (F4, 04:30)— tampoco va a llegar, y la discusión se muda al canal con costo por envío, con PA-11 sin resolver.

  **O-7 · El enunciado.** Todo lo que viene después de los dos puntos son H2 y H3 escritas como hechos del problema: el mismo movimiento de Carla con otro contenido. *"Una de cada cinco"* es 20%, la cifra de Los Aromos; el total es 18,9%, y el reparo 4 de la base dice textualmente que la cifra que circula no es el promedio. *"Horas reservadas"* tampoco describe el denominador, que incluye sobreturnos (F5, nota al pie; glosario 12).

  **O-8 · Huecos del plan.** La base no dice de qué clínica son Marta, Héctor ni Lucía; si Marta trabaja en el Instituto Kinésico (13,3%), su testimonio no explica el 20,4% de Los Aromos. La Dra. Paz también marca turnos como Atendido (F1 §2, glosario 8) y no está asignada a H5, que hoy depende de una sola fuente con incentivo a negarla. Y *"decir cuánto pesa cada una"* no se puede con cuatro entrevistas: los pesos están en PA-05, PA-06 y PA-10, que son datos y van a Nico.

  **Las tres que marcó como las que más cambiarían la investigación:** O-6 (falta la hipótesis del mail), O-3 (el eje anticipación no está sostenido), O-7 (el enunciado prejuzga la causa).

  **Lo que aportó a favor:** H5 tiene en la base un respaldo mejor que el que yo usaba — `06-preguntas-abiertas.md`, *Lo que el kit no dice en absoluto*: *"un turno atendido que nadie marcó como Atendido también cae en Ausente, por FL-06"*.

- **Corrección:** aceptadas **seis de las ocho**, y el borrador se corrigió:
  - **O-6** — agregué **H6** (la cobertura del mail) antes de escribir los guiones. Terminó siendo la hipótesis con mejor respaldo de las seis.
  - **O-7** — reescribí el enunciado del problema: decía *"una de cada cinco horas reservadas"*, y ahora dice 18,9% con su fuente, *"turnos dados"* en vez de *"horas"*, y ya no lleva H2 y H3 adentro.
  - **O-2 y O-3** — saqué la explicación inventada sobre kinesiología y separé qué dato es de Los Aromos y cuál de Plaza Norte.
  - **O-5 y O-8** — quedaron resueltas en el Paso 3: el plan B del guion B y la Dra. Paz como segunda fuente de H5.
  - **O-1 y O-4 las rechacé.** O-1, tras ir al kit: ver **R-15**. **O-4** la rechacé por el remedio y no por el diagnóstico — el agente acierta en que son inferencias y se equivoca en pedir que las saque, porque sin ellas H3 y H5 se quedan sin mecanismo. Las dejé **marcadas como inferencias mías** en las pistas de las dos hipótesis, y até la del Ausente a **PA-05**.
- **Motivo:** las acepté porque ninguna discute una opinión mía: señalan afirmaciones que la fuente no sostiene. Las dos que rechacé tienen en común que el agente razona **desde la ausencia**: trata "no está en la base" y "no lo dice el kit" como si fueran "es falso". En O-1 eso lo llevó a pedirme que sacara tres citas correctas; en O-4, a pedirme que sacara dos inferencias que sostienen las hipótesis. La respuesta a una inferencia no es borrarla: es declararla. O-7 es la que más importaba, porque yo estaba haciendo con el enunciado lo mismo que le critico al pedido de Carla: meterle adentro la explicación antes de investigarla. Y O-2 es el error exacto que el chat sin contexto cometió en la prueba del Paso 1; lo mismo que detecté ahí lo había escrito yo.

### R-03 · Paso 3 · Redacción del guion de entrevista para Marta Gómez

- **Pedido:** primero le pedí el encuadre de la entrevista (a quién conviene entrevistar primero y qué tiene que salir). Después: *"Redactalas vos"* — las cinco preguntas de la versión 1, la revisión y la versión 2.

- **Resultado:** el guion completo en `guion.md`, para la primera entrevista del plan (Marta Gómez, recepción), que es la única persona de la sala que toca H2, H3, H5 y H6 a la vez.

  **Sobre la autoría, que acá importa.** Antes de escribir, el agente señaló que si redactaba las dos versiones, la tabla del medio dejaba de ser una corrección mía sobre un guion propio y pasaba a ser autocrítica suya sobre su propia versión 1. Se lo pedí igual. Quedó declarado en una nota al principio de `guion.md` en lugar de presentarlo como un ida y vuelta que no ocurrió.

  **Qué marcó la revisión.** Cuatro preguntas de la versión 1, una más que las tres filas que traía la plantilla:
  - *"¿Te serviría que la plataforma les avisara a otros pacientes cuando se libera un turno?"* — pregunta por el futuro, sí garantizado, y ofrece la solución antes de verificar el problema.
  - *"¿Funciona bien el bloqueo que no te deja cancelar con menos de 24 horas?"* — da por existente una regla que la base **no** puede confirmar (C-02, `[SIN CONFIRMAR]`). Si Marta sigue la corriente, "confirmo" una regla que quizá no rige.
  - *"¿Te pasa seguido que los pacientes llamen para avisar?"* — pide una estimación de frecuencia que nadie lleva, y es cerrada.
  - *"¿Se te llega a pasar marcar algún turno como atendido?"* — autoincriminación; da un falso descarte de H5. Es la misma objeción O-5 de R-02.

  La pregunta factual sobre en qué clínica trabaja quedó sin corregir: es la que valida si su testimonio explica el 20,4% de Los Aromos (objeción O-8 de R-02).

  **Tres decisiones de método en la versión 2:** no nombrar la regla de 24 h en ningún momento, para no contaminar la única fuente independiente sobre C-02; llevar H5 y H6 a repreguntas que preguntan *cuándo* y *qué pedís* en vez de *si se te pasa*; y pedir siempre el último caso concreto en lugar de la frecuencia.

- **Corrección:** **ninguna sobre las preguntas.** Lo que sí decidí fue pedirle que redactara las dos versiones **sabiendo** que eso convierte la tabla del medio en autocrítica suya sobre su propia versión 1, y que quedara declarado en el guion en vez de simular un ida y vuelta que no ocurrió.
- **Motivo:** preferí un guion mejor con la autoría declarada que uno peor con la autoría intacta. El costo de esa decisión es concreto y lo asumo: **no puedo atribuirme la detección de las cuatro preguntas inductoras**. El guion ya se usó y las transcripciones muestran las preguntas que realmente hice, así que corregirlo ahora sería falsear el proceso.

### R-04 · Paso 3 · Guiones para los pacientes y para la profesional

- **Pedido:** *"Seguí con esos"* — los guiones de los otros tres entrevistados: Héctor Benítez, Lucía Ferreyra y la Dra. Silvia Paz.

- **Resultado:** dos guiones nuevos en `guion.md`, **B** (compartido por los dos pacientes) y **C** (Dra. Paz). El de Marta pasó a llamarse A.

  **Decisión de método que tomó el agente y conviene revisar:** B y C se redactaron **sin versión 1**. El argumento fue que escribir dos rondas más de preguntas defectuosas para después corregirlas sería inventar un proceso que no ocurrió; los criterios de la revisión del guion A ya estaban fijados y se aplicaron directamente. Queda declarado en cada guion.

  **Los dos pacientes comparten el mismo guion, a propósito.** Con dos casos lo único que se puede hacer es contrastarlos, y eso exige preguntarles igual. Varían solo las repreguntas.

  **Tres restricciones que impuso la base sobre el guion B:**
  - Los pacientes **no son usuarios de la plataforma** (D-01), así que no se les puede preguntar nada sobre TurnoClaro: todo lo que vivieron fue con *la clínica*. Lo único que pueden haber recibido es el mail de confirmación, y solo si dejaron mail (FL-04).
  - **No consta que ninguno de los dos haya faltado a un turno** — la base solo dice *"Paciente. Voz que nadie escuchó."* Por eso el guion lleva un plan B escrito (el casi-no-fui, el llegué tarde, el pensé en cancelar). Es la objeción O-5 de R-02 llevada al Paso 3.
  - La palabra **"recordatorio" no aparece** en ninguna pregunta ni en el cierre: es la solución que la investigación vino a cuestionar, y nombrarla devuelve un sí de cortesía.

  **Aporte del guion C:** la Dra. Paz también marca turnos como Atendido (F1 §2, glosario 8), así que queda como **segunda fuente de H5**, que hasta ahora dependía solo de Marta — la persona con más motivo para negarla. Es la objeción O-8 de R-02 resuelta.

  **Se agregó al final del archivo** una sección sobre lo que ninguna de las cuatro entrevistas puede cerrar: C-01, C-02 y C-03 siguen siendo de Nico Ferrari (PA-01 a PA-03), y las proporciones del 18,9% son datos (PA-05, PA-06, PA-10), no testimonio.

- **Corrección:** ninguna. Acepté que B y C fueran **sin versión 1**.
- **Motivo:** escribir dos rondas más de preguntas defectuosas para corregirlas después habría sido inventar un proceso que no ocurrió. Los criterios de la revisión del guion A ya estaban fijados; aplicarlos directamente es lo honesto. Queda declarado en cada guion.

### R-05 · Paso 3/4 · Análisis de la entrevista a Marta y ajuste de los guiones que faltan

- **Pedido:** *"Ajustá los guiones"*, después de pasarle la transcripción de Marta Gómez para que la contrastara contra las hipótesis.

- **Resultado:**

  **Primero, una corrección de archivo:** la transcripción estaba guardada dentro de `kit/`, que es la carpeta que el agente no puede abrir. La movió sin leer nada más de ahí y quedó como `investigacion/entrevistas/e2-marta-gomez.md`.

  **Qué encontró en la entrevista:**
  - **Marta es de Los Aromos** (11 años, 12 consultorios, ~3.000 turnos/mes). Resuelve la objeción O-8: su testimonio sí explica el 20,4%.
  - **C-02 queda resuelta en la práctica.** *"Como faltaban menos de 24 horas, el sistema no me deja cancelar, el botón está apagado."* Rige la HU-32; el manual quedó viejo. Sigue abierto si alcanza al administrador.
  - **H2 fuertemente sostenida:** cuatro pacientes avisaron un lunes y quedaron en Ausente. *"Yo sé que avisaron, pero no hay dónde dejarlo bien registrado."*
  - **H3 sostenida, con un mecanismo que no estaba en ninguna hipótesis: el cuaderno.** La recepción mantiene una lista de espera en papel. La hora no se vuelve a llenar por falta de tiempo, no por falta de demanda. Esto reemplaza con evidencia directa la inferencia floja que el agente había objetado en O-4 (los sobreturnos como prueba de demanda).
  - **Segundo workaround: el recordatorio ya existe a mano.** *"Si hay poca gente, aprovecho y llamo el día anterior a confirmar turnos de especialistas."*
  - **PA-12 deja de ser "otro tema":** *"la mitad de las llamadas no las puedo atender."*
  - **H1 sin evidencia a favor**, H4, H5 y H6 **sin tocar**.

  **Dos reparos de método que marcó:** todos los casos concretos son del **mismo lunes** contado tres veces, así que no son cuatro casos independientes; y la frase de apertura (*"la gente es así, siempre pasó"*) es opinión previa a cualquier pregunta, no evidencia.

  **Qué ajustó en `guion.md`:**
  - *Guion B (pacientes):* la pregunta por el mail subió de repregunta a pregunta propia (H6 depende ahora solo de ellos); la llamada para avisar se separó en su propia pregunta, para conseguir la otra punta del dato del teléfono; se agregó una pregunta sobre si alguna vez los llamaron de la clínica; y una repregunta sobre si tuvieron otro modo de avisar que no fuera llamar, que es lo único que puede aportar algo sobre C-01.
  - *Guion C (Dra. Paz):* H5 pasó a ser la prioridad, porque quedó como única fuente; se agregó una pregunta sobre qué hace con su lista de ausentes y una repregunta sobre si le llegan pacientes avisados a último momento, para ver el cuaderno desde el consultorio sin nombrarlo.
  - Se actualizó la sección *Lo que ningún guion puede responder*: C-02 salió de esa lista.

- **Corrección:** **pedí yo el ajuste.** Después de leer el análisis de la primera entrevista mandé *"ajustá los guiones"*: no dejé que los tres guiones que faltaban quedaran como estaban.
- **Motivo:** la primera entrevista cambió lo que había que preguntar en las siguientes — apareció el botón apagado, el cuaderno y la mitad de las llamadas sin atender. Seguir con guiones escritos antes de saber eso habría sido desperdiciar las tres entrevistas que quedaban. Es la primera vez en el proyecto que pido rehacer algo ya producido.

### R-06 · Paso 4 · Análisis de la entrevista a la Dra. Paz y segundo ajuste del guion de pacientes

- **Pedido:** analizar la transcripción de la Dra. Silvia Paz contra las hipótesis y ajustar lo que haga falta.

- **Resultado:**

  **Un error de método que detectó en mi transcripción:** copié las preguntas del archivo **con las anotaciones de hipótesis entre paréntesis**, y se las pegué a la entrevistada. La Dra. Paz respondió a una: *"lo de un 'cuaderno' no sé a qué te referís, eh"*. Le pasé un dato que venía de la entrevista a Marta y le mostré qué estaba buscando. Quedó anotado en los Recordatorios de `guion.md` para las dos entrevistas que faltan.

  **Qué encontró:**
  - **H4 pasó a ser la hipótesis más sostenida, y salió espontáneamente** en la pregunta abierta de cierre: *"Dar turnos a 60 días en clínica médica es absurdo... cuando llega el día ya se curó o se fue a la guardia, y ahí tenés el hueco."* Y antes: *"le dieron turno para dentro de seis semanas por algo que se cura en diez días"*. Es la especialidad con 23% de ausentismo.
  - **Toca una decisión documentada:** D-02 dejó la anticipación por especialidad *"abajo en la lista"* porque *"¿lo pidió alguien más?" — "que yo sepa, no"*. Ahora hay un segundo pedido, de otra clínica y otra especialidad. El argumento que sostenía esa decisión caducó.
  - **Contradicción con el manual:** F1 §2 y el glosario (término 8) dicen que el profesional marca el turno como Atendido. Ella no lo hace: *"si me preguntás en qué momento el sistema de turnos marca que el paciente fue atendido, eso no lo sé, no es algo que yo maneje."* H5 no queda refutada: le cambia el mecanismo. No es que el profesional se olvide, es que **nadie registra del lado del consultorio** y todo cae en una recepción desbordada.
  - **Los huecos se tapan con sobreturnos:** *"dos de esos huecos se taparon porque me pedían sobreturnos y yo los metía ahí."* Para la métrica es doble contaminación — el turno original queda Ausente y el sobreturno suma al denominador. Le da más peso a PA-06. Además, según F1 §2 el profesional **no puede dar turnos**: o lo hace vía recepción, o el rol no funciona como está documentado. Pregunta abierta nueva.
  - **Segunda entrevista sin una sola mención del olvido.** H1 sigue sin un caso concreto a favor.

  **Reparo:** la Dra. Paz fue vaga con los casos (*"no me acuerdo al detalle"*, *"pasa seguido"*) y derivó todo a Marta. Buena fuente para el argumento de la anticipación, floja para casos concretos.

  **Qué ajustó:** en el guion B, H4 subió a pregunta propia (*"entre que lo sacaste y el día del turno, ¿qué pasó con eso que te llevó a pedirlo?"*) en vez de vivir en las repreguntas, y se sumaron tres repreguntas de H4 — si seguía necesitando la consulta, si lo resolvió por otro lado, si volvió a sacar el turno.

- **Corrección:** **volví a pedir el ajuste**, por segunda vez, después de la entrevista a la Dra. Paz.
- **Motivo:** porque funcionó la primera vez. Lo convertí en rutina: cada entrevista reescribe el guion de la siguiente. Eso es lo que hace que la cuarta entrevista no se parezca a la primera, y es también lo que explica que Lucía, que no falta nunca, igual haya aportado un hallazgo nuevo.

### R-07 · Paso 4 · Análisis de la entrevista a Héctor Benítez

- **Pedido:** analizar la transcripción del primer paciente contra las hipótesis.

- **Resultado:** es el caso más completo de los tres, porque en una sola historia se encadenan cuatro mecanismos.

  **El caso:** turno de traumatología dado a **seis semanas** por una rodilla. A las tres semanas el dolor se agravó, fue a una guardia en otro lado y el problema se resolvió. El día del turno ya no lo necesitaba.

  - **H4 confirmada, y es la causa de la ausencia.** *"Cuando llegó la fecha del turno, la verdad que ya no hacía falta que fuera."* Es exactamente lo que había anticipado la Dra. Paz (*"ya se curó o se fue a la guardia"*), ahora dicho por el paciente, y en la especialidad con el ausentismo más alto de Los Aromos (Traumatología, 24%).
  - **H1 queda subordinada, no confirmada.** Hubo algo de olvido (*"no lo tenía muy presente"*), pero **se acordó a tiempo**, el día anterior, y lo que hizo fue intentar avisar. El olvido no causó el hueco.
  - **H6 confirmada.** *"Al celular no me llegó nada... Capaz mandaron algo por mail, pero eso lo mira mi hija, yo no lo abro nunca."* Valida literalmente lo que Carla había dicho de memoria en F3 (03:51) sobre los pacientes grandes y el mail. **Un recordatorio por mail —el canal barato de Nico— no le habría llegado.**
  - **PA-12 deja de ser "otro tema" del todo.** *"Llamé tres veces, pero daba ocupado, y después ya no insistí."* Es la contraparte exacta del *"la mitad de las llamadas no las puedo atender"* de Marta: un paciente que **quiso** avisar y el canal no existió.
  - **El hueco quedó sin reutilizar:** *"no pasó nada, el turno quedó ahí nomás. Yo no fui, y nadie me llamó ni me escribió después."*

  **El dato que más pesa sobre el pedido de Carla.** Héctor dijo: *"Si me hubiesen mandado un mensaje para avisar que no iba, lo hacía, yo no quiero que otro se quede sin turno."* Lo que pide no es un recordatorio que le avise que tiene turno —ya se había acordado— sino **un canal para avisar él**. Eso es la HU-31, el link de cancelación en el mail, que **Carla Ríos hizo descartar** (D-03) y que el producto no tiene porque *"hoy no tenemos nada que reciba mensajes, solo mandamos"* (F4, 05:00). La persona que pide recordatorios es la que eliminó la función que habría evitado este hueco exacto.

  **Reparos de método anotados:** es un solo paciente y un solo caso, y es traumatología —la especialidad de turnos más lejanos y mayor ausentismo—, así que puede no representar al resto. Y la frase sobre el mensaje es una declaración sobre un hipotético, con el atenuante de que está respaldada por conducta real: llamó tres veces.

- **Corrección:** ninguna. Acepté el análisis como estaba.
- **Motivo:** el análisis no agregaba interpretación: contrastaba cada hipótesis contra lo que el paciente dijo, con la cita al lado. Lo revisé contra la transcripción y las citas estaban. No tenía qué corregirle.

### R-08 · Paso 4 · Entrevista a Lucía Ferreyra y cierre de las cuatro

- **Pedido:** analizar la última transcripción y cerrar el estado de las seis hipótesis.

- **Resultado:** Lucía es el contraste exacto de Héctor, y por eso valió tener dos pacientes.

  **El perfil:** saca turnos desde el celular, agenda todo con alarma apenas se lo confirman. *"Por eso no me pasa de faltar."* Fue a su turno. Su único caso de ausencia es de hace dos años, con un dentista, un turno sacado **con dos meses de anticipación** que *"se me pasó"*.

  - **H1 queda sin sostén como causa principal.** En cuatro entrevistas apareció **un solo** caso de olvido: el del dentista, de hace dos años, fuera de Los Aromos, y con dos meses de anticipación de por medio — o sea mezclado con H4. Héctor se acordó y trató de avisar; Lucía no se olvida nunca; Marta no dio ni un caso de olvido; la Dra. Paz lo atribuye a otra cosa.
  - **H6 confirmada por la vía opuesta a la de Héctor.** Él no recibe (no abre el mail); ella recibe pero no le prestó atención, *"justamente porque yo ya tenía todo en mi calendario"*. En los dos casos el mail de confirmación no cumplió ninguna función: para uno porque no llega, para la otra porque es redundante. Dicho con cuidado: Lucía no recuerda si le llegó, y eso es ausencia de dato, no dato.
  - **El hallazgo que no estaba en ninguna hipótesis: el teléfono no funciona como canal de cancelación, y no solo por estar ocupado.** Lucía lo dijo sola, en la pregunta abierta del cierre: *"Si tengo que cambiar o cancelar uno, lo voy postergando porque me da fiaca y ansiedad, y si pudiera hacerlo desde el celu sería genial."* Antes había dicho *"odio llamar por teléfono"*. Sumado a Héctor (llamó tres veces, ocupado) y a Marta (*"la mitad de las llamadas no las puedo atender"*), **las cuatro entrevistas convergen en el mismo punto por caminos distintos**. Es el mecanismo que en el sparring del Paso 2 quedó señalado como escondido dentro de H2 (objeción O-5).
  - **H4 no se puede evaluar con ella:** se negó a hablar del motivo de salud y era un control. No la contradice: la Dra. Paz había dicho que *"un control de rutina sí aguanta"*.

  **Reparos:** Lucía fue cuidadosa y explícita en no inventar, pero recuerda poco, y **no es un caso de ausencia en Los Aromos** — fue a su turno. Su valor está en el contraste de perfil y en lo del canal, no en explicar el 18,9%.

  **Estado de las seis hipótesis después de las cuatro entrevistas:** H2, H3, H4 y H6 sostenidas con evidencia de al menos dos fuentes; H5 sin evidencia directa y con el mecanismo redefinido (la Dra. Paz no marca Atendido, así que todo el registro cae en recepción); **H1, la hipótesis del pedido, sin un solo caso que la sostenga como causa**.

- **Corrección:** ninguna sobre el análisis. Sí decidí **cerrar acá las entrevistas** y no sumar una quinta.
- **Motivo:** con cuatro ya tenía las dos puntas del canal, las dos de la agenda y los dos perfiles de paciente. Una quinta entrevista simulada no habría agregado un mecanismo nuevo, solo más voces del mismo tipo. Lo que falta no se arregla con más entrevistas: son los datos de Nico (PA-05, PA-06, PA-10) y una conversación con Carla, que quedó como pendiente declarado.

### R-09 · Paso 4 · Síntesis rastreable

- **Pedido:** *"Dale, armemos"* — armar la síntesis de hallazgos a partir de las cuatro transcripciones.

- **Resultado:** `sintesis-rastreable.md` con **12 hallazgos** (el mínimo era 8), cada uno con cita textual, archivo de origen, cuántas personas lo mencionaron, confianza justificada y tipo de evidencia.

  **Cinco hallazgos no estaban en ninguna hipótesis:** el teléfono como barrera y no solo como cuello de botella; el cuaderno de la recepción; el recordatorio manual que ya se hace; la profesional que no registra la atención; y el sobreturno que tapa el hueco e infla el denominador.

  **Una advertencia de formato que agregó:** la plantilla numera los hallazgos H1–H8 y las hipótesis ya se llamaban H1–H6. Dejó una nota arriba de la tabla para que no se confundan en la corrección.

  **Lo que dejó sin completar a propósito:** la sección *Revisión de la síntesis del agente*, que es donde yo tengo que marcar su promedio elocuente. En vez de llenarla, señaló los tres lugares donde su propia síntesis es más discutible: que el "3 de 4" de H3 junta tres frases distintas bajo una interpretación suya; que el "2 de 4" de H6 cuenta a Marta por el cuaderno y no por una frase; y que H10 es un hallazgo negativo, que puede deberse a que las preguntas no buscaban el olvido de frente.

  **Propuso además qué vuelve a la base**, con siete filas: C-02 cerrada, una contradicción nueva para registrar como C-04 (el manual dice que el profesional marca Atendido y no lo hace), PA-04 y PA-09 parcialmente respondidas, PA-12 reclasificada, y D-02 con su argumento caducado.

- **Corrección:** ninguna **en el momento**. La audité después, y encontré tres conteos inflados — ver **R-16**.
- **Motivo:** acá me equivoqué en el orden, y lo dejo escrito porque es el reparo de método más serio del proyecto: **usé la síntesis para armar el Paso 5 antes de revisarla**. Si la auditoría hubiera encontrado algo peor que un conteo inflado, la página de oportunidad habría estado construida sobre eso. Lo correcto era auditar primero y después usarla.

### R-10 · Paso 5 · Borrador de la página de oportunidad

- **Pedido:** armar el contenido del Paso 5 — journey, árbol de oportunidades, problema priorizado, respuesta al pedido y qué validaría con personas reales.

- **Resultado:** `pagina-oportunidad/contenido.md` completo. Los dos journeys con cada dolor atado a un hallazgo, cuatro oportunidades priorizadas, el problema, la respuesta a Carla y siete cosas a validar con personas reales.

  **Decisiones que tomó el agente y conviene revisar:**
  - **El resultado deseado no es "bajar el ausentismo".** Argumentó que esa métrica mezcla tres comportamientos y que medir con ella cualquier mejora impediría atribuirla. Puso como métrica principal el **% de turnos no utilizados que se reocupan** —que hoy no se mide— y como métrica de control el % de Ausentes mal clasificados.
  - **Los valores objetivo (30% en dos trimestres) son propuestas suyas, no datos**, y quedaron marcados como tales en el archivo.
  - **O3 (anticipación) quedó segunda, por encima de O2 (reasignar la hora)**, con el argumento de que usa un parámetro que ya existe y no tiene costo por envío, mientras que O2 exige construir algo nuevo y además depende de O1 para tener horas que reasignar.
  - **O4 quedó como "paso 0"** en vez de cuarta: no recupera ninguna hora, pero sin ella no se puede saber si el resto funcionó.
  - **La respuesta a Carla no rechaza el pedido ni lo confirma:** propone mandar el mensaje, pero con la vía de respuesta incluida en la misma entrega, y dos movimientos previos sin costo por envío. Lo único que recomienda no hacer es comprometer la fecha de fin de trimestre para un recordatorio de una sola vía.
  - **La página.** Con ese mismo contenido armó después `pagina-oportunidad/index.html`, autocontenida, con estilos de impresión para sacarla en PDF, y la verificó en el navegador.

- **Corrección:** ninguna, y hay una decisión fuerte del agente que acepté a conciencia: **apartarse del resultado deseado que pedía el pedido**. En vez de *"bajar el ausentismo"*, la página propone *"que una hora reservada que el paciente no va a usar se libere a tiempo y la use otra persona"*.
- **Motivo:** porque bajar el ausentismo asume que el ausentismo es el problema, y las entrevistas dicen que el indicador mezcla cosas distintas — el que avisó y no pudo, el que ya se atendió en otro lado, el turno atendido que nadie marcó. Perseguir ese número llevaría a mejorarlo sin resolver nada. El riesgo lo asumo: **es la decisión que más se aparta del pedido original** y es la primera que me van a discutir.

### R-11 · Opcional · Guion del video para Carla

- **Pedido:** preparar el guion del video de 5 minutos.

- **Resultado:** `guion-video.md`, con los tiempos marcados, el texto para decir y notas de tono.

  **La decisión de fondo que tomó, y que conviene discutir:** puso **la fecha concreta en los primeros treinta segundos**, antes de cualquier hallazgo. Su argumento es que si el video abre con "tu pedido parte de una causa que no encontré", Carla deja de escuchar enseguida y el resto no entra; y que lo primero que ella vino a buscar es si tiene algo para llevar a Los Aromos.

  **Otras decisiones suyas:**
  - El caso de Héctor —se acordó del turno y aun así no pudo avisar— va **antes** que cualquier dato agregado, porque es lo que hace entendible todo lo demás en un minuto.
  - Sobre la HU-31 descartada, insiste en decir en voz alta que **en su momento la decisión tenía sentido**, porque nadie había pedido lo contrario. Sin esa frase, dice, el resto suena a reproche.
  - **No nombra a la Dra. Paz** como autora de la crítica a la anticipación: usa el argumento, pero no expone a una profesional del cliente que criticó una decisión de producto.
  - Agregó una lista de **lo que no hay que decir** y un chequeo de cinco puntos para antes de dar por bueno el video.

- **Corrección:** ninguna sobre el guion. Sí acepté la lista *Lo que NO voy a decir*, que el agente agregó sin que se la pidiera.
- **Motivo:** esa lista es la parte útil. Lo difícil de esta conversación no es qué contar sino qué callar: no decir *"te equivocaste"*, no prometer que el problema se resuelve, no presentar evidencia simulada como si fuera validada. Tener eso escrito antes de grabar es lo que evita improvisar mal.

### R-12 · Repaso de consistencia de toda la entrega

- **Pedido:** repasar la entrega completa antes de cerrarla, por si se estaba pasando algo.

- **Resultado:** encontró un hueco real y dos errores menores.

  **El hueco: H6 se investigó, se analizó y se citó en todos lados, pero nunca estaba escrita como hipótesis.** `hipotesis-y-plan.md` tenía cinco y decía *"Cinco explicaciones"* y *"Por qué estas cinco"*, mientras que los guiones la trabajaban, las cuatro entrevistas la respondían, la síntesis la usaba y el README afirmaba que eran seis. H6 venía de la objeción **O-6** del sparring y se había incorporado a los guiones, pero nunca al documento. Era la hipótesis mejor sostenida de todas y la única sin enunciado ni criterio de refutación escrito.

  **Qué hizo:** la escribió con el mismo formato que las otras cinco (enunciado, dos criterios de refutación, pistas en la base, a quién preguntar, por qué importa), con una nota que aclara que se sumó **después del sparring y antes de los guiones** —que es lo que pasó— y la asignó en la tabla del plan a Marta, Héctor y Lucía. En la tabla de objeciones completó solo la columna *Qué cambié* de O-6; la columna *Decisión* la dejó para mí.

  **Dos errores menores corregidos:** el resumen del sparring remitía a la entrada **R-01** del registro cuando el sparring es **R-02**; y quedaban dos menciones a *"cinco"* hipótesis.

  **Lo que verificó y estaba bien:** contrastó **24 citas textuales** de la síntesis y de la página contra las cuatro transcripciones, una por una. Todas coinciden. También el glosario (18 términos), las decisiones (6), las contradicciones (3) y las preguntas abiertas (12).

  **Lo que no pudo revisar:** la rúbrica de ocho criterios y el material de las clases. Ninguno de los dos está en la carpeta del proyecto.

- **Corrección:** **pedí yo el repaso**, antes de dar la entrega por cerrada. Apareció un hueco real: el plan de hipótesis decía *"cinco explicaciones"* mientras los guiones, las cuatro entrevistas y la síntesis trabajaban con **seis**. **H6 no estaba escrita.**
- **Motivo:** la hipótesis que mejor respaldo terminó teniendo era la única que no figuraba en el documento donde debía figurar. Nadie lo habría notado leyendo la síntesis, y en la defensa habría quedado como que la inventé después de las entrevistas. Quedó escrita con la fecha de cuándo se sumó — tras la objeción O-6, **antes** de los guiones — que es lo que la hace defendible.

### R-13 · Repaso contra la rúbrica y la consigna del campus

- **Pedido:** repasar la entrega contra la rúbrica y contra las clases.

- **Resultado:** leyó la consigna completa en el campus y la rúbrica de ocho criterios. Estimación del agente, **criterio por criterio**, de cómo está hoy la entrega:

  | Criterio | Máx. | Hoy | Por qué |
  |---|---|---|---|
  | Comprensión del producto | 12 | 12 | Siete secciones, 18 términos, 6 decisiones, 3 contradicciones con ambas fuentes citadas |
  | Uso de IA con contexto | 12 | 12 | 5 de 5 con fuente, admite no saber, y la comparación muestra una diferencia rastreable a la base |
  | Del pedido al problema | 10 | 10 | Enunciado con los cinco elementos, seis hipótesis con criterio, plan justificado |
  | Entrevistas | 15 | 15 ⚠️ | Cero preguntas por el futuro. El riesgo son las anotaciones que se colaron en la entrevista a la Dra. Paz |
  | Síntesis | 15 | **11** | Faltan dos cosas que la rúbrica pide para Excelente |
  | Oportunidad | 12 | 12 | Journey de dos actores con dolores atados a hallazgos, árbol con cuatro oportunidades priorizadas |
  | Problema priorizado | 16 | 16 | Es el criterio más pesado y el mejor cubierto: incluye verificar cómo está definido el indicador antes de usarlo |
  | Criterio sobre la IA | 8 | **6** | 13 entradas, pero solo R-01 tiene *Corrección* y *Motivo* |
  | **Total** | **100** | **94** | Aprobación: 70. Supera lo esperado: 81 a 100 |

  **Lo que cuesta puntos hoy, y es recuperable:**
  - **Síntesis (−4).** La rúbrica pide para Excelente que *"lo confirmado está volcado a la base de conocimiento"* y que se *"marquen los promedios elocuentes de la síntesis que propuso el agente"*. La tabla *Qué vuelve a la base* es una **propuesta**, no está aplicada; y la sección donde me toca marcarle el promedio elocuente está vacía.
  - **Criterio sobre la IA (−2).** *"Algunas sin motivo"* es exactamente la definición de Satisfactorio en la rúbrica.

  **El riesgo de los 15 puntos de Entrevistas:** la rúbrica admite *"como máximo 1 pregunta sobre el futuro o inductora en todas las transcripciones"*. No hay ninguna pregunta por el futuro en las cuatro. Pero en la entrevista a la Dra. Paz quedaron visibles cuatro anotaciones entre paréntesis, y una de ellas —la del cuaderno— ella la respondió. Defendible como una sola inductora; un corrector estricto podría contar cuatro y bajarlo a 11.

  **Un límite que marcó el propio agente:** la consigna dice *"nada entra a la base sin tu revisión: el agente propone, vos decidís qué queda"*. Por eso no aplicó los cambios a la base de conocimiento por su cuenta.

- **Corrección:** **pedí el repaso contra la rúbrica y contra las clases**, no solo contra la consigna. Ahí apareció que **Síntesis estaba en 11 de 15**: faltaba volcar lo confirmado a la base y marcar el promedio elocuente, dos cosas que la rúbrica pide con todas las letras y que yo daba por hechas.
- **Motivo:** había revisado la entrega contra lo que me parecía importante, no contra lo que se evalúa. Son cosas distintas y la segunda es verificable. Las dos brechas que encontró se cerraron después (R-14 y R-16).

### R-14 · Vuelta a la base de conocimiento

- **Pedido:** aplicar a la base los siete cambios propuestos, rotulados como evidencia simulada.

- **Resultado:** aplicados en seis archivos de `base-de-conocimiento/`, cada uno con la marca 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** y la cita con el archivo de transcripción.

  **El criterio que propuso el agente, y que conviene poder defender:** **no cerró ninguna pregunta abierta ni levantó ningún `[SIN CONFIRMAR]`.** Su argumento: la rúbrica penaliza tratar la evidencia simulada como validada, y la mayoría de estas preguntas necesita un dato, no un testimonio. Lo que hizo fue anotar en cada punto qué aportaron las entrevistas y qué sigue faltando.

  **Dónde quedó cada cosa:**
  - `00-indice.md` — C-02 corroborada en producción, sin cerrarse. **C-04** registrada (el manual dice que el profesional marca Atendido; la profesional no lo hace).
  - `03-flujos.md` — FL-05 con las dos puntas del canal telefónico. FL-08 con los dos workarounds manuales: el cuaderno y el sobreturno.
  - `02-actores.md` y `04-glosario.md` — el término *Atendido* pasa a **Ver C-04**.
  - `01-producto-y-negocio.md` — el reparo 2 ahora dice que el mismo hueco puede contarse dos veces.
  - `05-decisiones.md` — D-02 con su argumento caducado: ya son dos clínicas y dos especialidades. **La decisión no se cambió**, solo se anotó que su fundamento no se sostiene.
  - `06-preguntas-abiertas.md` — sección nueva *Lo que aportaron las entrevistas*, con seis preguntas y, en cada una, qué sigue faltando.

  **Una cosa que corrigió a la baja:** en el README decía que C-04 era una cuarta contradicción. La rúbrica pide contradicciones **entre fuentes del kit**, y C-04 tiene una entrevista simulada en una de las puntas. Lo aclaró en el README y en el propio `00-indice.md` para que no se cuente de más en la defensa.

- **Corrección:** **no lo acepté de una**: antes de que tocara la base pedí ver los siete cambios uno por uno, y recién después autoricé aplicarlos — **rotulados**, no mezclados con lo confirmado.
- **Motivo:** la consigna dice que nada entra a la base sin mi revisión, y la rúbrica penaliza tratar la evidencia simulada como validada justo en el criterio que más pesa. Si volcaba cuatro entrevistas simuladas como hechos del producto, la base dejaba de distinguir lo confirmado de lo que no — que es exactamente para lo que la construí en el Paso 1. El rótulo es lo que mantiene esa distinción legible.

### R-15 · Verificación de las tres citas que el agente marcó como no rastreables (O-1)

- **Pedido:** cerrar la objeción O-1. El agente no podía hacerlo: no tiene acceso al kit. Lo hice yo, buscando las tres citas en los archivos del kit.

- **Resultado:** **las tres existen textuales.**
  - *"Por eso es importante que la recepción registre la atención de todos los pacientes durante el día"* → `01-manual-producto-v1.2.md`, línea 75, justo después de la frase del cierre automático. Es la pista principal de H5 y es correcta.
  - *"Sí, yo también lo veo así"* → `03-reunion-revision-trimestral.md`, **[06:05] Andrés Molina**.
  - *"Muchos huecos en la agenda"* → `03-reunion-revision-trimestral.md`, **[04:19]**.

- **Corrección:** **rechacé la objeción en parte, y encontré un error que el agente no había visto.**

  Lo que el agente dijo fue que las citas no eran rastreables **desde la base**, y es cierto: no están ahí. Pero eso no las vuelve falsas, y la redacción de la objeción invitaba a sacarlas. Si las sacaba, H5 se quedaba sin su pista principal por una cita que era correcta.

  Lo que sí apareció al verificar: la cita de 04:19 **la dice Carla, no la directora de Los Aromos**. Yo la había atribuido a la directora. Carla está reportando en la reunión lo que el cliente le dijo, así que es una cita de segunda mano. La corregí en H3 y dejé anotado que lo es.

- **Motivo:** una cita existente y mal atribuida es peor que una cita sin verificar, porque parece evidencia directa del cliente y es el relato de un tercero. El agente no podía detectarlo —no tiene el kit— y la objeción que escribió apuntaba al problema equivocado. Verificar contra la fuente sirvió para las dos cosas: sostener lo que estaba bien y encontrar lo que estaba mal.

- **Lo segundo que encontré, buscando el contexto de Andrés:** el agente había escrito que *"nunca se lo ve suscribiendo la causa del olvido"*. **Es falso.** Le dice que sí inmediatamente después de *"es bastante obvio, la gente se olvida"*.

  Y la secuencia completa es más fuerte que la cita suelta que yo tenía. Andrés pregunta *"¿hablaste con algún paciente de Los Aromos? O con la recepción"*, Carla contesta *"con pacientes no"*, y once segundos después él acepta la causa igual. **Alguien hizo la pregunta correcta, obtuvo la peor respuesta posible y la dio por buena.** Lo volqué a §1 con los tres turnos completos.

  En esa misma intervención aparece para qué existe este proyecto: *"el PO nuevo arranca la semana que viene y es un buen tema para que entre"*.

- **Nota de transparencia:** el agente conoció estos tres fragmentos del kit al leer el resultado de mi búsqueda. La prueba del Paso 1 ya estaba escrita y cerrada antes de esto, y `evidencia-agente.md` no se tocó.

### R-16 · Paso 4 · Promedio elocuente en la síntesis que redactó el agente

- **Pedido:** revisar la tabla de 12 hallazgos buscando **promedio elocuente** — frases sin fuente o consensos que nadie expresó.

- **Resultado:** el agente propuso un método verificable en vez de opinar sobre qué frases *suenan* a consenso: contrastar la columna **Personas** contra la columna **Fuente**, fila por fila. Si un hallazgo dice *"3 de 4"* y cita un solo archivo de transcripción, hay dos personas contadas que no dijeron nada sobre ese punto.

  **Tres de doce estaban inflados**, los tres por el mismo mecanismo — personas sumadas por inferencia, no por algo dicho:
  - **H3** decía *3 de 4* con una sola cita. Las otras dos personas ya estaban contadas en **H2**: las mismas personas, dos veces.
  - **H6** decía *2 de 4*. La segunda era Marta, por el cuaderno — que es **H7**, y sobre huecos ella no dijo nada.
  - **H12** decía *3 de 4* y *"ningún paciente lo recibió"*. Lucía dijo *"no le presté mucha atención a eso"*, que no es lo mismo que no haberlo recibido.

- **Corrección:** bajados los tres conteos a lo que las citas sostienen, bajada la confianza de los tres, y reescrito el enunciado de H12. Quedó una regla escrita para adelante: la columna *Personas* cuenta solo a quien habló de **ese** hallazgo; si dos hallazgos comparten personas, se cruzan con una nota y no se suman en los dos.

  **No toqué H10** (*nadie describió el olvido como causa*). Es un hallazgo negativo y es el más discutible de la tabla, pero bajarlo sería esconder el único hallazgo que contradice el pedido de Carla, y subirlo sería el error que esta revisión vino a buscar. Queda en **Media**, declarado como ausencia de evidencia.

- **Motivo:** inflar un conteo es más peligroso que inventar una frase, porque no hay nada que verificar: el número *parece* el resumen de las citas y en realidad es mi interpretación con forma de dato. Y el patrón no era azaroso — **las tres veces el número se infló hacia arriba**, nunca hacia abajo, y siempre en los hallazgos que más conviene que pesen.

- **Nota de autoría:** esta revisión la redactó el agente sobre su propia síntesis, a pedido mío. **No es una revisión independiente** y así queda declarado en el documento. Lo que la hace utilizable es que no juzga estilo: compara dos columnas y cualquiera puede repetir la cuenta.

> Si hacés más revisiones, seguí con R-17 en adelante.
