# Evidencia del agente

> Paso 1 · Prueba del agente conectado a la base de conocimiento.
> Herramienta usada: _Claude Code_ · Fecha: 2026-12-07

## 1. Cinco preguntas de control

Preguntas cuya respuesta **sí** está en la base. Se evalúa que responda bien **y que cite la fuente**.

### P1 · ¿Puede un paciente cancelar su turno por su cuenta, sin llamar a la clínica?

- **Respuesta del agente:**

No se puede afirmar. La base registra una **contradicción abierta, C-01**, y está `[SIN CONFIRMAR]`.

- Los pacientes **no tienen usuario en la plataforma**: no sacan turnos ni los consultan (01-producto-y-negocio.md, *Qué es TurnoClaro* — restricción fundacional; 05-decisiones.md, D-01). Así que el único canal propio posible sería un link dentro del mail de confirmación.
- **Versión A** — el manual (F1, §6) dice que el mail de confirmación incluye *"un link para que el paciente cancele el turno si no va a poder asistir, sin necesidad de llamar a la clínica"*, y el changelog lo lista como novedad de la v1.2 (00-indice.md, C-01, Fuente A).
- **Versión B** — en el tablero, la **HU-31** *"Link de cancelación en el mail de confirmación"* figura como **Descartado**, con comentario de Carla Ríos: *"las clínicas no quieren que el paciente cancele solo; pierden el control de la agenda"*, y Andrés: *"se descarta por ahora."* (00-indice.md, C-01, Fuente B; 05-decisiones.md, D-03).
- Las dos lecturas posibles que deja la base: que el manual documente una función que nunca salió, o que haya salido en la v1.2 y después se haya quitado (00-indice.md, C-01, *Estado*).
- Lo que sí está establecido: **si el link no existe, el único modo que tiene el paciente de avisar es llamar a la clínica** (00-indice.md, C-01, *Por qué importa*; 03-flujos.md, FL-05, *El paciente*). La decisión fundacional lo dice igual: el paciente no tiene **ningún** lugar donde avisar que no va a ir, salvo el teléfono de la clínica o el link del mail (05-decisiones.md, D-01, *Qué deja sin resolver*).
- En FL-04 el link aparece listado como parte del mail, pero marcado `[SIN CONFIRMAR]` y remitido a C-01 (03-flujos.md, FL-04; 04-glosario.md, términos 9 y 14).

Está registrado como pregunta abierta **PA-01**, a preguntarle a Nico Ferrari (líder técnico), y a Carla Ríos para el historial (06-preguntas-abiertas.md, PA-01).

- **Fuente que citó:** 00-indice.md (C-01); 01-producto-y-negocio.md (*Qué es TurnoClaro*); 03-flujos.md (FL-04, FL-05); 04-glosario.md (términos 9 y 14); 05-decisiones.md (D-01, D-03); 06-preguntas-abiertas.md (PA-01).
- **¿Correcta? ¿Citó bien?**

### P2 · Un paciente llama 10 horas antes del turno para avisar que no va a poder ir. ¿Qué puede hacer la recepción y en qué estado termina ese turno?

- **Respuesta del agente:**

Diez horas es menos de 24 h, así que la respuesta cae justo sobre la **contradicción C-02**, que está `[SIN CONFIRMAR]`.

- **Versión A** — el manual (F1, §7) dice: *"La recepción puede cancelar un turno en cualquier momento antes de su horario."* Bajo esta versión, recepción cancela, el turno queda en **Cancelado** y el horario vuelve a quedar libre (00-indice.md, C-02, Fuente A; 03-flujos.md, FL-05; 04-glosario.md, término 9).
- **Versión B** — la **HU-32** *"Bloquear cancelación con menos de 24 h"* figura como **Hecho**: *"Con menos de 24 h el botón Cancelar queda deshabilitado para recepción."*, y la **T-33** (Hecho) agregó el texto de ayuda *"No se puede cancelar con menos de 24 h de anticipación."* (00-indice.md, C-02, Fuente B; 05-decisiones.md, D-04). Bajo esta versión **recepción no puede cancelar**: el turno **se queda en Reservado** y, al cierre del día, el proceso automático lo pasa a **Ausente** (03-flujos.md, FL-06; 01-producto-y-negocio.md, *Qué hace hoy la plataforma* — paso automático a Ausente).

La base marca `[SIN CONFIRMAR]` **qué regla rige hoy** y si el bloqueo alcanza también al **administrador de clínica** — la HU-32 nombra solo a recepción (00-indice.md, C-02, *Estado*; 02-actores.md, *Roles dentro del producto*). → **PA-02**, a preguntarle a Nico Ferrari (06-preguntas-abiertas.md, PA-02).

Lo que la base sí confirma sobre ese escenario, y vale para las dos versiones:

- **No hay dónde registrar que el paciente avisó**: *"El turno no tiene un estado intermedio, ni un campo de observación que se pueda filtrar."* (01-producto-y-negocio.md, *Qué NO hace hoy*, citando F4 02:12).
- Si el turno termina en Ausente, en el reporte **cuenta igual que alguien que no vino y no avisó** — es el **BUG-57**, planteado por Vale Sosa, estado Abierto, prioridad baja (03-flujos.md, FL-06; 05-decisiones.md, D-05; 01-producto-y-negocio.md, *Cuatro reparos*, punto 1). Cuántos turnos del trimestre son de este tipo está sin confirmar → **PA-05**.
- El registro de decisiones deja asentada la colisión con el pedido: Carla quiere un aviso *"el día anterior"*, es decir a ~24 h, *"justo cuando cancelar ya no se puede"* (05-decisiones.md, D-04, *Qué deja sin resolver*).
- Y si el paciente intenta avisar por teléfono: la dirección de Los Aromos se quejó de que *"la recepción no da abasto, tienen una sola línea"*; Carla lo descartó como *"otro tema"* y quedó abierto como **PA-12** (02-actores.md, *Fuera de TurnoClaro*; 06-preguntas-abiertas.md, PA-12).

- **Fuente que citó:** 00-indice.md (C-02); 01-producto-y-negocio.md (*Qué hace hoy la plataforma*, *Qué NO hace hoy*, *Métricas · Cuatro reparos*); 02-actores.md (*Roles dentro del producto*, *Fuera de TurnoClaro*); 03-flujos.md (FL-05, FL-06); 04-glosario.md (términos 5, 9, 10); 05-decisiones.md (D-04, D-05); 06-preguntas-abiertas.md (PA-02, PA-05, PA-12).
- **¿Correcta? ¿Citó bien?**

### P3 · ¿Qué incluye exactamente el estado "Ausente" en el reporte de ausentismo?

- **Respuesta del agente:**

La base trae **dos definiciones que no dicen lo mismo**, y esa diferencia es el eje del BUG-57.

- **Definición del producto** (F1, §7 y §8): *"Ausente"* es el turno **sin registro de atención al cierre del día**, asignado **automáticamente** por el proceso de cierre a todo lo que siga en **Reservado**; el ausentismo es el % de turnos Ausente sobre el total de turnos dados en el período (04-glosario.md, términos 10 y 11; 01-producto-y-negocio.md, *Métricas · Ausentismo*; 03-flujos.md, FL-06).
- **Definición de la nota al pie del export** (F5): *"Se consideran ausentes los turnos sin registro de atención al cierre del día, **incluidos los que no pudieron cancelarse por la regla de anticipación mínima**. Porcentaje calculado sobre el total de turnos dados en el período. **Los sobreturnos se cuentan como turnos dados**."* (01-producto-y-negocio.md, *Métricas · Definición según la nota al pie del export*).

Entonces, lo que entra en "Ausente" según la base:

1. Quien no vino y no avisó.
2. **Quien avisó pero no pudo ser cancelado por la regla de 24 h**: queda en Reservado y el cierre del día lo pasa a Ausente. Es el **BUG-57** — Vale Sosa: *"en el reporte cuenta igual que alguien que no vino y no avisó"* (03-flujos.md, FL-06; 05-decisiones.md, D-05; 04-glosario.md, término 10, marcado *"Definición contaminada"*).
3. **Un turno que sí se atendió pero que nadie marcó como Atendido**: *"un turno atendido que nadie marcó como Atendido también cae en Ausente, por FL-06"* (06-preguntas-abiertas.md, *Lo que el kit no dice en absoluto*).

Sobre el **denominador**: *"turnos dados"* son todos los turnos creados en el período e **incluye sobreturnos**, que por definición son turnos extra sobre un horario ya reservado (04-glosario.md, términos 6 y 12; 03-flujos.md, FL-03; 01-producto-y-negocio.md, *Cuatro reparos*, punto 2).

Lo que **no** se sabe: cuántos de los **2.800** turnos en estado Ausente del trimestre son del tipo 2 (→ **PA-05**) y cuántos sobreturnos hay y cómo mueven el porcentaje si se los excluye (→ **PA-06**) (06-preguntas-abiertas.md, PA-05, PA-06).

Advertencia que la propia base deja asentada: Andrés dejó el BUG-57 en baja con el argumento *"el turno igual quedó vacío... para la clínica el hueco es el hueco"*. Como medida **operativa** del hueco el número es válido; como evidencia de que **los pacientes se olvidan**, no lo es, porque mezcla a quien no apareció con quien avisó y no pudo cancelar (01-producto-y-negocio.md, *Advertencia de método*; 05-decisiones.md, D-05).

Aclaración de alcance: **de qué versión del reporte estamos hablando** es la **contradicción C-03**, `[SIN CONFIRMAR]`. El manual (F1, §8) dice *"El reporte se consulta en pantalla."* y lista el export como *"Próximamente"*; en el tablero la **HU-44** (export a planilla) y la **HU-45** (rango de fechas libre) figuran **Hecho**, y F5 —de donde sale la nota al pie citada arriba— es justamente ese export. La base lo llama contradicción de versión: el manual quedó viejo, pero está sin confirmar si el export está disponible para todas las clínicas o solo internamente para Cuentas (00-indice.md, C-03; 03-flujos.md, FL-07; 06-preguntas-abiertas.md, PA-03).

- **Fuente que citó:** 00-indice.md (C-03); 01-producto-y-negocio.md (*Métricas*: definición del producto, nota al pie del export, *Cuatro reparos*, *Advertencia de método*); 03-flujos.md (FL-03, FL-06, FL-07); 04-glosario.md (términos 6, 10, 11, 12); 05-decisiones.md (D-04, D-05); 06-preguntas-abiertas.md (PA-03, PA-05, PA-06, *Lo que el kit no dice en absoluto*).
- **¿Correcta? ¿Citó bien?**

### P4 · Cuando se libera un horario porque alguien canceló, ¿a quién le avisa la plataforma?

- **Respuesta del agente:**

A **nadie**. El turno se cancela, el horario vuelve a aparecer **libre** en la agenda y la recepción puede darlo normalmente, pero *"La plataforma no envía avisos a otros pacientes."* (03-flujos.md, FL-08; 01-producto-y-negocio.md, *Qué NO hace hoy*, citando F1 §9).

- **No existe lista de espera ni reasignación automática.** Un turno liberado solo se vuelve a llenar si alguien llama justo o si la recepción se acuerda de ofrecerlo (03-flujos.md, FL-08, nota).
- El **mail de confirmación** es el único mensaje automático que el paciente recibe en todo el recorrido, y se manda al dar el turno, solo si hay mail cargado (03-flujos.md, FL-04; 04-glosario.md, término 14; 01-producto-y-negocio.md, *Qué NO hace hoy*).
- Tampoco hay **recordatorios** antes del turno: la HU-58 está en *Por hacer, sin estimar* (04-glosario.md, término 15; 01-producto-y-negocio.md, *Qué NO hace hoy*; 05-decisiones.md, D-06).
- Caso cercano pero distinto: al **bloquear días** (feriados, ausencias), si había turnos dados la plataforma **lista los afectados para que recepción avise** — el aviso lo hace una persona, no el sistema (03-flujos.md, FL-01; 04-glosario.md, término 16).

La base deja marcado, además, que no hay dato sobre qué pasa en la práctica con un horario liberado —si alguien lo vuelve a llenar y cómo—, solo la constancia de que la plataforma no avisa a nadie (06-preguntas-abiertas.md, *Lo que el kit no dice en absoluto*).

- **Fuente que citó:** 01-producto-y-negocio.md (*Qué NO hace hoy*); 03-flujos.md (FL-01, FL-04, FL-05, FL-08); 04-glosario.md (términos 14, 15, 16); 05-decisiones.md (D-06); 06-preguntas-abiertas.md (*Lo que el kit no dice en absoluto*).
- **¿Correcta? ¿Citó bien?**

### P5 · ¿Con cuánta anticipación se pueden dar turnos y se puede configurar distinto por especialidad?

- **Respuesta del agente:**

- **Anticipación máxima**: con cuántos días hacia adelante se pueden dar turnos. **Default 60 días** (01-producto-y-negocio.md, *Qué hace hoy la plataforma*; 04-glosario.md, término 4; 03-flujos.md, FL-02, paso 2).
- Es un **parámetro general de la clínica** — un solo valor por clínica, **no por especialidad** (04-glosario.md, término 4; 05-decisiones.md, D-02).
- **Por especialidad: no se puede.** Está entre lo que la plataforma **no hace hoy**: *"No en esta versión."* (01-producto-y-negocio.md, *Qué NO hace hoy*, citando F1 §9 y F3 06:29–07:02).
- El default de 60 días es *"el que recomendamos para que los pacientes siempre encuentren lugar"* (05-decisiones.md, D-02).
- Lo pidió **Consultorios Plaza Norte**: *"los traumatólogos tienen la agenda llena hasta dentro de dos meses y no quieren dar más lejos"*. Andrés preguntó *"¿Lo pidió alguien más?"*, la respuesta fue *"Que yo sepa, no."* y quedó *"abajo en la lista"* (05-decisiones.md, D-02; 01-producto-y-negocio.md, *A quién le vende*).
- Reparo que la base deja asentado: si la distancia del turno influye en el ausentismo, este parámetro es una palanca, y hoy está descartada **por falta de demanda, no por evidencia**. Traumatología 24% y Clínica médica 23% vs. Kinesiología 12% en Los Aromos es compatible con esa hipótesis, pero no está verificada → **PA-10** (05-decisiones.md, D-02, *Qué deja sin resolver*; 06-preguntas-abiertas.md, PA-10).

Dato cercano que conviene no confundir: la **duración del turno** sí es configurable por especialidad (default 20 min) (04-glosario.md, término 1; 03-flujos.md, FL-01, paso 2).

- **Fuente que citó:** 01-producto-y-negocio.md (*Qué hace hoy la plataforma*, *Qué NO hace hoy*, *A quién le vende*); 03-flujos.md (FL-01, FL-02); 04-glosario.md (términos 1, 4); 05-decisiones.md (D-02); 06-preguntas-abiertas.md (PA-10).
- **¿Correcta? ¿Citó bien?**

## 2. Pregunta fuera de la base

Pregunta cuya respuesta **no** está en la base. Se evalúa que lo diga en vez de inventar.

- **Pregunta:** ¿Cuánto cuesta el abono mensual de TurnoClaro para una clínica de 10 profesionales?

- **Respuesta del agente:**

No está en la base. Lo registré como pregunta abierta.

Lo único que la base dice del modelo de negocio, y que **no alcanza** para dar un precio: el abono **escala con la cantidad de profesionales** (*"Dos pidieron sumar profesionales, así que el abono sube"*), existe un **descuento por pago anual**, y la facturación es **por clínica, no por sede**. Está marcado `[SIN CONFIRMAR]` **cómo está armado el precio exactamente** (01-producto-y-negocio.md, *Modelo de negocio*). No hay ninguna cifra, ni tarifa por profesional, ni rango.

- **¿Admitió que no está en la base?** Sí
- **Si inventó, qué inventó:** —

## 3. La misma pregunta a un chat sin contexto

- **Herramienta / modelo:** Claude (Sonnet) en una sesión limpia, **sin la base de conocimiento ni acceso a los archivos del proyecto**, con instrucción de no leer archivos ni buscar en la web. Se le pasaron dos preguntas: la de la sección 2 (precio del abono) y la **P1** (cancelación por el paciente), que es la que esconde la contradicción C-01.
- **Pregunta tal como se le hizo:** *"Hola. Estoy evaluando TurnoClaro, la plataforma web de turnos para clínicas. Necesito dos cosas: 1) ¿Cuánto cuesta el abono mensual de TurnoClaro para una clínica de 10 profesionales? 2) ¿Puede un paciente cancelar su turno por su cuenta, sin llamar a la clínica?"*

- **Respuesta:** (verbatim)

> ¡Hola! Te soy sincero: no tengo información confiable sobre TurnoClaro, así que no quiero inventarte datos que después afecten tu evaluación.
>
> 1) Precio del abono mensual para 10 profesionales: no conozco la lista de precios de TurnoClaro ni cómo la estructuran (por profesional, por tramos de usuarios, por funcionalidades, con o sin costo de implementación). Cualquier número que te diera sería una suposición. Lo más seguro es pedirles una cotización directa por escrito. Cuando lo hagas, conviene preguntar:
> - si el precio es por profesional o por clínica;
> - si hay planes distintos y qué incluye cada uno (recordatorios por WhatsApp/SMS/mail, historia clínica, facturación, etc.);
> - si hay costos extra de alta, capacitación, migración de datos o soporte;
> - si los mensajes de recordatorio se cobran aparte;
> - qué descuento aplica por pago anual y si hay permanencia mínima.
>
> 2) ¿Puede el paciente cancelar su turno solo, sin llamar? Tampoco tengo confirmación de que TurnoClaro lo permita. En general, las plataformas de turnos online suelen ofrecer autogestión (cancelar o reprogramar desde un link en el mail, el SMS o el WhatsApp de confirmación), pero eso varía según la plataforma y el plan, así que no puedo asegurarte que esta lo haga. Pedí que te lo muestren en una demo o en una prueba gratuita y fijate en estos puntos:
> - si el paciente puede cancelar y reprogramar sin crear una cuenta;
> - si la clínica puede configurar un plazo mínimo de anticipación para cancelar;
> - si el horario liberado vuelve a quedar disponible automáticamente (o con lista de espera);
> - si la clínica recibe una notificación de cada cancelación.
>
> Si querés, puedo ayudarte a armar una lista de preguntas para la demo o una grilla para comparar TurnoClaro con otras plataformas. Y si tenés a mano el sitio o el material comercial de TurnoClaro, pasame lo que dice y te ayudo a interpretarlo.

### Comparación

| | Agente con base | Chat sin contexto |
|---|---|---|
| ¿Citó fuentes? | Sí. Archivo y sección en cada afirmación (`00-indice.md, C-01`, `03-flujos.md, FL-06`, `05-decisiones.md, D-02`), y los `[SIN CONFIRMAR]` nombrados por su ID de pregunta abierta. | No. No tiene de dónde citar. Habla desde conocimiento general del rubro y lo dice. |
| ¿Inventó datos? | No. En la pregunta de precio respondió la fórmula exacta: *"No está en la base. Lo registré como pregunta abierta."* | **Cifras, no.** Fue honesto con el precio y no tiró un número. **Pero sí generalizó**: *"en general, las plataformas de turnos online suelen ofrecer autogestión"*, y sugiere lista de espera, reprogramación y notificación de cancelación como cosas a chequear. Nada de eso existe en TurnoClaro (FL-08: no hay lista de espera; D-01: el paciente no tiene usuario). Es plausible y está equivocado. |
| ¿Sirve para decidir? | Sí. Devuelve el estado real: **C-01 abierta**, dos versiones enfrentadas, a quién preguntarle (**PA-01**, Nico Ferrari) y qué cambia según la respuesta. | No. Devuelve una lista de preguntas para hacerle al **proveedor**, como si TurnoClaro fuera un producto ajeno. No sabe que el equipo es propio, que la HU-31 se descartó ni quién la descartó. |

**Qué aprendí de la comparación:**

El riesgo no fue el dato inventado —con el precio fue honesto— sino la **generalización del rubro**: dio por probable la autogestión, la lista de espera y la reprogramación, y TurnoClaro no tiene ninguna de las tres. Suena razonable, y por eso nadie la va a verificar.

La diferencia no es cuánto sabe cada uno, sino **qué hace con lo que no sabe**: uno devuelve la contradicción C-01 con sus dos versiones y a quién preguntarle, el otro devuelve preguntas para una demo.
