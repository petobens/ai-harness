---
name: google-slides
description: >-
    Reads, inspects, edits, and builds Google Slides with gws. Use when the user
    asks to read or inspect a deck, replace or restyle slide text, add,
    duplicate, or delete slides, copy a template slide, or render slides to
    check their visual fit. Supports any deck, with Muttdata defaults for new
    presentations. Visual execution, not content strategy.
metadata:
    short-description: Read, edit, and build Google Slides with gws
    category: productivity
    requires:
        bins:
            - gws
            - curl
            - jq
            - magick
            - pass
---

# Google Slides

Use `gws` to read, inspect, edit, build, and render Google Slides. For existing
decks, preserve their design unless the user requests a restyle. For new decks,
use the user's chosen template or design; default to the Muttdata conventions
below when none is specified. Adding slides to an existing deck should follow
that deck's design, including when it is not a Muttdata deck.

The work is visual execution, not content strategy. Content — storyline, titles,
chips, bullets, template recommendations — may already be decided upstream. Do
not invent the argument; render the provided content by changing only the text
needed. When the content names a recommended template slide, treat that as a
visual hint, not a content instruction.

## Role boundaries

- These boundaries govern how you create and edit slides; plain reads and
  inspections have no such limits. When editing, you own visual execution, not
  content strategy — assume titles, chips, and bullets may already be final.
- Do not rewrite content unless necessary for visual fit. Prefer layout
  adaptation over wording changes.
- If content is too dense, preserve readability and suggest splitting the slide
  rather than shrinking typography aggressively.
- If substantial net-new content would be needed to complete a slide, say a
  content pass is needed rather than expanding the argument yourself. At most
  make minimal wording fixes for fit, grammar, truncation, or parallelism.

## Muttdata decks

These defaults apply when creating a Muttdata deck, maintaining its template
library, or creating a new deck without another specified design. They do not
restyle unrelated decks.

Default: [Muttdata Slides Library (light)](https://docs.google.com/presentation/d/12G7M0_faRN2twRY0zrVaZOpvFOvx6h_3EK5gsRvFB4M/edit).
Presentation ID: `12G7M0_faRN2twRY0zrVaZOpvFOvx6h_3EK5gsRvFB4M`.

Alternative: [original Muttdata template](https://docs.google.com/presentation/d/1_dE4_JqjIfj-aL30WJvxpV0YCgoPbJsQHOr8z1gJHCo/edit).
Presentation ID: `1_dE4_JqjIfj-aL30WJvxpV0YCgoPbJsQHOr8z1gJHCo`.

Use the default template for new decks unless the user requests the alternative
or another design; existing decks keep their current design. Preserve the
selected template's source styling. The chip-size and title-marker-image rules
below apply only to the alternative template.

- Build new Muttdata slides from the best matching template slide and preserve
  its design. Template-library expansion may use user-specified reference decks.
- Content-slide titles use DM Sans bold, 21 pt in the default template and
  24 pt in the alternative.
  These sizes assume a 720 × 405 pt slide; scale for other page sizes. Keep them
  consistent instead of shrinking individual titles to fit. Use two lines or
  adjust the layout when needed. Covers, section dividers, and hero statements
  retain their separate display hierarchy.
- Keep section chips compact and visually secondary to the title. On a
  720 × 405 pt slide, start with 8 pt text and roughly 16 pt height for one
  line or 23 pt for two; scale proportionally for other page sizes. Keep
  typography, alignment, and modest padding consistent across the deck. Check
  the longest label before applying a shared width.
- Use unbulleted card headings above regular body bullets. When adapting a
  template, remove decorative bullet circles beside those headings and reclaim
  their indentation. Preserve meaningful icons and timeline markers.
- For the light template, keep the native pill-shaped title marker that comes
  with a copied template slide, with its size and placement. Never delete and
  recreate it: the Slides API cannot set corner radius, so `createShape` with
  `ROUND_RECTANGLE` gives a much smaller default radius that looks square.
  When a slide lacks the marker, start from a template slide that already has
  one. The [copy service](#copying-a-template-slide-across-decks) copies whole
  slides, not individual elements. To repair a square marker in place, look
  for a fully rounded pill on the same slide: `duplicateObject` it, apply the
  marker's transform and outline, delete the square shape, and bring the dot
  to the front. The corner rounding scales with the shape.
  Check the corners on a zoomed render; full-slide thumbnails hide the
  difference.
- For the alternative template, preserve the original rounded title-marker
  image from the template layout. When a copied layout needs a replacement,
  reuse that asset and its placement rather than rebuilding it with
  rectangular shapes.
- Vertically center a content-slide title with its title marker; check this
  after moving a title or changing its size. Titles copied from other slides
  can carry different line or paragraph spacing, which shifts the text even
  when the box position matches. Give every title the template's paragraph
  style and check the alignment on the render of every slide. Judge each title
  against its marker, not against other slides: an offset shared by every
  slide is still misaligned.
- Center text inside boxed chips, pills, badges, and number circles
  horizontally (paragraph `alignment: CENTER`) and vertically (shape
  `contentAlignment: MIDDLE`). When the label is a separate text box layered
  over the shape, also align the box's center with the shape's center. Check
  every such label in the deck, not only the one reported, and confirm it on
  the render.
- When source or assumption notes are needed, place them just below the footer
  rule with a small readable gap. Align the visible text with the rule's left
  edge, accounting for text-box padding, and leave room above the slide edge.
  Each note should clarify that slide, such as its sources, example basis, or
  what a figure excludes. Remove footers that only repeat deck-wide date, unit,
  or status labels.

### Visual emphasis

Use these preferences when selecting Muttdata layouts or adapting their design
within the requested scope:

- Make the supplied relationship visible: contrast through paired panels,
  progression through stages, hierarchy through layers, or flow through arrows.
- Give each slide a clear focal point. Use scale, placement, and selective
  saturated color to separate the main message from supporting detail.
- Give equivalent items equal visual weight; use asymmetry when the supplied
  content warrants emphasis. Keep quantitative chart proportions accurate.
- When supplied content includes a takeaway, give it a distinct place without
  competing with the title. Do not invent one or require a takeaway bar on
  every slide.
- Review the sequence as well as individual slides. Keep recurring navigation,
  such as progress dots, consistent. When a run of dense slides needs a pause,
  suggest a section divider or statement slide rather than adding one.

## Rules

- Use the Google Slides API through `gws` for reads and edits, and the documented
  Apps Script copy service for cross-deck copies. Do not use desktop or browser
  UI automation, simulated keyboard/mouse input, or clipboard-based editing
  (including `wdotool`) unless the user explicitly requests that approach.
  If an API operation is unavailable, try an API-supported alternative and
  verify its render; otherwise report the limitation instead of switching to
  UI automation.
- Creating a presentation, copying a slide into a deck, or trashing a
  presentation requires user authorization. Use authorization already given in
  the request or conversation; ask only when the action is outside that scope.
  Normal text edits to an existing deck need no extra confirmation.
- Do not ask for task-level permission before safe local prep, such as
  inspecting a deck, building request JSON in `/tmp`, or running `--dry-run`. If
  the environment requires sandbox approval, request it as a tool permission
  only.
- Google Slides reads and writes require network access. In restricted
  sandboxes, if a `gws` command fails with a DNS, discovery, or other
  network-access error, rerun the same command with escalated tool permissions;
  do not treat it as a presentation or API-shape failure.
- When reading a deck, keep the content in agent context and return only a brief
  confirmation with the title, ID, URL, and inspected slides by default. Do not
  paste slide text, a full extraction, or a summary unless the user explicitly
  asks for one.
- Always inspect the target presentation before editing, and review every edited
  or created slide for visual fit before reporting done.
- Make the smallest safe change that achieves the goal, and preserve consistency
  across the whole deck.
- The first delivered version of each slide must already be visually clean — no
  known overflow, clipping, excessive line breaks, or poor fit left for a later
  round.
- Accept Slides URLs or IDs; always pass the bare presentation ID (the segment
  after `/presentation/d/`) to `gws`.
- Use `gws schema slides.presentations.METHOD` or `gws slides --help` when unsure
  about params or request bodies.
- Report final title, ID, URL, and operations performed. Identify substantive
  changes by slide number; include before/after values when meaningful figures
  change.

## Files (create, find, copy, rename, trash)

Use the `google-drive` skill for these. A presentation's mimeType is
`application/vnd.google-apps.presentation`; pass it when creating, and confirm
the target matches it before copy, rename, or trash. (Note: "copy" here means
copying a whole presentation file in Drive, a different operation from copying
a single template slide between decks (see _Copying a template slide across
decks_).)

```bash
# Create a blank presentation
gws drive files create \
    --params '{"fields":"id,name,webViewLink","supportsAllDrives":true}' \
    --json '{"name":"Presentation title","mimeType":"application/vnd.google-apps.presentation","parents":["root"]}'
```

## Reading and inspecting

Reading and inspecting are different intents. Read when you need the deck's
content — to show it or answer a question about it. Inspect when you are preparing
an edit and need element `objectId`s, placeholder types, text run indices,
geometry, and styling. Both save the response to `/tmp` first, then parse the
local JSON, which avoids losing the read to terminal output truncation or a
transient network error, and verify it is a presentation payload, not an API
error object:

```bash
jq -e '(has("error") | not) and (.slides | type == "array")' /tmp/slides-read.json
```

If it contains an `error` with DNS, discovery, connection, or temporary lookup
wording, rerun the same `gws` command with escalated network permissions. Do not
pipe a failed response into `jq` as if it were a deck.

### Reading content

For a read, fetch the full payload — omit the `fields` mask so nothing is left
out, including text inside grouped elements and table cells:

```bash
gws slides presentations get \
    --params '{"presentationId":"PRES_ID"}' \
    2> /dev/null > /tmp/slides-read.json
```

Use the compact slide index for a read confirmation; extract full slide text only
when the user explicitly asks. The extractor recurses through grouped children and
table cells:

```bash
jq -r '
  def texts:
    [
      .shape?.text?.textElements[]?.textRun?.content,
      (.elementGroup?.children[]? | texts),
      .table?.tableRows[]?.tableCells[]?.text?.textElements[]?.textRun?.content
    ] | flatten | map(select(. != null));

  "TITLE\t" + (.title // ""),
  (.slides | to_entries[] |
    ["SLIDE", (.key + 1 | tostring), .value.objectId,
      ([.value.pageElements[]? | texts[]]
       | map(gsub("\u000b"; " ")
       | gsub("\n"; " ")
       | gsub("  +"; " ")
       | gsub("^ +| +$"; ""))
       | map(select(length > 0))
       | .[0:4]
       | join(" | "))
    ] | @tsv)
' /tmp/slides-read.json
```

Text baked into images, charts, or other raster assets is not API-native; render
a thumbnail (see _Verifying_) and inspect visually when that content matters.

### Inspecting for edits

For edit prep, add a field mask to surface the `objectId`s, placeholder types, run
indices, geometry, and styling you need while keeping the response manageable; it
also reaches text inside grouped elements and table cells:

```bash
fields="title,pageSize,slides(objectId,\
slideProperties.layoutObjectId,pageElements(objectId,size,transform,\
shape(shapeType,placeholder,text(textElements(startIndex,endIndex,\
textRun(content,style),paragraphMarker(bullet,style)))),\
elementGroup(children(objectId,size,transform,\
shape(shapeType,placeholder,text(textElements(startIndex,endIndex,\
textRun(content,style),paragraphMarker(bullet,style)))),image,\
table(tableRows(tableCells(text(textElements(startIndex,endIndex,\
textRun(content,style),paragraphMarker(bullet,style)))))))),image,\
table(tableRows(tableCells(text(textElements(startIndex,endIndex,\
textRun(content,style),paragraphMarker(bullet,style)))))))))"
params="$(jq -nc \
    --arg fields "$fields" \
    '{presentationId:"PRES_ID",fields:$fields}')"
gws slides presentations get \
    --params "$params" \
    2> /dev/null > /tmp/slides-read.json
```

From the output, note for each shape you intend to edit: its `objectId`, the
`placeholder.type` (e.g. `TITLE`, `SUBTITLE`, `BODY`), the text run
`startIndex`/`endIndex` (zero-based, end exclusive — these are the ranges you
target for styling), and its position/size. Element order is z-order.

For layout checks, use the element's transformed bounds, not raw `size`: Slides
may normalize dimensions and store the visible scale in `transform`. Compose
parent transforms for grouped elements and account for the declared units.

When post-processing this output programmatically, account for two quirks:
`startIndex` is omitted entirely when it is `0` (read it as `.get("startIndex",
0)`, never index directly), and `gws` prints a `Using keyring backend` banner to
stderr. Pipe with `2>/dev/null` when feeding stdout to a JSON parser; never
`2>&1`, which merges that banner into the JSON and breaks the parse.

## Editing an existing deck

Text and styling changes on slides already in the deck. Creating new slides is
template-first and covered below.

### Text and style edits

Every edit below is one `gws slides presentations batchUpdate` call (requests
apply atomically; one invalid request rolls back the whole batch). Preview
requests with `--dry-run`; it does not replace API read-back or visual
verification. For non-trivial JSON, write
`/tmp/slides.json` and pass `--json "$(cat /tmp/slides.json)"`.

```bash
gws slides presentations batchUpdate --dry-run \
    --params '{"presentationId":"PRES_ID"}' \
    --json "$(cat /tmp/slides.json)"
```

**Replace text (the common case).** `replaceAllText` is the simplest way to
swap template placeholder text. Scope it to one slide with `pageObjectIds`.

```json
{
    "requests": [
        {
            "replaceAllText": {
                "containsText": {
                    "text": "{{TITLE}}",
                    "matchCase": true
                },
                "replaceText": "Q3 Revenue",
                "pageObjectIds": [
                    "SLIDE_OBJECT_ID"
                ]
            }
        }
    ]
}
```

**Replace a uniformly styled shape's text.** Read its text-run and paragraph
styles, then delete all text, insert the replacement, and reapply those styles.
For mixed formatting, preserve each run's emphasis and paragraph/bullet structure;
applying the first run's style to the whole shape flattens the original design.
Map emphasis to complete words in the replacement, not proportional character
offsets that can split words across styles. The example below uses uniform text:

```json
{
    "requests": [
        {
            "deleteText": {
                "objectId": "SHAPE_ID",
                "textRange": {
                    "type": "ALL"
                }
            }
        },
        {
            "insertText": {
                "objectId": "SHAPE_ID",
                "insertionIndex": 0,
                "text": "New copy"
            }
        },
        {
            "updateTextStyle": {
                "objectId": "SHAPE_ID",
                "textRange": {
                    "type": "ALL"
                },
                "style": {
                    "bold": true,
                    "fontSize": {
                        "magnitude": 18,
                        "unit": "PT"
                    }
                },
                "fields": "bold,fontSize"
            }
        }
    ]
}
```

**Restyle existing text** over an explicit range (indices from inspect; omit the
range or use `{"type":"ALL"}` for the whole shape):

```json
{
    "requests": [
        {
            "updateTextStyle": {
                "objectId": "SHAPE_ID",
                "textRange": {
                    "type": "FIXED_RANGE",
                    "startIndex": 0,
                    "endIndex": 12
                },
                "style": {
                    "bold": true,
                    "foregroundColor": {
                        "opaqueColor": {
                            "rgbColor": {
                                "red": 0.0,
                                "green": 0.06,
                                "blue": 1.0
                            }
                        }
                    }
                },
                "fields": "bold,foregroundColor"
            }
        }
    ]
}
```

Supported style fields mirror the Slides API: `bold`, `italic`, `underline`,
`strikethrough`, `smallCaps`, `foregroundColor` (RGB floats `0..1`), `fontFamily`,
`fontSize` (`{magnitude, unit:"PT"}`), and `link` (`{url}`). Always set `fields`
to exactly the keys you changed.

**Slide-level operations** (each a single request in a `batchUpdate`):

- Create a blank slide: `createSlide` with optional `insertionIndex` (zero-based)
  and `slideLayoutReference.predefinedLayout`. Prefer copying a template slide
  over `createSlide`.
- Duplicate a slide: `duplicateObject` with `{objectId:"SLIDE_ID"}`; reposition
  the copy with a follow-up `updateSlidesPosition`
  (`{slideObjectIds:["NEW_ID"],insertionIndex:N}`).
- Delete a slide: `deleteObject` with `{objectId:"SLIDE_ID"}`.

For anything the above do not cover — shapes, images, tables, geometry,
recoloring — build the requests directly against the Slides `batchUpdate` API.
To add another item like an existing bullet or card, use `duplicateObject` with
an `objectIds` map, then move the copy and replace its text.

**Batch pitfalls.** Requests in a batch run in order against the changing deck,
but indices and transforms you computed come from your earlier read:

- Send one combined `updatePageElementTransform` per element. A later absolute
  transform built from the original read silently undoes an earlier move.
- For a `RELATIVE` move that aligns one element with another, compute
  `translateX` as target minus current (for example, pill center minus label
  center). The reverse sign moves the element further away.
- An `ABSOLUTE` transform also replaces the scale. Text boxes often store their
  size as a fixed base times `scaleX`/`scaleY`, so moving one with `scaleX: 1`
  shrinks it. Copy the current scale from your read, or use a `RELATIVE` move.
- Do not mix `replaceAllText` with index-based edits (`deleteText` ranges,
  `insertText` indices) on the same shape in one batch; the replacement shifts
  the indices. Re-read between the two batches.
- `replaceAllText` matches its text anywhere in scope, including inside longer
  strings, so a short find such as `15%` also rewrites body copy. Use a find
  string that is unique within `pageObjectIds` and check each reply's
  `occurrencesChanged`. An unexpected count means a collision; 0 usually means
  someone edited the text after your read, so re-read before retrying.
- `gws` passes `--json` as one argument, which fails above about 128 KB
  ("Argument list too long"). Split large request lists into several batches.

**Table pitfalls.**

- A row cannot shrink below its text plus the template's fixed cell padding
  (about 350,000 EMU per row at 11 pt); a smaller `minRowHeight` is ignored.
  Before adding rows or a second header row, check that the table still clears
  the caption and footer. If not, move the table up or shorten the caption
  rather than shrinking type.
- `mergeTableCells` appends the text of every merged cell to the upper-left
  cell, and inserted rows and columns copy the reference row's or column's
  fill and emphasis. Clear old text before merging, insert new text after, and
  reset fills and bold on inserted cells.
- `tableCells` omits cells hidden by a merge, so a cell's position in that list
  is not its column. Address `cellLocation` with each cell's
  `location.rowIndex` and `location.columnIndex`; merged cells also carry
  `rowSpan` and `columnSpan`. `deleteText` with `type: ALL` on an empty cell
  fails and rejects the whole batch; skip the delete for empty cells.

### Rendering a slide outline

When the input includes an internal plan, slide-number labels, or HTML comments,
use them to guide construction without rendering them as slide copy. Preserve
content hierarchy when mapping claims and supporting text into lists or cards.
A Markdown table can supply a comparison, timeline, or chart; follow any visual
specification and preserve its relationships and source notes. Render chart
input data as the chart, without duplicating the input table unless requested.

### Text replacement and fitting

- For newly generated decks, use titles and optional chips instead of subtitles,
  unless the user requests subtitles. Remove unused subtitle placeholders from
  copied layouts. In the default template, the DM Mono 10.5 pt `>` line below
  the title is a subtitle placeholder, not a chip. Remove it unless subtitles
  are explicitly requested.
- When a title takes fewer lines or a subtitle is removed, rebalance the body.
  Compare the visible gap below the title with the space above the footer; move
  the complete content group, including cards, labels, text, icons, and arrows.
  Check layout-inherited elements too. Before changing a shared layout or
  master, identify every slide it affects; include those slides in visual
  verification afterward.
- Change text content but preserve formatting. Take particular care not to flip
  bold to regular or regular to bold, and preserve font family, size, color,
  emphasis, alignment, and text-box structure unless the user requests a restyle
  or a small change is required for fit.
- When reusing a duplicated table or card for different content, reset emphasis
  that belonged to the source content, such as a bold, filled total row that
  now holds an ordinary row.
- A `**Chip:**` field is a short context label (e.g. "Overall Outlook"),
  not a subtitle or second title. Keep it to one to three words; it classifies
  the slide rather than extending the title's argument.
  Render it in an existing chip/badge/pill/tag element. If the selected layout
  has none, choose a suitable layout with one; never repurpose the `>` subtitle
  line as a chip. Preserve the element's styling and position. When creating or
  restyling slides using the alternative template, apply the compact-chip
  defaults above.
- Treat each text box or shape as a hard bounding box: text must fit fully inside
  without overflow, clipping, or collision. Use the template's original text as
  the practical maximum density, unless the user asks for denser slides. Then
  add only facts already in the deck (speaker notes or other slides), keep body
  text at or above the template's size, enlarge boxes where space allows, and
  render to confirm the fit.
- Let the container wrap text naturally. Do not add manual line breaks, paragraph
  breaks, or blank lines to force wrapping unless they are already in the
  template. Preserve the original paragraph structure when possible.
- If replacement text overflows, first remove unnecessary manual breaks or excess
  paragraph spacing. If it still does not fit, prefer a better template slide or
  split the content rather than forcing denser copy or shrinking type.
- When highlighting values in a comparison table, fit the highlight to the value
  and preserve consistent alignment across the whole grid, including unhighlighted
  cells. Check both text centering within the highlight and alignment with peers.
- For content-only edits, adjust geometry to fix overflow, overlap, clipping, or
  unbalanced space. Broader design changes should follow the user's request.
- Before finishing, review every edited text box for overflow, clipped text,
  empty lines, unnatural wrapping, and over-dense copy.

### Maintaining the template library

When the user explicitly asks to expand or clean the template deck, source slides
may come from their specified reference decks. Select a small set of broadly
reusable layouts that add a distinct structure to the library. Skip specialized
business examples and near-duplicates rather than importing every source variant.
Copy selected slides natively and place additions in the matching section.

Give each slide a concise, descriptive title that explains its layout or purpose,
such as "Waterfall With Driver Annotations". By default, use lorem ipsum for body
text, bullets, card headings, subtitles, and captions. Do not retain the source's
argument or substitute new business advice. Preserve numbering and generic
functional labels where needed to understand a chart or diagram. Use consistent
dummy values for metrics, keeping chart proportions and calculations coherent.

Replace complete text fields or paragraphs, not substrings inside words. Inspect
grouped text, table cells, speaker notes, links, and labels baked into images for
source content. Clear or neutralize source-specific content on the added slides,
preserving brand assets and reusable icons. Leave speaker notes empty on library
slides.

Imported slides often keep the source deck's chrome. Match it to an existing
library slide: title-marker size, outline weight, and position; the title's
alignment with the marker; and the `>` subtitle line's font, size, and position.
Compare both slides on a zoomed render, since text-box padding differs between
sources even when the box coordinates match.

## Creating slides (template-first)

- Choose the source design using the scope rules above. Prefer a suitable slide
  in the target deck or selected template; copy the best structural match (see
  _Copying a template slide across decks_) and adapt its content.
- Preserve native elements when copying a layout. Build a new layout when the
  requested design has no suitable source or copying is unavailable.
- Treat the copied slide as the source of truth for layout, spacing, typography,
  shapes, containers, alignment, emphasis, and footer behavior.
- In layout libraries, use structural slide titles as selection signals rather
  than content to reproduce.
- If an existing target slide is a poor fit, prefer replacing it with a copied
  template slide rather than redesigning it by hand.
- Preserve the source styling unless the user requests a design change or an
  adjustment is needed to prevent a layout defect.

### Template slide selection

Before adding a slide, review the selected source deck and pick the slide whose
structure best matches the content. Match by layout, not superficial text
similarity. Common structures: title, section divider, slide with a top-right
chip/badge, single statement, 2-column comparison, 3-column framework, card grid,
timeline, quote/highlight, image + text, metrics/KPI, process/flow.

Prefer the template slide whose number of text fields, grouping, hierarchy, chip
placement, and density most closely match the target content.

Selection priority:

1. Exact match on a recommended template slide title, when available and
   structurally sound.
2. Best structural fit for the content.
3. Preservation of visual quality and readability.
4. Recommended slide number, when provided.
5. Variety across the deck.
6. Minimal editing effort.

Variety guardrail: maximize template variety across the deck while preserving
coherence, but never choose a worse-fitting slide just for variety. When several
are equally suitable, prefer one not yet used (or used less) in the deck. Reuse
the exact same template slide only when it is clearly the best fit or when
consistency across a repeated sequence is desirable. When in doubt, choose the
more restrained option and stay as close to the original template as possible.

When the user asks for layout variety, list the source layout of every slide in
the deck, including slides you did not edit, before claiming that no layout
repeats.

### Replacing a slide with a different layout

To change an existing slide's layout, copy the new template slide (it is
appended), fill it, then:

1. Copy the old slide's speaker notes into the new slide's notes shape
   (`slideProperties.notesPage.notesProperties.speakerNotesObjectId`).
2. In one batch, `updateSlidesPosition` the new slide into the old slide's index
   and `deleteObject` the old slide.
3. Re-read the deck, confirm the slide count, and renumber any "NN / total" page
   footers on every slide whose position changed.
4. Render the new slide.

### Copying a template slide across decks

The Slides API cannot copy a slide between presentations while preserving its
design, so this goes through the Muttdata Apps Script web app. Its deployed
source is [copy-slides-webapp.gs](scripts/copy-slides-webapp.gs); edit that
copy and redeploy when the web app changes. Prefer a source slide `objectId`
(from inspecting the template deck); `sourceSlideIndex` (1-based) is the
fallback. `insertionIndex` sets the destination position (1-based, unlike the
Slides API); omit to append.

```bash
url="$(pass show gcloud/appscript/copy-slides/webapp-url)"
secret="$(pass show gcloud/appscript/copy-slides/webapp-secret)"
jq -nc \
    --arg secret "$secret" \
    --arg src SOURCE_PRES_ID \
    --arg dst DEST_PRES_ID \
    --arg slide SOURCE_SLIDE_OBJECT_ID \
    '{secret:$secret, sourcePresentationId:$src, destinationPresentationId:$dst, sourceSlideObjectId:$slide}' |
    curl -sSL -H 'Content-Type: application/json' -d @- "$url"
```

A success response is `{"ok":true,"newSlideObjectId":"..."}`; failure is
`{"ok":false,"error":"..."}` or an HTTP status ≥ 400. After copying, inspect the
new slide and replace only the text content needed.

Run the command as written. Adding `-X POST` makes `curl -L` re-send a POST to
the redirect, which returns a Drive "file not found" HTML page even when the
copy succeeded. On any unexpected response, check the destination's slide count
before retrying, so a retry does not create a duplicate slide.

## Verifying

Before a final readiness verdict, re-read the live deck, especially when another
session may be editing it. Preserve concurrent changes and verify their effect
on the reviewed content. Render newly changed slides whose visual fit has not
been checked; do not repeat unchanged renders solely for this read-back.

The deck JSON cannot reveal whether text overflows its box, collides, or wraps
badly — only a render can. For each slide you created or edited, render it and
look at the result before reporting done:

```bash
# Returns a PNG URL for one rendered slide
url="$(gws slides presentations pages getThumbnail \
    --params '{
        "presentationId": "PRES_ID",
        "pageObjectId": "SLIDE_OBJECT_ID",
        "thumbnailProperties.thumbnailSize": "LARGE"
    }' \
    2> /dev/null | python3 -c \
    'import json,sys; print(json.load(sys.stdin)["contentUrl"])')"
curl -sSL "$url" -o /tmp/slide.png
```

Then open `/tmp/slide.png` with an image-viewing tool and inspect it for overflow,
clipping, collisions, awkward wrapping, contrast, and vertical balance between
the title, body, and footer. Fix any defect and re-render before finishing.

`getThumbnail` is an expensive read request for quota, so use it as a final
visual check per created or edited slide, not after every intermediate edit.
Structured read-back (text runs, indices, styles) stays the right tool for
verifying content and styling; the render is specifically for visual fit.

Each render takes several seconds, so a whole deck rendered one slide at a time
can exceed a command timeout. For many slides, render a few in parallel into a
fresh directory and stack them into contact sheets for review:

```bash
out="$(mktemp -d)"
jq -r '.slides | to_entries[] | "\(.key + 1) \(.value.objectId)"' \
    /tmp/slides-read.json |
    xargs -P 6 -L 1 sh -c '
        url=$(gws slides presentations pages getThumbnail \
            --params "{\"presentationId\":\"PRES_ID\",\"pageObjectId\":\"$1\"}" \
            2> /dev/null | jq -r .contentUrl)
        curl -sSL "$url" -o "$(printf "%s/slide_%02d.png" "'"$out"'" "$0")"'
# One sheet per group of about six slides; repeat for later groups
magick "$out"/slide_0[1-6].png -resize 50% -append "$out/sheet_1.png"
```

Finish the render and review before reporting. Do not hand off with a render
still running in the background, and do not run two render jobs that write the
same files.

## What to avoid

- Rebuilding a suitable native source slide without a reason.
- Inferring a design from screenshots when native source elements are available.
- Imposing Muttdata styling on a deck with another specified design.
- Reformatting copied slides unnecessarily, or carelessly changing bolding,
  emphasis, shape geometry, or layout rhythm.
- Overlapping text, icons, or shapes; text overflow, clipping, truncated
  paragraphs, hidden lines, or body copy spilling outside its container.
- Adding unnecessary line breaks, blank lines, or manual wraps that make text
  taller than needed.
- Exceeding the text capacity suggested by the template's original content.
- Broken geometry or misalignment introduced during text replacement.
- Leaving any slide with unresolved overlap, overflow, clipping, or accidental
  formatting drift.
