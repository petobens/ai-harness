# Compensaciones y salarios pagados

Modelo del schema `compensations`. **Esta skill lo lee; no lo escribe.** Para
cargar, recargar, borrar o revisar salarios pagados (931 de RDD, contractors,
Facturas de Honorarios) usar la skill `mutt-payroll-load`, que escribe con el
conector `postgres-compensations`.

## Salarios pagados (SSOT) [CONFIRMADO POR AUGUSTO 2026-11]

Los salarios pagados salen de las planillas de Finance y se cargan una vez por
mes en tres tablas:

| Tabla | Moneda | Clave | Vínculo con Bamboo |
|---|---|---|---|
| `paid_salaries_rdd` | ARS | `cuil`, `period` | `cuil` con FK a `bamboo.employees`: si la persona no está en Bamboo, falla todo el INSERT |
| `paid_salaries_contractors` | USD | `employee_id`, `period` | `employee_id` |
| `paid_salaries_subcontractors` | USD | `employee_id`, `period` | `employee_id` |

- **RDD:** sueldo base para las vistas = `remunerativo − sac − bono − plus_vac`
  (`paid_salaries_rdd_metrics.rdd_gross_salary`). `sueldo_mensual` ya viene
  prorrateado por días en altas y bajas. Las licencias no se guardan: quedan
  como diferencia entre `sueldo_mensual` y `remunerativo`. Los conceptos no
  remunerativos (indemnización, preaviso, VNG, guardería, viáticos) van solo
  como total en `no_remunerativo`.
- **Contractors:** `contractor_salary` es el **sueldo trabajado**, no lo
  cobrado. Los extras van aparte: horas o feriado KOF en
  `extra_compensation_usd`, RDG y guardería en `rdg`, comisiones en
  `sales_commissions`. **Los bonos nunca se cargan** (se prorratean por otro
  lado).
- Los que facturan (Facturas de Honorarios) se cargan con el sueldo de Bamboo,
  no con la factura, salvo altas y bajas del mes.
- Personas que no están en Bamboo no tienen fila (hoy, la empleada de limpieza).
- Después de cada carga se corre
  `compensations.refresh_paid_and_payroll_salaries()`.
- Detalle de mapeos, casos especiales e historial de cargas: skill
  `mutt-payroll-load`.

## Mes cerrado [VERIFICADO 2026-11-17]

`compensations.view_parameters.forecast` es **automático**, no un flag manual:

- `false` si `period < 202601`;
- `false` si hay **al menos una fila** en `paid_salaries_rdd` de ese período;
- `true` en cualquier otro caso.

Consecuencias:

- **Cargar RDD cierra el mes**, aunque no estén cargados contractors ni
  subcontractors.
- Con el mes cerrado, `paid_and_payroll_salaries` deja de traer el **forecast**
  de contractors y subcontractors de ese mes: si todavía no se cargaron los
  pagados, el costo HR del mes cae (en 202610 fueron ~USD 500K). Antes de
  analizar costo HR de un mes recién cerrado, chequear que las tres tablas
  tengan filas del período.
- El P&L aplica el ajuste cuando el mes está cerrado y Finance ya cargó
  salarios distintos de comisiones de ventas. Ver [P&L](control-center-pnl.md).

## Vistas, fórmulas y objetos

Nombres [VERIFICADOS 2026-09]. Fórmulas [SIN VERIFICAR] salvo donde se indica.

Objetos: `compensations.paid_and_payroll_salaries` (MV, serie combinada),
`payroll_metrics`, `payroll_all`, `payroll_needs`, `view_parameters` (vistas),
`parameters` (tabla de parámetros mensuales) y los inputs `paid_salaries_rdd`,
`paid_salaries_contractors`, `paid_salaries_subcontractors` (tablas). RDD se
vincula a `bamboo.employees` por `cuil`; los otros dos traen `employee_id`. La
comparación entre pagado y forecast une por `employee_id` y `period`.

- **Desvio de costo:** pagado - forecast. **Porcentual:**
  `100 * (pagado - forecast) / ABS(forecast)`, NULL si forecast es cero. Solo
  para periodos anteriores al mes actual.
- **Matched:** diferencia absoluta <= `GREATEST(1, ABS(forecast) * 0.01)`. Usa
  FULL OUTER JOIN, asi que distingue `Paid only`, `Forecast only`, `Variance` y
  `Forecast`.
- La comparación de desvíos toma períodos anteriores al mes actual. Para el
  cierre de payroll y el P&L, consultar `view_parameters.forecast`.
- **Este dominio si tiene moneda propia:** `currency`, `official_usd`,
  parametros `_ars` y `_usd`. La regla USD de revenue no aplica aca.
- `payroll_needs` fabrica IDs con `990000 + ROW_NUMBER()` y estado `Planned`. No
  son empleados reales.
- No hay imputacion directa de payroll a deal o cuenta: la conexion pasa por
  dedicaciones o asignaciones.

**`compensations.view_headcount_plan` [VERIFICADO 2026-11-04]:** plan de
headcount por mes y departamento contra el payroll.

- Los departamentos que no son Operations salen tal cual de
  `compensations.headcount_plan` (carga manual).
- **Operations (departamento 1) se calcula**:
  `ceil(revenue realista del mes de la BU 3 / target_revenue_per_headcount / target_utilization_percentage)`,
  con los parámetros de `compensations.parameters` del mes. El revenue sale de
  `view_revenue` unido a `oas.accounts` **por nombre de cuenta**.
- `payroll_headcount` = empleados distintos en `compensations.payroll` del mes y
  departamento; `headcount_diff` = plan − payroll.
- **Solo genera 2026** (el rango de meses está fijo en la vista).
- Los parámetros de 2026 son revenue por HC 8.500 y utilización 0,8 en
  enero–marzo y 0,9 desde abril. Son supuestos de este plan, no targets de la
  compañía.

**`compensations.parameters_info` [VERIFICADO 2026-11-04]:** no es una vista
sino el diccionario de los parámetros mensuales de `compensations.parameters`
(`parameter`, `description`): fee de contractors, ganancias y su umbral, ajuste
por inflación, dólar oficial, beneficios RDD (gym, PeYa, prepaga, internet),
aportes y contribuciones, y bono variable. No describe los dos parámetros del
plan de headcount.

**Otros objetos que usa Compensation Center [VERIFICADO 2026-09-28] (existencia;
fórmulas sin leer):** `compensations.headcount_plan` / `view_headcount_plan`
(plan de headcount, con upsert y delete desde Parameters), `salary_band`,
`payroll_restriction`, `contractor_special_fees`,
`employee_extra_compensations`, `working_hour_adjustments`, `parameters_info`, y
`finance.view_salary_cost` (vista con `employee_id`, `month`, `salary_cost`:
salario mensual por empleado, usado en Dedication Control; definición verificada
en `time-tracking.md`). Filas aproximadas: `headcount_plan` 72, `salary_band`
26, `contractor_special_fees` 2, `payroll_restriction` 1,
`employee_extra_compensations` 0.

**Dedication Control** compara `finance.view_salary_cost` contra el costo
imputado, uniendo dos fuentes de dedicaciones: `time_tracking.view_master_final`
(`'Current'`) y **`time_tracking_old.view_master_final` (`'Legacy'`)**. Solo
meses cerrados (anteriores al mes actual) y separando `used_standard_cost`.
[VERIFICADO 2026-09-28] `time_tracking_old` cubre **2022-01-03 a 2024-12-31**
(112.648 filas) y `time_tracking` arranca el **2025-01-01**. Para historia
anterior a 2025, la fuente es `time_tracking_old` (`view_master_final`,
`mv_master`, `dedications_daily`).

## Salarios pagados: vistas [VERIFICADO 2026-11-24]

```text
paid_salaries_rdd → paid_salaries_rdd_metrics ┐
paid_salaries_contractors ────────────────────┼→ paid_salaries (FULL JOIN por period + employee_id)
paid_salaries_subcontractors ─────────────────┘      → paid_salaries_metrics (+ view_parameters + Bamboo)
                                                        → paid_and_payroll_salaries (MV, junto a payroll_all y payroll_metrics)
```

- **`paid_salaries`**: una fila por `period` y `employee_id` con los tres
  orígenes lado a lado (`rdd_*` en ARS, `contractor_salary` y
  `extra_compensation_usd`, `subcontractor_salary`). Toma `max` de RDD por
  empleado y período y suma contractors y subcontractors.
- **`paid_salaries_metrics`**: los pagados llevados a costo con los parámetros
  del mes (`official_usd`, contribuciones, ganancias, beneficios RDD, fee de
  contractors, bono variable) y los datos de Bamboo (contrato, step,
  departamento, área). Columnas de salida clave: `salary_cost`,
  `compensation_cost`, `total_compensation_cost`, `total_compensation_usd`,
  `net_salary_usd`, `prov_fixed_bonus`, `prov_var_bonus`. Es la mitad "pagado"
  de `paid_and_payroll_salaries`.
- `eligible_variable_bonus = false` para quien ingresó desde octubre del año del
  período.
- **`salary_discrepancies`** no compara pagados: compara `finance.salary_costs`
  contra los meses de alta en `bamboo.employees` desde 2022, y lista `missing`
  (mes esperado sin sueldo) y `extra` (sueldo sin estar de alta). Es un chequeo
  de carga de Finance.

## Otros objetos del schema [VERIFICADO 2026-11-24: existen; sin uso en análisis]

- **Cartas de compensación**: `compensation_letter_input` (vista),
  `compensation_letter_salary_input`, `compensation_letter_bonus_input`.
- **Bonos 2025**: `bonus_2025`, `view_bonos_2025`. Es historia cerrada del ciclo
  2025.
- **Simulador interactivo**: `interactive_compensation`,
  `summarized_interactive_salary`, `summarized_real_salary`,
  `salary_adjustment`.
- **Pivots por departamento**: `department_compensation_pivot`,
  `department_contract_split` (vistas).
- **Extras**: `contractor_extra_salary`, `employee_extra_costs`,
  `extra_costs_period`, `ganancias`, `payroll_input`.

Todos son montos por persona: datos sensibles.

## Errores frecuentes

- **Tratar `forecast` como un flag que se marca a mano.** Desde 202601 depende
  de que haya filas de RDD. Los períodos anteriores siempre tienen
  `forecast = false`.
- **Leer el costo HR de un mes con RDD cargado y sin contractors** como si fuera
  completo.
- **Sumar ARS de RDD con USD de contractors** sin convertir con
  `view_parameters.official_usd`.
- **Usar `compensations.payroll_all` para cruzar contra Bamboo.** Es lenta; usar
  `bamboo.compensation_scheme` y `bamboo.employees_joined`.
- **Usar `compensations.bkp_paid_salaries_rdd_20261103`.** Es un respaldo.
- **Usar `salary_discrepancies` como desvío pagado vs forecast.** Compara la
  carga de Finance (`finance.salary_costs`) contra Bamboo.
- Montos de salarios por persona son datos sensibles: no exponerlos en salidas
  de alcance amplio.
