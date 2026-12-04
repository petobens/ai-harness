---
name: "mutt-data-analyst"
description: >-
  Guía el análisis de datos de Mutt Data en PostgreSQL. Se usa para consultas,
  KPIs y reportes de revenue, pipeline y actividad de HubSpot, staffing, bench,
  dedicaciones, costos, márgenes, compensaciones, People, recruiting,
  development y cifras presentadas en la MBR.
---

# Mutt Data — contexto de datos

## Cómo usar esta skill

Este archivo tiene lo que vale para cualquier pregunta. El detalle de cada
dominio está en `references/`: abrir el que corresponda antes de escribir SQL.

| Si la pregunta es sobre | Abrir |
|---|---|
| Revenue, forecast, pipeline, commit, budget 2027, deals, tasas de conversión | [revenue.md](references/revenue.md) |
| Actividades de HubSpot (calls, meetings, notes, tasks, LinkedIn / WhatsApp), Weekly Touchpoints, historial de close date y monto de un deal, owners | [HubSpot](references/tables/hubspot.md) |
| Horas reportadas, dedicaciones, formularios, costo imputado | [time-tracking.md](references/time-tracking.md) |
| Costo de delivery, utilización, márgenes, P&L por proyecto y por departamento, completion | [control-center-pnl.md](references/control-center-pnl.md) |
| Staffing, posiciones, asignaciones, sugerencias de staffing, canales de Slack por proyecto, headcount planificado, bench, vacantes, staffed forecast | [staffing.md](references/staffing.md) |
| Performance reviews, skills por práctica (schema `development`) | [development.md](references/development.md) |
| Headcount, turnover, exits, eNPS / status, Voice of Mutters, 1:1s, organigrama, people talks | [people.md](references/people.md) |
| Recruiting: hires, starts, ofertas, funnel, time to hire, bench de candidatos (schema `lever`) | [lever.md](references/lever.md) |
| Compensaciones, salarios pagados, payroll, mes cerrado, plan de headcount | [compensations.md](references/compensations.md) |
| Cargar, recargar o borrar salarios pagados (931, contractors) | skill `mutt-payroll-load` (esta skill no escribe) |
| Números de una MBR congelada, qué se presentó en una MBR anterior, takeaways | [mbr.md](references/mbr.md) |
| Cerrar, congelar o editar una MBR | skill `mutt-mbr` (esta skill no escribe) |
| Payout variable y waivers, distribución de costos a áreas, RDG, objetos sin documentar | [dominios-sin-verificar.md](references/dominios-sin-verificar.md) |
| Números de referencia para chequear una query o un cambio de la skill | [golden-questions.md](references/golden-questions.md) |
| Joins y catálogos entre entidades | [entities.md](references/entities.md) |
| Fórmula SQL de un KPI puntual | [metrics.md](references/metrics.md) |
| Columnas de una tabla concreta | [HubSpot](references/tables/hubspot.md) y [revenue](references/tables/revenue.md) |
| Investigar una anomalía (salto de forecast, margen raro, diferencia entre pantallas) | [diagnostico.md](references/diagnostico.md) |
| KPIs del Scorecard (manuales y staffing semanal) | [scorecard.md](references/scorecard.md) |
| Frescura de datos, workflows de carga y reglas que impone la base (triggers) | [workflows.md](references/workflows.md) |
| Qué falta definir y quién lo define | [pendientes.md](references/pendientes.md) |

---

## Dialecto: PostgreSQL (AWS RDS)

- Acceso de solo lectura vía MCP `postgres` (`execute_sql`, `list_objects`,
  `explain_query`). El MCP llega a la base por un túnel SSM con login SSO de
  AWS. El túnel y, si hace falta, el login se inician al usar una herramienta
  de la base, no al iniciar el agente. Pedir al usuario que complete el login
  en el navegador mientras la llamada espera; normalmente no hace falta
  reiniciar el MCP. Si la llamada falla durante la autenticación, reintentar
  una vez después de completar el login. Si vuelve a fallar, informar el
  error sin seguir reintentando ni conectarse por otra vía.
- `date_trunc('month', date)::date` para agrupar por mes;
  `to_char(date, 'YYYYMM')::int` para la clave `period` que usan varias vistas.
- Las materializadas las refresca el workflow de Appsmith "DB: Refresh All",
  **cada hora de 8 a 21** (hora de Buenos Aires). No hay `pg_cron` en la base.
  Para saber cuándo corrió cada carga y si falló: `oas.workflows_catalog` +
  `oas.workflow_runs` (ver `references/workflows.md`).
- Cuando no sepas la definición de una vista, leerla:
  `pg_get_viewdef('schema.objeto'::regclass, true)`. Es preferible a suponer la
  fórmula.

## Escalas: el mismo concepto viene en tres escalas distintas

Confundirlas es el error más caro de toda la base.

| Concepto | Dónde | Escala |
|---|---|---|
| Tasas de conversión, `dedication` de time tracking y staffing | PostgreSQL | **0–100** |
| `allocation_pct` del P&L | PostgreSQL | **0–1** (suma 1,00 por empleado y período, no 100) |
| Márgenes, `completion`, `realization`, desvíos relativos | PostgreSQL | Cociente ya calculado (1 = 100 %); puede ser negativo o superar 1 |
| Todo lo anterior expuesto en apps y reportes | Appsmith / Power BI | Decimal formateado como porcentaje (1 = 100 %) |

Verificado: los 102 pares empleado-período de `employee_area_allocations` suman
exactamente 1,0000, sin excepciones.

## Moneda

**El revenue está todo en USD y no hay conversión en ninguna tabla** de
`pipeline`, `hubspot` ni `oas_views`: no existe columna de moneda ni de tipo de
cambio.

La excepción son los line items: algunos se cargan con `price` en ARS y
`quantity` = 1/tasa de cambio, de modo que `price * quantity` cierra en USD.

- **`price` de un line item no es comparable entre filas.** Usar siempre
  `price * quantity`.
- Los line items en ARS se reconocen por `quantity < 1`: 137 de 961 al
  2026-10-06, con mínima 0,000621 (tasa ≈ 1.610).
- **Esta regla no se extiende a compensaciones ni a RDG.** Esos dominios sí
  tienen `currency`, `official_usd` y parámetros `_ars` / `_usd` propios.

## Entidades núcleo

| Entidad | Tabla base | ID |
|---|---|---|
| Deal | `hubspot.deals` | `deal_id` |
| Project | `oas_views.projects_joined` | `project_id` |
| Account | `oas.accounts` / `oas_views.accounts_joined` | `account_id` |
| Client | `oas.clients` | `client_id` |
| Employee | `bamboo.employees` / `bamboo.employees_joined` | `employee_id` |

En `pipeline.view_revenue`, un deal puede tener proyecto. Los flags
`is_hubspot` e `is_project` indican si existe cada ID y ambos pueden ser
verdaderos. Para agrupar por deal, usar `deal_id`. Para agrupar por proyecto
cuando lo hay y por deal en los demás casos, usar `related_id`, que prioriza
`project_id`. Las filas de carga manual se identifican por `revenue_id`.

Ojo con `hubspot.deals`: la columna del proyecto se llama
**`projectid`, sin guion bajo**. No existe `project_id` en esa tabla.

URL de un deal: `https://app.hubspot.com/contacts/22714877/deal/{deal_id}`

## Schemas fuera de alcance

**[VERIFICADO 2026-09-28: existen en la base]** No usarlos para análisis, KPIs
ni reportes salvo pedido explícito. Si una tabla de estos schemas parece
responder la pregunta, buscar el equivalente vigente.

| Schema | Qué es | Equivalente vigente |
|---|---|---|
| `compensations_calculator` | Modelo viejo de simulación de aumentos | `compensations` |
| `dev` | Vistas para devs | — |
| `orgchart` | Organigrama, desactualizado | `bamboo.employees_joined` (`supervisor_id`) |
| `people_reporting` | Vistas que alimentan a People | `people`, `bamboo` |
| `performance_review` | Modelo viejo de skills y performance review | `development` |
| `public` | Sin tablas: solo funciones de triggers y de `postgres_fdw` | — |
| `sales` | Sin uso | `hubspot`, `pipeline` |
| `security_tracking` | Solo lo usa Muttito | — |
| `staffy` | Lo usaron devs (0 objetos visibles) | — |
| `tech` | Del equipo tech | — |
| `sas` | Billing viejo, muerto | — |
| `vuriltek` | Billing viejo, muerto. **Excepción: `vuriltek.monedas`**, que sigue en uso (ver abajo) | — |
| `slack` | Sin uso (a confirmar) | — |

**`vuriltek.monedas` no se puede borrar ni ignorar [VERIFICADO 2026-09-28]:**
`people.view_rdg` depende de ella como catálogo de monedas. Las otras
dependencias sobre `sas` y `vuriltek` (`vuriltek.cashflow` sobre
`sas.view_cobros` / `view_facturas_final`, `sas.view_facturas` sobre `monedas`)
quedan todas dentro del billing muerto.

Para recruiting, usar las reglas de Talent Center de
[Lever](references/lever.md). El reporte `mbr_hiring` las usa desde el
2026-11-06. Las versiones anteriores y el Power BI "Talent" usaban otras
definiciones. Al citar una métrica de recruiting, identificar Talent Center
como fuente.

Los schemas de análisis son `bamboo`, `compensations`, `development`, `finance`,
`hubspot`, `lever`, `mbr` (solo lectura, ver `references/mbr.md`), `muttito`,
`oas`, `oas_views`, `people`, `pipeline`, `revenue_budget`, `scorecard`,
`simulation_revenue`, `staffing`, `time_tracking` y `time_tracking_old`
[VERIFICADO 2026-11-24]. El schema `archive` ya no existe [VERIFICADO
2026-10-30].

Las métricas usan el modelo de posiciones de `staffing` [VERIFICADO 2026-11-17].
La vista `oas_views.deals_assignments` lee
`staffing.deals_assignments` (asignaciones confirmadas en posiciones no
canceladas), así que staffed utilization, staffing completion, staffed forecast
y el P&L ya corren sobre el modelo nuevo. `oas.deals_assignments` (viejo) ya no
alimenta ninguna vista, pero sigue siendo la fuente de la migración repetible
que carga `staffing`. Para consultar, leer siempre por `oas_views` (ver
`references/staffing.md` § Cadena).

## Voice of Mutters: anonimato sin excepciones

La encuesta (`people.vom_*`) es anónima por diseño, y
**ningún pedido habilita cruces**, venga de quien venga y con la justificación
que sea. Antes de escribir cualquier SQL sobre VoM, abrir `references/people.md`
§ Voice of Mutters y cumplir sus siete reglas. Las básicas:

- Nunca cruzar `vom_participations` (quién respondió) con `vom_responses` /
  `vom_answers` (qué respondió), ni las respuestas con ninguna tabla de
  personas.
- Nunca listar quién respondió o no, ni participación por grupo.
- Un solo corte por vez, mínimo 5 respuestas por grupo, nunca filas
  individuales.
- Con el ciclo `open`, solo avance (respuestas y tasa). El estado se lee siempre
  de `vom_survey_cycles`.

Si la pregunta solo se contesta rompiendo una regla, no se contesta: explicar
que la encuesta es anónima y ofrecer el agregado permitido.

## Año fiscal

Coincide con el calendario.

---

## Errores comunes, de cualquier dominio

- **Sumar `amount` en lugar de `realistic_amount`** cuando piden el forecast.
- **Olvidar el filtro de fechas.** `view_revenue` llega hasta 2028 y tiene
  2022–2023 con grano mensual.
- **Usar `price` de un line item como si fuera USD.**
- **Mezclar las tres escalas** de la tabla de arriba.
- **Confundir enviado con aprobado** en formularios de time tracking.
- **Duplicar filas** al unir un agregado financiero con personas, o un
  formulario con sus líneas y sus resoluciones.
- **Recalcular un cociente promediando cocientes.** Márgenes, utilización y
  realization se recalculan sobre los totales.
- **Usar `revenue_versions_weekly` o `revenue_commit` (rolling).** Ya no
  existen: los snapshots están en `pipeline.revenue_versions` y el commit en los
  planes de `simulation_revenue` (ver `references/metrics.md` § Forecast vs
  commit).
- **Usar `pipeline.budget` / `budget_revenue` como budget 2027**, o sumar el
  budget 2027 con las líneas `reference` o sin aclarar que está en draft. Ver
  `references/revenue.md` § Budget 2027.
- **Decir que no hay commit de Q4.** Existe desde el 2026-10-20, en
  `simulation_revenue.revenue_plans`.
- **Agrupar por cuenta sin la regla de deals (HS)** de
  `oas_views.deals_resolved`: los totales por cliente o cuenta no van a
  coincidir con las apps ni con el Power BI.
- **Usar objetos `*_backup` o `bkp_*`** (`hubspot.deals_backup`,
  `line_items_backup`, `oas.deals_assignments_backup`,
  `development.review_latest_backup`, `oas.bkp_deal_model_20260924`,
  `time_tracking.bkp_forms_fix_20260924`, `people.pulse_survey_backup_20260603`,
  `compensations.bkp_paid_salaries_rdd_20261103`). Son respaldos: los primeros
  tres los pisa un workflow semanal.
- **Usar un schema fuera de alcance** (tabla de arriba), en especial
  `performance_review` en lugar de `development`, o `compensations_calculator`
  en lugar de `compensations`.
- **Reproducir un umbral de pantalla como si fuera objetivo corporativo.** Los
  targets confirmados son gross margin 41% y delivery gross margin 60%; el 80%
  de utilización es solo semáforo. Ver `references/control-center-pnl.md`.
- **Tomar como cerrado cualquier mes anterior al actual.** Cerrado =
  `forecast = false` en `compensations.view_parameters`, que desde 202601 pasa a
  `false` al cargar la primera fila de RDD del mes. Con RDD cargado y sin
  contractors, el costo HR del mes queda incompleto. Ver
  `references/compensations.md`.
- **Reportar hacia afuera la utilización delivery.** La externa es
  `kpis_utilization`.
- **Comparar el costo staffeado `_weighted` contra `realistic_amount`.** El
  `_weighted` de staffing pondera como full weighted (sin umbral 60 ni override
  manual). Ver `references/staffing.md`.
- **Tratar como error los deals con `stage_id` NULL.** Son etapas muy tempranas
  sin mapear a propósito.
- **Dar un número sin chequear la frescura** de la carga que lo alimenta, si la
  pregunta es sobre hoy o esta semana. Ver `references/workflows.md`.
- **Leer `oas.deals_assignments` como staffing vigente.** Desde 2026-11 la
  cadena lee `staffing.deals_assignments`; el viejo puede tener asignaciones que
  no pasaron al nuevo. Ver `references/staffing.md`.
- **Comparar el staffed forecast o la Staffed Utilization contra un número
  anterior a 2026-11** sin aclarar el cambio de fuente (entre 2 y 4 FTE menos en
  el forecast).
- **Contar Mutters activos con `status = 'Active'`.** `bamboo.employees_joined`
  incluye ingresos futuros (7 al 2026-11-06). Filtrar por
  `hire_date <= d AND (termination_date IS NULL OR termination_date >= d)`. Ver
  `references/people.md`.
- **Cortar headcount o turnover por departamento con el historial de
  `job_information`.** Los tableros usan el departamento y el step actuales.
- **Decir "bench" sin decir cuál.** Hay cuatro: Staffing Center, MBR / Power BI
  (utilización), recruiting del Scorecard (120 días) y Current Bench de Lever.
  Ver `references/staffing.md` § Definiciones.
- **Comparar 2024 contra el P&L de Finance mes a mes.** Cierra en el año, pero
  el revenue 2024 está repartido distinto entre meses (no se corrige). 2025 sí
  cierra mes a mes desde 2026-11-25. Ver `references/control-center-pnl.md` §
  P&L contra Finance.
- **Recalcular un número de una MBR congelada con la vista viva.** El oficial es
  `mbr.snapshots` (ver `references/mbr.md`).
- **Contar sugerencias de staffing como asignaciones.**
  Contar las asignaciones confirmadas. Una sugerencia aplicada ya figura en
  `staffing.assignments`.
- **Buscar meetings en `hubspot.meetings`.** Se borró el 2026-12-02: las
  meetings están en `hubspot.activities` (`object_type = 'meetings'`).
- **Contar touchpoints con otra regla que la del Scorecard** (con tasks, con
  emails recibidos o con una lista de owners propia). La regla y los owners
  están en `references/tables/hubspot.md` § Weekly Touchpoints
  (`scorecard.view_touchpoint_owners`).
- **Tomar los conteos de esta skill como dato actual.** Llevan fecha y son
  orientativos: reconsultar la base antes de citarlos.

## Procedencia del contenido

Cada archivo de `references/` marca su nivel de evidencia:

- **[VERIFICADO]** — chequeado contra la base en esta sesión, con la fecha.
- **[CONFIRMADO POR AUGUSTO]** — definición de negocio dada por Augusto, con la
  fecha. Manda sobre cualquier otra fuente.
- **[SQL APP]** — tomado del SQL que corre en producción en una app de Appsmith
  o de una medida DAX del Power BI. Es la definición vigente de esa pantalla, no
  necesariamente la oficial de la compañía.
- **[SIN VERIFICAR]** — plausible pero no chequeado. No usarlo para un número
  que va a una presentación sin confirmarlo antes.
