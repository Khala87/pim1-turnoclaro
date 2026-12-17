# 05 · Registro de decisiones

> Decisiones de producto ya tomadas, reconstruidas desde el kit.
> **Nota de numeración:** estos IDs son de esta base. El kit referencia un registro interno propio de TurnoClaro: la HU-32 se llama ahí *"Decisión D-04"* (F2). Se indica la correspondencia donde se conoce.

---

## D-01 · Los pacientes no tienen usuario en la plataforma
- **Cuándo:** anterior a la v1.2 del manual. Decisión fundacional.
- **Decisión:** TurnoClaro es una herramienta para que **la clínica** administre su agenda. El paciente no entra al sistema: no saca turnos, no los consulta.
- **Por qué:** no está explicitado en el kit. `[SIN CONFIRMAR]`
- **Quién:** no consta.
- **Fuente:** F1, §1 y §9.
- **Qué deja sin resolver:** todo canal hacia el paciente queda fuera de la plataforma (mail hoy; mensajería, si se decide). El paciente no tiene **ningún** lugar donde avisar que no va a ir, salvo el teléfono de la clínica o el link del mail (**C-01**).

## D-02 · La anticipación máxima es un parámetro general de la clínica
- **Cuándo:** v1.2 o anterior; ratificada en la revisión trimestral.
- **Decisión:** un solo valor de anticipación por clínica. Default 60 días, *"que es el que recomendamos para que los pacientes siempre encuentren lugar"*.
- **Por qué se mantiene:** Plaza Norte pidió configurarlo por especialidad porque *"los traumatólogos tienen la agenda llena hasta dentro de dos meses y no quieren dar más lejos"*. Andrés: *"¿Lo pidió alguien más?"* — *"Que yo sepa, no."* — *"Entonces abajo en la lista."*
- **Quién:** Andrés Molina.
- **Fuente:** F1 §3 y §9; F3 (06:29–07:02).
- **Qué deja sin resolver:** si la distancia del turno influye en el ausentismo, este parámetro es una palanca y hoy está descartada por falta de demanda, no por evidencia. Traumatología 24% vs. Kinesiología 12% (F5) es compatible con esa hipótesis. → **PA-10**
- 🔬 **[ENTREVISTAS · EVIDENCIA SIMULADA]** **El argumento de la decisión caducó.** Se mantuvo porque *"¿lo pidió alguien más?" — "que yo sepa, no"*. Ya son dos clínicas y dos especialidades: la Dra. Paz, de Los Aromos, dice *"dar turnos a 60 días en clínica médica es absurdo"* (`e3-silvia-paz.md`), y un paciente perdió un turno dado a seis semanas porque resolvió en una guardia (`e4-hector-benitez.md`). **La decisión no cambia acá**: cambia que su fundamento ya no se sostiene. → **PA-10**

## D-03 · Descartar el link de cancelación para el paciente
- **Cuándo:** sprint 2.
- **Decisión:** la **HU-31** *"Link de cancelación en el mail de confirmación"* queda **Descartado**.
- **Por qué:** comentario de **Carla Ríos** en el ticket: *"las clínicas no quieren que el paciente cancele solo; pierden el control de la agenda. Lo hablé con dos clientes."* Andrés: *"se descarta por ahora."*
- **Quién:** Andrés Molina, a pedido de Carla Ríos. Evidencia: dos clientes.
- **Fuente:** F2, sprint 2, HU-31.
- **Qué deja sin resolver:** contradice al manual (**C-01**). Y deja al paciente sin canal propio para avisar. **La misma persona que hizo descartar esta historia es la que ahora pide recordatorios** para que los turnos no queden vacíos.

## D-04 · Bloquear la cancelación con menos de 24 h
- **Cuándo:** sprint 2. *(El kit la identifica como "Decisión D-04".)*
- **Decisión:** con menos de 24 h de anticipación, el botón Cancelar queda **deshabilitado para recepción**. La T-33 agregó el texto explicativo.
- **Por qué:** *"proteger a la clínica de cancelaciones de último momento."*
- **Quién:** no consta quién la propuso; implementada por Nico Ferrari.
- **Fuente:** F2, sprint 2, HU-32 y T-33.
- **Qué deja sin resolver:** contradice al manual (**C-02**) y genera el BUG-57. Un paciente que avisa a tiempo-pero-tarde queda registrado como ausente. Además, **colisiona con el pedido**: Carla quiere un aviso *"el día anterior"* (F3, 05:08), es decir, a ~24 h — justo cuando cancelar ya no se puede.

## D-05 · Dejar el BUG-57 en prioridad baja y aclararlo con una nota al pie
- **Cuándo:** refinamiento del sprint 3.
- **Decisión:** no se separa en el reporte a quien avisó de quien no apareció. Se agrega una nota al pie al export explicando el criterio.
- **Por qué:** Andrés: *"No es urgente, es un tema de cómo se cuenta. El turno igual quedó vacío, ¿no? Para la clínica el hueco es el hueco."* Nico: separarlo exigiría un estado intermedio o un campo filtrable que hoy no existe. Julieta: *"¿y la recepción lo cargaría? Porque ya están bastante cargadas."*
- **Quién:** Andrés Molina. Planteado por Vale Sosa.
- **Fuente:** F4 (01:36–02:50); F2, BUG-57.
- **Qué deja sin resolver:** la métrica que sostiene todo el pedido mezcla dos comportamientos distintos. Como medida del **hueco** es válida; como prueba de que **los pacientes se olvidan**, no. → **PA-05**

## D-06 · Los recordatorios quedan para el PO nuevo, sin estimar
- **Cuándo:** revisión trimestral y refinamiento del sprint 3.
- **Decisión:** se crea la **HU-58** *"Recordatorios a pacientes"*, estado **Por hacer (sin estimar)**, sin responsable. Andrés en la reunión con Carla: *"Armemos recordatorios para fin de trimestre; que lo tome el PO nuevo. Yo lo acompaño."*
- **Por qué:** presión comercial por Los Aromos + *"recordatorios es algo que en algún momento íbamos a tener que hacer. Todos los competidores lo tienen o lo están por tener."*
- **Quién:** Andrés Molina.
- **Fuente:** F2, HU-58; F3 (04:55, 07:16); F4 (05:36).
- **Qué deja sin resolver:** el canal (mail / SMS / mensajería), quién paga el costo por envío, y —sobre todo— **si el olvido es realmente la causa**. Julieta lo pregunta dos veces y queda sin responder: *"si vamos a diseñar el mensaje, me gustaría saber qué necesitan"* (F4, 05:31).
