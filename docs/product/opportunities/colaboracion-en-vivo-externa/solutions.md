---
created: 2026-12-14 11:35
opportunity: colaboracion-en-vivo-externa
status: testing-several
chosen: kit-ti-externos, acceso-invitado-sin-cuenta
---

# Soluciones para: Colaboración en vivo que se escapa de Teams

> **Alcance de esta exploración:** solo reuniones con invitados de otras empresas. Decisión del equipo (2026-12-14): en reuniones internas la evidencia no muestra fricción y la salida a otras herramientas es costumbre. El brief todavía describe el segmento original (toda reunión de más de 5 personas).

## Lo que dice la evidencia ahora

- **[product] [value] #11** (se sale de Teams porque le falta algo, no por costumbre): **contradicted**. 6 de 9 trabajan fuera de Microsoft porque el contenido ya vive allí o lo impone otro; solo 2 de 9 salieron porque Teams les falló (`real`, entrevistas 2026-12-09). En la encuesta, en reuniones internas 7 de 8 salen por costumbre (`survey`).
- **[opportunity] [value] #10** (minutos perdidos y asistentes fuera): **weakened**. Se cumple solo con externos: ~6,3 min promedio y 12 de 14 con ≥3 min, contra ~1 min en internas (`survey`). En las entrevistas, la causa principal de no participar es el contexto físico (celular, salas), no el acceso (`real`).
- **Lo que se sostiene:** con externos, la barrera es la política y la cuenta (5 de 7 entrevistas con externos, `real`), y casi toda la fricción viene de los artefactos de M365 con invitados (9 de 9 con ≥3 min, `survey`).
- **Abierto:** [opportunity] [viability] #1 (TI sustituye Miro, Mural o Notion por Max). Solo hay aritmética de precios (`secondary`) y la señal de Isabel, que paga USD 1.200/año de Miro (`real`).

## Línea base: lo que se hace hoy

Cuando el invitado no puede entrar, se vuelve a compartir pantalla y alguien dicta (dictado en 8/12, `real`). Después:

- se envía el archivo o el resumen por correo (9 de 14), o se da acceso más tarde (6 de 14) (`survey`);
- a veces la reunión salta a un Google Sheet, Mentimeter o Slido "de emergencia" y luego alguien pasa todo a mano (4 de 9 casos con artefacto de M365, `survey`);
- o se usa la herramienta del cliente, cuando la impone por contrato (Renzo, `real`).

Fuentes: `docs/product/evidence/insights/2026-12-09-1934-colaboracion-en-vivo-externa-encuesta-lote-2.md`, `docs/product/evidence/insights/2026-12-09-1934-colaboracion-en-vivo-externa-entrevistas-reales.md`.

## Alternativas

### A1. Herramientas colaborativas integradas en la reunión (`colaboracion-integrada`)

La idea aparcada en el brief: pizarra y notas nativas con lo que hoy falta (agrupar, votar, plantillas, más de 20 personas). Ataca la carencia de funciones. Para Valeria Montoya (primary). Reemplaza Miro y Mural.

### A2. Invitado sin cuenta en los artefactos de la reunión (`acceso-invitado-sin-cuenta`)

El invitado edita la pizarra y las notas con el mismo enlace de la reunión, sin crear cuenta, con controles que TI acepta (acceso solo durante la reunión, lectura después). El resultado queda en el tenant de quien convoca. Ataca la barrera de cuenta y aprobación. Para Andrés Quiroga (secondary) y Valeria Montoya (primary). Reemplaza el dictado y el correo posterior.

### A3. Diagnóstico de acceso antes de la reunión (`diagnostico-acceso-invitados`)

Al invitar, Teams le muestra a quien convoca qué va a funcionar para cada externo y por qué (política propia, política del cliente, tipo de cuenta), con un plan B. Ataca no saber quién bloquea qué. Para Valeria Montoya (primary). Reemplaza descubrir el bloqueo en vivo.

### A4. Kit de configuración para reuniones con externos (`kit-ti-externos`) — no es software nuevo

Guía y checklist para TI con lo que M365 ya trae (Whiteboard para participantes anónimos, política de apps para invitados), más una hoja para quien convoca sobre qué usar con externos. Ataca bloqueos que son configuración del propio tenant. Para Ricardo Almeida (tertiary) y Valeria Montoya (primary). Es lo más pequeño que podría funcionar.

### A5. Trabajar sobre el artefacto externo y quedarse con el resultado (`puente-artefacto-externo`)

Se abre el Miro o el Google Docs del cliente dentro de la reunión, y al cerrar queda una copia del resultado en SharePoint de quien convoca. Ataca el caso de "el contenido vive allí o lo impone el cliente". Para Valeria Montoya (primary). Reemplaza la copia manual al formato oficial.

## Comparación

| Alternativa | Deseable | Factible | Viable | Creencia más riesgosa |
|---|---|---|---|---|
| A1 | weak: con externos la barrera es el acceso y no las funciones; carencia de funciones en 1/9 (survey) y 2/9 (real) | to check with tech | weak: Whiteboard y Loop ya vienen en M365 sin Max; "otra pizarra" es paridad (secondary, research 2026-12-08) | En las reuniones con externos, lo que impide colaborar es la falta de funciones de la pizarra y las notas, no el acceso del invitado |
| A2 | mixed — pain evidenced, relief not tested: barrera de cuenta o política en 5/7 con externos (real); 9/9 con artefacto de M365 ≥3 min (survey). No resuelve el celular | to check with tech: notas Loop vedadas a externos; Whiteboard depende de la configuración del tenant (secondary) | mixed: lo que sostiene a Miro y Mural son los invitados gratis; la sustitución cierra con ~20% de penetración (secondary); que quede atado a Max es assumption | [viability] La TI de cuentas de 100+ habilitaría la edición de invitados sin cuenta con controles, y la TI del invitado no lo bloquearía |
| A3 | mixed — pain evidenced, relief not tested: Isabel (real) y 2 menciones (survey); saber la causa no desbloquea si es del cliente | to check with tech: leer la política del tenant ajeno es dudoso | weak: no mueve el paso a Max; reducir tickets es assumption | [feasibility] Teams puede saber, antes de la reunión, qué permite la política del tenant del invitado |
| A4 | mixed — pain evidenced, relief not tested: bloqueo por política propia confirmado en Nuria (real); varios bloqueos son del otro lado (Isabel, Diego, Renzo) | strong: configuraciones existentes y documentadas (secondary, learn.microsoft.com verificado 2026-12-08) | weak: no lleva a Max; retención como mucho (assumption) | [value] La mayoría de los bloqueos con externos está en la configuración del tenant de quien convoca, y su TI la cambia si recibe el kit |
| A5 | mixed — pain evidenced, relief not tested: contenido afuera o impuesto 6/9; retrabajo 11/12 (real) | to check with tech: APIs de terceros; hoy sus apps en Teams exigen cuenta del proveedor (secondary) | weak: legitima las herramientas externas, va contra la sustitución #1 | [value] Quien convoca usaría la copia en SharePoint como base del formato oficial en lugar de rehacerlo |

## Decisión

Se eligen para testear en paralelo **A4** y **A2**, la misma recomendación de la IA. Decidió el equipo el 2026-12-14.

- A4 es lo más barato, y su creencia (dónde está el bloqueo) dice cuánto hace falta A2.
- A2 ataca la barrera que más se repite y es la única que podría sostener el argumento de Max.
- Esto cambiaría la decisión: que la TI no habilite la edición sin cuenta (A2 muere), o que la mayoría de los bloqueos sea del lado del cliente (A4 muere).
- Aviso: ninguna alternativa mueve con claridad el paso a Max; la viabilidad #1 sigue abierta.

## Para testear

- **A4** — "La mayoría de los bloqueos con externos está en la configuración del tenant de quien convoca, y su TI la cambia si recibe el kit": si el bloqueo es del otro lado o TI no cambia la configuración, el kit no destraba nada. Se diseña en /design-solution-tests.
- **A2** — "La TI de cuentas de 100+ habilitaría la edición de invitados sin cuenta con controles, y la TI del invitado no lo bloquearía": Nuria muestra que hoy TI deshabilita justamente eso. Si no lo habilita, A2 no llega al usuario. Se diseña en /design-solution-tests.

## Propuesta de valor: Kit de configuración para reuniones con externos (A4)

- **Dolor que alivia:** la pizarra está deshabilitada para externos por política propia y la mitad de los invitados no aporta (Nuria, real); ~8 min perdidos cuando hay artefactos de M365 con externos (survey).
- **Ganancia:** el invitado entra a la pizarra de la reunión con lo que la cuenta ya paga, y quien convoca sabe de antemano qué usar con externos.
- **Reemplaza:** el dictado y la salida de emergencia a Google; cambiar cuesta una configuración, no una herramienta nueva.
- **Deliberadamente no hace:** no agrega funciones, no resuelve bloqueos del tenant del cliente ni al invitado que entra desde el celular, no crea software.

## Propuesta de valor: Invitado sin cuenta en los artefactos de la reunión (A2)

- **Dolor que alivia:** "no me haga crear otro [usuario]" (taller citado por Diego, real; 4 de 6 talleres no crean la cuenta); permisos que aprueba el dueño mientras presenta (Renzo, real).
- **Ganancia:** el invitado aporta con el enlace que ya tiene, y el resultado queda del lado de quien convoca.
- **Reemplaza:** compartir pantalla y dictar, el correo posterior y "dar acceso después"; ya no se depende de la cuenta del invitado.
- **Deliberadamente no hace:** no compite con Miro en reuniones internas, no agrega funciones de pizarra, no resuelve el celular ni la sala con un solo equipo (eso es `participacion-desde-celular-y-salas`).

## Creencias

- [product] [value] En las reuniones de más de 5 participantes se sale a herramientas externas (Miro, Notion, Google Docs…) porque Teams no permite colaborar en vivo como lo necesitan, y no por costumbre ni porque el contenido ya viva en esas herramientas. *(registrada, #11 — contradicted)*
- [opportunity: colaboracion-en-vivo-externa] [value] En cuentas de 100+ licencias, quienes conducen reuniones de más de 5 participantes pierden al menos 5 minutos por reunión en accesos y permisos de herramientas externas, al menos 1 de cada 5 asistentes no logra participar en la parte colaborativa, y hoy lo resuelven con algún rodeo (archivos por correo, rehacer el trabajo después). *(registrada, #10 — weakened)*
- [opportunity: colaboracion-en-vivo-externa] [viability] En cuentas de 100+ licencias, TI aprobaría el incremento de USD 8 por usuario por mes de Max si con eso puede dar de baja herramientas de colaboración pagadas por las áreas (Miro, Mural, Notion) cuyo costo sea al menos la mitad del incremento. *(registrada, #1)*
- [feature: kit-ti-externos] [value] En al menos la mitad de las reuniones con invitados externos donde un artefacto de M365 falló, el bloqueo está en la configuración del tenant de quien convoca, y la TI de ese tenant la cambia dentro del mes si recibe el kit. *(registrada, #12)*
- [feature: acceso-invitado-sin-cuenta] [viability] En cuentas de 100+ licencias, la mayoría de los responsables de TI consultados habilitaría que invitados sin cuenta editen la pizarra y las notas de la reunión, si el acceso dura solo la reunión y queda en lectura después; y la política del tenant del invitado no lo impide. *(registrada, #13)*

## Descartadas o aparcadas

- **A1 — discarded:** la evidencia contradice su premisa. Con externos, la barrera es el acceso y la política, no las funciones (carencia de funciones en 1/9 en la encuesta, 2/9 en las entrevistas), y "otra pizarra" es paridad con lo que M365 ya incluye sin Max.
- **A3 — parked:** saber la causa no desbloquea si el bloqueo es del cliente, y su factibilidad es dudosa. Vuelve si el test de A4 muestra que quien convoca no sabe dónde está el bloqueo.
- **A5 — parked:** su dolor (el resultado fuera del formato oficial) pertenece a `resultado-al-formato-oficial`. Vuelve cuando se explore esa oportunidad.

## Resultado

*(Lo completa /analyze-solution-tests.)*
