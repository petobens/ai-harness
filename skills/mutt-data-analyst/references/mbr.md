# MBR: schema `mbr` (app Appsmith MBR)

El schema `mbr` es el de la app MBR (Monthly / Quarterly Business Review).
**Esta skill solo lo lee.** Para cerrar un mes, congelarlo, escribir takeaways o
revisar el deck usar la skill `mutt-mbr`, que escribe en `mbr` con el conector
`postgres-mbr`. El detalle de cada tabla, el deck y el proceso de cierre está en
esa skill (`references/schema.md`, `cierre.md`, `deck.md`).

## Qué sirve para análisis [VERIFICADO 2026-11-24]

| Objeto | Qué tiene | Uso |
|---|---|---|
| `mbr.editions` | Una fila por mes: `status` (`draft` / `final`), `frozen_at`, `meeting_date`, `deck_title`, `deck_url` | Saber si un mes tiene MBR, cuándo se presentó y si está congelado |
| `mbr.snapshots` | Un dataset congelado por mes (`month`, `dataset`, `rows` jsonb, `row_count`, `query_hash`, `frozen_at`) | **La versión oficial de los números de un mes congelado** |
| `mbr.section_takeaways` | Key takeaways por mes y sección (`node_key`, `summary`, `items`) | Lo que se dijo de cada sección |
| `mbr.manual_values` | Valores de Finance copiados a mano del deck (`item`, `value`, `unit`, `source`) | EBITDA, P&L del commit y otros que la base no tiene |
| `mbr.archive_pages` | Decks ya presentados, página por página, con `text` y `tsv` (búsqueda de texto) | Qué se presentó en un mes anterior a la app |
| `mbr.archive_summaries` | Resumen por mes de cada deck archivado | Contexto histórico rápido |
| `mbr.deck_nodes` | Árbol de secciones y slides (`node_key`, `parent_key`, `kind`, `title`) | Resolver un `node_key` a su slide |

Al 2026-11-24:

- **Congelado:** solo octubre 2026 (`editions.status = 'draft'`, congelado el
  2026-11-18, presentado el 2026-11-16), con 24 datasets `mbr_*` (pipeline, P&L
  de Finance, PS, delivery, headcount, hires, exits, hiring, eNPS…).
- **Archivados como deck** (`status = 'final'`, sin snapshot): 18 meses entre
  enero 2025 y septiembre 2026, con el texto de cada página en `archive_pages`.

## Reglas

- **Si un mes está congelado, el número de la MBR es el del snapshot**, no el
  que da hoy la vista viva. Las vistas se recalculan (reclasificaciones, cargas
  tardías, migración de staffing) y pueden diferir del deck. Ante "¿cuánto dio X
  en la MBR de octubre?", leer `mbr.snapshots` (`dataset` y `rows`); ante
  "¿cuánto da X hoy?", la vista.
- Para cifras que Finance carga a mano, como EBITDA, buscar el mes y el ítem
  en `mbr.manual_values`. La app las marca con una "F".
- Si el dato presentado no está en su fuente, buscar el mes en
  `mbr.archive_pages` antes de informarlo como faltante.
- Los datasets del snapshot son el resultado de las queries de la app
  (`query_hash`). La definición de cada métrica sigue siendo la de esta skill;
  si la MBR decide otra regla para el deck, gana la MBR y la diferencia está
  anotada en `mutt-mbr` (`references/diferencias-conocidas.md`).
- Tablas operativas de la app, que no son datos de análisis: `access_managers`,
  `admins`, `viewers`, `node_owners`, `node_status`, `node_overrides`,
  `comments`, `audit_log`, `ai_prompts`, `ai_runs`, `close_checks`,
  `slide_images`, `slide_text_blocks`, `schema_migrations`.

```sql
-- ¿Qué tiene congelado un mes?
SELECT e.month, e.status, e.frozen_at, e.meeting_date, count(s.dataset) AS datasets
FROM mbr.editions e
LEFT JOIN mbr.snapshots s ON s.month = e.month
GROUP BY 1, 2, 3, 4
ORDER BY 1 DESC;

-- Filas de un dataset congelado
SELECT r.*
FROM mbr.snapshots s, jsonb_array_elements(s.rows) r
WHERE s.month = date '2026-10-01' AND s.dataset = 'mbr_people_monthly';
```

## Errores frecuentes

- **Recalcular un número de una MBR congelada con la vista viva** y presentarlo
  como "el de la MBR".
- **Tratar `editions.status = 'final'` como congelado.** Verificar que exista el
  dataset del mes en `snapshots`. Un deck archivado puede figurar como `final`
  sin snapshot.
- **Escribir en `mbr` desde esta skill.** Solo `mutt-mbr`.
