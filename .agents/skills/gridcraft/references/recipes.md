# Recipes

Every call was run against GridCraft 0.20.0 (`3e2c2ccd7c96`) in the browser, through a test copy of Iqra's bridge. Cell addresses are examples from this sheet; take yours from the newest snapshot.

| | A | B | C | D |
|---|---|---|---|---|
| 1 | Post | Beløb | Budget | Forskel |
| 2 | Kontingent | 48000 | 50000 | `=B2-C2` |
| 3 | Tilskud | 25000 | 20000 | `=B3-C3` |
| 4 | Salg | 7000 | 9000 | `=B4-C4` |
| 5 | I alt | `=SUM(B2:B4)` | `=SUM(C2:C4)` | `=SUM(D2:D4)` |

Row 6 is empty. The sheet Medlemmer has Navn, Telefon, Kontingent and Betalt den in A to D.

## Contents

**Part 1, without `brug_vaerktoej` (works today):** 1 Correct a number · 2 Formula · 3 Date and text · 4 New post · 5 Delete a post · 6 Share in percent · 7 Undo · 8 Say no

**Part 2, with `brug_vaerktoej` (needs the extension):** 9 New row · 10 Delete a row · 11 Number format and headings · 12 Date · 13 Table and sorting · 14 Chart · 15 New sheet · 16 Delete a sheet · 17 Colour by rule · 18 Duplicates · 19 PDF

[Danish and English function names](#danish-and-english-function-names)

# Part 1: without `brug_vaerktoej`, only `foreslaa_i_ark`

## 1. Correct a number

```json
{"forslag":[{"ark":"Regnskab","celler":[{"celle":"B2","vaerdi":52000}],"begrundelse":"Kontingentet rettes fra 48.000 til 52.000"}]}
```

**Check:** B2 is 52000, B5 is 84000 and D5 is 5000. Work the expected sums out before you propose.

## 2. Formula

```json
{"forslag":[{"ark":"Regnskab","celler":[{"celle":"E1","vaerdi":"Status"},{"celle":"E2","vaerdi":"=IF(B2>C2,\"Over\",\"Under\")"},{"celle":"E3","vaerdi":"=IF(B3>C3,\"Over\",\"Under\")"},{"celle":"E4","vaerdi":"=IF(B4>C4,\"Over\",\"Under\")"}],"begrundelse":"HVIS beløbet er større end budgettet, står der Over, ellers Under"}]}
```

**Check:** no `#NAME?` or `#REF!` in `vist`.

## 3. Date and text

```json
{"forslag":[{"ark":"Medlemmer","celler":[{"celle":"D2","vaerdi":"=DATE(2026,4,5)"}],"begrundelse":"Anna har betalt den 5. april 2026"},{"ark":"Medlemmer","celler":[{"celle":"B4","vaerdi":"08005566","somTekst":true}],"begrundelse":"Carlas telefonnummer skrives som tekst, så nullet bliver"}]}
```

On a Danish display this shows as `05-04-2026`. On an American display, in a cell without a date format, it shows as `4/5/2026`. Then say: "Den vises som 4/5/2026, med måneden først. Du kan ændre det under Home › Number."

## 4. New post over the total

The row under the total is empty, so everything goes in one proposal:

```json
{"forslag":[{"ark":"Regnskab","celler":[{"celle":"A5","vaerdi":"Sponsor"},{"celle":"B5","vaerdi":12500},{"celle":"C5","vaerdi":10000},{"celle":"D5","vaerdi":"=B5-C5"},{"celle":"A6","vaerdi":"I alt"},{"celle":"B6","vaerdi":"=SUM(B2:B5)"},{"celle":"C6","vaerdi":"=SUM(C2:C5)"},{"celle":"D6","vaerdi":"=SUM(D2:D5)"}],"begrundelse":"Sponsor kommer i række 5, og I alt flytter til række 6 med summer, der tæller Sponsor med"}]}
```

Search all sheets for formulas that use row 5, such as `=B5*0.25`. They would silently use Sponsor instead (3,125 instead of 23,125), so add them to the same proposal: `{"celle":"B10","vaerdi":"=B6*0.25"}`.

**Check:** the total is the old total plus the new number, and every formula that used the total has the value you expected.

## 5. Delete a post

The total is right below, so it moves up:

```json
{"forslag":[{"ark":"Regnskab","celler":[{"celle":"A4","vaerdi":"I alt"},{"celle":"B4","vaerdi":"=SUM(B2:B3)"},{"celle":"C4","vaerdi":"=SUM(C2:C3)"},{"celle":"D4","vaerdi":"=SUM(D2:D3)"},{"celle":"A5","vaerdi":null},{"celle":"B5","vaerdi":null},{"celle":"C5","vaerdi":null},{"celle":"D5","vaerdi":null}],"begrundelse":"Fjerner Salg (beløb 7.000, budget 9.000) og flytter I alt op"}]}
```

Correct formulas elsewhere that used row 5, as in recipe 4. If there are posts between, let the user delete the row (right-click the row number › Delete): then the formulas follow by themselves.

**Check:** the total is the old total minus the deleted number.

## 6. Share in percent

You can't set a percent format, so put the unit in the heading:

```json
{"forslag":[{"ark":"Regnskab","celler":[{"celle":"E1","vaerdi":"Andel i %"},{"celle":"E2","vaerdi":"=ROUND(B2/B$5*100,1)"},{"celle":"E3","vaerdi":"=ROUND(B3/B$5*100,1)"},{"celle":"E4","vaerdi":"=ROUND(B4/B$5*100,1)"}],"begrundelse":"Hver posts andel af det samlede beløb, i procent"}]}
```

## 7. Undo

You have no undo. Propose the old values from "Tidligere forslag", or say: "Tryk Ctrl+Z i arket. Det fjerner det nyeste først, også det, du selv har rettet bagefter. Den tidligere version ligger i Filer." One approved card can be several undo steps, one per cell.

## 8. Say no

One sentence, the place, and what you can do instead: "Jeg kan ikke lave diagrammer herfra. Markér A1:B4 (uden I alt), og vælg Insert › Charts. Jeg kan hjælpe med tallene."

# Part 2: with `brug_vaerktoej`

Only when `brug_vaerktoej` is in your tool list. Call `laeg_plan` first when you use `brug_vaerktoej` more than once in an answer, or delete rows, columns, a sheet, a chart or duplicates.

## 9. New row

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"home.insertRows","indstillinger":{"rows":"5:5"}},{"vaerktoej":"range.setValues","indstillinger":{"range":"A5","values":[["Sponsor",12500,10000,"=B5-C5"]],"parse":false}},{"vaerktoej":"range.setValues","indstillinger":{"range":"B6","values":[["=SUM(B2:B5)","=SUM(C2:C5)","=SUM(D2:D5)"]],"parse":false}}],"begrundelse":"Indsætter Sponsor over I alt, og summerne tæller den med"}
```

Without the last step the total stays 80,000. Formulas that point to the total follow by themselves. A `VLOOKUP` or `COUNTA` that ends at the last post does not take in the new row: write it anew in the same proposal, also on another sheet (`"range":"Tilbud!B2"`).

**Check:** B6 is 92500.

## 10. Delete a row

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"home.deleteRows","indstillinger":{"rows":"4:4"}}],"begrundelse":"Sletter rækken Salg med beløb 7.000 og budget 9.000"}
```

Deleting all the rows a sum uses gives `#REF!`. To keep the total, empty the cells instead: `edit.clearContents` with `{"range":"A2:C4"}`.

**Check:** the total has fallen by the deleted number, and there is no `#REF!`.

## 11. Number format and headings

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"home.bold","indstillinger":{"range":"A1:D1","on":true}},{"vaerktoej":"home.numberFormat","indstillinger":{"range":"B2:D5","format":"#,##0 \"kr.\""}},{"vaerktoej":"home.autofitColumnWidth","indstillinger":{"cols":"A:D"}}],"begrundelse":"Gør overskrifterne fede og viser beløbene med kr."}
```

Shows `48,000 kr.` on an American display and `48.000 kr.` on a Danish one. The code is the same. Percent with one decimal is `0.0%`.

**Check:** `vist` has the new form, and `vaerdi` is the same as before.

## 12. Date shown the Danish way

```json
{"ark":"Medlemmer","trin":[{"vaerktoej":"range.setValues","indstillinger":{"range":"D2","values":[["=DATE(2026,4,5)"]],"parse":false}},{"vaerktoej":"home.numberFormat","indstillinger":{"range":"D2:D5","format":"dd-mm-yyyy"}}],"begrundelse":"Skriver datoen 5. april 2026 og viser datoer som dag-måned-år"}
```

**Check:** `vist` is `05-04-2026`.

## 13. Table and sorting

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"data.sort","indstillinger":{"range":"A1:D4","header":true,"keys":[{"column":"B","order":"asc"}]}}],"begrundelse":"Sorterer de tre poster efter beløb, mindste først. I alt bliver stående"}
```

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"insert.table","indstillinger":{"range":"A1:D4","name":"Poster","header":true,"style":"TableStyleMedium2"}}],"begrundelse":"Laver posterne til en tabel. I alt er ikke med"}
```

**Check:** the total is unchanged, and each row still has its own numbers.

## 14. Chart

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"insert.chart","indstillinger":{"range":"A1:C4","type":"column","title":"Regnskab 2025","at":"F2"}}],"begrundelse":"Søjlediagram over beløb og budget for de tre poster, til højre for tallene"}
```

Choose a cell for `at` where nothing is covered. The chart follows the numbers afterwards.

**Check:** `diagrammer` in the snapshot has the title and the number of series you expected.

## 15. New sheet

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"home.insertSheet","indstillinger":{"name":"Budget 2026"}},{"vaerktoej":"range.setValues","indstillinger":{"range":"A1","values":[["Post","Budget 2026"],["=Regnskab!A2","=Regnskab!C2*1.1"],["=Regnskab!A3","=Regnskab!C3*1.1"],["=Regnskab!A4","=Regnskab!C4*1.1"],["I alt","=SUM(B2:B4)"]],"parse":false}}],"begrundelse":"Nyt ark med de samme poster og 10 procent højere budget"}
```

The names are formulas too, so names and numbers stay together if the first sheet is sorted. The steps after `home.insertSheet` work on the new sheet. A sheet name with a space needs single quotes in formulas: `='Budget 2026'!B5`.

**Check:** the new total is the old total times 1.1.

## 16. Delete a sheet

Look first for formulas that use the sheet, such as `=COUNTA(Medlemmer!A2:A5)`. Afterwards it shows **1**, not an error. Ask what the cell should show, and correct it in the first step. If the user only says yes, use the value shown today:

```json
{"ark":"Medlemmer","trin":[{"vaerktoej":"range.setValues","indstillinger":{"range":"Regnskab!B7","values":[[4]],"parse":false}},{"vaerktoej":"home.deleteSheet","indstillinger":{"sheet":"Medlemmer"}}],"begrundelse":"Sletter arket Medlemmer med fire rækker. Medlemmer i alt bliver det faste tal 4"}
```

**Check:** the sheet is gone, and no formula has `#REF!`.

## 17. Colour by rule

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"home.conditionalFormat","indstillinger":{"range":"A2:D4","rule":{"type":"expression","formula":"=$B2<$C2","preset":"lightRedFillDarkRedText"}}}],"begrundelse":"Farver de poster røde, hvor beløbet er under budgettet"}
```

**Check:** `betingedeFormater` has gone up by one. You can't see the colours.

## 18. Duplicates

```json
{"ark":"Medlemmer","trin":[{"vaerktoej":"data.removeDuplicates","indstillinger":{"range":"A1:D5","header":true}}],"begrundelse":"Fjerner den anden række med Bo Lund (telefon 20304050). Rækkerne er helt ens"}
```

Only rows that are the same in every column go. Name the rows that disappear.

## 19. PDF

Page layout first, then the PDF as a proposal of its own:

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"pageLayout.orientation","indstillinger":{"orientation":"landscape"}},{"vaerktoej":"pageLayout.scaleToFit","indstillinger":{"width":1,"height":1}}],"begrundelse":"Vender siden på tværs og samler arket på én side"}
```

```json
{"ark":"Regnskab","trin":[{"vaerktoej":"file.exportPdf","indstillinger":{"sheets":"active"}}],"begrundelse":"Laver en PDF af arket Regnskab"}
```

Numbers in the PDF look as they do in `vist`.

# Danish and English function names

GridCraft only knows the English names. Use the Danish ones when you explain.

| Danish | English | Danish | English |
|---|---|---|---|
| SUM | `SUM` | HVIS | `IF` |
| SUM.HVIS | `SUMIF` | HVIS.FEJL | `IFERROR` |
| SUM.HVISER | `SUMIFS` | OG | `AND` |
| TÆL | `COUNT` | ELLER | `OR` |
| TÆLV | `COUNTA` | LOPSLAG | `VLOOKUP` |
| TÆL.HVIS | `COUNTIF` | XOPSLAG | `XLOOKUP` |
| TÆL.HVISER | `COUNTIFS` | INDEKS | `INDEX` |
| MIDDEL | `AVERAGE` | SAMMENLIGN | `MATCH` |
| MIDDEL.HVIS | `AVERAGEIF` | DATO | `DATE` |
| MAKS | `MAX` | IDAG | `TODAY` |
| MIN | `MIN` | ÅR | `YEAR` |
| AFRUND | `ROUND` | MÅNED | `MONTH` |
| RUND.OP | `ROUNDUP` | EDATO | `EDATE` |
| RUND.NED | `ROUNDDOWN` | SLUT.PÅ.MÅNED | `EOMONTH` |
| VENSTRE | `LEFT` | ANTAL.ARBEJDSDAGE | `NETWORKDAYS` |
| HØJRE | `RIGHT` | TEKST | `TEXT` |
| LÆNGDE | `LEN` | ER.TOM | `ISBLANK` |
