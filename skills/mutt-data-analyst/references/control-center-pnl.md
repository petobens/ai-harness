# Control Center: delivery, utilización y P&L por proyecto

## La fuente canónica [VERIFICADO 2026-09]

**`time_tracking.view_project_metrics_monthly` es la definición oficial del P&L
por proyecto.** La materializada `time_tracking.mv_project_metrics_monthly` es
un passthrough exacto de esa vista, sin agregarle nada.

Esto resuelve la contradicción entre pantallas: cuando el DAX del Power BI y el
JavaScript de Appsmith calculan completion o realization distinto,
**manda esta vista**. Las otras dos son recálculos de respaldo para cuando no
llega el valor precalculado.

Grano: una fila por mes × `account_id` × `related_key` (proyecto o deal).
`row_key` es el md5 de esa combinación.

**[VERIFICADO 2026-10-01] Ni la vista ni la MV tienen columna `period`.** El mes
es `month_start` (date), con `year`, `quarter` y `month`. Para cruzar con las
tablas de `finance` usar `to_char(month_start, 'YYYYMM')::int`. El margen bruto
se llama `gross_profit_margin`, no `gross_margin`.

## Fórmulas del P&L [VERIFICADO — leídas de la definición de la vista]

```text
delivery_gross_profit  = revenue - delivery_cost - staffed_delivery_cost_forecast - delivery_expenses
gross_profit           = delivery_gross_profit - cor_expenses_allocated - cor_hr_cost_allocated
operating_income       = gross_profit - overhead_cost - operating_expenses_allocated - operating_hr_cost_allocated

<cada>_margin          = <cada resultado> / revenue        -- NULL si revenue = 0

delivery_margin_multiplier = revenue / (delivery_cost + staffed_delivery_cost_forecast + delivery_expenses)
target_revenue             = (delivery_cost + staffed_delivery_cost_forecast + delivery_expenses) * 2.5
completion                 = revenue / target_revenue
realization                = revenue / assigned_standard_rate
```

Puntos que importan:

- **El 2,5 es el factor de `target_revenue` y está hardcodeado en la vista.** No
  es una configuración de pantalla ni un objetivo por área: es la definición
  vigente de completion. Si cambia el objetivo, cambia la vista.
- **Los tres resultados son acumulativos**, cada uno resta una capa más.
  `delivery_gross_profit` no es `gross_profit`.
- **`staffed_delivery_cost_forecast` entra en el costo de delivery**, junto con
  el costo reportado. No es una alternativa al reportado, se suman.
- **El staffed forecast toma desde hoy inclusive, por día**
  (`date >= CURRENT_DATE` en
  `deals_assignments_metrics_monthly_mv.staffed_cost_weighted_forecast`). En el
  mes en curso solo cuentan los días que faltan; los anteriores van por horas
  reportadas. Cambia todos los días: un número del mes en curso no es
  reproducible de un día para otro. [VERIFICADO 2026-11-17]
- **Desde 2026-11 el staffed forecast sale del modelo de posiciones** (schema
  `staffing`, ver `staffing.md` § Cadena vigente). Meses cerrados no cambian; el
  forecast quedó entre 2 y 4 FTE por debajo del modelo viejo.
- **Los márgenes ya están divididos por revenue.** Un valor de 1 equivale a
  100%; si los costos superan el revenue, el margen es negativo.
- **Los márgenes son NULL cuando revenue es 0**, no cero. Un promedio de
  márgenes que ignore eso miente.
- Recalcular un margen agregado siempre sobre los totales, nunca promediando los
  márgenes de cada fila.

## HR cost allocated: cómo se arma el pool [VERIFICADO 2026-10-01]

Leído de `finance.hr_costs_monthly`, `finance.hr_costs_to_prorate_monthly` y de
la vista del P&L.

**1. Costo de HR por departamento y mes** (`finance.hr_costs_monthly.hr_cost`):

```text
hr_cost = total_compensation_cost      -- compensations.paid_and_payroll_salaries
        + capitalization               -- employee_salary_impact_recovery, con signo negativo
        + bonus_reversal               -- employee_bonus_recovery, con signo negativo
        + cost_transfer                -- employee_cost_transfers
        + sales_commissions            -- finance.finance_salaries, type = 'sales commissions'
        + adjustment
```

El ajuste, cuando corresponde, se calcula así:

```text
adjustment = finance_salaries
           - (total_compensation_cost + capitalization + bonus_reversal + cost_transfer)
```

**Regla del adjustment [CONFIRMADO POR AUGUSTO y VERIFICADO 2026-11-25]:** en un
mes cerrado, **Finance define el total de HR y su reparto por departamento; el
payroll solo dice quién es cada persona**. La condición es por mes, no por
departamento: si Finance cargó salarios en el mes (cualquier departamento, sin
contar `sales commissions`), **todos** los departamentos del mes llevan
adjustment.

| Departamento en un mes cerrado | adjustment | hr_cost (sin comisiones) |
|---|---|---|
| Payroll y Finance | Finance − payroll | Finance |
| Solo Finance (todo 2024; R&D 2025) | Finance | Finance |
| Solo payroll (Tech 2025) | − payroll | 0 |

- Así, si Finance pone a alguien en otro departamento que el payroll, cambia el
  adjustment de los dos departamentos y **el total no se mueve**. El payroll de
  esas personas sigue visible en `total_compensation_cost` y en el detalle por
  persona (Compensation Center › P&L Allocation Cost).
- **Hasta el 2026-11-25 la condición era por departamento** y un departamento
  con payroll y sin filas de Finance conservaba su payroll: en 2025, las 5
  personas de Tech (departamento 4 en el payroll; Finance las cargó como "Staff
  Tech" bajo R&D, departamento 8) se contaban dos veces, +239.774 de opex. En
  las cifras de 2025 congeladas antes de la corrección (incluida la MBR de
  octubre de 2026), el opex anual quedó 239.774 por encima y el operating
  income, 239.774 por debajo.
- El corte por departamento sigue el de Finance (en 2025 el costo queda en R&D y
  Tech en 0). Si alguna vez se quiere el reparto del payroll, hace falta una
  tabla de grupos de conciliación (p. ej. "2025: Tech + R&D"); hoy no existe.
- **Control:** en todo mes cerrado,
  `sum(hr_cost - sales_commissions) = sum(finance_salaries)`. Query en
  `diagnostico.md` § HR de un mes cerrado que no cierra con Finance.

**2. Pool a prorratear por departamento**
(`hr_costs_to_prorate_monthly.hr_cost_to_prorate`):

| Departamento | Se le resta | Va a |
|---|---|---|
| CoR: 1 Operations, 2 Mixilo, 9 Habit | `delivery_cost` + `staffed_delivery_cost_forecast` de su BU (3, 2 y 5) | `cor_hr_cost_allocated` |
| Resto | su `overhead_cost` | `operating_hr_cost_allocated` |

El pool CoR es el **non-delivery cost**: costo de HR de los departamentos de
delivery que no quedó imputado a horas delivery. Definición de negocio: HR cost
allocated = costo total de HR − delivery cost. [CONFIRMADO POR AUGUSTO]

**3. Prorrateo** [VERIFICADO 2026-11-04 en `view_project_metrics_monthly`]**:**

- **CoR:** `cor_revenue_share` = revenue de la fila / revenue del mes de su
  departamento CoR (`cor_department_id`, que sigue a la BU). Si ese departamento
  no tiene revenue en el mes, partes iguales entre sus filas. Filas sin
  `cor_department_id`: 0.
- **Operativo:** `operating_revenue_share` = revenue de la fila / revenue total
  del mes. Si no hay revenue, por `cost_allocation_basis`
  (`delivery_cost + staffed_delivery_cost_forecast + overhead_cost`); si tampoco
  hay costo, 0. Los pools operativos (gastos y HR a prorratear) excluyen los
  departamentos 1, 2 y 9.
- **Dentro de la cuenta:** `account_allocation_share`, con la misma lógica a
  nivel cuenta.

**El pool cierra exacto.** En los 12 meses de 2026, la suma de
`cor_hr_cost_allocated` en la MV es igual al pool CoR, con diferencia 0. Ningún
pool de 2026 es negativo. **Se descartó la hipótesis de que la MV sobreasigna HR
por no restar capitalización y bonus reversal**: ya vienen restados en
`hr_costs_monthly`.

**Asimetría a tener en cuenta:** el `hr_cost` es por departamento del empleado,
pero el delivery cost que se le resta es por BU de la cuenta. Una persona de
Operations que imputa horas a una cuenta de Mixilo baja el pool de Mixilo, no el
de Operations. Hoy no genera pools negativos, pero explica por qué el
non-delivery cost de un departamento puede no coincidir con un cálculo por
persona.

## Mes cerrado [CONFIRMADO POR AUGUSTO 2026-10-01; regla VERIFICADA 2026-11-17]

**Un mes está cerrado cuando tiene `forecast = false` en
`compensations.view_parameters`.**
Desde enero de 2026, la primera fila de RDD del período cierra el mes. Los
períodos anteriores figuran cerrados por definición. Ver
[la regla de cierre](compensations.md).

- Para aplicar el ajuste, la vista exige además una fila del período en
  `finance.finance_salaries` cuyo tipo sea distinto de `sales commissions`,
  de cualquier departamento.
- Al 2026-11-11: RDD cargado hasta 202610, así que enero–octubre cerrados.
  Consultar siempre la vista antes de asumir.
- **No usar el criterio calendario** ("todo mes anterior al actual") para P&L ni
  gross profit: un mes pasado puede seguir abierto hasta que se cargan los
  salarios pagados.
- Algunas pantallas de compensaciones usan criterio calendario (ver
  [Compensaciones](compensations.md)). Es la regla de esa pantalla, no la
  definición de cierre.

## País y región (P&L by Geo)

**Criterio de negocio [CONFIRMADO POR AUGUSTO 2026-10-06]:** el país es el de la
cuenta; si el deal no tiene cuenta real, el de su compañía en HubSpot. Un deal
HS (cargado sobre la cuenta genérica de un portfolio) cuenta como "sin cuenta
real". Es la regla de `oas_views.deals_resolved`, y la aplica el Power BI.

**La vista del P&L ya lo aplica [VERIFICADO 2026-11-04].** En
`view_project_metrics_monthly` y su MV, los deals HS toman el país y la región
de `deals_resolved`, así que el revenue por región del P&L coincide al peso con
el revenue por región de `view_revenue` resuelto con `deals_resolved` (2026:
LATAM, North America y Europe iguales). No hace falta resolver el país por
fuera.

Hasta octubre 2026 la vista los dejaba en Argentina (la cuenta genérica), y por
eso el revenue por región no cuadraba con los márgenes por región. Un análisis o
una captura anterior a ese cambio puede mostrar esa diferencia.

- El país de la compañía de HubSpot es el de la **casa matriz**: multinacionales
  como Syngenta o Adecco caen en el país de su HQ aunque el deal se venda en
  otro mercado.
- Una compañía sin país cargado produce una fila de país vacía.
- Deals HS en preventa generan filas con costo (horas o staffing) y sin revenue.
- **Excepción [VERIFICADO 2026-11-04]:** `delivery_cost_by_employee_monthly_mv`
  todavía toma país y región de la cuenta, así que ahí los deals HS siguen en
  Argentina (2026: 46 deals, ~35K de delivery cost). Un corte por región del
  detalle por persona no cuadra con el P&L por esos deals.
- **Comparar geos y BU por gross margin, no por delivery gross margin.** Mixilo
  Services tiene delivery cost estructuralmente bajo y absorbe mucho CoR HR; su
  DGM sale alto en cualquier país donde pese.
- En meses forecast hay deals con revenue y sin staffing cargado, lo que infla
  márgenes de oct–dic. Para un P&L by Geo, usar meses cerrados.
- `delivery_expenses` vale 0 en todo 2026 [VERIFICADO 2026-10-06].

## P&L por departamento (Company P&L)

[SQL APP P&L Center + VERIFICADO 2026-11-06]

El Company PnL del Power BI (tabla `PNL Rows`) se arma por departamento, no por
proyecto. Está en P&L Center › P&L › By department (solo admins), desde enero
2026, con meses cerrados y forecast.

| Línea | Fuente |
|---|---|
| Revenue | `pipeline.view_revenue.realistic_amount`, toda la compañía (una sola línea, sin departamento) |
| HR por departamento | `finance.hr_costs_monthly`: `total_compensation_cost`, `cost_transfer`, `bonus_reversal`, `capitalization`, `adjustment`, `sales_commissions` (y `finance_salaries` para el % del adjustment) |
| Expenses por departamento | `finance.expenses` → `oas.accounts` → `oas.areas.department_id`: **el departamento del área de la cuenta del gasto**, como el Power BI. En 2026 no queda ningún gasto sin departamento |
| Headcount por departamento | personas distintas con fila en `compensations.paid_and_payroll_salaries` en el mes. **No es el headcount de Bamboo** (`people.md`) |

- **Cost of Revenue** = departamentos con
  `oas.departments.cost_of_revenue = true`: Operations, Mixilo y Habit.
  **Operating expenses** = S&M, R&D, G&A, Finance, People y, si tienen costo,
  Tech y Unassigned.
- **Cierra con la vista del P&L por proyecto, al peso** (verificado en la app en
  todos los meses de 2025 y 2026):
  - Gross profit y operating income = los de `mv_project_metrics_monthly`.
  - CoR HR =
    `delivery_cost + staffed_delivery_cost_forecast + cor_hr_cost_allocated`.
  - CoR expenses = delivery expenses + CoR expenses allocated.
  - Opex HR = `overhead_cost + operating_hr_cost_allocated`. Opex expenses =
    `operating_expenses_allocated`.
  - Si no cierra, una fuente cambió entre cargas: no es una fórmula distinta.
- En meses forecast el `adjustment` es 0 hasta que se cargan los salarios
  pagados.
- **2025 coincide con el P&L de Finance** desde el 2026-11-25 (ver § P&L contra
  Finance). Antes daba 239.774 más de opex por el doble conteo de Tech (ver § HR
  cost allocated, regla del adjustment).
- El detalle por empleado del costo HR (asignaciones, recuperos, adjustment)
  está en Compensation Center › P&L Allocation Cost, sobre la misma
  `finance.hr_costs_monthly`.

## P&L contra Finance, 2024 y 2025 [VERIFICADO 2026-11-25]

Referencias de Finance: 2024 = "2024 P&L Consolidado - PnL", pestaña "2024 P&L
Consolidated Final"; 2025 = "(WIP) 2025 P&L PnL Consolidated", pestaña "2025
P&L - Post bonus adj." (la base coincide con la versión post bonus, no con las
anteriores).

| Año | Revenue | CoR | Opex | Operating income | Finance OI |
|---|---|---|---|---|---|
| 2024 | 6.512.579 | 4.036.168 | 1.506.214 | 970.197 | 970.141 |
| 2025 | 11.251.801 | 7.093.741 | 2.581.180 | 1.576.880 | 1.576.874 |

- **2025** coincide mes a mes (±5 por redondeo) en revenue, CoR, opex y
  operating income.
- **2024** coincide en costos mes a mes (no hay payroll: el HR es directamente
  `finance.finance_salaries`), pero
  **el revenue está repartido distinto entre meses**: cierra en el año (+52) y
  difiere hasta ±33K por mes (ene −27,4K, may −31,6K, dic −32,9K, feb +25,6K,
  mar +24,8K, sep +21,3K). Sale de `pipeline.revenue` por proyecto.
  **No se corrige, por decisión de Augusto (2026-11-25).** No comparar 2024
  contra Finance mes a mes ni usar sus meses para YoY finos sin aclararlo.

## Costo delivery por empleado [VERIFICADO 2026-11-04]

`time_tracking.delivery_cost_by_employee_monthly_mv` compara lo reportado contra
lo staffeado, por mes × cuenta × proyecto o deal × empleado.

- **Reportado** (de `view_master_final`): `delivery_hours`,
  `delivery_standard_rate` y `delivery_cost` suman `assigned_*` solo si el
  empleado es CoR y la cuenta es billable (misma regla que la clasificación de
  horas).
- **Staffeado** (de `oas_views.deals_assignments_metrics`):
  `staffing_delivery_cost` y `staffing_delivery_hours`, con el mismo filtro. Usa
  `staffed_cost_weighted`, que pondera como full weighted (ver `staffing.md`).
- **`deviation_cost`** = `delivery_cost − staffing_delivery_cost`;
  **`deviation_pct`** = desvío / |staffeado|, NULL si no hubo staffing.
- `avg_dedication`, `assigned_pct` y los pesos (`dedication_weight`,
  `staffing_dedication_weight`) sirven para ponderar; `salary_cost`,
  `has_salary_cost` y `used_standard_cost` vienen de `mv_master` (ver
  `time-tracking.md`).
- Excluye filas sin costo, horas ni staffing. País y región salen de la cuenta
  (ver la excepción en § País y región).

## Otros objetos [VERIFICADO]

| Objeto | Tipo | Para qué |
|---|---|---|
| `time_tracking.delivery_cost_by_employee_monthly_mv` | MV | Detalle y desvíos por empleado, cuenta, proyecto/deal y mes. Ver § Costo delivery por empleado |
| `time_tracking.company_delivery_utilization_employee_monthly_mv` | MV | Horas y costo por empleado y mes en las 4 categorías (`delivery_`, `non_delivery_`, `overhead_`, `internal_`, `total_`). **No precalcula utilización**: las dos se derivan de estas columnas. Trae `employee_billable_tag`, `employee_cost_of_revenue`, `pending_forms`, `used_standard_cost` y `refreshed_at` [VERIFICADO 2026-10-06] |
| `finance.expenses` | tabla | Gastos: `expense_id`, `period`, `account_id`, `type`, `amount` |
| `oas.control_center_user_account_access_mv` | MV | Alcance de cuentas por usuario: `work_email`, `account_id`, `is_admin` |

**Grants manuales [VERIFICADO 2026-09-28]:** `oas.control_center_access_grants`
(`access_grant_id`, `employee_id`, `scope`, `account_id`, `client_id`,
`area_id`, `country_id`, `comments`, `created_by/at`, `updated_by/at`) se
administra desde BizOps Center · Access Management. `scope` ∈ `admin` (todo el
Control Center), `account`, `client`, `portfolio` (area) o `country`. La MV
combina esos grants con los roles de la cuenta (`access_sources`) y marca
`is_admin`.

Hoy hay 15 grants: 9 `admin`, 4 `portfolio`, 1 `account`, 1 `country`.
[VERIFICADO 2026-09-28]

Las queries del Control Center y del Staffing Center además recortan a
**`business_unit_id IN (2, 3, 5)`**, que son las tres BU billable. Ops Retention
Target usa solo la 3.

**Business units (`oas.business_units`)** [VERIFICADO 2026-09-28]

| id | business_unit | billable |
|---|---|---|
| 1 | Internal | no |
| 2 | Mixilo Services | sí |
| 3 | Professional Services | sí |
| 4 | Mixilo Product | no |
| 5 | HABIT Services | sí |
| 6 | HABIT Internal | no |

`control_center_user_account_access_mv` recorta cuentas en la mayoría de las
consultas de la app, pero **no en el reporte de utilización**. Es alcance
implementado consulta por consulta, no una política de permisos de la base.

## Clasificación de horas y costo

[VERIFICADO 2026-10-06 — misma regla en el DAX y en
`company_delivery_utilization_employee_monthly_mv`]

Cruza dos flags, no uno:

| Cuenta billable | Empleado CoR | Categoría |
|---|---|---|
| sí | sí | delivery |
| no | sí | non-delivery |
| sí | no | overhead |
| no | no | internal |

Usa `business_units[account_billable]` y
`dedications[employee_cost_of_revenue]`, **no** el tag `employees[billable]`.

## Utilización: son dos medidas distintas [SQL APP]

- **Utilización delivery** = horas delivery / (horas delivery + horas
  non-delivery).
- **`kpis_utilization`** = horas delivery / todas las horas imputadas.

- **Utilización delivery billable** = la utilización delivery, restringida a
  empleados con `employee_billable_tag = 'Billable'` [CONFIRMADO POR AUGUSTO
  2026-10-06]. Valores del tag: `Billable` y `Non Billable`. La usan Gross
  Profit y el Scorecard.

No son intercambiables y aparecen en el Power BI y en las apps. Con denominador
cero devuelven `null`, no cero. Recalcular siempre sobre horas sumadas, nunca
promediando utilizaciones por empleado.

**La que se reporta hacia afuera es `kpis_utilization`.** [CONFIRMADO POR
AUGUSTO 2026-10-01] Si piden "la utilización" sin aclarar, usar esa. La
utilización delivery es de uso interno.

Desvío de costo = `delivery_cost - staffing_delivery_cost`; desvío relativo =
esa diferencia / `ABS(staffing_delivery_cost)`, `NULL` si el plan es cero.
**Es fracción, no porcentaje.**

## Targets y umbrales

| Métrica | Valor | Estado |
|---|---|---|
| Gross margin (`gross_profit_margin`) | 41% | **Target de la compañía** [CONFIRMADO POR AUGUSTO 2026-10-01] |
| Delivery gross margin | 60% | **Target de la compañía** [CONFIRMADO POR AUGUSTO 2026-10-01] |
| Utilización | 80% | **Solo semáforo de la app** (Control Center). No reportarlo como objetivo. |
| Completion y realization | 80% | **Target del deck MBR / QBR Leadership.** En revisión por el nuevo framework de Delivery |
| PS delivery utilization | 90% | **Target del deck MBR / QBR Leadership** |
| Revenue / delivery cost | 2,5 | Factor de Full Targeted Revenue ("Total PS CoR × 2.5"), el mismo que `target_revenue` |

Los tres primeros están hardcodeados en el JavaScript del Control Center para
pintar semáforos. Los del deck están en `SETTINGS.targets` de MBR Report. Si
piden "el target de utilización" para el MBR, es el 90% del deck. Para el
Control Center, el 80% es solo semáforo.

**Full Completion y Full Realization en MBR** usan el CoR de Operations
(departamento 1): Full Targeted Revenue = CoR de PS × 2,5. Completion y
realization salen de la vista del P&L, no del DAX por dedicaciones del Power BI.
Un target se compara contra el margen recalculado sobre los totales, nunca
contra un promedio de márgenes.

## Riesgos

- Confundir `delivery_gross_profit` con `gross_profit`.
- Sumar todo el staffing al costo reportado en vez de solo
  `staffed_delivery_cost_forecast`.
- Mezclar utilización delivery, delivery billable y `kpis_utilization`, o
  reportar la delivery hacia afuera.
- Tratar como cerrado un mes con `forecast = true` en `view_parameters`.
- Comparar un P&L del mes en curso entre dos días distintos: el staffed forecast
  cambia a diario.
- Buscar una columna `period` en `mv_project_metrics_monthly`: es `month_start`.
- Presentar una diferencia entre pantallas como error de datos sin antes igualar
  alcance, período y fórmula.
- Duplicar agregados financieros al unirlos con la tabla de personas.
