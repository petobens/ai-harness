# Dominios con nombres verificados y fórmulas sin verificar

Material extraído del SQL de las apps y del Power BI. **Todos los nombres de
objetos de este archivo fueron chequeados contra la base y existen** (verificado
2026-09). Las fórmulas y reglas **no** fueron verificadas contra la definición
de las vistas: usarlas para orientarse, no para un número que va a una
presentacion sin confirmarlas antes.

---

## Compensaciones y payroll

Movido a `references/compensations.md` (2026-11-17).

## Time tracking: iniciativas internas

[VERIFICADO 2026-09-28] `time_tracking.internal_initiatives` tiene una sola
columna, `form_id` (~140 filas): es la lista de formularios marcados como
iniciativa interna. Muttito la escribe con el flag `internal_initiatives` al
enviar. Las líneas del formulario siguen teniendo `project_id` o `deal_id`.

## Payout variable FY2026 de M2 / M3 de Operations [SQL APP Payout Simulator, 2026-11-05]

La app Payout Simulator calcula el payout variable de los M2 / M3 de Operations
sobre las cuentas que cada uno ve en Control Center (sin los accesos manuales).

- **Retention Revenue** = Renewal + Upsell, todos los stages menos Closed Lost.
- **Eligible Closed Origination** = New + XSell, solo Closed Won.
- **Pipeline TCV** = New + XSell en Committed / Proposal Sent / Contract
  Negotiation, con start en 2026.
- **Gross Margin** = Σ gross profit ÷ Σ revenue del P&L
  (`mv_project_metrics_monthly`), recalculado sobre totales.
- Si el GM paga 0, se aplica un −25% al revenue (guardrail).
- **Waivers** (`compensations.payout_waivers`, VERIFICADO 2026-11-06): ajustes
  auditados por año fiscal, por sección (`retention`, `pnl`, `guardrail`) y por
  nivel (`project`, `account`, `employee`).
  - Los montos **reemplazan** al valor real (`revenue_override`,
    `cost_override`, `gm_pct_override`) o lo sacan (`omit`).
  - En P&L solo cambian el GM%, no el GM.
  - `guardrail` (solo nivel employee, `omit = true`) no aplica el −25% a esa
    persona; su GM sigue en 0.
  - Al 2026-11-06 hay 1 waiver (guardrail, FY2026).
  - `compensations.margin_waivers` es el modelo anterior y está vacía.
- **El target de Retention nunca se ajusta con waivers.**
- `GetPayoutActuals` tiene hardcodes: salario base fijo de `employee_id` 117 y
  exclusión del 407.
- Es dato de compensación: no exponer payouts por persona en salidas de alcance
  amplio.

## P&L: distribucion de costos a areas

Objetos: `compensations.employee_area_allocations` (tabla),
`employee_cost_transfers`, `employee_salary_impact_recovery`,
`employee_bonus_recovery` (vistas), `employee_salary_impact` (tabla),
`oas.areas`, y para conciliar `finance.hr_costs_monthly` (vista),
`finance.finance_salaries` (tabla).

- **`allocation_pct` suma 1,00 por empleado y periodo. [VERIFICADO: 102 pares,
  cero invalidos.]** Sin asignacion explicita se toma 1,00 al area original.
- **Costo distribuido:** cada componente salarial x `allocation_pct`, redondeado
  a dos decimales antes de agregar.
- **Costo neto P&L:** distribuido - `salary_impact_recovery` - `bonus_recovery`.
- **Costo de sistema para Finance:**
  `total_compensation_cost + capitalization + bonus_reversal + cost_transfer`.
- Las transferencias ya se usan para reconstruir el cambio de imputacion.
  Sumarlas otra vez al distribuido duplica el movimiento.
- El headcount por area usa `COUNT(DISTINCT employee_id)` y
  **puede repetir una persona entre areas**. No sumar headcounts de areas.
- Distribucion a areas no es lo mismo que imputacion por dedicacion a un
  proyecto.

## Clientes, cuentas y proyectos

Escritura en `oas.clients`, `oas.accounts`, `oas.projects`; lectura en
`oas_views.clients`, `accounts_joined`, `projects_joined`.

La cuenta tiene `business_unit_id`, `area_id` y responsables: `account_lead_id`,
`delivery_lead_id`, `project_administrator_id`, `executive_sponsor_id`,
`sales_lead_id`, `hrbp_id`. El proyecto tiene `phase_id`, `folder_id`,
`slack_channel_id`.

Las altas ejecutan `set_config('app.user_email', ...)`, lo que indica contexto
de usuario en las escrituras. La auditoría queda en `oas.accounts_audit_log`,
`clients_audit_log` y `projects_audit_log` [VERIFICADO 2026-10-06]; ver
`entities.md`.

## People: directorio y seguimiento

**Headcount, turnover, exits, eNPS del status, 1:1s, people talks, Pulse viejo y
organigrama se movieron a `references/people.md`** (2026-11-06), con las
definiciones de People Analytics y MBR Report. Acá queda lo que todavía no está
verificado.

Lectura central `bamboo.employees_joined`; historiales en
`bamboo.job_information`, `employment_status`, `compensation_scheme`,
`development`, `view_career_path`. Seguimiento en `people.status` /
`view_status`, `one_to_one` / `view_one_to_one`, `talks` / `view_talks`,
`view_exit_interviews`, `hiring_checkup`.

- `hires_terminations` y `employees_per_day` eran tablas calculadas DAX del
  Power BI, no objetos de PostgreSQL.
- **Voice of Mutters** se movió a `references/people.md` § Voice of Mutters
  (2026-11-24).
- Los checkups distinguen 3m y 6m con campos distintos en cada uno.

**Objetos que usa People Center [SQL APP, 2026-09-28]:**
- **People Management** lee `people.view_status`, `view_one_to_one`,
  `view_talks`, `view_exit_interviews` y `view_hrbp`, más
  `oas_views.accounts_joined` y `projects_joined`.
- **People Management** escribe en `people.status` (update), `people.talks` y
  `people.exit_interviews` (insert, update y delete), y el HRBP de la cuenta en
  `oas.accounts.hrbp_id`.
- **Mutters Directory** lee `bamboo.employees_joined`, `job_information`,
  `employment_status`, `compensation_scheme`, `view_career_path` y
  `development.*` (ver `references/development.md`). Desde el 2026-11-05 es una
  tab de **People Analytics** (página Analytics); la página original se borró.
- **People Analytics** (2026-11-06 en `master`) lee `bamboo.employees_joined` +
  `people.view_hrbp`, `people.view_status`, `view_one_to_one`, `talks`,
  `view_exit_interviews` y las `pulse_survey*`. Solo lectura. Definiciones en
  `references/people.md`.
- **La lista de cuentas del HRBP excluye `client_id` 26 y 44 [VERIFICADO].** No
  son clientes reales: son los contenedores "Target Leads" y "Hubspot Deals".
  Excluirlos también en cualquier conteo de cuentas o clientes.
- `bamboo.compensation_scheme` tiene salario bruto (`gross_salary`, `currency`,
  `usd_20`, bonos). Es dato sensible: no exponerlo en salidas de alcance amplio.

## Development y performance reviews

Movido a `references/development.md`, verificado contra la base el 2026-09-28.

## ClickUp: salud de delivery

`oas.clickup_cards`: `task_id`, `project_id`, `folder_id`, `list_id`,
`client_status`, `client_complaints`, `archived`, `url`.

- **Client Complaints:** tareas con `client_complaints = 'Yes'`. **Red:**
  `Fearful`. **Amarillas:** `Regular expectations` o `Doubtful`. **Verdes:**
  `Optimistic` o `Completely on board`.
- Todas cuentan `DISTINCTCOUNT(task_id)`: **son tarjetas, no clientes.**
- Las medidas base no excluyen `archived`. Que fecha gobierna la serie no esta
  definido.

## RDG: gastos y autorizacion

`people.rdg` / `people.view_rdg`: `rdg_id`, `employee_id`, `invoice_date`,
`concept`, `amount`, `currency_id`, `receipt_link`, `authorizer_id`. Catalogo de
monedas en `vuriltek.monedas`: es lo único vigente del schema `vuriltek`, porque
`view_rdg` depende de él.

- `view_rdg` distingue `authorized`, `approved` y `paid`.
  **Autorizado no es pagado.** Falta de resolucion no es denegacion.
- El alta no tiene `deal_id`, `project_id` ni `account_id`. No hay imputacion a
  cliente demostrada.
- Sumar montos por moneda por separado hasta tener una conversion validada.

## Seguridad de equipos (solo Muttito)

**Fuera del alcance de análisis.** Estos objetos los usa únicamente la app
Muttito; no usarlos para reportes ni KPIs salvo pedido explícito. `tech` es un
schema del equipo tech.

`tech.employees` (vista), `security_tracking.wazuh_agents`,
`security_tracking.observations`, vinculados por `work_email` / `user_email`.

- Indicadores: `dns_status`, `antimalware_status`, `encryption_status`, todos
  contra `'passed'`.
- Toma un agente por persona con `last_keep_alive DESC LIMIT 1`.
  **Sin dato no es incumplimiento**, y un agente no es el inventario completo.

## Scorecard financiero manual (Power BI)

Hoy los KPIs manuales viven en el schema `scorecard` (ver `scorecard.md`) y
`oas.scorecard_manual` es una vista de compatibilidad. En la app nueva, los de
Finance se agregan al mes con la **última semana**, no con promedio. En el Power
BI, las medidas `Cash to Expenses`, `Delayed Invoicing Over 30 Days` y
`Overdue Payments` eran **promedios de valores cargados a mano**, no calculos
sobre facturas. Un promedio de porcentajes reportados no equivale al porcentaje
recalculado sobre importes. No hay una fuente vigente de caja, facturas o
cobranzas para reconciliarlos. `sas` (`view_facturas_final`, `view_cobros`) y
`vuriltek.cashflow` son del billing viejo, que ya está muerto: no usarlos.

## Objetos sin documentar [VERIFICADO 2026-11-24: existen; contenido y uso sin revisar]

No usarlos para un número sin leer antes su definición (`pg_get_viewdef`) y
confirmar quién los usa.

- **Time tracking (BizOps):** `time_tracking.bizops_dashboard_metrics`,
  `bizops_people_queue`, `bizops_forms_history`, `bizops_form_dedications`,
  `request_project`, `view_dedications_rejected`, `view_master_final_history`,
  `cost_project_monthly_mv`.
- **Muttito:** `muttito.people_semaphore` (y sus copias `_dev` y `_muttito`),
  `view_mutters`, `view_projects_info`, `employee_report`,
  `pending_forms_inactive`, `weekly_time_tracking`.
- **oas / oas_views:** `oas.standard_rates`, `phases`, `continents`,
  `country_reference`, `historic_leads`, `project_peers`,
  `project_peers_no_supervisor`, `assignments_old` (modelo viejo);
  `oas_views.deals_assignments_combined`, `deals_assignments_headcount`,
  `deals_assignments_dedications`, `deals_finance`, `account_access`,
  `skill_survey`. `oas.account_mrr_buckets`, `account_growth_buckets` y
  `oas_views.view_accounts_tier` son del tiering de cuentas: fuera de la skill
  por decisión de Augusto (ver `pendientes.md`).
- **Otros:** `hubspot.view_deals_owners`, `pipeline.view_budget`,
  `pipeline.view_revenue_versions`,
  `simulation_revenue.revenue_scenario_events`,
  `finance.expenses_to_prorate_monthly`.
