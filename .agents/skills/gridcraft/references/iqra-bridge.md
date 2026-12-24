# The contract between Iqra's chat and GridCraft

For developers. The agent doesn't need this file to do its work.

**Source:** the user's description of Iqra at `main`, commit `f0d2047` (2026-12-23). Iqra's code was not read or run here. Statements marked **tested** were run against GridCraft 0.20.0 (`3e2c2ccd7c96`) in Chromium, with a test copy of the bridge.

| Part | Status |
|---|---|
| [Today](#today) | In Iqra now: one tool, `foreslaa_i_ark` |
| [Two small improvements](#two-small-improvements-to-today) | Proposed. No new tools |
| [The extension](#the-extension) | Proposed. **Does not exist yet.** The agent must not promise it |
| [Later: write directly](#later-write-directly) | Proposed for later |

# Today

## Who does what

| Part | Responsibility | Must not |
|---|---|---|
| Model | Reads the snapshot, calls `foreslaa_i_ark` | Reach `request` or `execute`, or be told that something is done before it is |
| Convex | Checks calls against the schema and the rules; stores conversations, proposals, decisions and versions | Change the workbook |
| Chat panel (Iqra's origin) | Shows the card with Celle, Før and Efter; Vis i arket, Godkend, Ret, Afvis | Call `window.gridcraft` |
| Bridge (GridCraft's origin) | Reads the cells again, writes, saves | Run a method or a command outside its list |
| GridCraft | Carries out commands | – |

```
Model ─foreslaa_i_ark─> Convex ─proposal─> chat panel ─MessagePort─> bridge ─window.gridcraft─> GridCraft
```

Iqra and GridCraft have different origins on purpose. The bridge and GridCraft share one. **Tested:** a page on another origin got no messages from GridCraft and could not read `window.gridcraft`; a bridge on GridCraft's origin, framed by a page on another origin, worked.

## The tool

```json
{
  "type": "object",
  "required": ["forslag"],
  "properties": {
    "forslag": {
      "type": "array", "minItems": 1, "maxItems": 40,
      "items": {
        "type": "object",
        "required": ["celler"],
        "properties": {
          "ark": { "type": "string" },
          "celler": {
            "type": "array", "minItems": 1, "maxItems": 200,
            "items": {
              "type": "object",
              "required": ["celle", "vaerdi"],
              "properties": {
                "celle": { "type": "string" },
                "vaerdi": { "type": ["number", "string", "boolean", "null"] },
                "somTekst": { "type": "boolean" }
              }
            }
          },
          "begrundelse": { "type": "string" }
        }
      }
    }
  }
}
```

**Answer:** a fixed text that the proposals are shown and nothing has changed, or an error in Danish that the model can correct from.

| When | Calls in GridCraft |
|---|---|
| Snapshot | `docInspect`, `sheet.read` with `formulas` and with `formatted` |
| Vis i arket | `selection.set` |
| Approve | `sheet.read` for each cell; if it is as "Før": `range.setValues` with `parse: false` for each cell |
| Failure on the way | `range.setValues` with the old values |
| Save | `file.save`; the decision and the new version are stored together |

## Comparison with the requirements

| Requirement | Iqra today | Status |
|---|---|---|
| Few and clear tools | One | Meets it |
| No free `request` or `execute` | Fixed calls | Meets it |
| Old and new value before approval | The card | Meets it |
| Nothing marked in the sheet; no comments used as marks | Yes | Meets it. `review.newComment` would replace the user's comment (**tested**) |
| Numbers never reinterpreted | `parse: false`, digits as text refused | Meets it |
| Refused when the content has changed | Yes | Meets it |
| Don't write while the user is typing in a cell | `mode` is checked and the keyboard locked. Made 2026-12-23, not merged at the time of writing | Meets it once merged |
| One card is one undo step, rolled back as a whole | One step per cell; old values written back | Improvement 1 |
| Danish numbers and dates | Shown and typed the American way | Improvement 2 |

# Two small improvements to today

## 1. Run a card as one script

**Problem (from the description):** three cells give three undo steps, and a failure leaves two extra steps.

**Change:** send all cells of a card in one call.

```json
{"command":"automate.runScript","params":{"trusted":true,"commands":[
  {"command":"range.setValues","params":{"sheet":"Regnskab","range":"B2","values":[[52000]],"parse":false}},
  {"command":"range.setValues","params":{"sheet":"Regnskab","range":"B3","values":[[27350.5]],"parse":false}}
]}}
```

**Gain (tested):** three cells gave one step, "Run Script". When the second cell failed, all values were as before and there were no extra steps.

**Conditions:** a build from commit `c69c968` or later; the official 0.20.0 refuses a script without a name (from the description). `trusted: true` is needed: a file that has a stored script of its own refuses the call without it (**tested**). It covers this call only.

## 2. Set the region when GridCraft is ready

**Problem (tested):** without a region, `48.000` typed by the user becomes 48 and `05.04.2026` becomes 4 May, without a warning. Dates from the agent show as `4/5/2026`.

**Change:** once, after `gridcraft:ready`:

```json
{"command":"app.region","params":{"region":"nl-NL"}}
```

Add `"region": "nl-NL"` to the snapshot, so the agent knows what the user sees.

**Gain (tested):** the user's `48.000`, `1.250,50`, `12,5` and `05.04.2026` are read right. Numbers show as `48.000,50` and dates as `05-04-2026`, also in cells that `=DATE(…)` fills. No new field for dates is needed.

**What it doesn't touch (tested):** the call gave no undo step, didn't mark the file as changed, and the saved file was the same. Files opened afterwards follow the region. `range.setValues` and scripts work as before; the commands and recipes of this skill gave the same results with and without it. GridCraft remembers the choice in the browser, but the call can be made at every start.

| Region | Date | For Danish users |
|---|---|---|
| `nl-NL` | `05-04-2026` | Closest. Month names in formats are Dutch (`mei`, `maart`), so use formats with digits. "5. april 2026" stays text |
| `de-DE` | `05.04.2026` | Reads "5. april 2026" too, but shows it as `5-Apr-26` |
| `da-DK` | – | Refused. Doesn't exist |

**Conditions:** a build from commit `3e2c2ccd` or later. In earlier builds the region changes what is shown but not how typing is read, so `48.000` would be typed as it looks and still become 48 (**tested** on `c69c968`). Don't set it there.

**Still wrong with a region (tested):** text that is pasted is read the American way, and `1.5` becomes 1 May.

# The extension

**Does not exist in Iqra.** It follows the four tools of WordCraft, so the chat can use the same pattern for every app. `foreslaa_i_ark` stays as it is and has the place of `foreslaa_aendringer`.

| Tool | Same as in WordCraft | Different in GridCraft |
|---|---|---|
| `foreslaa_i_ark` | Proposals for content; the same fixed answers | Cells instead of paragraphs |
| `brug_vaerktoej` | `trin`, `begrundelse`, `udenforMarkering`, answers | `afsnit` becomes `ark`; the place is in each step's `indstillinger`, because GridCraft's commands take a range, rows, columns, a table or a chart |
| `find_vaerktoejer` | `soeg`; up to 12 of `vaerktoej`, `navn`, `findesUnder`, `indstillinger` | Searches only the approved list, and shows the settings from that list. GridCraft's own text also names settings the list doesn't have, such as `code` for `home.numberFormat`, and doesn't say which ones the bridge requires, such as `parse` |
| `laeg_plan` | `trin` (1 to 8); waits for the user's decision | Nothing |

## `brug_vaerktoej`

```json
{
  "type": "object",
  "required": ["ark", "trin", "begrundelse"],
  "properties": {
    "ark": { "type": "string" },
    "trin": {
      "type": "array", "minItems": 1, "maxItems": 10,
      "items": {
        "type": "object",
        "required": ["vaerktoej", "indstillinger"],
        "properties": {
          "vaerktoej": { "type": "string" },
          "indstillinger": { "type": "object" }
        }
      }
    },
    "begrundelse": { "type": "string" },
    "udenforMarkering": { "type": "boolean" }
  }
}
```

A plan is required when one answer uses `brug_vaerktoej` more than once, or deletes rows, columns, a sheet, a chart or duplicates. If an approved step fails, the corrected proposal should be allowed under the same plan.

## The approved list

A command must pass three checks:

1. It is in `commands()` of the running version.
2. It is on the list in [commands.md](commands.md), checked both when it is proposed and when it runs. Everything else is blocked.
3. Its settings are right: every setting marked `*` is there, and **no unknown name** is. GridCraft doesn't check this itself: `cell.set` with `celle` instead of `cell` answered "ok" and overwrote the cell the user stood in (**tested**).

For `range.setValues`, `parse` must be `false`, and the values follow the rules of `foreslaa_i_ark`.

## The card

There is no old and new value for a colour or a new row, so the card shows each step in words. For `range.setValues`, `edit.clearContents` and the commands that delete, it also shows the old content, read just before. A fixed line stands on every card: "Kan fortrydes i GridCraft, men fortryd fjerner også det, der er rettet bagefter."

## Course of an approval

1. Check that the right file is in front and that `docInspect().mode` is `Ready`. Otherwise refuse, as today.
2. Lock the keyboard, and open it again in a `finally`.
3. Read the sheet again and compare its cells with the snapshot the proposal was made from. After a row has been inserted or deleted, older proposals for the sheet point to the wrong rows: refuse them.
4. Note which sheet is in front. Run **one** script that starts by putting the target sheet in front:

   ```json
   {"command":"automate.runScript","params":{"trusted":true,"commands":[
     {"command":"sheet.activate","params":{"sheet":"Regnskab"}},
     {"command":"home.insertRows","params":{"rows":"5:5"}},
     {"command":"range.setValues","params":{"range":"A5","values":[["Sponsor",12500,10000,"=B5-C5"]],"parse":false}},
     {"command":"range.setValues","params":{"range":"B6","values":[["=SUM(B2:B5)","=SUM(C2:C5)","=SUM(D2:D5)"]],"parse":false}}
   ]}}
   ```

5. Put the old sheet in front again with `sheet.activate`, if it still exists. That gives no undo step.
6. `file.save`, and store the decision and the version together.

**Tested** with 73 commands on a sheet that was not in front: each changed the right sheet only, gave one undo step, and undo gave the same file back. Without `sheet.activate`, and with `sheet` in the settings instead, two commands changed the **wrong** sheet and nine did nothing or failed.

A script answers only with the number of steps. Chart numbers and table names come with the next snapshot.

| Situation | What must happen |
|---|---|
| A step fails | GridCraft rolls everything back itself, with no extra undo steps (**tested**). Don't call `edit.undo` |
| No answer within 30 s | The outcome is **unknown**. Read again before anything is repeated or stored as rejected |
| A step starts with `automate.` | GridCraft skips it silently. The list has none |
| A step starts with `file.`, or has `path` | GridCraft refuses the whole script |

## PDF

`file.exportPdf` can't run in a script, so it must stand alone in its proposal. The bridge puts the sheet in front, calls `execute("file.exportPdf", {"sheets":"active"})` and restores the sheet.

**Tested:** GridCraft sends the PDF as `gridcraft:save` with `export: true` and the name of the workbook with `.pdf`. Iqra must look at `export` and store a new file. Stored as an ordinary save, the PDF would become the newest version of the workbook.

## What the snapshot needs

The agent can't use a table, a chart or a filter it doesn't know about. `docInspect` already has it (**tested**):

| Field per sheet | From |
|---|---|
| `tabeller`: name, range | `tables` |
| `diagrammer`: id, type, title, cell, number of series | `charts` |
| `flettet`, `filter`, `fastlaast`, `synlighed`, `beskyttet` | `merges`, `autofilter`, `freeze`, `visibility`, `protected` |
| `kommentarer`, `betingedeFormater`: number | `comments`, `conditionalFormats` |
| `navne` for the workbook | `names` |
| `region` for the workbook | `app.region` with `{}` |

## Order of building

1. Improvement 1, since the extension uses the same script.
2. `brug_vaerktoej` with rows, columns and formats, and the check of settings.
3. The larger snapshot, then tables, charts and sheets.
4. PDF, when `export` is handled.

# Later: write directly

"Skriv direkte" doesn't exist for GridCraft today, and every proposal waits for the user. If it is added, let it approve at once only:

- `foreslaa_i_ark`, when every cell was empty
- commands under Format in [commands.md](commands.md) with the class `change`

Everything that overwrites, deletes, moves, inserts or exports should still wait. GridCraft has no tracked changes, so nobody can see afterwards what the agent has written.

# What the bridge can't solve

Danish month names, and pasted text such as `48.000`, which becomes 48 in every region (**tested**). That takes a `da-DK` region and regional pasting in GridCraft itself.

# To check in Iqra

- Is `export` read when a file comes with `gridcraft:save`?
- What is stored for a proposal when `window.gridcraft` answers "did not answer within 30 s"?
- Does the user get a message when a damaged file opens as plain text? GridCraft says nothing to the page (**tested**).
