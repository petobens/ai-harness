# Schema `hubspot`

Réplica de HubSpot en Postgres. Portal ID **22714877**; URL de un deal:
`https://app.hubspot.com/contacts/22714877/deal/{deal_id}`.

Quién carga cada tabla y cada cuánto: `references/workflows.md` § Cargas
principales. Desde el 2026-12-02 casi todo lo escriben tres workflows:
**API: Hubspot Revenue**, **API: Hubspot Stages & Owners** y
**API: Hubspot Activities**.

## `hubspot.deals` (1.741 filas al 2026-12-02, 45 columnas)

**Están todos los deals de HubSpot, de cualquier fecha** [VERIFICADO 2026-12-02:
1.741 en la base = 1.741 en HubSpot]. Hasta el 2026-12-02 el workflow solo
actualizaba los deals con close date desde 2026: los ~500 anteriores quedaban
congelados (en la base, sin cambios desde agosto o septiembre 2026). Desde esa
fecha se actualizan todos.

Ver `references/entities.md` para el detalle de columnas.

Campos que cambian el cálculo de revenue:

| Columna | Efecto |
|---|---|
| `conversion_rate_manual` | override de tasa; gana sobre la matriz |
| `line_item_revenue` | si es true, el revenue sale de los line items |
| `kick_of_yet`, `kickoff_date` | alimentan el flag `kickoff` que fuerza tasa 100 en meses pasados y el corriente |
| `pricing_structure` | modalidad de facturación |
| `length_of_contract`, `headcount` | dimensionamiento |

Columnas nuevas (2026-12-02), útiles para ver si un deal está desatendido:

| Columna | Propiedad de HubSpot | Qué es |
|---|---|---|
| `last_contacted_date` | `notes_last_contacted` | Último contacto real (call, email de ventas o meeting). Cargado en ~1.250 deals |
| `num_sales_activities` | `num_notes` | Cantidad de actividades registradas en el deal |
| `num_times_contacted` | `num_contacted_notes` | Cantidad de contactos |
| `next_step` | `hs_next_step` | El "Next step" del dueño. **Casi nadie lo usa** (7 deals con valor) |
| `hs_lastmodified_at` | `hs_lastmodifieddate` | Fecha **y hora** de la última modificación en HubSpot. Es la marca de agua del incremental. `hs_lastmodifieddate` sigue siendo `date` |

`company_id`, `account_id` y `projectid` no vienen de HubSpot tal cual:
`company_id` lo calcula el workflow (compañía Primary del deal, si no la primera
asociada) y `account_id` lo completan los triggers (`workflows.md` § triggers).

## `hubspot.line_items` (1.017 filas al 2026-12-02)

`line_item_id`, `line_item`, `amount`, `price`, `quantity`, `start_date`,
`end_date`, `deal_id`, `description`, `vuriltek_invoice_id`, `sas_invoice_id`,
`hs_lastmodified_at`. Los dos de factura enlazan con facturación (schemas
`vuriltek` y `sas`; 630 line items tienen uno) y **no vienen de HubSpot**.

- `amount` y `price` son `integer`: los decimales de HubSpot se truncan.
- Solo se cargan los line items **completos** en HubSpot (monto, fechas de
  inicio y fin, deal, y fin posterior al inicio). Desde el 2026-12-02 uno que
  queda incompleto **no se borra ni se actualiza**: conserva su última versión
  completa y su vínculo a factura (antes se borraba). Se borran solo los que ya
  no existen en HubSpot.
- FK a `hubspot.deals` con `ON DELETE CASCADE`.

`line_items_inconsistencies` (vista) detecta line items mal cargados — revisarla
antes de confiar en un total por deal.

## Actividades (desde 2026-12-01)

### `hubspot.activities`

Una fila por actividad de HubSpot. PK (`object_type`, `activity_id`).

| `object_type` | Filas al 2026-12-02 | Desde |
|---|---|---|
| `emails` | 152.026 | 2022-10 |
| `tasks` | 54.241 | 2022-10 |
| `meetings` | 10.039 activas (+17 borradas en HubSpot) | 2018-05 |
| `communications` | 5.859 | 2023-02 |
| `notes` | 2.522 | 2022-10 |
| `calls` | 1.800 | 2022-10 |

- **Emails desde el 2026-12-02**: la service key `hubspot-read` tiene
  `sales-email-read`; se cargó todo el histórico (coincide con HubSpot mes por
  mes) y el incremental los trae cada 2 h. `engagement_type` `EMAIL` = enviado,
  `INCOMING_EMAIL` = recibido. Son ~10.000 por semana en 2026, con picos de
  mails automáticos (por ejemplo "tiene un nuevo documento disponible de MUTT
  DATA SAS"). Desde noviembre 2026 entran muchos más recibidos (una bandeja
  conectada en NA).
- **Conteos que coinciden con HubSpot** [VERIFICADO 2026-12-02]: emails, tasks,
  meetings, notes y calls, contra la Search API por `hs_createdate`.
  `communications` no se puede comparar con el conector.
- Columnas: `engagement_type`, `owner_id` (→ `deals_owners.owner_id`),
  `created_at`, `activity_at` (`hs_timestamp`), `modified_at`, `direction`,
  `status`, `outcome`, `subject`, `body`, `ai_summary` (calls), `duration_ms`,
  `meeting_start`, `meeting_end`, `has_deal`, `archived`, `synced_at`.
- **`engagement_type`** usa los mismos valores que los reports de HubSpot:
  `CALL`, `EMAIL` (enviado), `INCOMING_EMAIL`, `FORWARDED_EMAIL`, `MEETING`,
  `NOTE`, `TASK`, `LINKEDIN_MESSAGE`, `WHATS_APP`, `SMS`. `communications` =
  LinkedIn, WhatsApp y SMS (mensajes registrados a mano o por integración; SMS
  casi no se usa).
- **`body` solo está en las actividades con deal** (`has_deal = true`, 7.600
  filas), sin HTML y hasta 20.000 caracteres. El resto tiene tipo, dueño,
  fechas, asunto y resultado. Puede tener datos personales de contactos: no
  exponerlo en apps abiertas.
- **`archived = true`** = borrada en HubSpot (la revisión de los últimos 90 días
  corre los domingos a la noche y omite los emails). Filtrar `NOT archived`.
- **Que una actividad no tenga deal es normal** (~45% de las calls y notes lo
  tienen): prospección, gestión de cuentas, partners, temas internos.
- `outcome` de calls es el id de la disposición (un GUID), no el texto. El
  `outcome` de las meetings casi nunca se carga (2.098 de 2.830 vacíos en 2026):
  no sirve para "meeting completada".

### `hubspot.activity_associations`

Actividad → deal o company. PK (`object_type`, `activity_id`, `to_type`,
`to_id`); `to_type` = `deal` o `company`. 64.980 filas (15.930 a deals) al
2026-12-02. Una actividad puede tener varios deals. Para contar actividades con
un deal, usar `has_deal` o un `EXISTS` por (`object_type`, `activity_id`), así
cada actividad cuenta una sola vez.

### Weekly Touchpoints [VERIFICADO 2026-12-02]

Automático en el Weekly Scorecard desde el 2026-12-02 (query `GetScTouchpoints`
del repo `appsmith-scorecard`). Misma regla que los dashboards de HubSpot que
Maru sumaba a mano (reports 91781501 PS y 343291906 NA): por `created_at` en
hora de Buenos Aires, semana lunes a domingo, tipos `EMAIL` (enviado), `CALL`,
`MEETING`, `NOTE`, `LINKEDIN_MESSAGE`, `WHATS_APP` (y `SMS` solo NA).
**Sin tasks ni emails recibidos**, `NOT archived`.
- **Owners**: `scorecard.view_touchpoint_owners` = owners de HubSpot cuyo mail
  es de un empleado de Bamboo de *Sales & Marketing* fuera de la división
  Marketing, más las excepciones de `scorecard.touchpoint_owners` (`include`
  true / false, `team` forzado; hoy 8). **Equipo NA** si más de la mitad de los
  deals del owner está en el pipeline North America
  (`hubspot.deals.pipeline = '853792142'`); si no, PS. Da los mismos 22 owners y
  equipos que los dashboards, más Agustin Garcia (Sales, no estaba en ninguno).
- **El manual de Manual Input no es comparable antes de agosto 2026**: los
  dashboards cambiaron de regla durante el año (feb–abr no sumaban NA; may–jul
  sumaban tasks o a Ivan Bouzada de Marketing). De agosto a noviembre coincide
  salvo Agustin Garcia (+50 a 120 por semana). El manual quedó como "Manual
  (deprecated)" y desde diciembre 2026 no se carga
  (`scorecard.manual_kpis.auto_from`); el target mensual sí.

## Historial de deals

- **`deal_stages_record`** (5.415 filas, 1.741 deals al 2026-12-02) +
  `view_deal_stages_record`: una fila por deal, etapa y día en que entró
  (`deal_id`, `stage_id`, `date_entered` date). Base para velocity, tiempo en
  etapa, primera entrada a Closed Won / Proposal Sent y Pipeline Movement. Desde
  el 2026-12-02 se reemplaza deal por deal (antes se vaciaba y recargaba entera
  una vez por día): nunca queda vacía. En `deal_property_history` el reemplazo
  borra solo lo que HubSpot ya no devuelve y hace upsert del resto (borrar e
  insertar en la misma sentencia chocaba con la PK; arreglado el 2026-12-02).
- **`deal_property_history`** (nueva, 2026-12-02; 10.541 filas): cada cambio de
  `closedate` (6.531), `amount` (4.002) y `hs_next_step` (8) desde la creación
  del deal, con `changed_at` (timestamptz), `value` (texto), `source_type`
  (CRM_UI, API, AUTOMATION…) y `updated_by_user_id`. PK (`deal_id`, `property`,
  `changed_at`). Sirve para ver deals que patean la close date o cambian de
  monto. El historial de `amount` de los deals en ARS es largo porque el
  workflow "Line Item ARS Update" actualiza el monto dos veces por día.
- **`deals_audit`** (+ `view_deals_audit`, `view_audits`): lo llena un trigger
  cuando cambian monto, close date, stage, type, headcount, cuenta, proyecto o
  duración **en la base**. Solo tiene lo que pasó desde que existe el trigger y
  no dice quién lo cambió en HubSpot; para eso, `deal_property_history`.
- `conversion_rate_empiric`, `view_empiric_conversion_rate_ps`: tasas de
  conversión observadas, para contrastar con las teóricas.

## Catálogos

- `deals_stages` (9 filas), `deals_types` (4 filas): ver `entities.md`.
- `deals_owners` (55 filas al 2026-12-02, 21 desactivados): desde el 2026-12-02
  incluye a los usuarios desactivados (`owner_archived = true`), que siguen
  siendo dueños de deals y actividades viejas. Nunca se borra un owner.
- `deals_companies` (1.171 filas): firmográficos.
- `conversion_rates` (36 filas): matriz stage × type con las tres tasas.

## Ya no existe

- **`hubspot.meetings`** (borrada el 2026-12-02; tenía 7 filas). Las meetings
  están en `hubspot.activities` con `object_type = 'meetings'`. Las sales
  meetings del Scorecard salen de
  `hubspot.deals.sls_meeting_scheduled / completed`; las R&D meetings se cargan
  a mano en Manual Input desde noviembre 2026 (`rnd_meetings_completed`).

## No usar

- `deals_backup` (50.399 filas) y `line_items_backup` (42.348 filas): respaldos
  históricos, no reflejan el estado actual.
- Cualquier `*_bkp_20261202`: backups de la migración de workflows del
  2026-12-02, para borrar.
- `deals_insert_preview`: staging de inserción.

## Vistas seguras

`deal_safe_view` (10 columnas) expone un subconjunto de campos del deal.
**Confirmar si es la vista que deben usar las apps con acceso restringido** — si
es así, preferirla sobre `hubspot.deals` en cualquier app con usuarios de
permisos acotados.
