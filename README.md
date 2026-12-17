# PIM1 · Proyecto Integrador Módulo 1 — TurnoClaro

**Autora:** Katherine Gutierrez
**Caso:** TurnoClaro · investigación del pedido de recordatorios
**Fecha de entrega:** 17 de diciembre de 2026

---

## 1. Qué contiene esta carpeta

```
base-de-conocimiento/      Las 7 secciones + instrucciones del agente
evidencia-agente.md        Preguntas de control, pregunta fuera de la base y comparación
investigacion/
  hipotesis-y-plan.md      Problema reformulado, hipótesis y plan
  guion.md                 Guion inicial y corregido
  entrevistas/             Las 4 transcripciones completas
sintesis-rastreable.md     Tabla de hallazgos con citas y fuentes
pagina-oportunidad/        Journey, árbol de oportunidades y problema priorizado (HTML o PDF)
registro-revision-ia.md    Qué produjo la IA, qué corregí y por qué
guion-video.md             Guion del video de 5 min para Carla (opcional)
kit/                       Material de partida (no es entregable)
```

## 2. Cómo está conectado el agente a la base

**Herramienta:** Claude Code _(confirmar: es la que usé para el agente de la base; las entrevistas se hicieron aparte, en una sala de agentes-persona en claude.ai)_

**Pasos para reproducirlo:**
1. Abrir Claude Code con esta carpeta (`PB/`) como directorio de trabajo. No hace falta configurar nada más: el agente lee los archivos directamente del disco.
2. Pedirle que lea `base-de-conocimiento/instrucciones-agente.md` y lo siga al pie de la letra, y después los siete archivos de esa carpeta.
3. Darle la restricción que hace que la prueba sirva: **no puede leer ni listar nada fuera de `base-de-conocimiento/`** —en particular `kit/`, que es el material de partida— ni usar conocimiento general sobre clínicas o software de salud. Si la respuesta no está en la base, tiene que decirlo con esas palabras.

**Archivo de instrucciones:** `base-de-conocimiento/instrucciones-agente.md`

> La restricción del punto 3 no es un detalle: sin ella, el agente completa los huecos con lo que sabe del rubro y la prueba de `evidencia-agente.md` pierde sentido. Eso es exactamente lo que hizo el chat sin contexto con el que lo comparé.

## 3. El problema priorizado

> Cuando un paciente no va a poder usar su turno, hoy no tiene cómo decirlo a tiempo: el único canal es un teléfono que la recepción no da abasto para atender y que una parte de los pacientes no va a usar.
> La clínica se entera al cierre del día, cuando la hora ya se perdió y no hay a quién ofrecérsela, aunque haya gente anotada esperándola.

## 4. Decisiones principales y por qué

| Decisión | Por qué |
|---|---|
| **A quién entrevisté y a quién no.** Entrevisté a Marta Gómez (recepción, Los Aromos), a la Dra. Silvia Paz (profesional) y a dos pacientes de perfiles opuestos: Héctor Benítez, mayor y sin uso de mail, y Lucía Ferreyra, joven y organizada desde el celular. Dejé a **Carla Ríos fuera de las cuatro**. | Los dos pacientes opuestos eran la única forma de saber si el canal falla por quién lo recibe o por qué dice; terminaron fallando los dos, por motivos contrarios. A Carla la dejé afuera **a propósito y para el final**: es quien hizo el pedido, y escucharla primero habría orientado todas las preguntas hacia su hipótesis en vez de ponerla a prueba. |
| **Qué hipótesis investigué.** Seis, cada una con criterio de refutación. La del pedido —que los pacientes se olvidan— la puse como H1 y la traté igual que a las demás. | Si la hipótesis del negocio no entra con criterio de refutación, la investigación solo puede confirmarla. H1 terminó siendo la única sin un solo caso a favor, y eso solo se pudo afirmar porque estaba planteada de modo que pudiera caerse. |
| **Cómo prioricé las oportunidades.** Por impacto, frecuencia y evidencia, pero con dos criterios de desempate: que la oportunidad **ya tenga el mecanismo construido** en el producto, y que no dependa de otra para tener material. | Por eso O3 (anticipación por especialidad) quedó por encima de O2 (reasignar la hora liberada): usa un parámetro que ya existe y no cuesta por envío. Y por eso O4 quedó como paso 0 y no última: no recupera ninguna hora, pero sin ella no se puede atribuir ninguna mejora. |
| **Qué respondí al pedido original.** Sí al mensaje, no al recordatorio tal como está pedido: el mensaje y la vía de respuesta tienen que ir en la misma entrega. | El paciente que faltó **se acordó** del turno el día anterior: un recordatorio le habría dicho algo que ya sabía. Lo que no tuvo fue por dónde avisar, y eso es la HU-31, descartada en el sprint 2 a pedido de la misma persona que hoy pide recordatorios (D-03). |

## 5. Qué herramientas de IA usé en cada paso

| Paso | Herramienta | Para qué |
|---|---|---|
| 1 · Entender el producto | Claude Code, con la base como única fuente | Responder seis preguntas de control citando archivo y sección, incluida una sin respuesta en la base. En paralelo, un chat sin contexto respondió las mismas preguntas para comparar. |
| 2 · Pedido vs. problema | Claude Code como sparring | Objetar mi borrador de hipótesis: ocho objeciones, de las cuales la más útil fue que me faltaba una hipótesis sobre la cobertura del canal (H6). |
| 3 · Entrevistar | Claude Code para los guiones; sala de agentes-persona en claude.ai para las entrevistas | Redactar los cuatro guiones y autocriticar la versión 1 del primero. Las entrevistas las conduje yo. |
| 4 · Sintetizar | Claude Code | Doce hallazgos con cita, fuente, cantidad de personas y confianza, más los cinco que no estaban en ninguna hipótesis. |
| 5 · Oportunidad | Claude Code | Journeys, árbol de oportunidades, priorización y la página HTML. |

El detalle de qué corregí está en `registro-revision-ia.md`.

## 6. Nota sobre la evidencia

Las entrevistas se hicieron con **agentes-persona**: la evidencia es **simulada**.
Qué validaría con personas reales está en la página de oportunidad.

Dos reparos de método que quedaron registrados y que vale la pena leer antes que las transcripciones:

- En la entrevista a la Dra. Paz pegué las preguntas **con mis anotaciones entre paréntesis**, y ella respondió a una de ellas: *"lo de un 'cuaderno' no sé a qué te referís, eh"*. Está anotado en el guion como recordatorio.
- Lucía Ferreyra es una entrevistada **muy complaciente**. Lo que la salva es que repitió varias veces que prefería no inventar detalles que no recordaba.

---

## Checklist de la entrega

- [x] Base de conocimiento con las 7 secciones + `instrucciones-agente.md`
- [x] Glosario con al menos 15 términos — **18**
- [x] Registro de decisiones con al menos 3 entradas — **6** (D-01 a D-06)
- [x] Al menos 2 contradicciones entre fuentes, identificadas y registradas — **3** (C-01, C-02, C-03), las tres entre fuentes del kit y citando ambas fuentes
  - Hay una **C-04** registrada en `00-indice.md` — el manual dice que el profesional marca Atendido y la profesional entrevistada no lo hace — pero **no cuenta para este punto**: una de las dos puntas es una entrevista simulada, no una fuente del kit. Está aclarado en el propio archivo.
- [x] Agente que responde 5 preguntas de control citando fuente
- [x] Agente que admite no saber ante una pregunta fuera de la base
- [x] Comparación con un chat sin contexto
- [x] Problema reformulado + al menos 3 hipótesis con criterio de refutación — **6**
- [x] Plan de investigación
- [x] Guion: versión inicial y versión corregida
- [x] 4 transcripciones completas
- [x] Síntesis con al menos 8 hallazgos (cita, fuente, personas, confianza, tipo de evidencia) — **12**
- [x] Lo confirmado, volcado a la base de conocimiento — siete cambios, rotulados como evidencia simulada, sin cerrar ninguna pregunta abierta
- [x] Promedio elocuente marcado en la síntesis del agente — tres conteos inflados, corregidos
- [x] Página de oportunidad con journey, árbol, problema priorizado, respuesta al pedido y qué validaría
- [x] Registro de revisión de la IA con al menos 5 entradas — **16** (R-01 a R-16), todas con *Corrección* y *Motivo*
- [x] README completo
- [ ] _(Opcional)_ Video de hasta 5 min para Carla — guion escrito en `guion-video.md`, falta grabarlo

**Lo que era pendiente mío y quedó cerrado:** las ocho objeciones del sparring están decididas — seis aceptadas, **O-1 y O-4 rechazadas con argumento** — con los cierres *Qué acepté / Qué descarté* escritos; la sección *Revisión de la síntesis del agente* está escrita, con la autoría declarada; y las 16 entradas del registro tienen *Corrección* y *Motivo*.

**Lo único que falta:** grabar el video, que es opcional.

**Evaluación:** rúbrica de 8 criterios, 100 puntos, se aprueba con 70.
