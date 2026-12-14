# Microsoft Teams

mode: existing · commercial

Microsoft Teams es la herramienta de comunicación y colaboración de Microsoft 365: chat, reuniones, llamadas y archivos, integrada con Word, Excel, PowerPoint y Outlook. Está en el mercado desde 2017 y en producción, con cientos de millones de usuarios activos mensuales. Se vende como licencia por usuario dentro de los planes de Microsoft 365, con renovación anual por cuenta.

## Para quién

- **Comprador:** el área de IT de organizaciones que usan Microsoft 365. Contrata y despliega la herramienta; los empleados la reciben instalada.
- **Usuarios:** los empleados de esas organizaciones. En reuniones hay dos roles:
  - **Convocan y conducen:** en su mayoría Team Leads y mandos medios.
  - **Participan:** el resto.
- **Cuentas por tamaño:** 71% con menos de 100 licencias; 24% entre 100 y 1.000; 5% con más de 1.000 (estas concentran el 58% de las licencias totales).

## Lo que sabemos

Fuente de todos los datos: brief del caso (clase AFPM).

**Modelo comercial**
- Planes: Business Basic → Standard → Premium → Max (Max añade capacidades avanzadas de reuniones). Premium → Max cuesta USD 8 por usuario por mes. — brief del caso
- Últimos 12 meses: 94% de las cuentas renovó, 2,4% subió de plan, 3,6% bajó de plan o no renovó. — brief del caso
- Quienes bajaron o no renovaron citan, en orden: "pagamos por funciones que no usamos", "costo", "el equipo ya usa otras herramientas" (sin especificar). — brief del caso

**Uso por módulo**
- Reuniones es el módulo más usado: 82% de los usuarios activos participa en al menos una reunión por semana. Chat diario: 64%. Archivos: 31%. Llamadas 1:1: 22%. — brief del caso
- El usuario promedio del "segmento corporativo" pasa 11,4 h semanales en reuniones de Teams. ⚠️ El brief no define "segmento corporativo" respecto a los tramos por tamaño de cuenta. — brief del caso
- 41% de las reuniones tiene más de 8 participantes; 23% supera la hora. — brief del caso

**Dentro de las reuniones**
- Uso de funciones (% de reuniones): compartir pantalla 67%, chat 44%, reacciones 38%, grabación 21%, salas para grupos pequeños 9%, notas 8%, Whiteboard 5%. — brief del caso
- En reuniones de más de 5 participantes, en el 29% se comparte en el chat un enlace externo (Google Docs, Notion, Miro, Mural, FigJam, Jira, dashboards, presentaciones). — brief del caso
- Comentarios negativos post-reunión: audio/video 34%, demasiadas reuniones o demasiado largas 26%, colaboración durante la reunión 19%, notificaciones y ruido 12%, otros 9%. — brief del caso

**Fuera de las reuniones**
- 37% de las organizaciones tiene además Slack o Google Chat activo en al menos un equipo. — brief del caso
- Los archivos viven en SharePoint; 46% de los tickets de soporte del módulo Archivos es "no encuentro el archivo". — brief del caso

## Creencias no verificadas

Ordenadas por impacto × incertidumbre. La primera es la próxima a atacar.

1. [opportunity: colaboracion-en-vivo-externa] [viability] En cuentas de 100+ licencias, TI aprobaría el incremento de USD 8 por usuario por mes de Max si con eso puede dar de baja herramientas de colaboración pagadas por las áreas (Miro, Mural, Notion) cuyo costo sea al menos la mitad del incremento.
2. [opportunity: resultado-al-formato-oficial] [viability] En cuentas de 100+ licencias, TI aprobaría el incremento de Max para quienes conducen sesiones si se le muestra el retrabajo posterior evitado y los incidentes que se evitan, sin necesidad de dar de baja otras herramientas.
3. [product] [viability] Las cuentas no suben a Max porque IT (el comprador) no percibe el valor de las reuniones avanzadas: quienes lo sentirían son los Team Leads, que convocan las reuniones pero no deciden la compra.
4. [opportunity: resultado-al-formato-oficial] [value] En cuentas de 100+ licencias, quienes conducen sesiones de trabajo de más de 5 participantes dedican al menos 30 minutos por sesión a pasar el resultado a mano a otro formato o sistema y a redistribuirlo, y al menos 1 de cada 4 tuvo en el último trimestre un incidente por un resultado que llegó tarde, mal o no llegó.
5. [opportunity: participacion-desde-celular-y-salas] [value] En cuentas de 100+ licencias, en al menos 1 de cada 3 sesiones de trabajo de más de 5 participantes hay al menos un participante que entra desde el celular o desde una sala con un solo equipo y no aporta directamente a la parte colaborativa: su aporte llega dictado, después de la reunión, o no llega.
6. [product] [value] Los Team Leads y mandos medios sufren el costo de las reuniones improductivas lo suficiente como para cambiar cómo las preparan y conducen si tuvieran la herramienta para hacerlo.
7. [opportunity: participacion-desde-celular-y-salas] [viability] En cuentas de 100+ licencias con personal de campo, planta o ventas en ruta, TI subiría de plan a quienes convocan si con eso los participantes desde el celular o la sala aportan sin necesitar una licencia adicional.
8. [product] [value] El 37% de organizaciones que también usa Slack o Google Chat lo hace por preferencia de los equipos, no por una carencia concreta de Teams.
9. [product] [viability] La baja por "pagamos por funciones que no usamos" se concentra en cuentas de menos de 100 licencias que compraron un plan sobredimensionado.
10. [opportunity: colaboracion-en-vivo-externa] [value] En cuentas de 100+ licencias, quienes conducen reuniones de más de 5 participantes pierden al menos 5 minutos por reunión en accesos y permisos de herramientas externas, al menos 1 de cada 5 asistentes no logra participar en la parte colaborativa, y hoy lo resuelven con algún rodeo (archivos por correo, rehacer el trabajo después).
   — weakened by [docs/product/evidence/insights/2026-12-09-1934-colaboracion-en-vivo-externa-entrevistas-reales.md] (2026-12-09): se cumple en 4–5 de 12, solo con externos, celulares o salas; la causa principal de no participar es el contexto físico, no el acceso.
11. [product] [value] En las reuniones de más de 5 participantes se sale a herramientas externas (Miro, Notion, Google Docs…) porque Teams no permite colaborar en vivo como lo necesitan, y no por costumbre ni porque el contenido ya viva en esas herramientas. — prioridad ↑ por [docs/product/evidence/research/2026-12-08-1352-colaboracion-en-vivo-externa.md] (2026-12-08): Teams limita a los externos (notas Loop vedadas, Whiteboard solo durante la reunión, guests sin apps); no dice nada de las reuniones solo internas ni de la costumbre.
   — contradicted by [docs/product/evidence/insights/2026-12-09-1934-colaboracion-en-vivo-externa-entrevistas-reales.md] (2026-12-09): 6 de 9 que trabajan fuera de Microsoft lo hacen porque el contenido ya vive allí o lo impone otro; solo 2 de 9 salieron porque Teams les falló.
12. [feature: kit-ti-externos] [value] En al menos la mitad de las reuniones con invitados externos donde un artefacto de M365 falló, el bloqueo está en la configuración del tenant de quien convoca, y la TI de ese tenant la cambia dentro del mes si recibe el kit. — propuesta por [docs/product/opportunities/colaboracion-en-vivo-externa/solutions.md] (2026-12-14)
13. [feature: acceso-invitado-sin-cuenta] [viability] En cuentas de 100+ licencias, la mayoría de los responsables de TI consultados habilitaría que invitados sin cuenta editen la pizarra y las notas de la reunión, si el acceso dura solo la reunión y queda en lectura después; y la política del tenant del invitado no lo impide. — propuesta por [docs/product/opportunities/colaboracion-en-vivo-externa/solutions.md] (2026-12-14)
