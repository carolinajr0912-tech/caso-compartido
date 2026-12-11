---
created: 2026-12-10 18:16
status: framed
segment: Team Leads y mandos medios que conducen talleres, plannings, retros o actas de más de 5 participantes, con o sin externos, en cuentas de 100+ licencias
personas: valeria-montoya, jorge-castillo, andres-quiroga-invitado-externo, matias-ferrero-equipo-ya-migrado, ricardo-almeida, camila-restrepo
---

# Oportunidad: El resultado de la reunión no sale en el formato oficial

Quienes conducen sesiones de trabajo de más de 5 participantes en cuentas de 100+ licencias pasan a mano lo que se produjo al formato o sistema oficial (la plantilla Word, el Excel de seguimiento, Azure DevOps, Jira, un PDF para quien no estuvo). Les cuesta entre 20 minutos y 4 horas por sesión, y cuando se retrasan o se olvidan, el costo cae sobre la operación. Importa ahora porque es el hallazgo más repetido de las entrevistas (11 de 12), y porque buena parte de esos destinos son de Microsoft.

> Llegó como: "en Teams tiene un alto costo llevar el resultado al formato oficial después de la reunión" — un hallazgo de las entrevistas del 2026-12-09, encuadrado aparte de la participación desde el celular o las salas (ver `participacion-desde-celular-y-salas`), porque lo sufre otra persona.

## Segmento y personas

- Valeria Montoya (primary): **lo sufre**. Es "el puente entre lo que hicimos y lo oficial".
- Jorge Castillo (secondary): no hace el retrabajo, pero recibe el resultado tarde o en un canal que no revisa.
- Andrés Quiroga (secondary): no hace el retrabajo. Como externo, recibe el resultado por correo o PDF.
- Matías Ferrero (negative): lo sufre en parte (el paso del tablero a Jira, como Valentina), aunque su problema principal es otro.
- Ricardo Almeida (tertiary): no lo sufre. Es quien responde la creencia de viabilidad.
- Camila Restrepo (negative): no lo sufre.
- Falta: quien conduce en cuentas de menos de 100 licencias (el 71% de las cuentas) → `/generate-personas`.

## Señales

| Señal | Procedencia | Fuente |
|---|---|---|
| 11 de 12 rehacen a mano el resultado en otro formato o sistema; de 20 min a 4 h por sesión (mediana ~60 min) | real | docs/product/evidence/insights/2026-12-09-1934-colaboracion-en-vivo-externa-entrevistas-reales.md |
| 8 de 12 tuvieron un incidente por un envío tardío u olvidado (un camión mal enviado, USD 400, ~60 devoluciones, una rectificación de un mes) | real | ídem |
| Los destinos suelen ser de Microsoft: Word oficial, Excel, SharePoint, Azure DevOps | real | ídem |
| Contraejemplo: si el artefacto es el resultado ("la columna verde"), el costo es 0 (Gustavo) | real | ídem |
| Quienes reciben el resultado lo leen en WhatsApp, en el celular o en papel (Diego, Joaquín, Paula) | real | ídem |
| Con externos: 9 de 14 enviaron archivo o resumen por correo; 4 pasaron contenido a mano a SharePoint o Excel | synthetic | docs/product/evidence/insights/2026-12-09-1934-colaboracion-en-vivo-externa-encuesta-lote-2.md |
| 46% de los tickets de Archivos es "no encuentro el archivo" | unverified | brief del caso |
| Las notas se usan en el 8% de las reuniones | unverified | brief del caso |

## Resultado de negocio

Comercial: subida de plan de Premium a Max (USD 8 por usuario por mes) en cuentas de 100+ licencias. Retención como efecto secundario.

## Restricciones

- Licencia por usuario dentro de los planes de M365, renovación anual por cuenta.
- TI define las políticas de seguridad, acceso de invitados y retención de datos; su capacidad de soporte y capacitación es limitada.
- El formato oficial cambia en cada organización y a veces lo impone un tercero: el cliente (Renzo), el Ministerio (Ignacio), la auditoría.
- No se conoce ni fecha ni presupuesto.

## Creencias

Referencias a `docs/product/overview.md`, el registro único de creencias.

- [opportunity: resultado-al-formato-oficial] [value] En cuentas de 100+ licencias, quienes conducen sesiones de trabajo de más de 5 participantes dedican al menos 30 minutos por sesión a pasar el resultado a mano a otro formato o sistema y a redistribuirlo, y al menos 1 de cada 4 tuvo en el último trimestre un incidente por un resultado que llegó tarde, mal o no llegó.
- [opportunity: resultado-al-formato-oficial] [viability] En cuentas de 100+ licencias, TI aprobaría el incremento de Max para quienes conducen sesiones si se le muestra el retrabajo posterior evitado y los incidentes que se evitan, sin necesidad de dar de baja otras herramientas.
- Relacionada: [product] [viability] Las cuentas no suben a Max porque IT no percibe el valor de las reuniones avanzadas.

## Agenda de investigación

| Creencia | Instrumento | Decisión que desbloquea | Para cuándo |
|---|---|---|---|
| [opportunity] [value] | Datos propios: % de reuniones de más de 5 personas seguidas, en 24 h, de un archivo subido a SharePoint o de un correo de Outlook al mismo grupo | Dimensionar antes de encuestar | 2026-12-23 |
| [opportunity] [value] | Encuesta a quienes conducen (`/design-survey`): minutos posteriores, destino, incidentes del último trimestre | Seguir a `/explore-solutions` o descartar | 2027-01-22 |
| [opportunity] [viability] | Entrevistas a compradores de TI (las ya planificadas, con preguntas agregadas) | Si el argumento de compra es el retrabajo evitado y no la sustitución de herramientas | 2027-01-29 |

Las fechas son una propuesta; el brief del caso no da plazos.

## Ideas candidatas (sin evaluar)

- Salida directa a plantillas oficiales.
- Crear los ítems en el sistema de registro durante la reunión.
- Un resumen con acuerdos y responsables legible en el celular.
- Enviar el resultado por el canal que usa quien lo recibe.
