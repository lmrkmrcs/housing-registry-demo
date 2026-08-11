# Housing Resident Registry: case study

A desktop registry of everyone living in company housing at a palm oil mill in Sabah, Malaysia, built during my software developer internship (March – August 2026). It replaced a 24-page scanned paper list that nobody could search.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Tkinter](https://img.shields.io/badge/ttkbootstrap-FF6F00?style=flat-square)
![offline](https://img.shields.io/badge/runs-fully_offline-success?style=flat-square)

> ### 📋 About this repository
> This is a **written case study**, not a code drop. The full source belongs to my employer and is not published here, what follows is the problem, the design decisions, and short excerpts illustrating the techniques used.
>
> Every name, IC number and area name in the screenshots is **synthetic**, generated for this repository and checked against the real database to guarantee no real resident appears. The synthetic IC numbers use state code `-99-`, which does not exist, so they cannot collide with a real person.

---

## The problem

The mill houses several hundred people across staff quarters, two kampung areas, contractor blocks and the outlying collecting centres. The only record was a **24-page scanned document**, photographed page by page, listing each household by area and block.

That format fails at the two things it was needed for. Security at the gate could not answer "does this person actually live here" without flipping through pages. And when management asked how many people lived in a given area, somebody counted by hand.

The list also mixes categories that look similar but are not: a block code like `A1` repeats across different areas, so a block number alone does not identify a house. Area plus block together do.

## Screenshots

![Main window](screenshots/01_main.png)

*The full register. Left sidebar keeps a live count per area, the table supports search and per-block filtering, and rows flagged for follow-up are highlighted. All data shown is synthetic.*

![Add resident form](screenshots/02_form.png)

*Add and edit share one modal. Area and block are dropdowns rather than free text, because inconsistent spelling was one of the problems in the paper list.*

---

## Design decisions

### 1. One row per person, not one row per household

The paper list grouped people under a household head, which made the head easy to find and everyone else invisible. The database stores **one row per resident**, each carrying the area, block, name, IC or passport number, job title, relationship to the employee, and age:

```python
CREATE TABLE IF NOT EXISTS penduduk (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    kawasan TEXT NOT NULL,
    blok TEXT NOT NULL,
    nama_penghuni TEXT NOT NULL,
    no_kp TEXT,
    jawatan TEXT,
    hubungan TEXT,
    umur INTEGER,
    ditanda INTEGER NOT NULL DEFAULT 0,
    catatan TEXT,
    created_at TEXT NOT NULL DEFAULT (datetime('now', 'localtime')),
    updated_at TEXT NOT NULL DEFAULT (datetime('now', 'localtime'))
)
```

`hubungan` (relationship: spouse, child, parent, and so on) is what keeps households reconstructable from flat rows. A dependent is no longer a name squeezed into the margin of somebody else's entry.

### 2. Search that matches how people actually ask

Security does not know which field they are searching. They have a name, or a number on an IC, or they know the person drives a lorry. So one search box queries three columns at once:

```python
query += " AND (nama_penghuni LIKE ? OR no_kp LIKE ? OR jawatan LIKE ?)"
```

Results stay sorted by area then block, so a search that returns a whole family keeps them together rather than scattering them by insertion order.

### 3. Counts that maintain themselves

The sidebar totals, total records, distinct areas, distinct blocks, and how many rows are flagged, are all derived from the data on every refresh rather than stored anywhere. There is no counter to forget to update. Clicking an area name filters the table to it, which is the question that got asked most often.

### 4. Transcribing a scanned document honestly

The initial load came from reading 24 photographed pages. Some IC digits and handwritten ages were genuinely illegible. Rather than guess, the loader leaves those fields blank and records the uncertainty:

```python
NOTE ON ACCURACY: this was transcribed from photographed/scanned tables by
reading each page image. IC numbers and a few faint handwritten ages could
not be 100% verified against the source. Rows with genuinely illegible or
missing fields are left blank/None rather than guessed, and a few uncertain
values are flagged in `catatan`.
```

A registry that quietly invents a digit in an IC number is worse than one with a visible gap, because nobody knows to check it. The `ditanda` flag and the `catatan` note field both exist so an uncertain row can be marked and dealt with later instead of blending in.

### 5. Built to run on an office PC with nothing installed

Same constraint as the other systems I built there: no administrator rights, no database server, no internet. The whole thing is SQLite in a single file beside the executable, packaged with PyInstaller into a click-to-run `.exe`. Export goes to styled Excel or PDF via `openpyxl` and `reportlab`, so the printed list management is used to still exists, only now it is generated rather than retyped.

The interface is entirely in Malay, because the people using it work in Malay.

## Feature summary

| Area | What it does |
|---|---|
| **Registry** | One row per resident across 12 housing areas, add / edit / delete |
| **Search** | Single box matching name, IC or passport, and job title at once |
| **Filtering** | By area from the sidebar, by block from a dropdown, combined with search |
| **Sorting** | Click any column heading, with numeric columns sorted as numbers |
| **Flagging** | Rows marked for follow-up are highlighted and counted separately |
| **Export** | Styled Excel and PDF, exporting whatever the current filter shows |
| **Deployment** | SQLite beside the executable, PyInstaller build, fully offline |

## Tech

**Python · SQLite · ttkbootstrap / Tkinter · openpyxl · reportlab · PyInstaller**, around 1,900 lines across the UI, data layer, exporters and splash screen.

## What I learned

The hard part was not the CRUD, it was deciding what to do with bad input. A scanned page gives you smudged digits and ages written in three different hands, and the tempting move is to make the data look clean by filling the gaps with something plausible. Doing that would have made the registry untrustworthy in exactly the situation it exists for, which is somebody at the gate needing to know whether a name is real.

Leaving a field blank and flagging the row is uglier on screen and correct in practice. That tradeoff, between a tidy-looking dataset and an honest one, came up again in every system I built during the internship.

## Author

**Leomark Marcus** · [LinkedIn](https://www.linkedin.com/in/leomarkmarcus) · [GitHub](https://github.com/lmrkmrcs)
