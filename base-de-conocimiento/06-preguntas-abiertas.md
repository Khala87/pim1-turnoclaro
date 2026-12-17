# 06 · Preguntas abiertas

> Todo lo marcado `[SIN CONFIRMAR]` en la base llega acá con un responsable a quien preguntarle.
> Las tres primeras resuelven las contradicciones de `00-indice.md` y conviene cerrarlas antes de entrevistar: cambian lo que hay que preguntar.
>
> 🔬 Las cuatro entrevistas del Paso 3 aportaron datos sobre varias de estas preguntas. **Ninguna queda cerrada**: la evidencia es simulada y la mayoría de estas preguntas necesita un dato, no un testimonio. Lo que aportaron está al final, en *Lo que aportaron las entrevistas*.

## Bloqueantes — resolver antes de las entrevistas

| ID | Pregunta | Por qué importa | A quién preguntar | Viene de | Estado |
|---|---|---|---|---|---|
| **PA-01** | ¿El mail de confirmación incluye hoy, en producción, un link de cancelación para el paciente? ¿Salió alguna vez? | Define si el paciente tiene **algún** canal propio para avisar. Cambia por completo el diseño de un recordatorio. | Nico Ferrari (líder técnico); Carla Ríos para el historial | **C-01** | Abierta |
| **PA-02** | ¿Está activa la regla de 24 h? ¿Alcanza solo a recepción o también al administrador de clínica? ¿Hay excepciones? | Es la causa del BUG-57 y choca con un recordatorio enviado "el día anterior". | Nico Ferrari | **C-02** | Abierta |
| **PA-03** | ¿Qué versión del reporte está desplegada y para quién? ¿El export está disponible para las clínicas o solo para Cuentas? | F5 —el dato que sostiene el pedido— salió de una función que el manual lista como futura. | Nico Ferrari / Carla Ríos | **C-03** | Abierta |

## Sobre la métrica

| ID | Pregunta | Por qué importa | A quién preguntar | Viene de | Estado |
|---|---|---|---|---|---|
| **PA-04** | ¿Qué porcentaje de pacientes tiene mail cargado? ¿Cuántos de esos mails se abren? | El mail es opcional. Si la cobertura es baja, el canal actual no llega y el "no se enteran" tiene otra explicación que el olvido. | Nico Ferrari (datos); administrador de clínica | F1 §4, F3 (03:51) | Abierta |
| **PA-05** | De los 2.800 turnos en estado Ausente del trimestre, ¿cuántos corresponden a pacientes que **sí avisaron** pero no pudieron cancelarse por la regla de 24 h? | Separa "se olvidó" de "avisó y el sistema no lo registró". Es la diferencia entre el pedido de Carla y otro problema distinto. | Vale Sosa / Nico Ferrari | BUG-57, D-05 | Abierta |
| **PA-06** | ¿Cuántos sobreturnos hay en el período y cómo mueven el porcentaje si se los excluye? | Están en el denominador por decisión explícita (F5, nota al pie). | Nico Ferrari | F5 | Abierta |
| **PA-07** | ¿El ausentismo de las otras 37 clínicas se parece al de estas tres? ¿Cuáles fueron las cinco que se quejaron? | El "uno de cada cinco" se calculó sobre 3 clínicas y se presenta como promedio general. | Carla Ríos | F5, F3 (02:29) | Abierta |
| **PA-10** | ¿Hay relación entre la anticipación con que se dio el turno y la probabilidad de ausencia? | Traumatología 24% y Clínica médica 23% vs. Kinesiología 12%; Plaza Norte dice que sus traumatólogos dan turnos a dos meses. Si la relación existe, la palanca es la anticipación (D-02), no el recordatorio. | Nico Ferrari (datos) | F5, F3 (06:29) | Abierta |

## Sobre la solución pedida

| ID | Pregunta | Por qué importa | A quién preguntar | Viene de | Estado |
|---|---|---|---|---|---|
| **PA-08** | ¿AvisaTurno se integra con TurnoClaro o lo reemplaza? ¿Qué le mostró exactamente el vendedor a la directora de Los Aromos? ¿De dónde sale el 80%? | Define si es un competidor o un complemento, y si la amenaza de churn es real. | Carla Ríos; dirección de Los Aromos | F6, F3 (03:12) | Abierta |
| **PA-11** | Si se manda por SMS o mensajería instantánea, ¿quién paga el costo por envío: TurnoClaro o la clínica? | Nico lo plantea (*"centavos por mensaje, pero multiplicalo"*, ~3.000 turnos/mes solo en Los Aromos) y nadie lo resuelve. Condiciona el modelo de negocio. | Andrés Molina / Carla Ríos | F4 (05:00) | Abierta |
| **PA-12** | ¿Qué pasa cuando un paciente de Los Aromos llama para cancelar? La dirección se quejó de que *"la recepción no da abasto, tienen una sola línea"*. | Carla lo descartó como *"otro tema"*. Si el paciente quiere avisar y no puede comunicarse, el recordatorio no evita el hueco. | Recepción de Los Aromos; dirección | F3 (04:19) | Abierta |

## Sobre la causa

| ID | Pregunta | Por qué importa | A quién preguntar | Viene de | Estado |
|---|---|---|---|---|---|
| **PA-09** | **¿Por qué faltan realmente los pacientes?** ¿Es olvido, o es otra cosa? | Es la pregunta del proyecto. Nadie habló con un paciente ni con una recepción. Julieta la hizo dos veces y quedó sin responder; Andrés se la hizo a Carla y la respuesta fue *"con pacientes no"*. Se asumió la causa: *"es bastante obvio, la gente se olvida"*. | Entrevistas (Paso 3) | F3 (05:46), F4 (05:18) | Abierta |

---

## Lo que aportaron las entrevistas

> 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** — agentes-persona, no personas reales. Ninguna pregunta se cierra con esto: queda anotado qué se sabe y qué sigue faltando.

| ID | Qué aportaron las entrevistas | Qué sigue faltando |
|---|---|---|
| **PA-02** | La regla de 24 h está **activa en producción**: *"el botón está apagado"* (`e2`). Rige la HU-32. | Si alcanza también al administrador de clínica. Lo responde Nico, no una entrevista. |
| **PA-04** | El canal no cumple función para ninguno de los dos perfiles de paciente: uno no abre el mail (*"eso lo mira mi hija"*, `e4`), la otra no le prestó atención porque ya se había agendado sola (`e5`). | **El dato de cobertura**, que es lo que la pregunta pide: qué % tiene mail cargado y qué % lo abre. Dos pacientes no son una medición. |
| **PA-06** | El mismo hueco puede contarse dos veces: como Ausente y como sobreturno en el denominador (`e3`). | Cuántos sobreturnos hay y cuánto mueven el porcentaje. |
| **PA-09** | **La pregunta del proyecto, y sigue abierta.** En cuatro entrevistas no apareció **ningún** caso de ausencia causada por olvido: el único paciente que faltó se acordó el día anterior e intentó avisar (`e4`); la otra no falta nunca porque se agenda sola (`e5`). Sí aparecieron dos mecanismos: **no poder avisar** y **que el motivo se resuelva antes de la fecha**. | Todo. Cuatro entrevistas simuladas no responden por qué faltan 2.800 turnos. Lo que cambia es **cuál es la hipótesis principal**, no la respuesta. |
| **PA-10** | Dos fuentes independientes apuntan a la anticipación: *"dar turnos a 60 días en clínica médica es absurdo"* (`e3`) y un turno a seis semanas que se perdió porque el paciente resolvió en una guardia (`e4`). | El cruce de ausentismo contra días de anticipación. Es un dato, no un testimonio. |
| **PA-12** | **Deja de ser "otro tema".** Carla lo descartó como un problema de la clínica; las entrevistas lo ponen en el centro: la recepción no atiende *"la mitad de las llamadas"* (`e2`), un paciente llamó tres veces y daba ocupado (`e4`), y una paciente directamente no llama: *"odio llamar por teléfono"* (`e5`). | La medición de llamadas perdidas en la central de Los Aromos. |

**Lo que no se puede cerrar con entrevistas:** C-01, C-02 y C-03 siguen necesitando a Nico Ferrari. Ninguna entrevista reemplaza ese dato, y el estado `[SIN CONFIRMAR]` se mantiene.

---

## Lo que el kit no dice en absoluto

- Qué pasa hoy, en la práctica, con un horario que se libera: si alguien lo vuelve a llenar y cómo. No hay dato, solo la constancia de que **la plataforma no avisa a nadie** (F1, §9).
- Cuánto cuesta un turno vacío para la clínica. Todo el caso habla de huecos sin ponerles valor.
- Si las clínicas estarían dispuestas a pagar por recordatorios, y cuánto.
- Qué parte del ausentismo es cancelación tardía, qué parte es no-show puro y qué parte es error de registro de la recepción (un turno atendido que nadie marcó como Atendido también cae en Ausente, por FL-06).
