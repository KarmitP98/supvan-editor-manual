# Supvan Editor (SupvanEditor(E)) – Operating Guide

Windows label designer for the SUPVAN T50 Pro (T50M Pro) printer. Start-menu name: `SupvanEditor(E)`. Files: `.sef`. Status bar shows "Current printer model: T50 Pro".
Verified by hands-on walk-through on 2026-12-07 (screen 1456x819 coordinate frame, window maximized). Items marked (UNVERIFIED) were not exercised.

## 0. Rules of engagement for Claude
- Work in the ALREADY-OPEN window. Never `open_application` (spawns duplicates). `request_access` for "SupvanEditor(E)" first.
- NEVER click Print (File > Print, big printer icon at ~(29,70), Print in Print preview). Print preview itself is fine.
- The app redraws SLOWLY: wait 3–5 s after any click before screenshotting. Dialogs (Media option, Open dialog) can take 5–8 s to appear; the title bar goes blank/greyed while a modal dialog is open. A stray extra click while waiting can toggle things. Don't re-click; wait.
- If a click is rejected/ignored, `mouse_move` to the target first, then click.
- Close dialogs with Cancel / Escape. Escape also closes menus (press twice to close submenus).
- Keep the Calibration Sticker file untouched: use File > New for scratch work, close without saving.
- Toolbar group layout shifts when the Media group is toggled; re-screenshot before clicking by coordinate.

## 1. Window layout (coordinates in 1456x819 frame; approximate)
| Area | Location | Notes |
|---|---|---|
| Menu bar | y≈26: File(22) Edit(62) Views(106) Insert(153) Layout(200) Table(246) Help(286) | |
| Ribbon toolbar | y 36–108 | groups: file icons, Media, Text, Layout, Align, Table |
| Quick tool row | y≈128 | select arrow(170), Text A(200), Line(241), Shape(283), Table(323), cut/copy/paste/undo/redo/delete, alignment-ish icons, grid |
| Left Object panel | x 5–150, y 130–750 | insert tools (below) |
| Canvas | x 185–1160 | label drawn with ruler (mm) top and left; "50 mm" width marker under label |
| Floating align bar | x≈1180, y 180–370 | vertical mini-toolbar (align icons) over canvas right edge |
| Right panel tabs | vertical tabs at x≈1221: Favorites(172) Preview(240) Object(312) Variable(385) | panel header says "Page" |
| Page buttons | bottom right: New(1290,736) Copy(1340,736) Delete(1390,736) | in Preview tab (page list) |
| Status bar | y≈771: "Printed qty:1", printer model; zoom −/+ at (1273,771)/(1387,771), 100% | |

### Ribbon details
- **Print group (left)**: big printer icon (29,70) = PRINT (don't click). Smaller icons (70,54),(103,54),(70,89),(103,89): other file actions incl. print-preview magnifier (103,89) (UNVERIFIED which is which; use File menu instead).
- **Media group** (146,68): shows media type (e.g. "Solid Label"), size code (e.g. T53135E), length (50.0 mm / Auto). Clicking opens Media option dialog (slow).
- **Text group**: font name box (Arial), size box (11.2 – typing in it is unreliable), Bold/Italic/Underline, font colour, A+/A− (grow/shrink font – reliable way to resize), char spacing (↔ 0), line spacing (↕ 0), alignment (left/center/right/justify), superscript X², subscript X₂, "690" (char count/width?), scale 100% (character width).
- **Layout group**: icon (604,68) opens Layout actions (rotate etc. – see Layout menu).
- **Align group**: 8 icons + "Align ▾" dropdown (687,90) – align objects relative to each other/label.
- **Table group**: table insert/edit icons.

## 2. Menus (verified)
**File**: New (Ctrl+N), Open (Ctrl+O), Import ▸ {Import Excel, Import Word, Import TXT, Import PDF}, Save (Ctrl+S), Save as, Settings(M)… (= Media option dialog), Print preview(P)…, Print(P)…, Recent files ▸, Exit.
**Edit**: Undo Ctrl+Z, Redo Ctrl+R (not Ctrl+Y), All Ctrl+A, Copy Ctrl+C, Cut Ctrl+X, Paste Ctrl+V, Copy To ▸ {Other Page, Follow-up page}, Delete, Find Ctrl+F, Replace Ctrl+H, Invert colors.
**Views**: Toolbar ▸ {Media, Text, Layout, Table, DIY} (checkbox toggles of ribbon groups), Label size (checked), Zoom ▸ {500…, 400%, 300%, 200%, 175%, …}, Management ▸ {Rename, Add to favorites, Lock, Unlock}.
**Insert**: Text, Arrange Text, Bar Code, Decorative Frame, Table | Line, Shape, Picture | Symbol, Date and Time, SEQ.
**Layout**: New page, Delete page, Align ▸ {Top, Center in vertical, Bottom, Left, Center in horizontal, Right, then Top in vertical/Center in vertical/Bottom/Left/Center in horizontal… (relative-to-label set)}, Order ▸ {Top, Move up, Bottom, Move down}, Apply ▸ {Follow-up page, Other Page}, **Rotate ▸ {Rotate 90° clockwise, Rotate 90° counterclockwise, 0°, 90°, 180°, 270°}**, Group.
**Table**: Insert, Delete, Row height, Column width, Merge cells, Split cells, Table attributes (enabled only with a table selected).
**Help**: Version update, About, Language.

## 3. Left Object panel (insert tools)
Text, Arrange Text, Decorative Frame, Bar Code, SEQ, Date and Time, Image, Table, Identifi… (identification/ID mark), Symbol, Straight line, Curve, **Excel**, AI Image Recognition, Industry Templates.
- Click a tool then click/drag on canvas to place.
- **Excel**: clicking opens a Windows "Open" file dialog filtered to Excel files (defaults to Documents). Cancel to abort. After choosing a file the sheet/columns are bound as variables (UNVERIFIED beyond the file dialog).

## 4. Right-hand panels
- **Favorites**: list of saved objects; buttons "Add to favorites" (top), Rename, Delete (bottom). Empty currently.
- **Preview** (really the Page list): thumbnails numbered 1..25 with "Repeat*1" per page (copies per page); bottom buttons New / Copy / Delete. Click thumbnail to jump to page.
- **Object**: z-order list of objects on current page rendered as large previews; buttons Top, Bottom, Delete.
- **Variable**: tree: Named Variable, Object Variable (lists each text object e.g. "文本2:Scale ID:"), Script Variable. Used with Attributes > Data Type.

## 5. Context menu (right-click on canvas or object)
Cut, Copy, Copy To ▸, Paste, Delete, Empty cell, Add to favorites, Apply ▸, Lock, Unlock, Adaptive, Group ▸, Order ▸, **Attributes(P)** (greyed with nothing selected).
Attributes dialog (frame object seen): tabs Fill | Location. Location: Position (Horizontal/Vertical mm), Size (Width/Height mm, "Keep horizontal and vertical ratio"), Rotate 0/90/180/270. Fill: line weight (e.g. 2 pt). Text objects add Data Type: Constant, Script Variable, Excel Import, SEQ, Object Variable, Named Variable (from earlier session).

## 6. Media option dialog (File > Settings or Media button)
Tabs **Media** and **Layout**.
- Media: Type tiles (Cable Label, Jewelry Label, Solid Label, Decor Label, Circular Label, Transparent Label, Index label, Round Label – scrollable), Size dropdown (e.g. T53135E), "Read(R)" (reads cassette from printer), Length mm + "Auto(A)" (greyed for fixed-size labels).
- Layout: page margins Left/Right/Up/Down mm (1.5/1.5/1.0/1.0 seen), Orientation Horizontal/Vertical.
- OK / Cancel.

## 7. Print preview (File > Print preview)
Separate full-screen window titled "Print preview". Top bar: Home, Previous page, Next page, The last page, zoom −/+ (100%), **Print (don't click)**, Close (468,29). Bottom-left shows page counter, e.g. "4/25". Shows each page rotated as it will print.

## 8. Recipes
1. **Set page size**: Media button (or File > Settings) > pick Type tile > Size dropdown > OK. Orientation in Layout tab. Current doc: Solid Label T53135E 50 mm wide, ~80 mm long (calibration sticker).
2. **Add text**: Object panel Text (or Insert > Text), click canvas, type. Escape/click elsewhere to leave edit mode.
3. **Rotate**: select object > Layout > Rotate > 90°/180°/270° (or Attributes > Location > Rotate). Not in the ribbon text group.
4. **Resize font**: use A+/A− buttons or select text in edit mode; typing the size box is unreliable.
5. **Draw lines**: Straight line tool (left panel) or Insert > Line; drag on canvas; hold weight in Attributes.
6. **Align**: select objects (shift-click), then Layout > Align or ribbon Align ▾ or floating align bar.
7. **Multi-page copy**: Right panel Preview tab > select page > Copy (bottom). Or Layout > New page / Edit > Copy To > Follow-up page.
8. **Excel batch (UNVERIFIED end to end)**: Excel tool or File > Import > Import Excel > choose file/sheet; then set a text object's Attributes > Data Type = Excel Import and map column. Repeat per row creates pages; check Variable tab, then Print preview to see N pages. The tube-printer manual's analogue: Import Excel File > Sheet1 > Import.
9. **SEQ numbering**: Insert > SEQ (or Data Type SEQ) – set start/step/count; pages/copies increment.
10. **Print preview**: File > Print preview, step with Next page, Close.
11. **Save**: Ctrl+S (.sef). Save as for new name. Export to image/PDF: not found in File menu (UNVERIFIED).

## 9. Known quirks
- Rotate lives in Layout menu, not the Text group.
- Font size field unreliable by typing; use A+/A−.
- Ctrl+A selects ALL objects when not in text-edit mode (and replaces nothing); inside edit mode selects text.
- Redo is Ctrl+R.
- Clicking in the canvas on text often selects the big decorative frame on top; use the Object tab list (right panel) to select/reorder.
- Window title goes blank while a modal dialog is up; dialogs appear several seconds late.
- Media toolbar group re-renders weirdly after clicking Media (labels shown greyed) until the dialog finishes opening.
- Page numbers/thumbnails all show "Repeat*1" – the number is copies per page.

## 10. Manual sources
- Local PDF `C:\Users\Karmit\Downloads\20180208025607563\Software_Instruction_Book.pdf` = **Supvan Tube Printer Software TP-E Editor** manual (NOT the T50 Pro label editor). Digest: side-session-notes/pdf-manual-digest.md. Concepts that carry over: Repeat/"One by one", Sequence, Import Excel, Print range, Half cut.
- Online (from search; unverified for Editor specifics): https://global.supvan.com/en-us/pages/download (PC Editor download), https://www.manualslib.com/manual/4573939/Supvan-T50m-Pro.html, https://manuals.plus/asin/B0CL48W4MZ, https://test.tml.lt/wp-content/uploads/2019/02/Software_Manual-TP80E.pdf (TP80E Excel import: set media, File > Import Excel File, pick sheet). Web research agent output: side-session-notes/web-research.md (if present).
- No official public manual for Supvan Editor Excel/SEQ/variables was found.

## 11. Not verified
Excel import end-to-end, Attributes dialog for text/barcode (Data Type panes), Table menu with a table selected, Date and Time / Symbol / Image / Identifi dialogs, Print dialog (deliberately not opened), toolbar small icon identities, export formats, Page-panel right-click menu, Help dialogs.

## 12. Web research addendum (from web-research.md; unconfirmed for T50 editor internals)
- Official download page: https://global.supvan.com/pages/download (lists T50M Pro PC Editor for Windows + T50M_Pro_driver.zip). https://www.supvan.com/en/services4 lists SupvanEditor(E) v2.4.25 (92 MB zip).
- "Supvan Editor" is the generic name of the PC software family (TP70E/TP76E/TP80E manuals): https://tml.lt/en/wp-content/uploads/2019/02/Software_Manual-TP80E.pdf
- Excel tip from a Supvan rep: set Excel cells to Text format, then File > Import > Excel and tick "first row is title" (UNVERIFIED in this editor).
- No public docs for barcode, table, named/script variables or density in the vendor editor; no public mention of .sef.
- Third-party protocol facts: 203 dpi, 384-dot head, density 0–9 (github.com/zpan45/t50-windows-driver, zlight-GA106/T50LabelPrinter).
- Full detail: side-session-notes/web-research.md

## 13. Learned from the user: replace an object (e.g. logo) on ALL pages
1. On page 1: Insert > Picture, pick the PNG (file dialog: click File name box, type full path, press Enter separately). Set size/rotation in Attributes (rotated logos: old one was W8.3 x H55, H-pos 3.0, V-pos 12.5, rotate 270).
2. Select the new object > right-click > **Copy To > Follow-up page** (copies to every later page, keeps same position).
3. On each later page the old object is still underneath: click the page thumbnail (right panel, Favorites/Preview list), click EMPTY canvas (900,650) first, then click the old object's uncovered top edge (224,253) and confirm in a zoom that exactly ONE box is selected, then press Delete.
4. DANGER: the first click after switching pages can SELECT ALL objects; Delete then wipes the page. Ctrl+Z restores it. Always click empty canvas first and verify before Delete.
5. Thumbnail list auto-scrolls so the next page is the slot at about (1324,680).
Done on the Calibration Sticker V2 file (25 pages), 2026-12-07; not saved by Claude.

## 14. Verified 2026-12-08 (previously gaps) – test assets in Downloads\supvan-test-assets (sample.xlsx from Apache POI test data, a generated apple icon PNG)
- **Arrange Text** (left panel, 91,150): click tool, click page -> dialog. Type icons at y≈320 (x 797, 827, 857, 887, 916, 946): 1st/2nd = wave, 4th = box (text on 4 sides), 6th = circle. Text field (870,383); Start/End angle only for circle (0–360); "Display baseline" shows a red guide in the editor, NOT in Print preview. OK (882,534) / Cancel (944,534). Delete removes the whole ring.
- **Image**: tool (36,322), click page -> file dialog (Windows Open dialog, File name box ≈(350,375)); type path + Enter. Placed top-left at natural ratio (300px -> 37.5 mm). Right-click menu: Cut, Copy, Copy To, Paste, Delete, Empty cell, Add to favorites, Apply, Lock, Unlock, Adaptive, Group, Order, Attributes (last item). Image Attributes = Location only: Position H/V, Size W/H, Rotate 0/90/180/270; fields at (650,289) H, (805,289) V, (650,364) W, (805,364) H, OK (814,563); screen blanks ~5 s after OK.
- **AI Image Recognition** (92,493): file dialog (Chinese filter, accepts png/jpg/bmp) -> "Image Editor – Crop / Rotate" (90° Left/Right, Reset, Reselect area, Fine angle, OK (916,610)/Cancel) -> inserts a normal image object. Preview may look rotated; Ctrl+Z removes the insert.
- **Excel** (36,493) or File > Import > Import Excel: file dialog (File name ≈(760,432)) -> Import dialog: sheet tabs, "first line is title" checkbox (731,268), column checklist at right, Next (773,565) -> Range (All / Range e.g. 1,3,5-12) -> OK (846,565). Result: ONE text object "Column:value" lines per ticked column + ONE PAGE PER ROW (10-row sheet, title row on -> 9 pages, Print preview 1/9). Variable tab lists it under Object Variable. Existing page 1 content stays; use a new document. The canvas lags when clicking page thumbnails (wait).
- **Shape**: drop-down arrow (303,128) -> Rectangle, Rounded rectangle, Ellipse, Triangle, Round, Arrow; then drag on page. **Curve** tool single drag gave a plain line.
- **Favorites tab**: header "Add to favorites", Rename/Delete at the bottom; empty by default. Right-click > Add to favorites(F) stores objects.
- **Import TXT**: opens an Excel-filtered dialog; a .txt gave "The file format is not supported". Import Word / Import PDF not exercised. No export-to-image/PDF found.
- **Industry Templates**: empty for this model. New dialog (Ctrl+N or File > New): categories All/Cable/Jewelry/Solid/Decor/Circular/Transparent/Index/Round/DIY, tiles like 50mm*80mm T53135E, OK (1097,623); asks Save changes? (Yes/No/Cancel) first when the doc is dirty.
- Still unverified: Print dialog (never opened), Word/PDF import, Read-cassette, Language/Version/About.
