---
created: 2026-12-03 19:53
status: framed
segment: Team Leads y mandos medios que conducen reuniones de >8 personas en cuentas Business Premium del sector tecnología (≥100 licencias, ≥3 países, facturación >USD 100M; 12.400 cuentas, 2,1M licencias)
personas: mariana-rojas, jorge-benitez, lucia-ferrer, tomas-aguirre
---

# Oportunidad: Colaboración en vivo durante las reuniones

Quienes conducen reuniones de más de 8 personas en cuentas Premium de tecnología multinacionales reparten el trabajo de la reunión entre herramientas externas compartidas por el chat: la reunión salta entre pestañas y parte de los asistentes pierde el hilo o no puede abrir el enlace. Es el momento porque la dirección mide el upgrade a Max (3,1% en el segmento) y hay un anuncio comprometido en CollabCon dentro de 5 meses.

## Segmento y personas

- Mariana Rojas (primary): lo sufre. Es quien conduce: abre dashboard, Excel y Miro por el chat y "la gente se pierde". Aproximación: BPO de un solo país, fuera del perfil exacto del segmento.
- Jorge Benítez (secondary): lo sufre como asistente. No puede abrir los enlaces externos y se queda sin contexto.
- Lucía Ferrer (tertiary): no lo sufre. Responde la creencia de viabilidad: ve Miro y Notion pagados por fuera de IT y no sabe justificar Max.
- Tomás Aguirre (negative): lo sufre, pero queda excluido a propósito, porque diseñar para él empujaría a copiar Figma o Miro.
- Falta: quien conduce reuniones en una empresa de tecnología distribuida en ≥3 países, con cuenta Premium. Ninguna persona actual encaja en el segmento → `/generate-personas`.

## Señales

| # | Señal | Procedencia | Fuente |
|---|---|---|---|
| S10 | 4.700 solicitudes en el segmento: "colaboración durante reuniones" es la 3ª categoría del portal de feedback en 12 meses (las más repetidas: coeditar en la llamada, votar o priorizar en vivo, no salir de Teams) | real | Portal de feedback, citado en el brief del segmento; datos en bruto no vistos |
| S11 | El 22% de los comentarios negativos post-reunión del segmento menciona la colaboración en vivo ("terminamos en otra herramienta", "la pizarra es difícil de encontrar y nadie la usa") | survey | Encuesta post-reunión, citada en el brief del segmento |
| S12 | En el 38% de las reuniones de >5 personas se comparte Miro, Mural o FigJam; mientras dura, la actividad en Teams cae | real | Telemetría, citada en el brief del segmento |
| S13 | Whiteboard se abre en el 6% de las reuniones; en la mitad se cierra antes de 2 minutos | real | Telemetría, citada en el brief del segmento |
| S14 | "Colaboración" aparece en las conversaciones de renovación sobre Max (sin conteo) | unverified | Ventas, anecdótico |
| S1 | En el 29% de las reuniones de >5 personas (todas las cuentas) se comparte un enlace externo | unverified | docs/product/overview.md (brief del caso) |
| S2 | Uso por reunión: Whiteboard 5%, notas 8%, compartir pantalla 67% | unverified | docs/product/overview.md |
| S3 | "Colaboración durante la reunión" es el 19% de las quejas post-reunión | unverified | docs/product/overview.md |
| S4 | El 41% de las reuniones tiene >8 participantes; el 23% pasa de la hora | unverified | docs/product/overview.md |
| S7 | Mariana salta entre pestañas; "Whiteboard no le da" | synthetic | docs/product/personas/mariana-rojas.md |
| S8 | Jorge no puede abrir los enlaces y pierde el contexto | synthetic | docs/product/personas/jorge-benitez.md |
| S9 | Miro y Notion pagados con tarjeta departamental, por fuera de IT | synthetic | docs/product/personas/lucia-ferrer.md |

**Señales en tensión** (apuntan a "el trabajo ya vive en otra herramienta", en contra de la creencia de valor):

| # | Señal | Procedencia | Fuente |
|---|---|---|---|
| S5 | El 37% de las organizaciones tiene Slack o Google Chat activo en algún equipo | unverified | docs/product/overview.md |
| S6 | "El equipo ya usa otras herramientas" aparece entre los motivos de baja o no renovación | unverified | docs/product/overview.md |

S12 es ambigua: sirve tanto a la creencia de valor como a su contraria.

**Señal de la oportunidad hermana, no de esta:** "pierdo tiempo pasando lo que decidimos a un documento después" (S11). Pertenece a la creencia del registro sobre convertir la reunión en acuerdos.

## Resultado de negocio

- Principal: **tasa de upgrade Premium → Max en el segmento**. Línea base: 3,1% de las cuentas en 12 meses. Cálculo propio sobre cifras `unverified`: unas 169 licencias por cuenta, así que cada punto porcentual de upgrade son unas 124 cuentas, unas 21.000 licencias y cerca de USD 2,0M al año.
- Resguardo: **retención en la renovación**. Lo que se haga no debe empujar a nadie a irse; "el equipo ya usa otras herramientas" ya es un motivo de baja.
- La dirección mira además los ingresos por licencia.

## Restricciones

- Presupuesto máximo: USD 5M. Para recuperarlo en 12 meses solo con upgrade hacen falta unos **+2,5 puntos** (de 3,1% a ~5,6%).
- Fecha: anuncio de features en CollabCon, dentro de 5 meses (hacia principios de mayo de 2027). Para que el anuncio esté informado, la agenda de investigación tiene que cerrar hacia mediados de febrero de 2027.
- Límites para cualquier solución: facilidad de uso, accesibilidad, compatibilidad con Microsoft 365, privacidad y seguridad corporativas, tiempo real, impacto mínimo en el rendimiento de la reunión.

## Creencias

Referencias a `docs/product/overview.md`, que es el único registro de creencias:

- **Valor**: #1 del registro, `[product] [value]` (los enlaces externos salen porque Whiteboard y las notas no resuelven lo que hay que hacer en la reunión, no por costumbre ni porque el trabajo ya viva ahí). Se aplica a este segmento así: **cae si** más de la mitad de los tableros externos compartidos en las reuniones del segmento existían antes de la reunión y se siguen usando después (son parte del flujo del equipo, no se crearon para la sesión).
- **Viabilidad**: #3 del registro, `[opportunity: colaboracion-en-vivo-en-reuniones] [viability]` En las cuentas Premium del segmento, que IT vea adopción real de la colaboración en vivo en sus equipos basta para mover el upgrade a Max al menos +2,5 puntos en 12 meses. **Cae si**, en conversaciones con compradores de IT, menos de 1 de cada 3 condiciona la compra de Max a la colaboración en reuniones, o si la pone por debajo del costo y la consolidación de herramientas. Cuantifica la #2 del registro para esta oportunidad.

## Agenda de investigación

| Creencia   | Instrumento (del más barato al más caro)                                                                                                                                                                                                                                                     | Decisión que desbloquea                                                                                                                       | Para cuándo |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| Viabilidad | `/research-market`: precios de Miro, Mural y FigJam en enterprise, qué incluyen los competidores en sus planes superiores, evidencia de analistas sobre ventas de colaboración en reuniones                                                                                                  | Acota las preguntas para compradores y descarta lo que el mercado ya responde                                                                 | 2026-12-18  |
| Valor      | Corte de telemetría sobre el 38%: qué parte de los enlaces a tableros se repite entre reuniones del mismo equipo (ya existían) frente a enlaces que aparecen por primera vez en esa reunión                                                                                                  | Primera lectura del umbral del 50% sin preguntar a nadie                                                                                      | 2027-01-08  |
| Valor      | `/design-survey`: encuesta en el producto a quienes conducen reuniones del segmento y compartieron un tablero externo en los últimos 30 días, más a quienes cerraron Whiteboard en menos de 2 min (¿el tablero se creó para la reunión? ¿por qué no Whiteboard?), con opt-in para entrevista | Confirma o refuta el umbral del 50%; segmenta "flujo existente" frente a "trabajo en vivo"                                                    | 2027-01-29  |
| Valor      | `/design-interview`: 8–10 entrevistas entre quienes dieron opt-in en la encuesta (quienes conducen + quienes abandonaron Whiteboard)                                                                                                                                                         | Qué trabajo en vivo no se resuelve hoy y por qué; seguir a `/explore-solutions` o reencuadrar hacia integrar con las herramientas que ya usan | 2027-02-12  |
| Viabilidad | Conversaciones con 10–12 compradores de IT de cuentas Premium del segmento, a través de ventas en renovaciones, más conteo sistemático de las menciones de "colaboración" en las conversaciones sobre Max (convierte S14 en dato)                                                            | Apostar por upgrade a Max (go/no-go de los USD 5M) o replantear como jugada de retención                                                      | 2027-02-12  |

## Ideas candidatas (no evaluadas)

- Herramientas colaborativas integradas en la reunión (la formulación original del pedido)
- Coeditar un documento entre varios durante la llamada (S10)
- Votar o priorizar en vivo (S10)
- Hacer una sesión de trabajo sin salir de Teams (S10)
