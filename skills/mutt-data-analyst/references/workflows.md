# Frescura de datos, workflows y reglas que impone la base

## Catálogo y corridas de workflows [VERIFICADO 2026-10-30]

El catálogo registra las cargas y alertas que corren en Appsmith. No hay
`pg_cron`.

- **`oas.workflows_catalog`**: `workflow_id`, `workflow_name`, `workspace`,
  `description`, `writes_to` (array de tablas), `slack_channel`,
  `schedule_cron`, `timezone` (America/Argentina/Buenos_Aires), `category`
  (`Write`, `Alert`, `Alert + Write`).
- **`oas.workflow_runs`**: una fila por corrida, con `started_at`,
  `finished_at`, `result` (`SUCCESS` / `FAILED`, en mayúsculas), `failed_step`,
  `error_type`, `error_message` y `duration`. Lo escribe el workflow "Monitor
  Workflow Runs" cada 15 minutos.

**Antes de dar un número que depende de una carga, chequear que la carga
corrió:**

```sql
SELECT c.workflow_name, c.schedule_cron, array_to_string(c.writes_to, ', ') AS writes_to,
       max(r.started_at) FILTER (WHERE r.result = 'SUCCESS') AS last_success,
       count(*) FILTER (WHERE r.result = 'FAILED' AND r.started_at > now() - interval '7 days') AS fails_7d
FROM oas.workflows_catalog c
LEFT JOIN oas.workflow_runs r ON r.workflow_id = c.workflow_id
GROUP BY 1, 2, 3
ORDER BY 1;
```

`workflow_runs` tiene datos desde el 2026-10-11.

## Cargas principales (hora de Buenos Aires)

| Workflow | Escribe en | Cuándo |
|---|---|---|
| API: Hubspot Revenue | `hubspot.deals`, `deals_companies`, `line_items`, `deals.company_id`, `oas.countries`, `country_aliases`, `oas.deals_assignments` (solo borrados) | :15, :30 y :45, de 7 a 21 h. Las :15 son completas (todo + borrados); las :30 y :45, incrementales |
| API: Hubspot Stages & Owners | `hubspot.deal_stages_record`, `deal_property_history`, `deals_owners` | 8:05, 10:05 … 20:05. La de las 8:05 revisa todos los deals; el resto, solo los modificados |
| API: Hubspot Activities | `hubspot.activities`, `activity_associations` | Cada 2 h (incremental). Domingo 21–23 h también marca las borradas |
| API Post: Line Item ARS Update | HubSpot (line items y deals) | 11:43 y 17:43 |
| DB: Refresh All | Refresca las materializadas | Cada hora (minuto 8), 8 a 21 h |
| DB: PipelineVersions | `pipeline.revenue_versions` | **Jueves 11 h** (se guarda 14:00 UTC) |
| DB: Expenses / Finance Salaries | `finance.expenses`, `finance.finance_salaries` | Todos los días, 10 h |
| DB: Deals Backup | `hubspot.deals_backup`, `line_items_backup`, `oas.deals_assignments_backup` | Martes 9 h |
| DB: Time Tracking Autosubmit | — | 18 h, lunes a viernes |
| DB: Hiring Checkup | `people.hiring_checkup` | 5 h |
| DB: Bamboo Exits Assignment Update | `staffing.assignments`, `staffing.staffing_suggestions` | Todos los días, 8 h |
| API: ClickUp / DB: Clickup Update Cards | ClickUp (`oas.clickup_cards`) | 9 h / 8, 11, 14 y 17 h |
| DB: Skills Forms | formularios de skills (`development`) | 3 h, lunes a viernes |
| DB: Development Backup | `development.review_latest_backup` | Lunes 6 h |
| Gsheets: Compensations / Parameters / Update Pipeline | Google Sheets (no la base) | Martes 9:14 / lun-mié-vie 11 h / lunes 10:12 |

[VERIFICADO 2026-11-24 contra `oas.workflows_catalog`: 35 workflows.] El
catálogo no lista ninguna carga de Bamboo ni de Lever: entran por fuera de
Appsmith.

**Workflows de HubSpot desde el 2026-12-02** [CONFIRMADO POR AUGUSTO]: "API:
Hubspot Revenue" reemplazó a API: Hubspot Deals, Companies y Line Items; "API:
Hubspot Stages & Owners" reemplazó a Deals Stages y Deals Owners; "API: Hubspot
Meetings" se apagó (su tabla se borró) y "Deals Contacts" nunca corrió. Antes de
esa fecha, en `workflow_runs` aparecen los nombres viejos.

- **Incremental = por fecha de modificación, no de cierre.** Revenue trae lo
  modificado desde `max(hs_lastmodified_at)` de deals y de line items (cada uno
  con su marca de agua) menos 10 minutos. Antes traía solo los deals con close
  date desde 2026.
- **Borrados:** solo en las corridas completas. Un deal se borra cuando HubSpot
  confirma que no existe (también de `oas.deals_assignments`); un line item,
  cuando ya no está en HubSpot. Hay guardias que frenan si se iban a borrar más
  de max(20, 10%).
- **Stages & Owners depende de Revenue**: elige los deals a revisar por
  `hubspot.deals.hs_lastmodified_at`.
- **Activities** trae calls, emails, meetings, notes, tasks y communications
  (emails desde el 2026-12-02). La revisión de borradas de los domingos no mira
  emails (`CHECK_SKIP`: son ~30.000 en 90 días y no terminaría); a mano:
  `{ "mode": "check_deleted", "days": 14, "types": ["emails"] }`. Ver
  `tables/hubspot.md` § Actividades.
- **Tokens de HubSpot** (2026-12-02): las queries de lectura usan el datasource
  `HubSpot API` con la service key `hubspot-read` (20 scopes de lectura +
  `sales-email-read`); Line Item ARS Update escribe con la service key `post`.
  La private app `appsmith` queda hasta confirmar que no falta ningún scope.
- Una corrida manual desde el editor de Appsmith **se corta a los ~60 s**
  sin registrar error
  (queda abierta en `workflow_runs` hasta que el monitor la marca TIMEOUT). Para
  cargas históricas: ventanas chicas, una por vez, pasando la ventana como data
  del Run (no editando `RUN`).

Consecuencias:

- **Una materializada puede tener hasta una hora de atraso** entre las 8 y las
  21, y toda la noche fuera de ese rango. Para un número que va a una
  presentación, usar la vista.
- "DB: Deals Backup" sobrescribe cada semana `hubspot.deals_backup`,
  `hubspot.line_items_backup` y `oas.deals_assignments_backup`. Usar los
  snapshots de revenue para analizar el historial.

## Alertas que ya existen

Los workflows de categoría `Alert` mandan chequeos a Slack. Algunos: "Time
Tracking Health" (forms de time tracking y sueldo vs costo asignado), "BizOps
Data Checks", "Pipeline Alerts", "Staffing Overasigned", "Portfolio Bamboo vs
Time Report", "People Checks", "Gross Profit Check", "Deals Revenue", "Open
Deals Update", "Infra Health", "Deals Message" y el mail "Deals Created Email".
Si una pregunta es "¿hay algo mal en X?", estos chequeos son el criterio vigente
de "mal". Su lógica vive en Appsmith, no en la base.

## Reglas que impone la base (triggers) [VERIFICADO 2026-10-30]

| Tabla | Trigger | Qué hace |
|---|---|---|
| `hubspot.deals` | `set_default_account_id` | Si el deal llega sin `account_id`, le asigna la cuenta genérica. Ver `entities.md` § Cuenta por defecto |
| `hubspot.deals` | `follow_hubspot_portfolio` | Si el deal está en la cuenta genérica de un portfolio y cambia `portfoliobu`, lo mueve a la cuenta genérica del nuevo portfolio |
| `hubspot.deals` | `log_deal_changes` | Registra cambios en `hubspot.deals_audit` |
| `oas.clients` | `enforce_tax_for_country3` | Fuerza `tax = 0` en clientes de Estados Unidos (`country_id = 3`) |
| `oas.accounts`, `oas.clients`, `oas.projects` | `fn_*_audit_log` | Auditoría en `*_audit_log` (ver `entities.md`) |
| `time_tracking.dedications` | `validate_dedication_sum` | Rechaza cualquier insert, update o delete que deje un formulario con `SUM(dedication) <> 100` |
| `people.status` | `prevent_delete_if_submitted` | No deja borrar un status ya enviado |
| `pipeline.manual_revenue` | `log_insert_` / `log_delete_manual_revenue` | Registran altas y bajas en `pipeline.manual_audit` |
| `compensations.employee_area_allocations` | `validate_employee_area_allocation` | Exige que `allocation_pct` sume 1,00 por empleado y período |

Si un dato "no tiene sentido" (un deal en una cuenta que nadie cargó, un cliente
de USA sin impuesto), revisar primero estos triggers antes de suponer un error
de carga.
