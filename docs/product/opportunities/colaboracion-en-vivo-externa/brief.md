---
created: 2026-12-08 13:32
status: framed
segment: Team Leads y mandos medios que conducen reuniones de más de 5 participantes en cuentas de 100+ licencias
personas: valeria-montoya, jorge-castillo, ricardo-almeida, camila-restrepo
---

# Oportunidad: Colaboración en vivo que se escapa de Teams

Quienes conducen reuniones de más de 5 participantes en cuentas de 100+ licencias sacan la colaboración en vivo a herramientas externas (Miro, Google Docs, Notion…), pierden tiempo de la reunión en accesos y permisos y dejan a parte de los asistentes sin participar; ahora importa porque las reuniones son el módulo más usado (82% semanal) y el paso a Max —que se vende por reuniones avanzadas— es solo del 2,4%.

> Llegó como: "Mejorar significativamente la colaboración y la interacción en tiempo real durante las reuniones y sesiones de trabajo, a través de herramientas colaborativas integradas" — un outcome con una solución adentro. La solución quedó aparcada como idea candidata.

## Segmento y personas

- Valeria Montoya (primary): lo sufre. Conduce talleres en Miro y pierde ~10 min en permisos; la mitad entra tarde.
- Jorge Castillo (secondary): lo sufre como participante. No sabe con qué cuenta entrar a enlaces externos y pide el archivo por correo.
- Ricardo Almeida (tertiary): no lo sufre. Responde la creencia de viabilidad porque decide la subida a Max y ve la TI en la sombra (Miro y Notion pagados por las áreas).
- Camila Restrepo (negative): fuera del alcance. Sale a Miro por portabilidad entre clientes, no por una carencia de Teams.
- Falta: quien conduce reuniones en cuentas de <100 licencias (71% de las cuentas); ninguna persona ni dato las representa → `/generate-personas`.

## Señales

| Señal | Procedencia | Fuente |
|---|---|---|
| 29% de las reuniones de >5 participantes comparte un enlace externo en el chat | unverified | brief del caso |
| 19% de los comentarios negativos post-reunión es "colaboración durante la reunión" | unverified | brief del caso |
| Whiteboard se usa en el 5% de las reuniones; notas en el 8% | unverified | brief del caso |
| 37% de las organizaciones tiene Slack o Google Chat activo | unverified | brief del caso |
| ~10 min por taller en accesos a Miro; 2 personas sin acceso | synthetic | docs/product/personas/valeria-montoya.md |
| Participante que no sabe con qué cuenta entrar y pide el archivo por correo | synthetic | docs/product/personas/jorge-castillo.md |
| Áreas que pagan Miro o Notion por su cuenta, sin visibilidad para TI | synthetic | docs/product/personas/ricardo-almeida.md |

La señal del 29% no distingue entre "Teams no alcanza" y "el contenido ya vivía en esa herramienta"; esa ambigüedad es la primera creencia del registro.

## Resultado de negocio

Comercial: subida de plan de Premium a Max (USD 8 por usuario por mes) en cuentas de 100+ licencias. Retención como efecto secundario ("el equipo ya usa otras herramientas" es la 3.ª razón de baja).

## Restricciones

- Licencia por usuario dentro de los planes de M365, renovación anual por cuenta.
- TI define las políticas de seguridad, acceso de invitados y retención de datos en Teams y SharePoint.
- La capacidad de soporte y capacitación de TI es limitada; cada despliegue genera tickets.
- No se conoce ni fecha ni presupuesto.

## Creencias

Referencias a `docs/product/overview.md`, el registro único de creencias.

- [product] [value] Se sale a herramientas externas porque Teams no permite colaborar en vivo, y no por costumbre ni porque el contenido ya viva allí.
- [product] [viability] Las cuentas no suben a Max porque IT no percibe el valor de las reuniones avanzadas.
- [opportunity: colaboracion-en-vivo-externa] [value] En cuentas de 100+ licencias, quienes conducen reuniones de más de 5 participantes pierden al menos 5 minutos por reunión en accesos y permisos de herramientas externas, al menos 1 de cada 5 asistentes no logra participar en la parte colaborativa, y hoy lo resuelven con algún rodeo (archivos por correo, rehacer el trabajo después).
- [opportunity: colaboracion-en-vivo-externa] [viability] En cuentas de 100+ licencias, TI aprobaría el incremento de USD 8 por usuario por mes de Max si con eso puede dar de baja herramientas de colaboración pagadas por las áreas (Miro, Mural, Notion) cuyo costo sea al menos la mitad del incremento.

## Agenda de investigación

| Creencia | Instrumento | Decisión que desbloquea | Para cuándo |
|---|---|---|---|
| [product] [value] carencia vs. costumbre | Datos propios: dominios de los enlaces externos por tipo de reunión + pregunta de encuesta "¿el contenido ya existía en esa herramienta?" | Si es costumbre, la oportunidad se descarta o se reformula hacia la interoperabilidad | 2027-01-15 |
| [opportunity] [value] minutos y asistentes perdidos | Encuesta a quienes conducen reuniones (`/design-survey`) → entrevistas a los opt-ins (`/design-interview`) | Seguir a `/explore-solutions` o descartar | encuesta 2027-01-15 · entrevistas 2027-01-29 |
| [opportunity] [viability] sustitución de herramientas externas | Investigación secundaria: precios por usuario de Miro, Mural y Notion, y benchmarks de gasto en TI en la sombra (`/research-market`) → entrevistas a compradores de TI | Si el argumento de sustitución sostiene el precio de Max | secundaria 2026-12-18 · entrevistas 2027-01-29 |
| [product] [viability] TI no percibe valor | Entrevistas a compradores de TI (las mismas de viability) | Cómo se empaqueta el argumento de compra | 2027-01-29 |

Las fechas son una propuesta; el brief del caso no da plazos.

## Ideas candidatas (sin evaluar)

- Herramientas colaborativas integradas en la reunión (tal como llegó la oportunidad). → `discarded` en [solutions.md](solutions.md) (2026-12-14): con externos la barrera es el acceso, no las funciones.
