# Pendientes

## A) Se resuelven leyendo la base — no preguntar, ejecutar

Estas quedan pendientes solo por tiempo. La forma de resolverlas es
`pg_get_viewdef('schema.objeto'::regclass, true)`.

- Definiciones completas de las vistas de compensaciones: qué componentes
  integran `total_compensation_cost`.


**Resueltos 2026-11-04:** `delivery_cost_by_employee_monthly_mv` y los shares de
prorrateo (ver `control-center-pnl.md`), `view_headcount_plan` y
`parameters_info` (ver `compensations.md`).

**Resueltos 2026-10-06:** `_weighted` de `deals_assignments_metrics` (ver
`staffing.md`), `company_delivery_utilization_employee_monthly_mv` (no
precalcula utilización, ver `control-center-pnl.md`), insumos de `mv_master` y
`finance.view_salary_cost` (ver `time-tracking.md`).

- ~~Reconciliación del pool de HR en la MV~~ — **resuelto 2026-10-01**: cierra
  exacto, ver `control-center-pnl.md`.

## B) Solo las puede contestar Augusto

Decisiones de negocio o conocimiento que no está en la base.

### Definiciones en disputa

- **Bench.** Hay cuatro definiciones conviviendo (ver `staffing.md` §
  Definiciones): umbral 70 en Staffing Center, 0,70 por utilización en el Power
  BI y MBR, el bench de recruiting del Scorecard (120 días) y el Current Bench
  de Lever (Talent Center). ¿Cuál es la oficial para Mutters contratados? ¿El
  Scorecard pasa al Current Bench de Talent Center?
- **El factor 2,5 de `target_revenue`** está hardcodeado en
  `view_project_metrics_monthly`. ¿De dónde sale y cada cuánto se revisa?

### HubSpot (2026-12-02)

- **Weekly Touchpoints:** ¿cuenta Agustin Garcia? La regla automática lo suma;
  los dashboards de Maru no lo tenían. Si no, `include = false` en
  `scorecard.touchpoint_owners`.
- **Tokens:** rotar la service key `post` (estuvo escrita en los headers del
  workflow ARS) y recortarle los scopes a `deals.write` + `line_items.write`;
  dar de baja el token de la private app `appsmith` cuando se confirme que
  `hubspot-read` alcanza.

### Vigencia


- ¿Sigue vigente la equivalencia FEMSA/KOF y el recorte a Portfolio 1–5 en la
  pantalla de alineación?
- ¿Qué versión del Power BI y de las apps es la de referencia cuando dos
  fórmulas difieren?

- **Lever:** las reglas de `lever.md` están acordadas con Talent, no validadas
  por Augusto. ¿Pasan a ser las oficiales para el MBR (Hiring engine) y el
  Scorecard?
- **Completion y realization 80%** del deck: en revisión por el nuevo framework
  de Delivery. ¿Cuándo y con qué valor?
- `delivery_cost_by_employee_monthly_mv` todavía deja los deals HS en el país de
  la cuenta genérica (Argentina). ¿Se alinea con `deals_resolved`, como la vista
  del P&L?
- **Fuera de la skill por decisión de Augusto (2026-10-30), hasta que estén
  validados:** el contenido de los targets del Scorecard
  (`scorecard.kpi_targets`, `manual_targets`) y el tiering de cuentas
  (`oas.account_tiers` y tablas relacionadas). No documentarlos ni usarlos.

**Resuelta 2026-11-06:** Commit Control (Revenue Center) lee el commit oficial
de cada mes de `revenue_plan_months` (kind `commit`, `replaced_by IS NULL`).
Control Center no lee commit. Ninguna app lee `revenue_commit_q3`.

**Resuelta 2026-11-04:** la vista del P&L ya asigna país y región de los deals
HS con `deals_resolved`; revenue y márgenes por región cuadran.

**Resuelta 2026-10-30:** el commit de Q4 existe (planes de
`simulation_revenue`); los snapshots corren los jueves.

**Resueltas 2026-10-06:** los deals con stage sin mapear quedan fuera a
propósito (etapas muy tempranas); criterio de país del P&L by Geo; definición de
utilización delivery billable.

### Semántica

- Qué significan los niveles 1–3 de skills (`level_score`) y cuánto dura la
  vigencia de una respuesta.
- Qué significan `orientation_score` (`exceeds` / `meets` / `partially_meets`) y
  `promotion_readiness` (`not_ready` / `ready_soon` / `ready_now`), y si
  committee es la evaluación final. Los valores ya están verificados; falta la
  definición de negocio.
- Qué define cada color de `people.status` y quién resuelve las acciones. (La
  fórmula del eNPS ya está en `people.md`; falta qué significa cada color para
  el Mutter.)
- Qué son en el negocio la capitalización (`employee_salary_impact_recovery`) y
  el bonus reversal (`employee_bonus_recovery`), y qué representa un cost
  transfer. **El cálculo ya está verificado**: entran a `hr_costs_monthly` con
  signo negativo los dos primeros (ver `control-center-pnl.md`); falta la
  definición de negocio.
- Qué son los montos de `finance.finance_salaries` en meses con
  `forecast = true`: ¿proyección, budget o carga anticipada?
- Qué expande la sigla RDG y quién opera aprobación y pago.

### Responsables

Casi todos los dominios identifican roles (`account_lead`, `delivery_lead`,
`director`, `hrbp`, `approver_id`, `authorizer_id`) pero ninguna consulta
demuestra quién decide qué. Si querés que la skill sepa a quién mandar una
pregunta, hay que escribirlo a mano.

## C) Deuda de la skill

- `references/metrics.md` y `references/entities.md` vienen de la versión
  anterior y todavía cubren solo revenue. Conviene revisarlos ahora que hay más
  dominios.
- Golden questions: hay un primer set en `golden-questions.md` (People, Lever y
  P&L contra los decks de agosto y septiembre 2026). Faltan revenue / forecast /
  commit; staffing tiene un primer set (2026-11-17).
- Time to hire / time to fill y women hire rate del People Monthly Report no
  están en la base (ver `lever.md`).
- Los conteos de filas están fechados pero se vencen. Al actualizar la skill,
  reconsultarlos o borrarlos.
- **Modelo de posiciones (schema `staffing`)**: ya alimenta las métricas desde
  2026-11-17 (ver `staffing.md` § Cadena vigente). Abierto:
  - Asignaciones que siguen solo en `oas.deals_assignments` y no pasaron al
    nuevo (Fattori, Pawlow, Merida, entre otras). ¿Se migran o se dan de baja?
  - Doble fuente: el viejo sigue cargando el nuevo con la migración repetible,
    pero ya hay ediciones hechas directo en Positions Center. ¿Cuál manda hasta
    el corte y cuándo se apaga la migración y el workflow sobre el viejo?
  - `end_override` = fin del deal − 1 día en muchas posiciones: si el deal se
    extiende, la asignación no. ¿Se pasa a NULL ("sigue al deal")?
  - Cuando se apague el viejo, sacar `oas.deals_assignments` de `workflows.md` y
    de la vista de backup semanal.
- **Modelo de compensaciones:** el SSOT de salarios pagados ya está en uso (RDD
  202608–202610; contractors y subcontractors con la regla de ago-2026, carga
  con la skill `mutt-payroll-load`). Abierto: alinear el forecast con los
  pagados, verificar contra la base las fórmulas de `paid_and_payroll_salaries`
  y `payroll_metrics`, y qué componentes integran `total_compensation_cost`.
- **Budget 2027** (`revenue_budget`): en armado. Cuando las partes estén
  `locked`, decidir si pasa a ser el target de 2027 (reemplazando a
  `pipeline.retention_target` para Ops) y documentarlo.
- `view_headcount_plan` tiene 2026 fijo: en 2027 no va a generar meses (ni el
  cálculo de Operations) hasta que se actualice.
- **Voice of Mutters** (2026-11-24): reglas de anonimato fijadas en la skill
  (sin cruces, un corte por vez, mínimo 5, solo avance con el ciclo abierto).
  Falta revisar el SQL de la pantalla que muestre resultados para confirmar la
  fórmula del eNPS de VoM. Recomendado reforzarlo en la base: que los roles de
  lectura (`claude_ro`, apps) no tengan SELECT sobre `vom_participations` ni
  sobre las tablas de respuesta crudas, y lean de una vista agregada con el
  umbral aplicado.
- **`bamboo.certifications`** está vacía: ¿quién la carga y cuándo?
- **`staffing.clickup_sync`**: el último proceso es del 2026-10-21. ¿Se apagó el
  sync o está fallando?
- **Objetos sin documentar** (lista en `dominios-sin-verificar.md` § Objetos sin
  documentar): clasificarlos como vigentes o fuera de alcance.
- Falta un mapa de qué objetos lee y escribe cada app de Appsmith. Los repos ya
  están clonados (`appsmith-*`): se puede armar leyendo los `.txt` de las
  queries.
