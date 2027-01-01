# Take-off: suggested UI design improvements

**Date:** 2026-12-30. **Reviewed:** the Take-off web app at `194dd07`.

**Audience assumed:** people who use Take-off regularly and know what it does, but aren't experts in it.
They don't need a tutorial each time. They do need to recognise controls without remembering what they
mean, to recover from slips, and to trust the numbers. **Touch tablets are an important target**, so every
feature must work without a mouse, hovering or a keyboard (decision 1).

## 1. Summary

The foundations are good: four clear pages, labelled tool icons, a calm palette, and a start on shared
design tokens. The main weaknesses are:

1. **It is easy to lose work.** Clear Draft deletes the whole project, and Clear Legend deletes every kind
   of markup on the drawing. Neither asks first, and there is no undo.
2. **Guidance is in the wrong place.** The hint for the current tool is below the drawing, usually off
   screen, while a flashing red banner covers the top of the page and moves the drawing.
3. **Some labels mislead.** "Save PDF" on the Quote page saves the marked-up drawing, not the quote. The
   button marked "100%" means "fixed price". "Not configured" appears on items that can't be configured.
4. **Marks are hard to see.** Yellow count marks have a contrast of 1.2:1 against white paper.
5. **The pages look as if they came from different apps.** There are three greens and three blues for
   buttons, several dialog designs, and emoji mixed with drawn icons.

**If only five things are done**, do these: [A1](#a1-protect-against-losing-work),
[A2](#a2-put-guidance-where-the-user-is-looking), [A3](#a3-make-marks-visible),
[A4](#a4-make-the-scale-hard-to-get-wrong) and [C1](#c1-say-what-each-control-does).

## 2. How this was reviewed

- I read the source of every page, the main shared components and `docs/requirements.md`.
- I ran a production build in headless Chromium at 1440×900, 1280×720 and 1024×768, with a
  **mocked back end**, an invented three-page A3 drawing and sample prices.
- Contrast ratios were calculated from the colours in the code, using the WCAG 2.2 formula.

**Limits.** No users were observed, so priorities are judgement based on established principles. The
sample drawing is much simpler than a real one: on a dense drawing, mark visibility and label clutter will
be worse than described. The sign-in page, real touch devices and screen readers weren't tested. The
catalogue price picker was reviewed from code only. The test browser used a substitute for Segoe UI, so
exact text widths will differ.

**Marking.** *Impact*: High, Medium or Low, for the user. *Size*: S (one component, mostly wording or
style), M (several components or new behaviour), L (a new pattern or structure). "Seen" means observed in
the running app; "code" means read in the source only.

## 3. Priorities

| # | Improvement | Impact | Size |
|---|---|---|---|
| [A1](#a1-protect-against-losing-work) | Confirm or undo every destructive action | High | S to confirm, L for undo |
| [A2](#a2-put-guidance-where-the-user-is-looking) | One fixed hint bar; remove the flashing banner | High | S |
| [A3](#a3-make-marks-visible) | Stronger count marks and matching colours | High | S–M |
| [A4](#a4-make-the-scale-hard-to-get-wrong) | Make an unchecked scale obvious | High | S–M |
| [C1](#c1-say-what-each-control-does) | Correct misleading labels on the Quote page | High | S |
| [A5](#a5-fix-the-tool-tooltips) | Fix the clipped tooltips | Medium | S |
| [A6](#a6-make-moving-around-the-drawing-easier) | Fit to page, wheel zoom and panning | High | M |
| [A7](#a7-rework-the-toolbar-and-project-row) | Regroup the toolbar and project row | Medium | M |
| [A8](#a8-tidy-the-sidebar) | Tidy the sidebar and make its actions discoverable | Medium | M |
| [B1](#b1-give-the-first-screen-a-purpose) | A useful empty state | Medium | S |
| [C2](#c2-simplify-the-cost-table) | Fewer columns and less noise in the cost table | High | M |
| [C3](#c3-give-the-table-more-room) | More room for the table | Medium | M |
| [C4](#c4-let-removed-rows-be-restored) | Restore removed rows | High | S–M |
| [C5](#c5-make-the-quote-something-you-can-send) | A real quote export | High | L |
| [D1](#d1-one-set-of-colours-buttons-and-dialogs) | One set of colours, buttons and dialogs | Medium | M |
| [D2](#d2-meet-contrast-and-size-minimums) | Meet contrast and target-size minimums | High | S |
| [E1](#e1-annotations), [E2](#e2-specification) | Annotations and Specification pages | Medium | S–M |

## 4. Take-off workspace

### A1. Protect against losing work

**Seen.** Each action below was clicked in the running app:

| Action | What it removed | Asked first? |
|---|---|---|
| ✕ on a measurement or area category | The category and its items | **Yes** |
| ✕ on a legend item | The item and its 6 count marks | No |
| Clear page | All count marks on the page | No |
| Clear Legend | Legend items, marks, **room annotations, measurements and areas** | No |
| Clear Draft | The whole project, on the server too | No |

The protection is the wrong way round: the smallest deletion asks, and the largest doesn't. The Erase tool
also acts at once, and a stray click in Count mode adds a mark. There is no undo anywhere (code).

**Suggested**

- **Now:** confirm Clear Draft, Clear Legend, Clear page and removing an item that has marks. State what
  will go, and name the button after the action: "Delete 13 marks, 1 room, 1 measurement and 1 area?"
  with **Delete** and **Cancel**, not OK.
- **Next:** add **Undo** and **Redo** (toolbar buttons, Ctrl+Z and Ctrl+Shift+Z) for marks, rooms,
  measurements, areas and legend items. Counting is fast and repetitive, so undo helps more than prompts.
  Then drop the prompts for anything undo covers, and show "6 marks removed. **Undo**" instead.
- **Rename the actions by what they do.** "Clear Legend" → "Clear all markup on this page". "Clear page"
  → "Clear count marks". "Clear Draft" → "Delete project".
- Move Clear Draft out of the row with Save and Download PDF, into a project menu ([A7](#a7-rework-the-toolbar-and-project-row)).

> Stage 22 of the development plan changes Clear Draft to delete only the markup and Quote. Choose its new
> label then: "Clear markup and quote" would be accurate. The confirmation is worth adding now.

*Principles: error prevention; user control and freedom.*

### A2. Put guidance where the user is looking

**Seen**

- The hint for the current tool sits *under* the drawing, inside the scrolling area. With an A3 page at
  100%, it was at 1,048 px in a 900 px window. The buttons beside it (**Done — Scan Legend**,
  **Finish area**, **Cancel**) are off screen too. Larger sheets make it worse.
- Because the real hint can't be seen, a second one is shown: 20 px red text, flashing on and off every
  second. It pushes the drawing down by about 79 px, and the drawing jumps back at the first click, just as
  the user is aiming. While it is "off" there is simply an unexplained blank band.
- In Legend mode there are up to four sets of instructions at once: banner, sidebar panel, empty message
  and hint. They use different words for the same thing ("legend region", "box", "split line").

**Suggested**

- Replace all of these with **one contextual bar fixed to the bottom of the drawing area**, always visible
  and always the same height. Put the current step on the left and its buttons on the right:

  > **Legend, step 2 of 3.** Drag the dividing line between the symbols and their names. `[Remove box] [Scan legend]`

- Remove the red banner and its animation. Red should mean an error.
- Say what is selected, not just what to do: "Counting **Double socket**: 6 on this page. Click a symbol
  to add one."
- If nothing is selected in Count mode, a click does nothing and gives no reason (code). Say "Choose an
  item in the list first" and highlight the list.
- Allow the bar to be reduced to one short line, for people who know the steps.

*Principles: visibility of system status; recognition rather than recall.*

### A3. Make marks visible

**Seen**

- Count marks are filled at 20% opacity with a 2-unit outline, which is half a pixel wide at 100% zoom.
  Yellow, the *first* colour given out, has 1.2:1 contrast on white. WCAG asks for 3:1 for graphics.
- There are only eight colours, repeated from the ninth item onwards (code). Legends often have more.
- Marks carry nothing but colour, so users with colour-blindness can't tell some items apart.
- **A measurement's colour in the sidebar isn't its colour on the drawing.** "Cable tray" has a pink dot in
  the list but a red line on the page: the list uses its own palette and ignores the chosen colour.
- Rooms, unfinished shapes, the first measurement colour and the overview frame are all red.

**Suggested**

- Use darker colours, a solid outline about 2 px wide on screen at any zoom, a thin white halo so marks
  stand out from line-work, and a fill of about 35%.
- When an item is selected, emphasise its marks and fade the rest. This makes missed symbols easy to spot.
- Offer a short code or number inside the mark (for example "DS") when zoomed in, so that colour isn't the
  only cue.
- Use the measurement's own colour in the sidebar and in the dialog's list of existing labels.
- Keep one neutral colour (slate blue, for example) for rooms and unfinished shapes.
- Add show/hide controls for counts, rooms, measurements and areas. A finished page is crowded.

### A4. Make the scale hard to get wrong

The scale decides every length and area, and so the price. Every drawing starts at 1:20, but nothing says
that this is a default nobody has checked. It is a small dropdown between the page size and the zoom.

**Suggested**

- Show an unchecked scale as a warning beside the control: "Scale 1:20, **not checked**". Clear it when the
  user chooses a scale or confirms the one shown.
- The first time Measure or Area is used on a drawing, ask for the scale in the contextual bar.
- Add **Set scale from a known length**: click two points, type the real distance. This also handles
  PDFs that were resized, and scales that aren't in the list.
- Put the common scales (1:20, 1:50, 1:100, 1:200) at the top of the list of 21.
- Show the scale beside lengths and areas in the Area dialog, as the Measure dialog already does.

> A known bug (B5 in `spa-requirements-update.md`) gives a new PDF the previous drawing's scale. Fix it with
> this change: together they make wrong quantities both likely and hard to notice.

### A5. Fix the tool tooltips

**Seen.** The toolbar hides anything that overflows its height, so the Annotate tooltip loses its first and
last lines. It also covers the next four tools. The Erase tool uses the browser's own tooltip instead, and
none of the custom tooltips appear on keyboard focus.

**Suggested**

- Show tooltips below the tile and outside the clipped area, on hover and on focus.
- Shorten them to a name, a shortcut and one line: "**Rooms (R)**: outline a room to list what's in it".
- Tablets have no hover, so nothing essential may be only in a tooltip.
- Move the longer explanation to the contextual bar.
- Say why a tool is disabled: "Count: scan the legend or add an item first".

### A6. Make moving around the drawing easier

Zoom is by buttons only, in steps of 25% between 50% and 400%. There is no wheel or pinch zoom, no drag to
pan, and no fit to page (code). At 50%, an A1 sheet is still about 1,190 × 840 px, larger than the 932 × 549 px
drawing area on a 1280×720 laptop, so **a whole A1 sheet can't be seen at once**. The page is centred at
100% on opening, which often shows neither a whole room nor the legend.

**Suggested**

- Open each drawing with **Fit to page**, and offer Fit page, Fit width and 100% in a zoom menu. "Reset"
  doesn't say what it resets.
- Ctrl+wheel to zoom about the pointer; Space+drag or middle-button drag to pan.
- On touch, pinch to zoom and drag with two fingers to pan, without adding marks or points by accident.
- Lower the minimum zoom to whatever fits the page.
- Put the overview in a corner that doesn't start on top of the legend. In the test it covered the
  legend, the legend box and the Scan Legend button, all in the first step of the workflow. Bottom right is
  safer, with a collapse button. Its header says only "Move"; call it "Overview".

*Users of drawing, map and PDF tools expect all of these (consistency with other software).*

### A7. Rework the toolbar and project row

**Seen**

- Project, file, page and view actions are mixed together across two rows. The project name comes after
  three buttons.
- Upload PDF is the first and most prominent control even when a drawing is open, when using it means
  discarding the project.
- Work is saved automatically two seconds after a change, but only the Save button shows a status, and only
  briefly. Users can't tell that they needn't save.
- Page tabs and their rename buttons are about 22 px high. With 20 pages (the server's limit) they
  would take many rows and squeeze out the project name.

**Suggested layout**

```text
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│ Take-off   Ground floor electrical ▾   ✓ Saved          Drawing  Quote  Rooms  Spec   Account ▾ │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ Legend  Count  Rooms  Measure  Area │ Erase │ ↶ ↷           Scale 1:50 ▾ │ − 75% ▾ + │ Export ▾ │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ ‹ Page 1: Ground floor │ Page 2: First floor │ Page 3 ›                                         │
├──────────────────────┬────────────────────────────────────────────────────────────────────────┤
│ COUNT ITEMS     + Add│                                                                        │
│ ● Double socket    6 │                              drawing                                   │
│ ● Downlight        5 │                                                                        │
│ LENGTHS              │                                                                        │
│ ● Cable tray  3.25 m │                                                           ┌──────────┐ │
│ AREAS                │                                                           │ Overview │ │
│ ● Floor tiling 3.78m²│                                                           └──────────┘ │
│                      ├────────────────────────────────────────────────────────────────────────┤
│                      │ Counting Double socket: 6 on this page. Click a symbol to add one.     │
└──────────────────────┴────────────────────────────────────────────────────────────────────────┘
```

- **Project menu** beside the name, on every page: rename, replace drawing, delete. This is also where
  Stage 22's project list would fit, so it's worth designing the two together.
- **Lasting save status** ("Saving…", "Saved", "Couldn't save. Try again") in place of the Save button. Keep
  Ctrl+S. Until Stage 21 is complete, say "Saved in this browser", because markup isn't on the server yet.
- **Export menu**: marked-up PDF and counts CSV together. They are now in different places.
- **Pages**: one scrolling row, with a menu of all pages when there are many. Show which pages have work on them.
- **Page size** is reference information. Move it to the page tab's tooltip or the scale menu.

### A8. Tidy the sidebar

**Seen**

- A red-outlined ✕ beside every row makes deletion the loudest thing in the list.
- Renaming needs a double-click, or F2 on legend items. The only clue is a tooltip, and touch users get none.
- Escape cancels a rename in Legend Items, but **saves it** in Measurements and Areas (code).
- One item stays highlighted in each of the three lists, so three rows can look active at once.
- "Legend region" is a 24 px heading, larger than the page's other headings.
- Counts, which are the point of the page, are 11 px pale grey (contrast 2.9:1).

**Suggested**

- Show counts at normal size in dark text, right-aligned, without brackets. Add a total for each section.
- Show rename and delete buttons on hover, focus and selection. On touch, show a "⋯" menu on every row, always visible.
- Highlight only the item that the current tool will use.
- Use the same row, and the same keys (Enter saves, Escape cancels), in all three lists.
- Rename "Legend Items" to "Count items". Items can be added by hand, and need no legend.
- Add number keys 1–9 to choose an item, and a filter box once there are more than about 12.
- Let the sidebar collapse. At 1024 px wide it takes 35% of the window.

## 5. Starting and waiting

### B1. Give the first screen a purpose

**Seen.** With nothing loaded, the drawing area is blank apart from "Upload a PDF to begin." in small text at
the top left. Beside it, the sidebar gives instructions for a legend that doesn't exist yet, and fifteen
controls are greyed out.

**Suggested**

- Centre a drop area: "Drop a drawing PDF here, or **Choose file**", with the limits (up to 20 MB and 20
  pages). Accept a file dropped anywhere on the page.
- Under it, show the workflow as three short steps: *Scan the legend → Count and measure → Price the quote*.
- Hide the legend instructions until there is a drawing.

### B2. Show honest progress

**Seen.** While a drawing is prepared, the page shows a spinning cartoon worker's head and flashing 30 px text,
or "Get ready to work!". The tools are enabled but do nothing useful, the page size says "Custom",
and an empty overview frame is shown.

**Suggested**

- Use a quiet spinner and steps: "Uploading… → Preparing pages… → Ready". Add "You can work on the quote
  while you wait", which is true, because uploads carry on across pages.
- Say what to expect if it takes more than about ten seconds.
- Disable the tools, scale and zoom until the page is shown (known issues 1.1 and B6).

### B3. Correct the offline messages

The "✓ Offline ready" badge and the banner's "will sync when reconnected" both promise something the app
doesn't do at present. Remove the badge until Stage 26, and change the banner to "You're offline. Changes are
kept in this browser."

## 6. Quote page

### C1. Say what each control does

| Now | Problem | Suggested |
|---|---|---|
| **Save PDF** | Saves the marked-up *drawing*. On a page called Quote, users will expect the quote | "Download marked-up drawing", in an Export menu |
| **100%** on each labour cell | Means "fixed sum, not per unit". Looks like a percentage, and has the same text whether on or off | A two-way switch: "Each / Fixed" |
| **+%** | Opens a browser prompt for markup | A small field labelled "Markup %" |
| **Draft Email** | It is a *price request to a supplier*, not an email of the quote | "Request prices…" |
| **Rate override** with small grey text below | The figure below is the effective rate, explained only by a tooltip | Show the calculated rate as the placeholder. Typing replaces it |
| **💲** and **🔍** | Unlabelled emoji, close together, with different results in different columns | One "Find price" button offering catalogue and saved prices |
| **Not configured** | Shown on sockets and cable tray, which can't be configured. Reads as unfinished work | Remove the column. Show "Configured ✓" beside the Configure button |
| **Configure ▾** | The arrow suggests a menu, but it opens a dialog | "Configure…" |

Also use one name for the page. It is "Quote" in the navigation, "Cost Table" in the heading and tab title,
and "Tables" in parts of the code.

### C2. Simplify the cost table

**Seen**

- Every row has up to three number fields and four buttons, all outlined, inside a full grid with striped
  rows. The totals, which matter most, are the same size as everything else.
- **No currency is shown** in the table or totals, although the Configure dialog uses £. Numbers use the
  US format setting.
- Red ✕ buttons and drag handles take the two most prominent columns.
- Items with a quantity of 0 look the same as the rest.
- Rows from price memory turn yellow and manual rows turn green, with no key.

**Suggested**

- Order the columns by how the user thinks: **Item · Qty · Unit · Labour · Material · Markup · Rate · Total**.
  Show £ in the headings or on the totals, and use the UK number format (decision 3).
- Use horizontal lines only, with no stripes or vertical lines. Show field borders on hover and focus, so
  that the table reads as a document until it is edited.
- Move delete to the right-hand end and, with the drag handle, show it on hover or focus. On touch, keep
  both reachable from a "⋯" menu. Dragging also needs
  a keyboard alternative ("Move up" and "Move down").
- Fade rows with a quantity of 0, and offer "Hide items with no quantity".
- Flag items that have a quantity but no price: "3 items have no price". A missing price is an expensive mistake.
- Replace the row tints with a small label ("Remembered", "From ABC Electrical"), which explains itself.
- Support Enter and the arrow keys to move between cells, as in a spreadsheet.
- Group rows under Counts, Lengths, Areas and Added items. The separate Measurements table then
  repeats information already shown, and can go.

### C3. Give the table more room

**Seen.** Five bars sit above the table, so its headings start 284 px down. On a 1280×720 laptop fewer than
seven rows fit. The drawing's total is below the last row, out of sight while prices are typed. On a
1024 px tablet, the Total column is cut off at the right.

**Suggested**

- Merge the title and page tabs into one row, and the actions and price list into another. That saves about 100 px.
- Fix a summary bar to the bottom: "Page 1: £727.93 · Project: £727.93".
- Move Saved Price Lists and Price Memory from below the table to a "Manage prices" side panel.
- Reduce rows from 54 px to about 40 px. The extra line under Rate override is what makes them tall.
- On tablets, keep Item and Total in view while the columns between them scroll.

### C4. Let removed rows be restored

The ✕ on a row that comes from the drawing *hides* it for good (code): nothing in the app brings it back,
its quantity silently leaves the total, and it doesn't ask first.

**Suggested:** call it "Exclude from quote", show "2 items excluded. **Show**" below the table, and allow
them to be restored. Offer Undo for deleted manual rows.

### C5. Make the quote something you can send

The app produces prices but no quote document. The only priced export is a CSV of totals per drawing.
The marked-up PDF also **leaves out measurements and areas** (code), although the user sees them on screen.

**Suggested**

- Add an itemised quote export (PDF and CSV), with the project name, items, quantities, rates, totals and VAT.
  Let the user choose whether labour, material and markup are shown separately to the customer.
- Include measurements and areas in the marked-up PDF, or say in the export menu that they are left out.

This is a new feature rather than a design fix, so it needs its own requirements.

### C6. Break up the Configure dialog

**Seen.** It is one 1,616 px column in a window that shows 519 to 681 px. The price total is at the very bottom.

**Suggested:** widen it to about 800 px; put the six board choices in two columns with their prices beside
them; keep the total in the fixed footer beside Apply; and collapse device types that have no entries.
Closing it by clicking outside throws away the changes, so ask first if anything has changed.

## 7. Annotations and Specification pages

### E1. Annotations

- **Lead with the rooms.** A 320 px text box, mostly empty in the test, comes before the room cards.
  Show the cards first, and make the text a **Copy as text** button.
- **Drop "4 boundary points".** It means nothing to users. Show the page's name instead of its number, and
  link to the room on the drawing.
- **Let one room be renamed or deleted.** At present the Erase tool ignores rooms, and the only way to remove
  one is to clear them all (code). This is the most important fix on this page.
- **Rename.** The tool is called Annotate but it makes a list of rooms. Use **"Rooms"** for
  both the tool and the page (decision 2).
- **Fix the empty state.** "Go back to the homepage" should be a link that opens the drawing with the tool selected.

### E2. Specification

- **Move between matches.** Add previous and next buttons, "3 of 12", and Enter for the next. Choosing a result
  now scrolls to the top of its page, not to the match, and doesn't show which result is selected.
- **Show the matching word in bold** in each result, so that results can be scanned quickly.
- **Say that highlights aren't saved.** Users will reasonably expect them to be. Better, save them once
  Stage 21 is done.
- **Merge search and highlighting into one row.** Replace "None" with "Select" or an eraser icon.
- **Move Clear Draft away.** On this page it deletes the drawing and all its markup too, with no prompt.
  Someone who wants a different specification could easily press it. "Replace specification" is what they need.

## 8. Visual design

### D1. One set of colours, buttons and dialogs

`tokens.css` is a good start, but much of the app doesn't use it. The components' styles contain **78
different hex colours**, 41 of them on the Quote page, and about a dozen font sizes, most of them written directly.

| Role | In use now | Suggested |
|---|---|---|
| Main action | `#4f8a6a`, `#27ae60`, `#2196f3`, `#0f5ea0`, `#1565c0` | One green, `#3f7558` (5.4:1 with white text) |
| Other actions | White outlined, solid grey `#6c757d`, unstyled browser buttons in three dialogs | White outlined |
| Delete | Red outlined, red ✕, solid red | Red text; solid red only on the final Delete button |
| Selected | `#e4edf1`, `#e3f2fd`, `#e8f4fd` | `#e4edf1` |
| Focus ring | Blue, green, red, or the browser's own | One 2 px ring everywhere |
| Icons | Drawn icons, plus 💾 📋 💲 🔍 ✉ ✏ ⏳ ⬇ | Drawn icons only: emoji look different on each device |

**Suggested**

- Build a few shared Svelte components: `Button`, `IconButton`, `Dialog`, `Tabs`, `Field` and `Toast`.
  Seven dialogs currently repeat their own layout and buttons.
- Replace the browser's `alert`, `confirm` and `prompt` boxes with the shared dialog and toast. They look
  foreign, can't explain much, and can't check a value as it is typed.
- Use one main action per screen. The Quote page now has solid green, grey and blue buttons together.
- Limit text to five sizes: 12 (minimum), 13, 14, 16 and 20 px. There are now 10 and 11 px labels in many places.
- Use sentence case throughout: "Add item", not "Add Item".

### D2. Meet contrast and size minimums

WCAG 2.2 level AA asks for 4.5:1 for small text, 3:1 for graphics and controls, and targets of at least
24×24 px (with some exceptions for spacing).

| Element | Now | Suggested |
|---|---|---|
| Counts and lengths in the sidebar | 2.9:1 (2.6:1 when selected) | `--color-text-primary` |
| Muted text `#8b95a1` on the app background | 2.7:1 | `#5f6b77` (4.8:1) |
| Add Item on the Quote page, white on `#27ae60` | 2.9:1 | `#3f7558` (5.4:1) |
| Blue dialog buttons | 3.1:1 | The main green |
| White on green, `#4f8a6a` | 4.1:1 | `#3f7558` |
| "Not configured" | 3.1–3.5:1 | Remove |
| Offline banner, white on orange | 2.9:1 | Dark text |
| Active tool icon | 2.0:1 | A darker amber. The label already passes |
| Yellow and lime area labels on the drawing | 1.2–1.5:1 | Dark text with a white halo |
| Remove buttons | 20×20 px | 28×28 px, or at least 40×40 px on touch |
| Rename buttons | About 19×17 px | The same |

Also label the zoom buttons for screen readers: they are read as "−" and "+".

## 9. Suggested order

1. **Quick fixes** (mostly S): confirmations (A1), the fixed hint bar (A2), mark colours (A3), the scale
   warning (A4), tooltips (A5), labels (C1), offline wording (B3), contrast (D2).
2. **Shared components** (D1). Do this before the larger layout work, so that nothing is styled twice.
3. **Workspace:** zoom and pan (A6), sidebar (A8), undo and redo (A1), empty and waiting states (B1, B2).
4. **Quote:** table (C2, C3), restoring rows (C4), Configure dialog (C6).
5. **With Stage 22:** toolbar and project menu (A7), because the project list changes the same area.
6. **Separate features, each needing requirements:** quote export (C5) and scale from a known length (A4).

**Effect on tests and documents.** Many end-to-end and unit tests find controls by their label or class
(for example "Clear Legend", "Save PDF" and `.legend-hint`), and `requirements.md` specifies many of these
labels and layouts. Stage 20 updates the end-to-end tests, so making the wording changes *before* it would
avoid updating them twice.

**Checking the result.** Watch three to five regular users do one real take-off, from upload to finished
quote. Note wrong clicks, pauses, work lost, and whether they check the scale. Doing this once *before* step 3
would also test the priorities in this report.

## 10. Work breakdown: proposed GitHub issues

**Twelve of these were created on 2026-12-30**; the *Issue* column gives their numbers. The rest are still for
review. Each is, or would be, an issue of type **Feature** in `PentlandForge/Take-off`. The quoted text is the proposed issue description; the rest is for this review only.
Descriptions don't mention this report or the development plan, because readers of that repository can't see them.

**Suggested parent:** the open issue #35, "Improve the visual design of the web app", could hold these as sub-issues.

### 10.1 Overview

| # | Title | From | Size | Depends on | Issue |
|---|---|---|---|---|---|
| **Group 1: quick, high value** | | | | | |
| F1 | Ask before deleting a project or markup | A1 | S | | |
| F2 | Show guidance for the current tool in one fixed bar | A2 | S–M | | #335 |
| F3 | Make count marks easier to see and tell apart | A3 | M | | #336 |
| F4 | Show when a drawing's scale hasn't been checked | A4 | S–M | PR #284 | |
| F5 | Use clearer labels on the Quote page | C1 | S | PR #233 | |
| F6 | Allow items removed from the quote to be restored | C4 | S–M | | |
| F7 | Allow a single room annotation to be renamed or deleted | E1 | S–M | | #337 |
| **Group 2: shared foundation** | | | | | |
| F8 | Use one set of buttons, dialogs and colours | D1 | M | | |
| F9 | Improve contrast and the size of small buttons | D2 | S | F8 | |
| **Group 3: workspace** | | | | | |
| F10 | Undo and redo changes to markup | A1 | L | PR #238, decision 5 (open) | |
| F11 | Fit the drawing to the window, and zoom and pan with mouse or touch | A6 | M | | #338 |
| F12 | Make the sidebar lists clearer and easier to edit | A8 | M | F8, PR #285 | |
| F13 | Add keyboard shortcuts for tools and items | A5, A8 | S–M | | |
| F14 | Show and hide types of markup | A3 | S | | |
| F15 | Improve the start screen and upload progress | B1, B2 | S–M | | |
| F16 | Always show whether work is saved | A7 | S | | #339 |
| F17 | Reorganise the toolbar, project actions and page tabs | A7 | M–L | F8, F16, PR #294 | |
| **Group 4: Quote** | | | | | |
| F18 | Simplify the cost table | C2 | M | F5, F8 | #340 |
| F19 | Give the cost table more room and keep totals in view | C3 | M | F18 | #341 |
| F20 | Make the Configure Item dialog easier to use | C6 | M | F8 | |
| **Group 5: other pages** | | | | | |
| F21 | Rename Annotations to Rooms, and put rooms first on the page | E1 | S–M | | #342 |
| F22 | Make it easier to search the specification | E2 | M | | #343 |
| **Group 6: new capabilities, each needing requirements first** | | | | | |
| F23 | Set the drawing scale from a known length | A4 | M | F4 | #344 |
| F24 | Include measurements and areas in the marked-up PDF | C5 | M | | #345 |
| F25 | Export an itemised quote | C5 | L | Decision 4 (open) | #346 |

### 10.2 Issue text

#### Group 1: quick, high value

**F1. Ask before deleting a project or markup**

> Clear Draft, Clear Legend, Clear page and removing a legend item that has count marks all delete work at
> once, without asking. Clear Draft deletes the whole project from the server, and Clear Legend also removes
> room annotations, measurements and areas.
>
> - Ask before each of these, on every page that has them.
> - Say what will be deleted, for example "13 marks, 1 room and 1 measurement".
> - Name the button after the action ("Delete"), not "OK".
> - Rename the actions to match what they do, for example "Clear count marks" in place of "Clear page".

**F2. Show guidance for the current tool in one fixed bar**

> The hint for the current tool, and buttons such as Finish area, are below the drawing and usually off
> screen. A flashing red banner repeats some of the guidance, and moves the drawing when it appears and
> disappears.
>
> - Show one bar, always visible at the bottom of the drawing area, with the current step and its buttons.
> - In Count mode, show the selected item and its count. If nothing is selected, say so when the user clicks.
> - Remove the flashing banner and the duplicate legend instructions in the sidebar.

**F3. Make count marks easier to see and tell apart**

> Count marks are pale, with a very thin outline, and yellow ones almost disappear on white paper. The eight
> colours repeat from the ninth item, and colour is the only thing that tells items apart.
>
> - Use stronger colours, a clear outline at every zoom level, and a white halo.
> - Emphasise the selected item's marks and fade the others.
> - Add a short code or number to marks, so that colour isn't the only cue.
> - Use a neutral colour, not red, for rooms and unfinished shapes.

**F4. Show when a drawing's scale hasn't been checked**

> Every drawing starts at 1:20, and nothing says that this is only a default. A wrong scale makes every length,
> area and price on the drawing wrong.
>
> - Mark the scale as "not checked" until the user chooses or confirms it.
> - Ask for it the first time Measure or Area is used on a drawing.
> - Put the most common scales at the top of the list.
> - Show the scale in the Area dialog, as in the Measure dialog.

**F5. Use clearer labels on the Quote page**

> Several labels don't say what the control does. "Save PDF" saves the marked-up drawing, not the quote.
> "100%" switches labour to a fixed sum. "Not configured" appears on items that can't be configured.
>
> - Rename Save PDF, Draft Email and Configure to match what they do.
> - Replace the 100% button with an "Each / Fixed" switch.
> - Enter the markup in a labelled field, not a browser prompt.
> - Show a configured status only for items that can be configured.
> - Use one name for the page in the navigation, heading and browser tab.
>
> **Related:** #217, #220 and PR #233 change how price lists and remembered prices work on the Quote page, and
> might affect this issue. Check them before starting.

**F6. Allow items removed from the quote to be restored**

> Removing a drawing's item from the cost table hides it for good. It doesn't ask first, the total changes, and
> nothing in the app brings the item back.
>
> - Call the action "Exclude from quote".
> - Show how many items are excluded, and allow each one to be restored with its prices.
> - Allow the deletion of a manually added row to be undone.

**F7. Allow a single room annotation to be renamed or deleted**

> A room annotation can't be renamed or removed on its own. The Erase tool ignores rooms, so the only way to
> correct one is to clear every room.
>
> - Let the Erase tool remove a room, without making it easy to remove one by accident when erasing a mark inside it.
> - Allow each room to be renamed and deleted on the Annotations page.
> - Make both possible on a touch tablet.

#### Group 2: shared foundation

**F8. Use one set of buttons, dialogs and colours**

> The pages use different greens and blues for the same kind of button, several dialog designs, and a mix of
> drawn icons and emoji. Most colours and font sizes are written directly in each component.
>
> - Add shared button, dialog, field, tab and message components, using the existing design tokens.
> - Use them on every page, with one main action colour and one focus style.
> - Replace the browser's alert, confirm and prompt boxes.
> - Replace emoji with drawn icons.

**F9. Improve contrast and the size of small buttons**

> Some text and icons are too pale to read easily, including the counts in the sidebar, and some buttons are only
> about 20 pixels across.
>
> - Meet WCAG 2.2 level AA contrast for text, icons and controls.
> - Make buttons at least 24×24 pixels, and at least 40×40 on touch tablets, which are an important target device.
> - Give the zoom buttons names that screen readers can use.

#### Group 3: workspace

**F10. Undo and redo changes to markup**

> A mistake while marking up can only be corrected by erasing it, and a deletion can't be reversed.
>
> - Add Undo and Redo buttons, with Ctrl+Z and Ctrl+Shift+Z.
> - Cover adding *and deleting* count marks, rooms, measurements, areas and legend items, including the "clear" actions.
> - Make it clear when the change being undone is on another drawing.

**F11. Fit the drawing to the window, and zoom and pan with mouse or touch**

> Zooming is only by buttons, between 50% and 400%, and moving around needs the scroll bars or overview. A whole
> A1 sheet doesn't fit on a laptop screen even at 50%.
>
> - Open each drawing fitted to the window, and offer Fit page, Fit width and 100%.
> - Zoom about the pointer with Ctrl+wheel, or by pinching on a touch screen.
> - Pan by dragging with Space held down or with the middle mouse button, or with two fingers on a touch screen.
> - Zooming and panning never add a mark or a point.
> - Start the overview where it is less likely to cover the legend.

**F12. Make the sidebar lists clearer and easier to edit**

> Counts are small and pale, a red delete button on every row dominates the list, and renaming relies on
> discovering a double-click. Three rows can look selected at once.
>
> - Make counts and totals prominent.
> - Show rename and delete buttons when a row is hovered, focused or selected.
> - On touch tablets, offer the same actions from a menu that is always visible.
> - Highlight only the item the current tool will use.
> - Make all three lists look and behave the same.
> - Allow the sidebar to be collapsed, and long lists to be filtered.

**F13. Add keyboard shortcuts for tools and items**

> Counting means moving repeatedly between the drawing, the toolbar and the item list.
>
> - Add a single-key shortcut for each tool, and number keys for the first nine items.
> - Ignore them while the user is typing in a field.
> - Show each shortcut in the tool's tooltip, and list them all in one place.

**F14. Show and hide types of markup**

> Once a drawing has counts, rooms, measurements and areas, they overlap and hide the drawing.
>
> - Allow each type to be shown or hidden.
> - Make it obvious when something is hidden.
> - Showing or hiding doesn't change quantities or exports.

**F15. Improve the start screen and upload progress**

> With no drawing open, the workspace is almost blank, with instructions for a legend that isn't there. While a
> drawing is prepared, a cartoon animation and flashing text say little about progress.
>
> - Show a central upload area that accepts a dropped file and states the size and page limits.
> - Summarise the steps: scan the legend, count and measure, price the quote.
> - Show progress as Uploading, Preparing pages and Ready, without flashing.

**F16. Always show whether work is saved**

> Changes are saved automatically, but only the Save button shows a result, and only for a moment. Users can't
> tell whether they need to press it.
>
> - Always show "Saving…", "Saved" or "Couldn't save", with a way to try again.
> - Say where the work is saved while markup is kept only in the browser.
> - Remove the Save button, but keep Ctrl+S.

**F17. Reorganise the toolbar, project actions and page tabs**

> Actions on the project, the file, the page and the view are mixed across two rows. Upload PDF is the most
> prominent button even when a drawing is open, and exports are in different places.
>
> - Put rename, replace drawing and delete in a project menu beside the project name, on every page.
> - Put the marked-up PDF and CSV in one Export menu.
> - Keep page tabs to one scrolling row, with a list of pages when there are many.

#### Group 4: Quote

**F18. Simplify the cost table**

> Every row has several outlined fields and buttons, so the prices and totals don't stand out. No currency is
> shown, and an item with no price is easy to miss.
>
> - Show £, the only currency needed for now, and make totals prominent.
> - Say how many items have a quantity but no price.
> - Fade or hide items with no quantity.
> - Show row controls only when needed, but keep them reachable on touch tablets, where nothing can be hovered.
> - Allow rows to be reordered by touch and from the keyboard.
> - Move between cells with Enter and the arrow keys.
> - Replace coloured rows with a label saying where a price came from.
>
> **Related:** #217, #220 and PR #233 change how price lists and remembered prices work on the Quote page, and
> might affect this issue. Check them before starting.

**F19. Give the cost table more room and keep totals in view**

> On a laptop, fewer than seven rows fit below the five bars at the top of the page. The total is hidden below the
> rows, and the Total column is cut off on a tablet.
>
> - Combine the bars above the table.
> - Fix the drawing and project totals to the bottom of the window.
> - Move saved price lists and remembered prices to a side panel.
> - Keep the Item and Total columns in view on narrow screens.

**F20. Make the Configure Item dialog easier to use**

> The dialog is one long column, and its total is out of sight at the bottom. Clicking outside it loses any changes.
>
> - Use a wider layout, with each board choice beside its price.
> - Keep the total in view.
> - Collapse device types that have no entries.
> - Ask before discarding changes.

#### Group 5: other pages

**F21. Rename Annotations to Rooms, and put rooms first on the page**

> The Annotate tool and Annotations page are about rooms, but their names don't say so. On the page, a large
> text box comes before the rooms, and details such as "4 boundary points" don't help users.
>
> - Use "Rooms" as the name of both the tool and the page, in the navigation, headings, messages and browser tab.
> - Show the rooms first, with a "Copy as text" button in place of the text box.
> - Show the drawing's name, and link each room to its place on the drawing.
> - When there are no rooms, link straight to the tool.

**F22. Make it easier to search the specification**

> Choosing a search result goes to the top of its page, not to the match, and there is no way to step through
> matches. Nothing says that highlights are lost when the user leaves the page.
>
> - Add next and previous buttons with a position, such as "3 of 12".
> - Go to the exact match, and show which result is selected.
> - Put search and highlighting in one row.
> - Say that highlights aren't saved.
> - Offer "Replace specification", and move the action that deletes the whole project away from it.

#### Group 6: new capabilities

**F23. Set the drawing scale from a known length**

> Some PDFs are resized, or use a scale that isn't in the list, so no choice gives correct measurements.
>
> - Let the user click two points and enter the real distance between them.
> - Show the calculated scale, and suggest the nearest standard one if it is close.
> - Update the drawing's existing lengths and areas.

**F24. Include measurements and areas in the marked-up PDF**

> The marked-up PDF has count marks and rooms, but leaves out the measurements and areas shown on screen, and
> doesn't say so.
>
> - Draw measurements and areas with their labels, colours and line styles.
> - Allow the user to choose which types of markup to include.

**F25. Export an itemised quote**

> The Quote page calculates prices but can't produce a quote. The only priced export is a CSV of drawing totals.
>
> - Export an itemised quote as PDF and CSV, by drawing, with a project total.
> - Let the user choose whether labour, material and markup are shown separately.
> - Agree what else it needs, such as VAT, company details and terms, before starting.

### 10.3 Already covered by open issues and pull requests

Don't create new issues for these. The pull request descriptions were read, but not their code.

| Existing | Covers | Effect on this list |
|---|---|---|
| #85 Description box | Clipped tooltips (A5) | Add to it: show on keyboard focus, shorten, and say why a tool is disabled |
| #192, #193, PR #285 | Measurement and area colours (A3) | Left out of F3 |
| #289, PR #290 | Collapsing the overview (A6) | F11 changes only its starting position |
| #195, PR #284 | Setting one scale for all pages (A4) | **Check F4 against it.** It copies the scale to other pages after the first measurement, so an unchecked 1:20 would spread |
| #197, PR #238 | "Undo Last" across drawings (A1) | **F10 overlaps.** It undoes additions, with no redo. Decide which design to follow (decision 5) |
| #217, #220, PR #233 | Rules for price lists and remembered prices | It replaces the "Remember prices" control, so do F5 and F18 after it |
| PR #294 | Projects with several PDFs | Affects F17. Settle its future first |
| #312, #313, #317, #320 | Scale, zoom, page size and banner bugs | F2 would also fix #320 |

### 10.4 Better raised as bugs

No open issue was found for these, but they are faults rather than features:

- **Offline messages promise features that don't work** (B3): "Offline ready", and "will sync when reconnected".
- **Escape saves a rename in the Measurements and Areas lists** instead of cancelling it (A8). The same fault in
  the legend list was fixed as #282.

## 11. Decisions

### Made

| # | Decision | Date | Effect |
|---|---|---|---|
| 1 | Touch tablets are an important target device | 2026-12-30 | Nothing may depend on hover, a mouse or a keyboard. Larger targets (D2, now High impact), touch zoom and pan (A6), always-visible row menus (A8, C2). Changes F7, F9, F11, F12 and F18. Test each change on a real tablet |
| 2 | "Rooms" replaces "Annotate" and "Annotations" | 2026-12-30 | The tool, page, navigation and messages (E1, F21) |
| 3 | £ is the only currency needed for now | 2026-12-30 | Show £ on the Quote page, with no currency setting (C2, F18) |

### Still needed

| # | Question | Affects |
|---|---|---|
| 4 | Should Take-off produce a quote for the customer, or only prices for the user's own quote? | C5, F25 |
| 5 | Should undo follow PR #238 ("Undo Last", additions only), or be a full undo and redo? | A1, F10 |
