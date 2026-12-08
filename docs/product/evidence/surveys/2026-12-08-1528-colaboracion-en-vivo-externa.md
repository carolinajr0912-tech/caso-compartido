---
created: 2026-12-08 15:28
opportunity: colaboracion-en-vivo-externa
status: draft
---

# Encuesta: colaboración en tiempo real durante las reuniones

- **Objetivos de aprendizaje:**
  - **G1. Magnitud de la fricción.** Cuántos minutos se pierden en accesos y permisos, qué parte de los asistentes queda fuera de la parte colaborativa y qué rodeos se usan después. Creencia: [opportunity: colaboracion-en-vivo-externa] [value] (≥5 min por reunión, ≥1 de cada 5 asistentes fuera). **Decisión:** seguir a `/explore-solutions` o descartar la oportunidad.
  - **G2. Carencia vs. costumbre.** Si se sale a herramientas externas porque Teams no alcanza, o porque el material ya vivía ahí o es la herramienta habitual del equipo. Creencia: [product] [value] #1. **Decisión:** mantener la oportunidad, o descartarla o reformularla hacia la interoperabilidad.
  - **G3. Con externos vs. solo internas.** Si la fricción se concentra en las reuniones con participantes de otras empresas, como sugiere la investigación secundaria del 2026-12-08. **Decisión:** el foco de la oportunidad (todas las reuniones o solo las que tienen externos).
- **Encuestados:** Team Leads y mandos medios que conducen reuniones de más de 5 participantes en empresas de 100+ licencias de Microsoft 365 (persona primaria: Valeria Montoya). Fuera: quien solo participa (Jorge Castillo), TI (Ricardo Almeida) y facilitadores externos (Camila Restrepo).
- **Filtro:** la empresa usa Teams para reuniones; 100 o más personas; condujo al menos 2 reuniones de más de 5 participantes en las últimas dos semanas (≈1 por semana).
- **Duración estimada:** 3 preguntas de filtro + 12 preguntas + 3 de reclutamiento, ~6 min.

## Filtro

S1. ¿Tu empresa usa Microsoft Teams para sus reuniones internas? [opción única]
   - Sí
   - No → **fuera**
   - No estoy seguro/a → **fuera**

S2. Aproximadamente, ¿cuántas personas trabajan en tu empresa? [opción única]
   - Menos de 100 → **fuera**
   - Entre 100 y 999
   - 1.000 o más
   - No lo sé → **fuera**

S3. En las últimas dos semanas, ¿cuántas reuniones de más de 5 participantes convocaste o condujiste tú? [opción única]
   - Ninguna → **fuera**
   - 1 → **fuera**
   - 2 o 3
   - Entre 4 y 6
   - 7 o más

## Preguntas

**Bloque A — La última reunión.** *Texto para el encuestado:* "Las siguientes preguntas son sobre la última reunión de más de 5 participantes que condujiste tú."

Q1. ¿Cuántas personas participaron en esa reunión, contándote a ti? [opción única]
   - 6 a 8
   - 9 a 12
   - 13 a 20
   - Más de 20
   > Goal: G1 — denominador para leer Q7 como proporción de asistentes.

Q2. ¿Participaron personas de fuera de tu empresa (clientes, proveedores, consultores, socios)? [opción única]
   - Sí
   - No
   - No lo recuerdo
   > Goal: G3 — corte principal del análisis.

Q3. Durante esa reunión, además de compartir pantalla, ¿en qué herramientas trabajaron juntos los participantes (escribiendo, dibujando o editando)? [opción múltiple]
   - Whiteboard de Teams
   - Notas de la reunión / Loop en Teams
   - Un archivo de Word, Excel o PowerPoint abierto para editar entre varios
   - Miro
   - Mural
   - Google Docs, Sheets o Slides
   - Notion
   - FigJam
   - Jira, Azure DevOps u otro gestor de tareas
   - Otra: ____
   - Ninguna: solo se habló o se compartió pantalla → **saltar a Q9**
   > Goal: G1, G2 — qué herramientas se usan de verdad. Una de Miro, Mural, Google, Notion, FigJam, gestor u Otra cuenta como "herramienta externa" para Q4–Q5.

Q4. *(Solo si en Q3 marcó al menos una herramienta externa a Teams)* El contenido que trabajaron en esa herramienta externa, ¿ya existía antes de la reunión? [opción única]
   - Sí, ya existía y se siguió trabajando ahí
   - No, se creó para esa reunión
   - No lo sé
   > Goal: G2 — separa "el material ya vivía ahí" de "se salió de Teams para esta reunión".

Q5. *(Solo si en Q3 marcó al menos una herramienta externa a Teams)* ¿Cuál fue la razón principal para usar esa herramienta en esa reunión? [opción única]
   - El material ya estaba en esa herramienta
   - Es la que el equipo usa siempre para esto
   - Teams no tiene una función que sirva para lo que necesitábamos
   - No sé si Teams tiene algo equivalente
   - En Teams los participantes de fuera de la empresa no podían participar
   - La eligió otra persona (un cliente, un facilitador, otra área)
   - Otra: ____
   > Goal: G2 — la razón declarada para una decisión concreta y reciente, no una opinión general. "No sé si Teams tiene algo" se separa de "Teams no tiene" a propósito: son problemas distintos (descubrimiento vs. carencia).

Q6. En esa reunión, ¿cuántos minutos se fueron, aproximadamente, en que la gente lograra entrar a la herramienta (abrir el enlace, iniciar sesión, pedir o dar permisos)? [opción única]
   - Ninguno
   - 1 a 2 minutos
   - 3 a 5 minutos
   - 6 a 10 minutos
   - Más de 10 minutos
   - No lo recuerdo
   > Goal: G1 — umbral de la creencia: ≥5 minutos. Cruzar con Q3 (herramienta de Teams vs. externa) y Q2 (con o sin externos).

Q7. ¿Cuántos asistentes no lograron participar en la parte colaborativa (no pudieron entrar, no tenían acceso o solo miraron)? [opción única]
   - Ninguno
   - 1
   - 2 o 3
   - 4 o más
   - No lo sé
   > Goal: G1 — con Q1 se calcula si ≥1 de cada 5 quedó fuera.

Q8. Después de esa reunión, ¿qué tuviste que hacer con lo que se trabajó? [opción múltiple]
   - Nada adicional
   - Enviar el archivo o un resumen por correo o chat a quien no pudo entrar
   - Pasar o rehacer el contenido en otro lugar (Word, PowerPoint, SharePoint, correo)
   - Dar acceso a la herramienta a alguien después de la reunión
   - Reconstruir los acuerdos desde la grabación o de memoria
   - Otra: ____
   > Goal: G1 — los rodeos de la creencia.

**Bloque B — El último mes.**

Q9. En el último mes, de las reuniones de más de 5 participantes que condujiste, ¿en cuántas se trabajó en conjunto en una herramienta que no es de Microsoft (Miro, Google Docs, Notion, Mural, etc.)? [opción única, escala de frecuencia]
   - En ninguna
   - En pocas (menos de la mitad)
   - En más o menos la mitad
   - En la mayoría
   - En todas
   > Goal: G1, G2 — frecuencia; evita que una sola "última reunión" atípica defina la respuesta.

Q10. En el último mes, de esas mismas reuniones, ¿en cuántas hubo participantes de fuera de tu empresa? [opción única, misma escala que Q9]
   - En ninguna
   - En pocas (menos de la mitad)
   - En más o menos la mitad
   - En la mayoría
   - En todas
   > Goal: G3 — tamaño del grupo "con externos" más allá de la última reunión.

Q11. Pensando en tus reuniones de Teams, ¿qué es lo más difícil de lograr que todos trabajen juntos en el mismo material durante la reunión? [abierta, opcional]
   > Goal: G1, G2, G3 — candidatos a "por qué" para las entrevistas; se codifica por temas.

**Bloque C — Sobre ti.**

Q12. ¿Cuál de estos describe mejor tu rol? [opción única]
   - Team Lead / líder de equipo
   - Jefe/a o gerente de área
   - Product Manager, Project Manager o Scrum Master
   - Otro: ____
   > Goal: segmento — confirma que la muestra es la del brief y permite cortar por rol.

## Filtro + invitación (reclutamiento para entrevistas)

R1. ¿Trabajas en el área de TI de tu empresa, o como consultor/a o facilitador/a independiente para clientes? [opción única]
   - Sí, en TI → no es candidato/a
   - Sí, como consultor/a o facilitador/a independiente → no es candidato/a (persona negativa, Camila Restrepo)
   - No

R2. ¿Aceptarías una conversación de 30 minutos sobre cómo trabajan juntos en tus reuniones? [sí / no]

R3. Si respondiste que sí, ¿cómo podemos contactarte? (correo o teléfono) [abierta, opcional]

*Prioridad para las entrevistas (interno):* primero quienes contradicen las creencias — usan herramienta externa con material que ya existía (Q4 = sí) o reportan 0 minutos y 0 asistentes fuera — y luego quienes las confirman con Q9 ≥ "en pocas".

## Distribución

| Canal | A quién llega y su sesgo | Alcance aprox. | Enlace |
|---|---|---|---|
| Encuesta dentro de Teams: aviso al organizador al terminar una reunión de más de 5 participantes, en cuentas de 100+ licencias | Exactamente el segmento, en el momento del dolor. **Canal propio:** sobrerrepresenta a quien está cómodo en Teams y responde encuestas; subrepresenta a quien ya mueve casi todo a Miro o Notion. Sesgo a reuniones recientes. | unknown — pedir al equipo de datos cuántos organizadores cumplen el criterio por semana | `?canal=teams` (campo oculto) |
| Grupo de LinkedIn de agilidad de Latinoamérica: **{nombre del grupo — por definir}** | Team Leads, Scrum Masters y PMs que facilitan; llega a quienes ya usan Miro y Notion (clave para G2). Sesgo: tech y software, muy usuarios de herramientas externas; puede traer gente de empresas de <100 (el filtro S2 la saca). | unknown | `?canal=linkedin` (campo oculto) |

- **Meta n:** 30 respuestas válidas en cada grupo de G3 — con externos (Q2 = sí) y solo internas (Q2 = no) — ≈60 en total que pasen el filtro. Con menos de 30 en un grupo, sus resultados se leen como direccionales.
- **Riesgo de alcance:** el alcance de los dos canales es unknown, así que hoy no se puede verificar que la meta sea alcanzable. Revisarlo en la primera revisión: con ~10% de respuesta del canal Teams y ~2–5% de LinkedIn, harían falta ~600 organizadores expuestos o ~1.500 miembros del grupo.
- **Primera revisión:** 2026-12-22.
- **Cierre:** 2027-01-15 (fecha de la agenda de investigación del brief).
