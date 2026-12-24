# Approved commands: part 2 only

For part 2 of SKILL.md. You can use these commands when you have the tool `brug_vaerktoej` ([iqra-bridge.md](iqra-bridge.md)). With `foreslaa_i_ark` alone, see part 1 in SKILL.md.

74 commands. Everything else is blocked: if a task needs another command, tell the user that you can't do it from the chat.

**This list does not replace the running version.** If `find_vaerktoejer` doesn't find a command, or its settings differ, the running version wins.

- **Tested:** GridCraft 0.20.0, commit `3e2c2ccd7c96`, in the browser build (Chromium). All commands except `file.exportPdf` ran inside `automate.runScript` on a sheet that was not in front. Each changed the saved .xlsx on the right sheet only, gave one undo step, and one undo gave the same file back. `file.exportPdf` ran on its own and handed over a PDF.
- **Headless:** the same engine; not every setting was run there. **Desktop:** not tested.

Classes: **change** = propose first. **always** = deletes, overwrites or exports, so name what is lost and never treat a general permission as approval.

Settings marked `*` are required by the bridge, also where GridCraft doesn't demand them: without a target, GridCraft uses the cell the user happens to stand in. Ranges are like `"B2:D5"` or `"Tilbud!B2"`; rows like `"5:5"` and columns like `"C:C"`, never with a sheet name. A command's own answer does not come back to you: read numbers, table names and chart numbers in the next snapshot.


## Cells

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `range.setValues` | `range`*, `values`*, `parse`* | change | Values and formulas that belong to a new row, column or sheet. `parse` must be `false`. `always` when a cell is not empty |
| `edit.fillDown` | `range`* | always | Copy the first row's formulas down. Overwrites the rest of the range |
| `edit.fillRight` | `range`* | always | Copy the first column's formulas to the right. Overwrites the rest |
| `edit.autoFill` | `source`*, `target`*, `mode` | always | Continue a series (`mode`: `series`, `months`, `copy`). Overwrites `target` |
| `range.move` | `range`*, `to`*, `overwrite` | change | Move cells; formulas follow. Refuses to overwrite unless `overwrite`: true, which is `always` |
| `edit.replace` | `what`*, `with`*, `all`*, `within`*, `matchCase`, `wholeCell` | always | Search and replace. `all`: true. `within`: `sheet` or `workbook`. Also changes the text in formulas |
| `edit.clearContents` | `range`* | always | Empty cells, keep formats |
| `edit.clearFormats` | `range`* | always | Remove formatting, keep content |
| `edit.clearAll` | `range`* | always | Remove content and formatting |

## Rows and columns

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `home.insertRows` | `rows`*, `count` | change | New empty rows above, for example `"5:5"`. A sum does not grow when the row comes right under its last cell |
| `home.insertColumns` | `cols`* | change | New empty columns to the left, for example `"C:C"` |
| `home.deleteRows` | `rows`* | always | Delete rows. Formulas that only used them become `#REF!` |
| `home.deleteColumns` | `cols`* | always | Delete columns. Same risk |
| `home.rowHeight` | `rows`*, `points`* | change | Row height in points |
| `home.columnWidth` | `cols`*, `chars`* | change | Column width in characters |
| `home.autofitRowHeight` | `rows`* | change | Fit the height to the content |
| `home.autofitColumnWidth` | `cols`* | change | Fit the width to the content, when numbers show as `####` |
| `home.hideRows` | `rows`* | change | Hide rows. They still count in sums |
| `home.unhideRows` | `rows`* | change | Show rows |
| `home.hideColumns` | `cols`* | change | Hide columns |
| `home.unhideColumns` | `cols`* | change | Show columns |

## Format

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `home.numberFormat` | `range`*, `format`* | change | Number format as a code, for example `#,##0 "kr."`, `0.0%`, `dd-mm-yyyy`. The code is written the English way in every region. Not `Currency`, which shows dollars |
| `home.bold` | `range`*, `on`* | change | Bold. Without `on` it switches |
| `home.italic` | `range`*, `on`* | change | Italic |
| `home.underline` | `range`*, `on`*, `style` | change | Underline |
| `home.fontName` | `range`*, `name`* | change | Font |
| `home.fontSize` | `range`*, `size`* | change | Font size in points |
| `home.fontColor` | `range`*, `color`* | change | Text colour, `#RRGGBB` or `auto` |
| `home.fillColor` | `range`*, `color`* | change | Fill, `#RRGGBB` or `none` |
| `home.borders` | `range`*, `preset`*, `style`, `color` | change | `preset`: `top`, `bottom`, `all`, `outside`, `none`, `topDoubleBottom` |
| `home.alignLeft` | `range`* | change | Align left |
| `home.alignCenter` | `range`* | change | Centre |
| `home.alignRight` | `range`* | change | Align right |
| `home.wrapText` | `range`*, `on`* | change | Wrap text in the cell |
| `home.cellStyle` | `range`*, `name`* | change | `Heading 1`, `Title`, `Total`, `Good`, `Bad`, `Normal`. English names only |
| `home.mergeCenter` | `range`* | always | Merge and centre. Deletes everything but the first cell |
| `home.unmergeCells` | `range`* | change | Split merged cells |
| `home.conditionalFormat` | `range`*, `rule`* | change | Colour by rule. The look goes inside `rule`, as `preset` or `style` |
| `home.clearRules` | `range`* | always | Remove conditional formatting |

## Tables, sorting and filters

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `insert.table` | `range`*, `name`*, `header`*, `style` | change | Make a table. Leave the total row out of the range |
| `table.totalRow` | `table`*, `on`* | change | Total row under the table |
| `table.totalFunction` | `table`*, `column`*, `function`* | change | `function`: `sum`, `average`, `count`, `max`, `min`, `none` |
| `table.style` | `table`*, `style`* | change | Look, for example `TableStyleMedium2` |
| `table.resize` | `table`*, `range`* | change | Take in more rows or columns |
| `table.convertToRange` | `table`* | always | Turn the table back into cells |
| `data.sort` | `range`*, `header`*, `keys`*, `matchCase` | change | Sort rows. `keys`: `[{"column":"B","order":"desc"}]`. Leave the total row out of the range |
| `data.filter` | `range`* | change | Filter buttons on the headings; switches on and off |
| `data.filterBy` | `column`*, `values`, `custom`, `top`, `blanks`, `clear` | change | Show some rows. Needs `data.filter` first. Hidden rows still count in `SUM` |
| `data.clearFilter` | `{}` | change | Show all rows again |
| `data.validation` | `range`*, `type`*, `operator`, `formula1`, `formula2`, `ignoreBlank`, `dropdown`, `inputTitle`, `inputMessage`, `errorStyle`, `errorTitle`, `errorMessage`, `clear` | change | Allowed values, for example a list with `formula1`: `Ja,Nej` |
| `data.removeDuplicates` | `range`*, `header`*, `columns` | always | Delete repeated rows |

## Charts

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `insert.chart` | `range`*, `type`*, `title`*, `at`*, `subtype`, `width`, `height` | change | Chart. `type`: `column`, `bar`, `line`, `pie`, `area`, `scatter`. Any other word gives a column chart. Leave the total row out |
| `chart.set` | `chart`*, `title`, `legend`, `dataLabels`, `gridlines`, `xTitle`, `yTitle`, `at`, `width`, `height` | change | Title, legend, axis titles, place, size |
| `chart.changeType` | `chart`*, `type`*, `subtype` | change | Another chart type |
| `chart.addElement` | `chart`*, `element`*, `on`*, `position` | change | `dataLabels`, `legend`, `axisTitles`, `gridlines`, `title` |
| `chart.selectData` | `chart`*, `range`, `byRows`, `categories`, `removeSeries` | change | Another range. Write the sheet name in it |
| `chart.setValuesRange` | `chart`*, `range`* | change | Other numbers, same look |
| `chart.delete` | `chart`* | always | Delete the chart |

## Sheets

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `home.insertSheet` | `name`*, `before` | change | New sheet. `before` counts from **0**. The next steps in the same proposal work on the new sheet |
| `sheet.rename` | `sheet`*, `name`* | change | New name. Formulas follow |
| `sheet.move` | `sheet`*, `to`*, `copy` | change | Move or copy a sheet. `to` counts from **0** |
| `sheet.tabColor` | `sheet`*, `color`* | change | Colour of the tab |
| `home.deleteSheet` | `sheet`* | always | Delete a sheet. Formulas that point to it become `#REF!` |
| `view.freezePanes` | `cell`* | change | Rows above and columns left of `cell` stay in view: `A2` for the heading row |
| `view.unfreezePanes` | `{}` | change | Undo that |

## Names and links

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `formulas.defineName` | `name`*, `refersTo`*, `scope`, `comment` | change | Name a range or a value |
| `formulas.deleteName` | `name`*, `scope` | always | Formulas that use the name become `#NAME?` |
| `insert.link` | `cell`*, `target`*, `text`, `tooltip` | change | Link. Only an address the user gave |

## Page and PDF

| Command | Settings | Class | What it does and what to know |
|---|---|---|---|
| `pageLayout.orientation` | `orientation`* | change | `portrait` or `landscape`. Any other word gives portrait |
| `pageLayout.printArea` | `range`* | change | What is printed |
| `pageLayout.printTitles` | `rows`*, `cols` | change | Heading row on every page: `"1:1"` |
| `pageLayout.scaleToFit` | `width`*, `height`, `scale` | change | Fit to a number of pages |
| `pageLayout.headerFooter` | `part`*, `section`*, `text`*, `page` | change | One part of header or footer: `Side &[Page] af &[Pages]`. `always` when there is text already |
| `file.exportPdf` | `sheets`*, `range`, `fitToPage`, `from`, `to` | always | PDF as a file of its own. `sheets`: `active` or `all`. Must be the only step |

## Why the rest is blocked

| Left out | Reason |
|---|---|
| `review.newComment`, `review.newNote` | Replaces a comment that is already in the cell, without a warning |
| `review.protectSheet`, `review.protectWorkbook` | A password in the chat, and the user can be locked out |
| `home.formatCells`, `macro.*`, `automate.*`, `python.*`, `insert.button` | Can do far more than the card can show |
| `file.open`, `file.save`, `file.new`, `file.close`, `window.*` | Files belong to Iqra |
| `edit.undo`, `edit.redo` | One shared list: the user's own work goes first |
| `edit.copy`, `edit.paste`, `selection.*` | Depend on the clipboard and on where the user stands |
| `insert.picture`, `data.getData`, `data.fromTextCsv` | Bring in files |
| `insert.pivotTable`, `data.solver`, `data.goalSeek`, `data.subtotal` and other analysis | Not tested for this skill |
