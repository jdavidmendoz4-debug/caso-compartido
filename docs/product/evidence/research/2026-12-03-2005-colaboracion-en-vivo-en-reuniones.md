---
source: secondary
method: mixed
date: 2026-12-03
created: 2026-12-03 20:05
question: ¿Qué cobra el mercado por la colaboración en vivo en reuniones, qué incluyen los competidores en sus planes superiores, hay evidencia de que esta capacidad mueva compras o upgrades, y por qué los equipos salen de la reunión a herramientas externas?
opportunity: colaboracion-en-vivo-en-reuniones
---

# Research: Colaboración en vivo durante las reuniones

Método: búsqueda web con 4 agentes en paralelo (competidores, precios, analistas y tendencias, alternativas). Lo que no se pudo verificar en la web está marcado `[conocimiento del modelo — verificar]`. Esta investigación habla del **mercado**. No verifica nada sobre los usuarios de Teams.

**Resumen.** Tres hallazgos cambian decisiones:

1. **El mercado cobra el plan superior por la IA, no por la colaboración.** No apareció ninguna evidencia de que la pizarra, la coedición o la votación en vivo decidan una compra o un upgrade. Teams Premium, Zoom y Copilot cobran por el resumen automático de la reunión (recap), la traducción y la seguridad. Los competidores usan la pizarra y las encuestas como gancho para pasar del plan gratis a uno pago, no para vender el plan superior.
2. **El argumento de "Max sale más barato que Miro" existe en papel, pero IT casi no ve ese gasto.** Miro y Mural Business cuestan más del doble que los USD 8 del salto a Max. Pero IT gestiona solo ~15% del gasto SaaS, y la presión por consolidar herramientas está bajando.
3. **Parte del dolor de los asistentes lo causa Teams.** Los invitados externos no pueden usar apps dentro de las reuniones de Teams, y Whiteboard tiene fuertes restricciones para externos. Además, la pizarra nativa tiene poca tracción en todo el mercado: Google cerró Jamboard y Microsoft retiró las apps independientes de Whiteboard.

## Competidores directos: colaboración dentro de la reunión

| Producto | Qué ofrece en vivo | En qué plan | ¿Palanca de upsell? | Fuente |
|---|---|---|---|---|
| Zoom Workplace | Whiteboard, Docs, encuestas, AI Companion | Free y Pro: 3 pizarras. Business (USD 18,33/mes anual): pizarras ilimitadas. Enterprise: precio desconocido | Sí: el tope de pizarras empuja de Pro a Business. El add-on de pago es Custom AI Companion | [verificado: https://zoom.us/pricing — 2026-12-03] |
| Google Meet / Workspace | Encuestas y Q&A nativos. **Sin pizarra nativa**: Jamboard cerró el 31-dic-2024 y Google deriva a FigJam, Lucidspark y Miro | Encuestas y Q&A desde Business Standard; Business Starter no las incluye | Sí: Google las agrupa como "Premium Meet features" | [verificado: https://support.google.com/jamboard/answer/14084927 ; https://support.google.com/meet/answer/10459644 — 2026-12-03] |
| Cisco Webex | Pizarra (gratis), Slido (encuestas, Q&A) | Pizarra en Free. Slido en los planes pagos (Meet: USD 12/mes) | Slido sí; la pizarra no | [verificado: https://pricing.webex.com/us/en/hybrid-work/meetings/all-features — 2026-12-03] |
| Slack Huddles | Canvases y notas de huddle con IA. La página de precios no menciona pizarra | Huddles grupales desde Pro (USD 7,25/mes anual) | Sí: huddles grupales y canvas | [verificado: https://slack.com/pricing — 2026-12-03] |
| Microsoft (referencia) | Loop y notas colaborativas en los planes estándar. Teams Premium centrado en recap con IA, traducción, marca y protección; su tabla comparativa **no** incluye pizarra, Loop ni encuestas | Loop estándar en Business/Enterprise. Whiteboard y Forms en reuniones probablemente estándar [conocimiento del modelo — verificar] | Lo que se cobra es la IA, no la colaboración | [verificado: https://learn.microsoft.com/en-us/MicrosoftTeams/teams-add-on-licensing/licensing-enhance-teams ; https://learn.microsoft.com/en-us/office365/servicedescriptions/teams-service-description — 2026-12-03] |

- **Adopción por función** (pizarra, votación, coedición) de cualquier proveedor: desconocida.
- **Zoom:** los usuarios pagos mensuales de AI Companion crecieron +184% interanual (Q1 FY27) [verificado: https://www.uctoday.com/unified-communications/zoom-reports-1-24bn-q1-revenue-as-ai-companion-users-surge-184/ — 2026-12-03].
- **Qué prueba:** todos los competidores ofrecen alguna colaboración en vivo, así que es un mínimo esperado.
- **Qué no prueba:** que se use, ni que genere conversión o retención. El cierre de Jamboard podría indicar poca tracción de la pizarra nativa; esto es una inferencia.

## Alternativas y no-consumo

- **Por qué se sale a herramientas externas.** El reparto entre "Whiteboard no alcanza" y "el trabajo ya vive allí" es desconocido. Hay señales en ambos sentidos:
  - **Whiteboard no alcanza:** en G2, Whiteboard tiene ~4.0/5 con ~50 reseñas y la queja principal es "funciones limitadas"; Miro tiene 4.6/5 con ~13.800 reseñas [verificado: https://www.g2.com/products/microsoft-whiteboard — 2026-12-03]. En Capterra hay quejas de lag [verificado: https://www.capterra.com/p/203470/Microsoft-Whiteboard/reviews/ — 2026-12-03]. Es señal, no hecho.
  - **El trabajo ya vive allí:** en el foro de Miro hay equipos que reutilizan el mismo tablero cada semana [verificado: https://community.miro.com/ask-the-community-45/can-boards-be-reused-8462 — 2026-12-03]. Miro, por su parte, se promociona para "seguir colaborando después de la reunión" [verificado: https://miro.com/blog/miro-and-microsoft-teams/ — 2026-12-03].
- **Integraciones dentro de Teams.** Las instalaciones y el rating de Miro, Mural y Loop en la tienda de Teams son desconocidos (AppSource bloqueó el acceso).
  - La app de Miro necesita que la habilite el admin de Microsoft y, en Enterprise, también el admin de Miro [verificado: https://help.miro.com/hc/articles/4406387211538 — 2026-12-03, vía extracto].
  - Que "llevar la herramienta externa a la reunión" sea el patrón dominante: desconocido.
- **Externos y Whiteboard** (documentación oficial):
  - En reuniones, los externos solo colaboran si el tenant lo permite.
  - En pestañas de canal y chat no está soportado.
  - En llamadas entre organizaciones, solo quien inició la conversación puede compartir.
  - [verificado: https://learn.microsoft.com/en-us/microsoft-365/whiteboard/manage-sharing-organizations — 2026-12-03]
  - Un hilo de 2020 en Tech Community dice que "al menos el 50% de las reuniones incluyen externos" (es señal, no hecho) [verificado: https://techcommunity.microsoft.com/discussions/microsoftteams/whiteboard-with-external-participants/1320853 — 2026-12-03].
- **Apps en reuniones.** "Microsoft does not support … guest users to use apps in a Teams meeting" (Miro). En móvil, los tableros solo se pueden ver [verificado: https://help.miro.com/hc/articles/4406387211538 — 2026-12-03, vía extracto].
- **Loop.** Si quien crea el componente no es el organizador, el componente queda en su OneDrive y el resto no tiene acceso automático (foro Q&A) [verificado: https://learn.microsoft.com/en-us/answers/questions/5564838/microsoft-loop-component-access-issue-in-teams-mee — 2026-12-03].
- **Retiro de Whiteboard.** Las apps independientes de Whiteboard se retiraron el 16-oct-2026; sigue disponible dentro de Teams y en la web [verificado: https://support.microsoft.com/en-us/whiteboard/retirement-standalone-microsoft-whiteboard-apps — 2026-12-03].
- **No hacer nada.** El 57% de las reuniones son llamadas ad hoc, sin invitación previa (Work Trend Index 2025) [verificado: https://microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday — 2026-12-03]. Inferencia: en esas llamadas pocas veces se prepara un tablero, así que predomina compartir pantalla. Qué porcentaje de reuniones es solo pantalla compartida: desconocido.

## Precios y modelos de negocio

USD por usuario/mes con facturación anual, salvo que se indique otra cosa.

| Herramienta | Business | Enterprise | Invitados / lectores | Integración en reuniones de Teams | Fuente |
|---|---|---|---|---|---|
| Miro | Starter 8 · Business 20 | A medida, mínimo 30 miembros (desconocido) | Business: invitados ilimitados con login | App en todos los planes; los invitados externos de Teams no pueden usarla | [verificado: https://miro.com/pricing/ — 2026-12-03] |
| Mural | Team+ 9,99 · Business 17,99 | Contact sales (desconocido) | Visitantes que editan desde Team+ | En todos los planes; requiere permiso del admin | [verificado: https://www.mural.co/pricing — 2026-12-03] |
| FigJam | Asiento Collab 3 (Professional) · 5 (Organization/Enterprise) | Asiento Collab 5 | Lectores gratis | Solo en reuniones programadas; la lista de planes se contradice entre páginas | [verificado: https://www.figma.com/pricing/ — 2026-12-03] |
| Notion | Plus 10 · Business 20 | A medida (desconocido) | Invitados gratis | No tiene app para reuniones | [verificado: https://www.notion.com/pricing — 2026-12-03] |
| Microsoft Loop | Incluido en M365 (requiere OneDrive/SharePoint) | Copilot en Loop requiere licencia de Copilot | — | Nativo | [verificado: https://learn.microsoft.com/en-us/microsoft-365/loop/loop-requirements — 2026-12-03] |
| Lucidspark | Team ~9–10 (mínimo 3 usuarios) | Lo cotiza ventas (desconocido) | — | Pestañas y "meeting stage" | [verificado: https://www.capterra.com/p/211643/LucidSpark/pricing/ — 2026-12-03, agregador] |

- **Comparación con Max.** Miro y Mural Business cuestan más del doble que el salto Premium → Max (USD 8); FigJam cuesta menos. Lo que solo traen los planes caros es acceso de invitados con login, SSO y controles de admin.
- **Quién compra.** IT gestionó el 15,2% del gasto SaaS y el 13,5% de las apps en 2025, y hay en promedio ~9,5 apps de colaboración por organización (Zylo, proveedor de gestión de SaaS, con sesgo comercial) [verificado: https://zylo.com/blog/saas-consolidation — 2026-12-03].
- **Escala de los proveedores.** Miro dice tener 100M+ usuarios y ~250.000 clientes [verificado: https://miro.com/newsroom/miro-launches-ai-workflows/ — 2026-12-03, vía extracto]. Figma tenía 1.405 clientes de más de USD 100k de ingreso anual recurrente y retención neta de 136% al 31-12-2025 [verificado: https://investor.figma.com/ — 2026-12-03, vía extracto].
- **La consolidación se frena.**
  - El 26% de las organizaciones consolidó apps en 2026, frente a 33% en 2025. Las apps por organización subieron +11% por la IA [verificado: https://www.bettercloud.com/monitor/the-2026-state-of-saas-report/ — 2026-12-03, vía extracto].
  - "Collaboration & Productivity" es la 3ª categoría con más herramientas duplicadas (Vertice, Q3 2026) [verificado: https://www.vertice.one/insights/tool-duplication — 2026-12-03].
  - Evidencia de recortes específicos de Miro o Mural a favor de M365: desconocida.

## Posicionamiento

- **Espacio saturado.** La pizarra como producto independiente: Miro, Mural, FigJam y Lucidspark compiten por profundidad, plantillas e IA, con integración "dentro de Teams" en todos los planes.
- **Espacio que se vacía.** La pizarra nativa de las suites. Google la abandonó y delega en socios. Microsoft retiró las apps independientes de Whiteboard. Zoom es el único que la usa como palanca.
- **Espacio en disputa.** La IA de reunión (resumen, notas, tareas) es donde todas las suites ponen el precio premium.
- Vacío visible, como inferencia a verificar: nadie resuelve bien la colaboración en vivo **con participantes externos**. Las restricciones están documentadas tanto en Whiteboard como en las apps dentro de las reuniones de Teams.

## Tendencias y evidencia de analistas

- **La colaboración no aparece como motor de compra.** No se encontró ninguna evidencia de analistas que muestre que la colaboración en la reunión decida una compra o un upgrade. Es ausencia de evidencia en una búsqueda corta; el detalle de Gartner y Metrigy está detrás de muro de pago.
- **Forrester TEI de Teams Premium** (2023, encargado por Microsoft, ROI proyectado de 108–360%). Los beneficios cuantificados vienen de:
  - el recap,
  - el agendamiento,
  - las licencias de terceros evitadas,
  - la traducción.
  - La pizarra no aparece [verificado: https://tei.forrester.com/go/microsoft/teamspremium/?lang=en-us — 2026-12-03].
- **Qué piden los compradores de IT** (UC Today, n=239, ene-2025). El 67,8% califica la IA como muy importante o esencial para elegir plataforma; los primeros pedidos son transcripción (55,2%) y resumen de reuniones (43,9%). La encuesta no mide colaboración [verificado: https://uctoday.com/67-of-businesses-say-ai-is-important-when-selecting-uc-platforms — 2026-12-03].
- **Por qué se cambia de suite** (Futurum, oct-2026). Quienes reemplazan una suite citan costo y ROI (58,4%); quienes la adoptan, la amplitud de funciones (50%). La participación de las suites en el gasto se mantiene plana, ~48–49% [verificado: https://futurumgroup.com/insights/enterprise-software-spending-lags-behind-stated-platform-consolidation-goals/ — 2026-12-03].
- **Adopción de pizarras** (Metrigy, 476 empresas, fecha probable 2020–21). El 21,6% usaba apps de pizarra y muchos despliegues los pidieron los empleados [verificado: https://www.techtarget.com/searchunifiedcommunications/news/252497753/Businesses-turning-to-whiteboard-apps-for-remote-workers — 2026-12-03].
- **Copilot** superó 30M de asientos pagos (FY26 Q4) [verificado: https://www.uctoday.com/unified-communications/microsoft-365-copilot-passes-30-million-paid-seats-as-cloud-and-ai-growth-power-record-quarter — 2026-12-03]. Los asientos de Teams Premium no se publican (desconocido).
- **Tamaño de mercado** de las pizarras colaborativas: del orden de USD 1–4 mil millones (2025), con un crecimiento estimado de ~12–21% anual. Las fuentes son firmas de baja calidad y sus estimaciones están muy dispersas [verificado: https://www.mordorintelligence.com/industry-reports/collaborative-whiteboard-software-market — 2026-12-03].

## Impacto en creencias

Las creencias de la agenda de la oportunidad van primero.

| Creencia (de overview.md) | Veredicto | Evidencia |
|---|---|---|
| #3 [opportunity: colaboracion-en-vivo-en-reuniones] [viability]: que IT vea adopción real de la colaboración en vivo mueve el upgrade a Max +2,5 pts | contradice (indirecto) | Ningún competidor ni analista muestra la colaboración como motor de upgrade; los planes superiores se venden por IA (TEI Teams Premium, Zoom, encuesta UC Today). IT gestiona ~15% del gasto SaaS (Zylo). El umbral "1 de cada 3 compradores" no se puede medir desde fuera. |
| #1 [product] [value]: los enlaces externos salen porque Whiteboard y las notas no resuelven el trabajo, no por costumbre | no dice nada (señales mixtas) | Las reseñas de Whiteboard señalan funciones limitadas (a favor). Los tableros se reutilizan cada semana y Miro se promociona para colaborar después de la reunión (en contra). No hay dato del reparto. Matiz nuevo: las restricciones para externos explican parte del "no puedo abrir el enlace" sin importar la herramienta. |
| #2 [product] [viability]: IT no sube a Max porque no ve adopción de las funciones avanzadas de reunión | contradice (indirecto) | Los motores de compra que reporta el mercado son IA, seguridad y costo; la falta de adopción no aparece como freno documentado. |
| #4 [product] [value]: el mayor costo para quien conduce es convertir la reunión en acuerdos y seguimiento | apoya (indirecto) | El mercado monetiza el recap, los puntos clave y las tareas; el 43,9% de los compradores de IT busca resúmenes de reunión. Es la voz del comprador, no la de quien conduce. |
| #5 [product] [value]: se usa Teams porque IT lo instala, no por preferencia | no dice nada | ~9,5 apps de colaboración por organización y shadow IT alto: es contexto, no preferencia. |

Ningún veredicto se escribe en `overview.md`. Si alguno justifica debilitar una creencia, lo decide `/review-evidence` usando este archivo como evidencia.

## Qué sigue necesitando research primario

- **Encuesta** (`/design-survey`, cuántos y con qué frecuencia):
  - qué parte de los tableros compartidos en las reuniones del segmento ya existía antes (umbral del 50% de la #1; se cruza con el corte de telemetría del 2027-01-08);
  - en qué porcentaje de reuniones hay invitados externos;
  - qué parte de las reuniones es solo pantalla compartida;
  - quién paga Miro, Mural o FigJam en la cuenta (IT o el departamento).
- **Entrevistas** (`/design-interview`, por qué y qué hacen hoy):
  - por qué quienes conducen eligen la herramienta externa en lugar de Whiteboard, y qué trabajo en vivo queda sin resolver;
  - con compradores de IT: si la colaboración en reunión condiciona la compra de Max frente a la IA, el costo y la consolidación (go/no-go de los USD 5M).
- **Pregunta nueva que sugiere el mercado:** ¿la colaboración en reunión es un mínimo esperado que protege la renovación, y no un motor de upgrade? La agenda ya contempla replantear la oportunidad como jugada de retención.
