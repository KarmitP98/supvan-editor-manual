---
name: supvan-editor
description: Operate SupvanEditor(E), the Windows label designer for the SUPVAN T50 Pro / T50M Pro printer, through computer use. Use when the user wants to design, edit, number, batch or preview labels (.sef files) in Supvan Editor — text, tables, barcodes/QR, dates, SEQ numbering, multi-page labels, replacing a logo on every page — or asks how the app works. Also use for any task mentioning Supvan, T50 Pro labels or .sef files.
---

# Supvan Editor operator skill

Drive the already-installed Windows app SupvanEditor(E) with the computer-use tools (screenshots, clicks, typing). Full details: `references/control-map-and-quirks.md` (control map, coordinates, recipes) and `references/Supvan-Editor-User-Manual.pdf` (illustrated 79-page manual).

## Get set up (for a new user)
1. Install the editor + printer driver from the manufacturer page: https://global.supvan.com/pages/download (T50M Pro PC Editor, Windows). Printing needs the printer connected; designing does not.
2. Start **SupvanEditor(E)** from the Start menu and leave it open and maximized. Status bar should read "Current printer model: T50 Pro".
3. Give Claude computer-use access to the app: `request_access` with "SupvanEditor(E)" (full tier). Access lapses after idle time — request again if a screenshot is refused.
4. If the screen is locked or the app window isn't visible, ask the user to unlock/show it. Never launch a second copy; if it is genuinely not running, open it once and wait ~20 s.

## Hard rules
- NEVER print: not File > Print, not the big printer ribbon icon, not the Print button inside Print preview. Print preview itself is safe. Only print if the user explicitly says to, and confirm quantity first.
- Don't save over or delete the user's existing label files unless asked. Use File > New (answer "No/Cancel" to save prompts about scratch work) or work in the document the user points to. Tell the user when a file is unsaved.
- Don't put the user's real personal data (names, folder paths in file pickers) into screenshots you share; cancel pickers that show them.

## How to work reliably
- Screen frame is 1456x819. Menu bar y≈26: File 22, Edit 62, Views 106, Insert 153, Layout 201, Table 246, Help 286. Object panel left (x 34/91, rows y 150–550). Right-panel tabs x≈1221: Favorites 172, Preview/pages 239, Object 312, Variable 385.
- The app redraws slowly: wait 3–5 s after clicks; dialogs appear late and the title bar blanks while one is open. Don't re-click while waiting.
- Spin boxes: click field, Ctrl+A, type value, press Tab (commits), then OK.
- File dialogs: click File name box, type the full path, press Enter as a separate key.
- Insert text fast: click quick-toolbar **A** (198,128), click the canvas spot, type, Escape.
- Objects made through dialogs (Date/Time, Table, SEQ, Bar Code) may land at the top-left or centre: drag them, or right-click > Attributes > Location and set Horizontal/Vertical mm. A selected object drags even if grabbed over another object.
- Fill table cells: double-click the cell, type, Escape.
- Barcode: Bar Code tool > click page > type data in Display Data (must not be empty) > pick symbology (CODE39/93/128, Codabar, ITF, UPC-A/E, EAN-8/13, QR, Data Matrix, PDF417) > OK. Data Type options: Constant, Script Variable, Excel Import, SEQ, Object Variable, Named Variable.
- SEQ: Insert SEQ, set Start/End/Step/Prefix/Suffix; End=N makes N labels (preview counter 1/N).
- Arrange Text (ring/wave/box text): tool (91,150) > click page > pick Type icon (y≈320) > type Text > OK (882,534). Image: tool (36,322) > click page > file dialog, type path + Enter. AI Image Recognition (92,493): file > crop/rotate editor > OK (916,610) inserts a normal image. Excel (36,493): file > pick sheet, tick first-line-is-title, tick columns > Next > All/Range > OK = one text object + ONE PAGE PER ROW (check Print preview counter). Shape drop-down arrow (303,128). Details and coordinates: references/control-map-and-quirks.md section 14.
- Import TXT does not work ("file format is not supported"); Word/PDF import unverified.
- Rotate is under Layout > Rotate. Redo is Ctrl+R/Ctrl+Y. Font size: use A+/A− (typing in the size box is unreliable).
- Multi-page: right panel Preview tab (New/Copy/Delete; "Repeat*N" = copies). Copy an object to all later pages: right-click > Copy To > Follow-up page.
- DANGER: after switching pages the first click can select ALL objects; Delete then wipes the page. Click empty canvas first, verify exactly one box is selected, then Delete. Ctrl+Z recovers.
- Some labels are in Chinese (OK/Cancel as 确定/取消, Text-tab captions, default names like 文本1). Positions are the same.

## Typical tasks
- **New label from a sample/PDF**: File > Settings(M) pick media (e.g. Solid Label, T53135E, 50 mm), build objects top to bottom with the recipes in the manual (chapter 10), verify in Print preview, then stop and tell the user it is unsaved/unprinted.
- **Batch of N numbered labels**: SEQ with End=N, or duplicate pages in the Preview tab; dates via Date and Time (+ Time Offset for expiry); verify the page counter in Print preview.
- **Replace a logo on all pages**: insert new picture on page 1 > Copy To > Follow-up page > on each later page delete the old picture (see the DANGER note).
- **Explain the app**: answer from the manual; mark anything not exercised (printing, Word/PDF import, cassette Read) as unverified.

## Finish
Report what was built, which file/page it is in, that nothing was printed, and whether the file is saved.
