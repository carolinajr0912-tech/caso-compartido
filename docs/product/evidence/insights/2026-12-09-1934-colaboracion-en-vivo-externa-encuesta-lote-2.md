---
created: 2026-12-09 19:34
source: survey
opportunity: colaboracion-en-vivo-externa
survey_design: docs/product/evidence/surveys/2026-12-08-1528-colaboracion-en-vivo-externa.md
results: docs/product/evidence/surveys/synthetic/lote-2/respuestas_encuesta.csv
n: 36 válidas (35 completas + 1 parcial) de 40
provenance: synthetic
---

# Análisis de encuesta, lote 2: colaboración en vivo con externos

> ⚠️ **Datos sintéticos.** Todas las filas traen `procedencia = synthetic`. Este análisis ensaya el método; **no es evidencia** y no confirma ni contradice creencias. Se lee junto al análisis del lote 1 (`2026-12-09-1831-colaboracion-en-vivo-externa.md`), al que replica en lo central.

## 0. Denominador y límites

- **n:** 40 respuestas, **36 válidas** (35 completas + 1 parcial, R025).
- **Descalificadas (4):** R003 (menos de 100 personas), R012 (no sabe si su empresa usa Teams), R021 (condujo 1 sola reunión), R028 (no sabe el tamaño de su empresa).
- **Por canal:** Teams 23, LinkedIn 13. Sin tasa de respuesta: el alcance de ambos canales es `unknown` en el diseño.
- **Grupos de G3:** con externos 15, solo internas 20, "no lo recuerdo" 1. Ninguno llega a la meta de 30. **Todo es direccional.**
- **Calidad:**
  - **R008:** 98 s; no usó herramientas en la última reunión, pero dice usar herramientas no Microsoft en "la mayoría" de las del mes. Se mantiene.
  - **R032:** con externos y sin herramientas; su abierta habla de conexión, no de colaboración.
  - **R038:** 2 o 3 personas no participaron, pero 0 minutos y ningún rodeo. Parece participación, no acceso.
  - **R017 (consultora) y R033 (TI):** se cuentan en el análisis, quedan fuera del grupo de entrevistas.
- **Q6:** la opción "3 a 5 min" sigue cayendo a ambos lados del umbral de 5 min. Se reporta piso (≥6 min) y techo (≥3 min).

## 1. G3 — ¿Se concentra en reuniones con externos? Sí, como en el lote 1

| Última reunión (con alguna herramienta) | Con externos (n=14) | Solo internas (n=17) |
|---|---|---|
| Minutos perdidos en entrar: ≥3 / ≥6 | **12 / 7** | 1 / 0 |
| Promedio estimado (punto medio) | **~6,3 min** | ~1,0 min |
| Al menos 1 asistente quedó fuera | **13** | 4 |
| Al menos 1 de cada 5 quedó fuera (seguro / por punto medio) | 2 / 6 | 0 / 0 |
| Algún rodeo después | **13** | 4 |

- **Frecuencia (Q10, n=35):** 22 condujeron al menos una reunión con externos en el mes; 8 en la mayoría o todas.
- **Se creía:** la investigación secundaria sugería concentración en reuniones con externos.
- **Muestra:** en las internas el problema prácticamente no aparece.
- **Decisión:** se mantiene el foco de la oportunidad en reuniones con externos.

## 2. G1 — Magnitud: lo que falla son los artefactos de Microsoft con invitados

| Con externos | n | ≥3 / ≥6 min | Promedio |
|---|---|---|---|
| **Hubo algún artefacto de Microsoft** (Loop, Whiteboard, Office) | 9 | **9 / 7** | **~8 min** |
| Solo herramientas no Microsoft | 5 | 3 / 0 | ~3 min |

- **Rodeos con externos:** enviar archivo o resumen por correo 9, dar acceso después 6, rehacer en otro lugar 4, reconstruir acuerdos 2, otro 1 (R024 pegó capturas en el chat).
- **Novedad — Google como salida de emergencia:** en 4 de los 9 casos con artefacto de Microsoft, Microsoft falló y la reunión saltó a Google, Mentimeter o Slido (R005, R013, R022, R030). Después alguien pasó el contenido a mano a SharePoint o Excel.
  - R030: *"armamos un google sheet de emergencia… una hora perdida"*.
- **Decisión:** la magnitud alcanza para seguir a `/explore-solutions`, con la oportunidad reformulada como "los invitados externos no pueden colaborar en los artefactos de M365".

## 3. G2 — ¿Carencia o costumbre? Depende de si hay externos

17 usaron una herramienta no Microsoft. Q4: en 9 el contenido ya existía, en 7 se creó para la reunión, 1 no sabe.

| Q5 — razón principal | Solo internas (n=8) | Con externos (n=9) |
|---|---|---|
| Herramienta habitual o el material ya estaba ahí | **7** | 2 |
| La eligió el cliente o un facilitador | 0 | 2 |
| Los externos no podían entrar en Teams / el cliente no lo permite (Otra) | 0 | **2** |
| No sabe si Teams tiene algo equivalente | 0 | 2 |
| A Teams le falta la función | 1 (plantillas de retro) | 1 (votación) |

- **Internas:** pesa la costumbre, con 0–2 minutos perdidos.
- **Con externos:** la salida la empujan el acceso o el ecosistema del otro lado.
- **Sesgo de canal:** 12 de los 17 con herramienta externa vienen de LinkedIn. En Q9, LinkedIn tiene 8/13 en "mayoría/todas"; Teams, 1/22. **La diferencia habla de la muestra antes que del segmento.**
- **R026 responde un "por qué" abierto del lote 1:** *"nunca logramos que entren al whiteboard, por eso nos pasamos a Miro hace un año"*. La costumbre de hoy puede nacer de una carencia de ayer.
- **Decisión:** la creencia #1 tal como está escrita sigue débil; la parte de carencia se sostiene solo con externos.

## 4. Abierta Q11 — temas (21 codificables)

| Tema | Menciones | Respondentes | Cita |
|---|---|---|---|
| Externos no pueden entrar o editar artefactos de Microsoft | **7** | R001, R006, R009, R013, R018, R024, R030 | R024: *"las notas de la reunión no las ven los invitados externos"* |
| La herramienta no es el problema (participación, preparación, no se necesita) | 5 | R004, R007, R016, R019, R020 | R016: *"durante la reunion la mayoria solo escucha"* |
| Limitaciones del Whiteboard (plantillas, +20 personas, celular, no saber usarlo) | 4 | R014, R031, R033, R039 | R039: *"con mas de 20 personas… nadie sabe donde escribir"* |
| Las reglas del otro lado también bloquean (proxy, seguridad del cliente, link tardío) | 3 | R010, R017, R036 | R036: *"Cada cliente tiene sus reglas"* |
| No se sabe qué funciona con externos o que existe Loop | 2 | R013, R037 | R013: *"no tengo claro que se puede usar con gente de afuera"* |
| Costo de licencias de invitado en Miro | 1 | R026 | *"Ahora el lio es pagar licencias de invitado"* |

## 5. Insights, por impacto

1. **La fricción solo aparece con externos y casi toda viene de los artefactos de M365** (9 de 9 casos con ≥3 min; ~1 min en internas). Replica el lote 1. → Reformular el brief.
2. **Cuando Microsoft falla con invitados, se improvisa en Google y después hay retrabajo.** → Candidato a métrica de resultado: costo posterior a la reunión.
3. **Las políticas entre empresas bloquean en ambos sentidos** (proxy y seguridad del cliente, link de Miro del cliente). → El problema es la colaboración entre tenants, no Teams contra Miro.
4. **En reuniones internas, salir a otras herramientas es costumbre y no duele.** → Se reconfirma bajar la prioridad de la creencia #1 tal como está escrita.
5. **Señales débiles:** no se sabe qué funciones sirven con invitados; el Whiteboard no escala con +20 personas; pagar licencias de invitado en Miro (R026) toca la creencia #4.

### "Por qué" para entrevistas

- ¿Qué bloquea exactamente: nuestro tenant, el del cliente o el tipo de cuenta?
- ¿Cuántas "costumbres" empezaron como una carencia, como la de R026?
- ¿Quién paga las licencias de invitado de las herramientas externas, y cuánto?
- ¿Por qué Google funciona como salida de emergencia y Loop no?

## 6. Grupo para entrevistas

Aceptaron (R2 = Sí), dejaron contacto (R3) y no son TI ni consultores: 16. Contacto en el CSV de resultados.

- **Contradicen las creencias (primero):**
  - **R034** — con externos en Miro y Google, material preexistente, 1–2 min, nadie fuera.
  - **R010** — usaron el Miro del cliente con poca fricción.
  - **R004, R015** — herramienta habitual, sin fricción.
  - **R019** — con compartir pantalla le alcanza.
  - **R031** — la carencia es de función (plantillas), no de acceso.
  - **R006** — internas sin fricción; señala el problema con el cliente.
- **Confirman:**
  - **R009, R001, R024, R040** — artefactos de Microsoft con externos.
  - **R013, R030, R022** — salida de emergencia a otra herramienta.
  - **R026** — se pasó a Miro por la carencia y ahora paga licencias de invitado.
  - **R036** — reglas del cliente.

## 7. Contraste con las creencias del overview

- **#2 [opportunity: colaboracion-en-vivo-externa] [value]:** con datos reales sería *weakened* — la magnitud se cumple solo con externos, y por los artefactos de M365, no por las herramientas externas.
- **#1 [product] [value]:** con datos reales sería *weakened* — predomina la costumbre, salvo con externos; fuerte sesgo de canal.
- **#4 [opportunity: colaboracion-en-vivo-externa] [viability]:** un solo indicio (licencias de invitado, R026); no alcanza.
- **No se anota nada en el overview:** los datos son sintéticos, y el 2026-12-08 el equipo decidió esperar evidencia real antes de mover estas creencias.

**Siguiente paso:** `/design-interview` con los "por qué" de la sección 5, entrevistando primero a quienes contradicen las creencias (cuando sean personas reales).
