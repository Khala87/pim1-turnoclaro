# 00 · Índice de la base de conocimiento

> Base de conocimiento de **TurnoClaro** · PIM1
> Mantenida por: Katherine Gutierrez · Última actualización: 2026-12-07

## Cómo leer esta base

Cada afirmación lleva su fuente entre paréntesis, con archivo y sección.
Lo que no está confirmado se marca con `[SIN CONFIRMAR]` y pasa a `06-preguntas-abiertas.md`.

**Regla de antigüedad.** El manual (F1) es la **v1.2 de marzo del año pasado**. El tablero (F2) va por el **sprint 3, en curso esta semana**. Donde los dos hablan de lo mismo y difieren, lo más probable es que el manual esté desactualizado — pero eso **hay que confirmarlo con el líder técnico**, no asumirlo: nada en el kit dice qué hay efectivamente desplegado en producción.

## Secciones

| Archivo | Contiene |
|---|---|
| `01-producto-y-negocio.md` | Qué es TurnoClaro, a quién le vende, cómo gana dinero, métricas, competencia. |
| `02-actores.md` | Quién usa el producto y quién decide qué dentro del equipo. |
| `03-flujos.md` | Recorridos principales de la plataforma, paso a paso. |
| `04-glosario.md` | Términos del dominio (18 términos). |
| `05-decisiones.md` | Registro de decisiones de producto (6 entradas). |
| `06-preguntas-abiertas.md` | Lo que no está confirmado y a quién preguntárselo (12 entradas). |
| `instrucciones-agente.md` | Instrucciones del agente que lee esta base. |

## Fuentes del kit

| ID | Archivo | Qué es | Fecha / versión |
|---|---|---|---|
| F1 | `01-manual-producto-v1.2.md` | Manual funcional de la plataforma | v1.2, **marzo del año pasado** |
| F2 | `02-tablero-sprints-1-3.md` | Export del tablero, sprints 1 a 3 | **esta semana** (sprint 3 en curso) |
| F3 | `03-reunion-revision-trimestral.md` | Revisión trimestral Andrés ↔ Carla | fin del trimestre pasado |
| F4 | `04-reunion-refinamiento-sprint-3.md` | Refinamiento sprint 3 con el equipo técnico | inicio del sprint 3 |
| F5 | `05-reporte-ausentismo-trimestre.md` | Ausentismo jul–sep, 3 clínicas | fin del trimestre |
| F6 | `06-folleto-avisaturno.md` | Folleto comercial del competidor | este trimestre |
| F7 | `07-mail-pedido.md` | Hilo de mail Carla ↔ Andrés | esta semana |

> F3 y F4 son **transcripciones automáticas resumidas**: ambas aclaran que se omitieron fragmentos. Las citas son utilizables, pero la ausencia de un tema en la transcripción no prueba que no se haya hablado.

---

# Contradicciones entre fuentes

## C-01 · El link de cancelación en el mail de confirmación

- **Fuente A** — F1, §6 *Mail de confirmación*: el mail incluye *"un link para que el paciente cancele el turno si no va a poder asistir, sin necesidad de llamar a la clínica"*. El changelog del manual lo lista como novedad de la v1.2.
- **Fuente B** — F2, sprint 2, **HU-31** *"Link de cancelación en el mail de confirmación"*: estado **Descartado**. Comentario de Carla Ríos: *"las clínicas no quieren que el paciente cancele solo; pierden el control de la agenda. Lo hablé con dos clientes."* Andrés: *"se descarta por ahora."*
- **Estado:** `[SIN CONFIRMAR]` si el link existe hoy en producción. Las dos lecturas posibles son que el manual documente una función que nunca salió, o que haya salido en la v1.2 y después se haya quitado.
- **Por qué importa:** si no hay link, el único modo que tiene un paciente de avisar es llamar a la clínica. Eso condiciona cualquier diseño de recordatorio.
- → **PA-01** (a quién preguntar: Nico Ferrari, líder técnico).

## C-02 · Cancelar "en cualquier momento" vs. la regla de 24 h

- **Fuente A** — F1, §7 *Estados del turno*: *"La recepción puede cancelar un turno en cualquier momento antes de su horario."*
- **Fuente B** — F2, sprint 2, **HU-32** *"Bloquear cancelación con menos de 24 h"*: estado **Hecho**. Comentario: *"Decisión D-04: proteger a la clínica de cancelaciones de último momento. Con menos de 24 h el botón Cancelar queda deshabilitado para recepción."* La **T-33** (Hecho) agregó el texto de ayuda: *"No se puede cancelar con menos de 24 h de anticipación."*
- **Estado:** `[SIN CONFIRMAR]` qué regla rige hoy y si alcanza también al administrador de clínica (la HU-32 nombra solo a recepción).
- 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** Marta Gómez describe la regla **activa en producción**: *"como faltaban menos de 24 horas, el sistema no me deja cancelar, el botón está apagado"* (`e2-marta-gomez.md`). Rige la HU-32 y el manual quedó viejo. **No cierra PA-02**: sigue sin saberse si el bloqueo alcanza al administrador, y la fuente es una entrevista simulada.
- **Por qué importa:** la regla de 24 h es la causa directa del **BUG-57** y contamina la métrica de ausentismo. Ver `01-producto-y-negocio.md`, sección *Métricas*.
- → **PA-02** (a quién preguntar: Nico Ferrari).

## C-03 · El reporte de ausentismo, ¿se exporta?

- **Fuente A** — F1, §8 *Reporte de ausentismo*: *"El reporte se consulta en pantalla."* y, como pendiente, *"**Próximamente:** exportar el reporte a planilla y comparar varios meses en un mismo gráfico."*
- **Fuente B** — F2, sprint 3, **HU-44** *"Reporte de ausentismo v2: exportar a planilla"* y **HU-45** *"rango de fechas libre"*: ambas **Hecho**. El comentario de la HU-44 dice: *"Cuentas ya lo usó para la revisión trimestral."* F5 es, de hecho, ese export.
- **Estado:** contradicción de versión. El manual quedó viejo. `[SIN CONFIRMAR]` si el export ya está disponible para todas las clínicas o solo internamente para Cuentas.
- **Por qué importa:** F5, la base de datos de todo el pedido, salió de una función que el manual todavía lista como futura.
- → **PA-03** (a quién preguntar: Nico Ferrari o Carla Ríos).


## C-04 · Quién registra la atención

> ⚠️ **Esta no es una contradicción entre dos fuentes del kit**, como C-01, C-02 y C-03. Una de las puntas es una entrevista simulada. Se registra porque afecta la lectura del ausentismo, pero no cuenta para el requisito de contradicciones documentales.

- **Fuente A** — F1, §2 *Roles*: el profesional *"marca un turno como Atendido"*. El manual lo lista entre lo que puede hacer.
- **Fuente B** — 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** Dra. Silvia Paz: *"si me preguntás en qué momento el sistema de turnos marca que el paciente fue atendido, eso no lo sé, no es algo que yo maneje"* (`e3-silvia-paz.md`).
- **Estado:** `[SIN CONFIRMAR]`. Una sola profesional, y simulada. Puede ser su caso o puede ser general.
- **Por qué importa:** si los profesionales no marcan, **todo el registro de la atención cae en recepción**, que es justo quien no da abasto. El riesgo del punto 1 de *Cuatro reparos* es entonces mayor que el documentado.
- → Validar con profesionales reales de tres clínicas (ver la página de oportunidad).

## Discrepancias menores (no son contradicciones internas del producto)

- **Cada cuánto avisa AvisaTurno.** F6 dice *"recordatorios automáticos 48 h y 24 h antes del turno"*; Carla en F3 (03:12) dice *"el día anterior"*. Carla describe de memoria un folleto que tiene adjunto. → **PA-08**.
- **"Uno de cada cinco".** F7 y F3 (02:29) lo dan como promedio; F5 da 18,9% sobre tres clínicas. No es lo mismo. Ver `01-producto-y-negocio.md`, sección *Métricas*.
