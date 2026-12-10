---
created: 2026-12-09 18:31
source: survey
opportunity: colaboracion-en-vivo-externa
survey_design: docs/product/evidence/surveys/2026-12-08-1528-colaboracion-en-vivo-externa.md
results: docs/product/evidence/surveys/synthetic/respuestas_encuesta.csv
n: 36 válidas (35 completas + 1 parcial) de 40
provenance: synthetic
---

# Análisis de encuesta: colaboración en vivo con externos

> ⚠️ **Datos sintéticos.** Todas las filas traen `procedencia = synthetic`. Este análisis ensaya el método; **no es evidencia** y no confirma ni contradice creencias.

## 0. Denominador y límites

- **n:** 40 respuestas. 4 descalificadas por el filtro (sin Teams, menos de 100 personas, dos con una sola reunión). Quedan **36 válidas**: 35 completas y 1 parcial (R027, solo bloque A).
- **Por canal:** Teams 23, LinkedIn 13. No hay tasa de respuesta porque el alcance de ambos canales es `unknown` en el diseño.
- **Meta de 30 por grupo de G3, no alcanzada:** con externos (Q2 = Sí) 16, solo internas (Q2 = No) 18, "no lo recuerdo" 2. **Todo es direccional.**
- **Calidad:**
  - **R035:** 158 s, Q8 contradictoria ("Nada adicional" y "Enviar archivo"), "En todas" en Q9/Q10 con Q2 = No, abierta "ok". Probable respuesta sin leer; se mantiene, no cambia conclusiones.
  - **R030:** marcó "Otra" = Microsoft Forms en Q3 y el salto la trató como herramienta externa. **Recodificada como solo-Microsoft**; sus Q4/Q5 se excluyen.
  - **R017 (consultora) y R033 (TI):** pasaron el filtro de la encuesta; se cuentan en el análisis pero quedan fuera del grupo de entrevistas.
- **Q6:** la opción "3 a 5 min" queda a ambos lados del umbral de 5 min de la creencia. Se reporta piso (≥6 min) y techo (≥3 min). Ajustar la escala en una próxima ola.

## 1. G3 — ¿Se concentra en reuniones con externos? Sí, casi toda

| Última reunión | Con externos (n=16) | Solo internas (n=16 con herramienta) |
|---|---|---|
| Minutos perdidos en entrar: ≥3 / ≥6 | **12 / 6** | 0 / 0 |
| Promedio estimado (punto medio) | **~5,3 min** | ~0,7 min |
| Al menos 1 asistente quedó fuera | **13** | 3 |
| Al menos 1 de cada 5 quedó fuera | 2 seguros, ~7 por punto medio | 0 |
| Algún rodeo después | **13** | 2–3 |

- **Frecuencia (Q10, n=35):** 22 tuvieron alguna reunión con externos en el mes; 9 en la mayoría o todas.
- **Se creía:** la investigación secundaria sugería concentración en reuniones con externos.
- **Muestra:** en las reuniones internas el problema prácticamente no aparece.
- **Decisión:** enfocar la oportunidad en reuniones con externos.

## 2. G1 — Magnitud: se cumple con externos, pero por otro mecanismo

- **Creencia #2:** ≥5 min en accesos a herramientas externas, ≥1 de cada 5 asistentes fuera, rodeos después.
- **Muestra (con externos):** ~5 min promedio; rodeos en 13 de 16 (enviar archivo o resumen por correo 9, dar acceso después 6, rehacer en otro lugar 4, reconstruir desde la grabación 3).
- **Hallazgo central — fallan los artefactos de Microsoft, no la salida a otras herramientas.** De los 16 con externos:
  - **9 se quedaron solo en Microsoft** (Loop, Whiteboard, archivos de SharePoint, Forms): **8 de 9** perdieron ≥3 min.
  - **7 usaron herramienta externa:** 4 de 7 perdieron ≥3 min; algunos reportan que funciona bien (R040: *"con externos en miro anda bien, les pasamos el link con acceso de editor y listo"*).
- **Decisión:** la magnitud alcanza para seguir a `/explore-solutions`, reformulando la oportunidad de "la colaboración se escapa de Teams" a "los invitados externos no pueden colaborar en los artefactos de Teams/M365".

## 3. G2 — ¿Carencia o costumbre? Mayormente costumbre

17 usaron una herramienta externa a Microsoft.

| Q5 — razón principal | n |
|---|---|
| Es la que el equipo usa siempre | 6 |
| El material ya estaba ahí | 5 |
| La eligió otra persona (cliente, facilitador) | 2 |
| No sé si Teams tiene algo equivalente | 2 |
| Teams no tiene la función / los externos no podían participar | **2** |

- **Q4:** en 13 de 17 el contenido ya existía antes de la reunión.
- **Sesgo de canal:** 13 de esos 17 vienen de LinkedIn, canal elegido por llegar a usuarios de Miro/Notion. En Q9, LinkedIn tiene 10/13 en "mayoría/todas"; Teams tiene 13/22 en "ninguna". **La diferencia habla de la muestra antes que del segmento.**
- **Decisión:** la carencia de Teams como causa de la salida (creencia #1) se ve débil. Si las entrevistas lo sostienen, explorar interoperabilidad (clientes en Google), no competir con Miro.

## 4. Abierta Q11 — temas (24 codificables)

| Tema | Menciones | Respondentes | Cita |
|---|---|---|---|
| Externos no pueden entrar o editar artefactos de Microsoft | **8** | R001, R005, R009, R015, R019, R022, R030, R037 | R009: *"Su tenant bloquea los archivos nuestros, piden acceso, yo apruebo, se cae, otra vez"* |
| La herramienta no es el problema (participación, preparación, sin dificultad) | 7 | R004, R008, R018, R020, R029, R031, R040 | R018: *"lograr que participen, no que entren"* |
| Fallas de coedición en Office (pisarse, escritorio vs. navegador, lentitud, celular) | 4 | R013, R025, R033, R039 | R039: *"alguno se queda viendo una version vieja"* |
| El acceso a la herramienta externa también cuesta | 3 | R011, R022, R032 | R022: *"Miro tambien pide cuenta, asi que tampoco es magia"* |
| El cliente trabaja en otro ecosistema (Google) | 2 | R011, R026 | R026: *"el cliente trabaja en google y nosotros en microsoft"* |
| Falta una función o no se sabe que existe | 2 | R016, R032 | R016: *"no sabia que teams tenia pizarra"* |

## 5. Insights, por impacto

1. **La fricción se concentra en reuniones con externos** (con externos 12/16 pierden ≥3 min; internas 0/16). → Reenfocar la oportunidad.
2. **Lo que se rompe es el acceso de invitados a Loop, Whiteboard y archivos de M365** (8 de 9 casos solo-Microsoft con externos; 8 menciones en la abierta). → Reformular el brief.
3. **La salida a herramientas externas es sobre todo costumbre** (11 de 17), con fuerte sesgo de canal. → Bajar prioridad de la creencia #1 tal como está escrita.
4. **El costo real está después de la reunión:** correos, accesos, acuerdos reconstruidos (R037: el acuerdo se cerró 3 días después). → Candidato a métrica de resultado.
5. **Señal menor:** fallas de coedición en Office y desconocimiento del Whiteboard, también en reuniones internas.

### "Por qué" para entrevistas

- ¿Qué bloquea exactamente al invitado: la política de nuestro tenant, la del tenant del externo o el tipo de cuenta? ¿Interviene TI?
- ¿Por qué Miro funciona con externos y Loop no? ¿Quién paga Miro?
- La "costumbre" del canal LinkedIn, ¿es elección o nace de una limitación vieja ya olvidada?
- Cuando el cliente impone la herramienta, ¿quién decide y qué se pierde?

## 6. Grupo para entrevistas

Aceptaron (R2 = Sí), dejaron contacto (R3) y no son TI ni consultores. Contacto en el CSV de resultados.

- **Contradicen las creencias (primero):**
  - **R040** — Miro con externos sin fricción.
  - **R004, R020, R013** — herramienta habitual, material preexistente, 0–2 min.
  - **R039, R028, R018** — reuniones internas sin fricción; R018 dice que el problema es la participación.
  - **R034** — mixto: externos en Jira, poca fricción, pero dio accesos después.
- **Confirman:**
  - **R009, R001, R015, R037** — artefactos de Microsoft con externos.
  - **R022, R032** — el Whiteboard no alcanzó y Miro también costó.
  - **R011, R026** — el cliente usa Google.
- **Aceptaron sin contacto:** R008, R030.

## 7. Contraste con las creencias del overview

- **#2 [opportunity: colaboracion-en-vivo-externa] [value]:** con datos reales sería *weakened* — la magnitud aparece con externos, no en reuniones internas ni por "herramientas externas".
- **#1 [product] [value]:** con datos reales sería *weakened* — predomina la costumbre, con sesgo de canal.
- **#4 [opportunity] [viability]:** no la aborda.
- **No se anota nada en el overview:** los datos son sintéticos, y el 2026-12-08 el equipo decidió esperar evidencia real antes de mover estas creencias.

**Siguiente paso:** `/design-interview` con los "por qué" de la sección 5, entrevistando primero a quienes contradicen las creencias (cuando sean personas reales).
