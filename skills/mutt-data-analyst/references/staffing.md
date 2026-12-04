# Staffing: asignaciones, vacantes y bench

Capacidad **planificada** para deals, en contraste con la capacidad
**reportada** que vive en time tracking.

## Cadena vigente [VERIFICADO 2026-11-17]

Desde 2026-11 todo el staffing sale del modelo de posiciones (schema
`staffing`):

```text
staffing.assignments + staffing.positions
 → staffing.deals_assignments (vista puente, mismas columnas que el modelo viejo)
   → oas_views.deals_assignments (+ deals_vacants + manual_revenue_assignments)
     → oas_views.deals_assignments_metrics (diario)
       → oas_views.deals_assignments_metrics_monthly_mv
           → time_tracking.view_project_metrics_monthly.staffed_delivery_cost_forecast → P&L, completion
       → scorecard.mv_staffing_weekly → Staffed (HC) Utilization y Staffed Target Revenue del Scorecard
       → time_tracking.delivery_cost_by_employee_monthly_mv
       → finance.hr_costs_to_prorate_monthly
```

| Objeto | Tipo | Nota |
|---|---|---|
| `staffing.assignments`, `staffing.positions` | tablas | **Las de escritura** (Positions Center / Staffing Center) |
| `staffing.deals_assignments` | vista | Puente: `assignment_id` → `deal_assignment_id`, `p.role`, `a.dedication`, **`headcount = p.hc`**, `p.deal_id`, `start_date = COALESCE(a.start_date, p.start_override)`, `end_date = COALESCE(a.end_date, p.end_override)`, `kick_off` siempre NULL |
| `oas_views.deals_assignments` | vista | Lectura. Completa fechas y kickoff con el deal y corta en `termination_date` |
| `oas_views.deals_assignments_final` | vista | Lectura — **no es intercambiable con la anterior** |
| `oas_views.deals_assignments_metrics` | vista | Métricas de costo planificado |
| `oas.deals_assignments` | tabla | **Modelo viejo.** Ya no lo lee ninguna vista; es la fuente de la migración repetible hacia `staffing` hasta que el nuevo esté en producción. Desde el 2026-12-02, "API: Hubspot Revenue" propaga a esta tabla los borrados de deals |

Reglas del puente:

- **Solo entra** `status = 'confirmed'`, con `employee_id` (sin placeholders ni
  candidatos de Lever), posición sin `cancelled_at` y con `deal_id` (las
  posiciones de proyecto no entran por acá).
- **El headcount es el de la posición**, no el de la asignación. Si una posición
  tuviera dos personas confirmadas a la vez, el `hc` se contaría dos veces. Al
  2026-11-17 no pasa (0 posiciones vigentes con más de una persona), pero
  chequearlo si cambia el uso.
- **`kick_off` por asignación se perdió**: queda el del deal. En el viejo solo 2
  filas tenían override y coincidían con el deal, así que no movió números.
- **`end_override` = fin del deal − 1 día** en muchas posiciones (el viejo
  dejaba NULL = "sigue al deal"). Si el deal se extiende, esas asignaciones no
  se extienden solas.

### Efecto de la migración [VERIFICADO en sesión de Claude Code, 2026-11-17]

- Costo staffeado de noviembre recalculado con el modelo nuevo: 608.175 contra
  608.187 en la MV del P&L (cierra).
- Costo staffeado ponderado, viejo → nuevo: Nov 26 619K → 608K; Dic 26 586K →
  575K; Ene 27 347K → 337K; Feb 27 255K → 250K.
- **Meses cerrados del P&L: no cambian** (el staffed forecast solo suma días
  `>= CURRENT_DATE`).
- **Staffed Utilization histórica del Scorecard se recalcula entera en cada
  refresh.** Mar–oct 2026 casi igual; ene–feb 2026 unos −2,6 FTE en Ops porque
  la migración canceló asignaciones duplicadas (personas al 200%): es
  corrección, no error.
- **Forecast desde nov 2026: entre 2 y 4 FTE menos.** Por ediciones hechas en
  Positions Center (FEMSA, Carvalho en COPEC 100 → 50, Dlocal, Mightycause) y
  por asignaciones que siguen solo en el viejo (Fattori en Common Works, Koho y
  Syngenta; Pawlow en Koantek y Parque Arauco; Merida).
- **El gross profit total no se mueve por staffing**: el pool de CoR HR es
  `hr_cost − delivery − staffed forecast`, así que bajar el staffed sube en la
  misma medida el CoR HR allocated. Cambia el reparto: delivery gross margin y
  completion por proyecto.

`deals_assignments_metrics` sí tiene columnas SQL propias, no son cálculos de
Power BI: `staffed_cost`, `staffed_cost_weighted`, `staffed_headcount_cost`,
`staffed_headcount_cost_weighted`, `staffed_hours`, `staffed_headcount_hours`,
`staffed_dedication`, `staffed_headcount`, `staffed_standard_rate` y sus
variantes `_weighted`, más `employee_cost_of_revenue`. [VERIFICADO]

### Cómo calcula `deals_assignments_metrics` [VERIFICADO 2026-10-06]

- **Grano diario** (empleado × deal × día hábil), sin Closed Lost.
- **Tres fuentes:** `oas_views.deals_assignments` (hoy sobre el modelo nuevo);
  vacantes de `oas_views.deals_vacants`, con costo fijo 4.000, standard rate
  8.000 y 8 h; y `oas_views.manual_revenue_assignments` (proyectos), con tasa
  100.
- **`staffed_cost` diario** = salario × `dedication`/100 / días hábiles del mes,
  redondeado a entero. El salario es el último de `finance.view_salary_cost`
  hasta ese mes, si no el último disponible, si no el standard cost del step.
- **`_weighted`** = métrica × tasa / 100. La tasa es 100 si el deal tiene
  kickoff y el día es anterior al fin del mes en curso; si no,
  `pipeline.deals_info.realistic_rate`, que es la
  **tasa de la matriz sin override manual y sin umbral de 60**.

Consecuencia: el costo staffeado ponderado equivale a **full weighted**, no al
Forecast. Un deal con tasa 25 aporta 25% de su costo aunque aporte 0 al
`realistic_amount`, y un `conversion_rate_manual` se ignora. No comparar
`_weighted` contra `realistic_amount` sin aclararlo.

## Definiciones [SQL APP]

- **Dedicación asignada** y **headcount asignado** son sumas independientes de
  `dedication` y `headcount`. No vale asumir `headcount = dedication / 100`.
- **Bench en Staffing Center:** `assigned_dedication <= 70` → Bench; si no, y
  `assigned_headcount < 1` → Virtual Bench; en otro caso → Staffed.
  **El orden de las condiciones importa.**
- **Bench operativo en Power BI:** empleados billable de Operations con
  `kpis_utilization` no vacía, ≥ 0 y < 0,70. **Es otra definición**: distinta
  medida, distinta población, distinto período.
  - **MBR Report** (2026-10) usa la misma idea: utilización < 70% del mes, Ops
    billable activos a fin de mes, **M3 y S3 excluidos**, con el departamento y
    el billable actuales (como el Power BI). Agosto 2026 daba 13 contra 9 del
    deck, por reclasificaciones posteriores al freeze.
- **Bench de recruiting del Scorecard** (`scorecard_people_kpis[Bench]`, hoy
  sobre `lever.pbi_scorecard_opportunities`): candidatos distintos archivados
  por motivo `Bench` en los 120 días hasta el cierre. No mide disponibilidad del
  personal contratado.
- **Current Bench de Lever** (Talent Center, acordado con Talent): candidatos
  cuyo último archivo de bench tiene motivo `Bench`, sin ventana de fecha. Una
  oportunidad posterior no los saca. Ver `lever.md` § Bench.
- **Brecha de cobertura:**
  `MAX(deal_headcount) - SUM(headcount de asignaciones con persona real)`,
  excluyendo nombres `Vacant%`. `COUNT(DISTINCT employee_id)` es cantidad de
  personas, distinta de headcount.
- **Alineación:** `Match` compara los conjuntos de proyectos del staffing
  vigente contra el último día reportado; **no compara los porcentajes**.
  `overstaffed` es dedicación asignada > 100.

**Cuatro definiciones de bench conviviendo**: dos de Mutters contratados
(Staffing Center por asignación; Power BI / MBR por utilización) y dos de
candidatos (Scorecard 120 días; Current Bench de Lever). Antes de reportar un
número de bench, decir cuál.

## Reglas no obvias [SQL APP]

- Las fechas efectivas priorizan `modified_start_date` y `modified_end_date`
  sobre las originales.
- El bench excluye `Closed Lost`, empleados `Vacant%`, IDs desde 99999, y exige
  personas `Active`, billable, en Operations, Mixilo o Habit (BU 2 Mixilo
  Services, 3 Professional Services, 5 HABIT Services; ver
  `control-center-pnl.md`). La alineación usa solo Operations.
- Las vacantes se evalúan sobre lo que intersecta hoy y los próximos 30 días.
  Ausencia de fila no significa que el deal no exista.
- La comparación de alineación solo cubre Portfolio 1 a 5 y agrupa cuentas con
  FEMSA o KOF bajo una misma clave. Es una excepción implementada para esa
  pantalla, no una equivalencia general.
- La asignación comercial se actualiza en `hubspot.deals`, columnas `account_id`
  y **`projectid`** (sin guion bajo).

## Foto de staffing de hoy

[SQL APP MBR Report · Presentation › Ops, VERIFICADO 2026-11-06]

Asientos de trabajo con clientes a hoy: asignaciones + vacantes próximas.

- **Asignaciones**: `oas_views.deals_assignments` con `status = 'Active'`,
  `stage <> 'Closed Lost'`, `start_date <= hoy` (o NULL) y `end_date >= hoy` (o
  NULL).
- **Vacantes**: `oas_views.deals_vacants` (unido a `oas_views.deals`) sin Closed
  Lost, que arrancan en ≤ 30 días y no terminaron.
- **Portfolio y director**: `oas_views.accounts_joined.area` y `director`.
  **`director` es un nombre**: se resuelve contra
  `bamboo.employees_joined.employee`. La mayoría de los directores reporta al
  COO; hay excepciones (p. ej. Portfolio 4 → Marian, HABIT / Mixilo → CEO).
- Al 2026-11-06: 136 Mutters, 136,2 FTE, 31 cuentas, 47 deals, 27 vacantes.
- Es información interna de staffing: no sumarla a un organigrama abierto a toda
  la empresa (ver `people.md` § Organigrama).

## Modelo de posiciones: schema `staffing`

[VIGENTE PARA MÉTRICAS DESDE 2026-11-17]

Reemplaza el staffing por deal con un modelo de **posiciones**. Las métricas lo
leen a través de la vista puente (§ Cadena vigente). Las tablas siguen
cambiando: leer las columnas antes de consultarlas directo, y preferir
`oas_views.deals_assignments` para cualquier número.

Conceptos a hoy:

- **`positions`**: posición por deal o proyecto, con rol, step mínimo, inglés
  mínimo, fluidez US, `hc`, bill rate y moneda, fase y continuidad
  (`continues_position_id`).
- **`assignments`**: persona (o placeholder, o candidato de Lever) en una
  posición, con `status`, `dedication`, fechas y `tentative_until`.
  `assignment_interviews` registra entrevistas con el cliente.
- **`position_requests`**: pedidos de posición generados desde los deals, que se
  revisan y aprueban (`approved_position_id`). `position_request_requirements` y
  `position_requirements` piden capacidades con nivel mínimo e importancia.
- **Taxonomía de capacidades extendida**: `capabilities_ext`, `practices_ext` y
  `capability_terms` (sinónimos), que apuntan a las oficiales de `development`.
- **Perfil de proyectos desde ClickUp**: `project_profile_people`,
  `project_profile_capabilities`, `project_industries` y `evidence_levels`.
- **`v_demand_without_supply`**: capacidades pedidas en deals que hoy no tienen
  oferta.
- **Roles libres**: `custom_roles` (una columna, `role`; 21 al 2026-11-24) suma
  roles que no están en el catálogo estándar.
- **Canales de Slack por proyecto** [VERIFICADO 2026-11-24]:
  `project_slack_channels` (`project_id`, `channel_id`, `channel_name`, `kind`,
  `source` `oas` / `manual`, `confirmed_at`, `confirmed_by`). 40 canales de 39
  proyectos, todos `kind = 'internal'` y confirmados. Es la fuente del canal de
  un proyecto para el SSOT de proyectos; `oas.projects.slack_channel_id` es el
  dato viejo.
- **Sync con ClickUp**: `clickup_sync` guarda hasta dónde se procesó cada folder
  (`clickup_folder_id`, `processed_until`; 50 folders, último proceso 2026-10-21
  al 2026-11-24, así que el perfil de proyectos puede estar desactualizado).
  `v_clickup_folder_projects` mapea folder → `project_id`. Los folders vienen de
  `oas.clickup_folders` / `oas_views.clickup_folders_joined` (`folder_id`,
  `folder_name`, `hidden`, `archived`, `projects`, `account_id`).

### Sugerencias de staffing [VERIFICADO 2026-11-24]

Propuestas de cambios a las asignaciones que se revisan en la app antes de
aplicarse. **No son staffing vigente.**

- **`staffing_suggestions`**: una por persona y corrida (`suggestion_id`,
  `employee_id` o `person_text` / `person_candidates` si no se pudo identificar,
  `lever_opportunity_id`, `headline`, `change_types`, `sources`, `score`,
  `confidence`, `approved`, `status`, `reviewed_by`, `reviewed_at`, `run_id`).
  - `status`: `pending` (33), `applied` (6) o `superseded` (37) al 2026-11-24,
    en 2 corridas. Una corrida nueva marca `superseded` las anteriores sin
    aplicar.
  - `change_types` (array): `new`, `end`, `dates`, `dedication`, `split`,
    `swap`, `tentative`, `identify`, `review`.
  - `sources` (jsonb): la evidencia de cada sugerencia, con `type` (`bamboo`,
    `lever_hired`, `time_tracking`, `acta` de la reunión de staffing,
    `position_request`, `app`, `drive`, `deals_proposal`, `client_hours_report`,
    `slack_member`), fecha, qué dice, qué significa, si apoya o no (`supports`)
    y un peso.
- **`staffing_suggestion_operations`**: las operaciones concretas de cada
  sugerencia (`op` = `create` / `end` / `update`), con el antes (`before_start`,
  `before_end`, `before_dedication`) y el después, y `applied_assignment_id`
  cuando se aplicó.
- El workflow "DB: Bamboo Exits Assignment Update" (diario, 8 h) escribe en
  `staffing.assignments` y `staffing_suggestions` cuando hay bajas en Bamboo
  (ver `workflows.md`).
- Las `sources` traen nombres y detalles de personas (renuncias, reemplazos,
  dedicación real): son información interna de staffing y People.


## Riesgos

- Contar una sugerencia `pending` o `superseded` como asignación. Solo cuenta lo
  aplicado, y lo aplicado ya está en `staffing.assignments`.

- Leer `oas.deals_assignments` como fuente vigente (ya no alimenta nada).
- Consultar `staffing.assignments` directo sin filtrar `status = 'confirmed'`,
  `employee_id` no nulo y posición no cancelada: no coincide con las métricas.
- Comparar forecast de staffing anterior y posterior a 2026-11 sin aclarar el
  cambio de fuente.

- Confundir disponibilidad del personal con candidatos en bench, o mezclar las
  definiciones de distintas pantallas.
- Contar vacantes como personas.
- Leer `Match` como igualdad de dedicación.
- Sumar asignaciones de intervalos distintos como si fueran simultáneas.
