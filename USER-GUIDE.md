# CAS API Tracker — User Guide

A step-by-step guide to building your **CAS promotion file** with the CAS API Tracker.

**App:** https://ourbee.github.io/cas-api-tracker/
**For:** teachers in West Bengal Government-aided colleges applying for CAS promotion under G.O. 1373-Edn(CS) / UGC Regulations 2016 (4th Amendment).

You do not need any technical knowledge. If you can fill in a form and choose a file, you can use this app.

> **The golden rule: back up after every sitting.** Your data is saved inside your browser, not on a server. Setup → **Backup & restore** → *Download backup* takes five seconds, and Home reminds you when it has been a while.

The tabs along the top: **Home · Bring in records · To check · Annexures · Scores · Print & submit · Setup**. The number beside *To check* is how many cards are open; it turns red when some hours can't count yet.

---

## Step 1 — Setup: who you are and your period

**Home** shows where you stand: **Next steps**, what needs you now, and the **score overview**. The things you set once are on their own tab, **Setup**, in four groups: *You*, *Sessions and rules*, *Printing*, and *Backup and Yellow Book links*.

1. Open **Setup → Profile & assessment period**. Fill in your **name, department, college and designation**.
2. Choose the **promotion sought** (Stage 1→2, 2→3, 3→4).
3. Enter your **date of joining** (for Stage 1→2) or the **date of your last promotion** (later stages), and your **service track**.

4. Add your **initials** as they appear in routines, duty lists and notices (e.g. RB).
5. If you have been Head of Department, open **Setup → Headship** and add the period. While you were head, a notice calling all HoDs to a meeting counts as a meeting you attended (ex officio). Other cells and committees you belong to go in Annexure D-1.

The app shows your **assessment period** and builds its **sessions** (1 July – 30 June; the first starts on your joining date and the last ends on the period's end). You never add sessions by hand.

## Step 2 — Bring in records: the Yellow Book

If you keep a day-by-day register workbook (the "Yellow Book"), start here.

1. In Google Sheets: **File → Download → Microsoft Excel (.xlsx)**.
2. **Bring in records → Upload files** → *Upload the Yellow Book (.xlsx)*.
3. The review shows each sheet, the session it goes to, the class length it found, and any place where the sheet's own **TOTAL row** doesn't match its daily values.
4. The proposed rows are sorted into **Ready**, **Ask me**, **Couldn't read** and **Not imported**. Check the *Ask me* ones: choose an annexure to include a row, or leave it out. When you choose a different annexure from the app's guess, it remembers your choice for that text in later uploads.
5. A row about to be created on a day that already carries the same work says so under it, so nothing is recorded twice by accident.
6. Click **Accept and create … rows**. The **upload report** links every row back to its cell, and lists what was not imported.

**No Yellow Book yet, or starting a new year?** Go to **Bring in records → Upload files → Blank Yellow Book format**, choose one session or all, and press **Download the blank format** (new in v7.6). Every date is already in place, and every column is coloured by who fills it:

- **Yellow (YOU)**: only you can fill it, such as arrival and departure, classes allotted and taken, leave, and your own decisions.
- **Blue (AI)**: an AI assistant can fill it from your minutes, rosters, Statements of Marks and certificates. You check it.
- **Grey (FORMULA)**: dates and formulas. Leave these alone.

On the *Part A* tab the colours go row by row. The first tab, **How to fill**, explains every column and has a message to give the AI along with your documents. When the file comes back, check the blue columns, open it once in Google Sheets or Excel so the formulas are worked out, download it as .xlsx, and upload it with the *Upload the Yellow Book* button. If you skip that step, the app tells you some formulas have not been worked out.

Uploading the same workbook again later only proposes what is new — so when you fill the Yellow Book for more years, upload it again.

**The "Category III" tab (new in v6).** The workbook's *Category III* tab holds several tables one under another. The app reads each table whose title line starts with an annexure code — **G-1 Publications**, **F-2 Talks delivered & papers presented** — into that annexure, and each row keeps its cell (*Category III, cell A5*) as a link. On the review page the sheet shows *Category III: G-1 4 rows, F-2 6 rows*. Anything else on that tab — the note at the top, *III(F) e-learning module candidates*, *NOT CLAIMABLE*, *Proof still needed* — is listed under **Notes — not imported** and never becomes a row; in particular no e-learning module (10 points) is ever made from the tab.

What the tab leaves open is not guessed: a type that is not one of the app's (for example *book_chapter*) is read at the **lowest** tier and marked *To confirm*; a journal whose UGC-list status is *toconfirm* is counted at 10 and asks for the IQAC's answer; a joint paper (*co-author*) with no author count is **not counted** until you enter the number of authors on its card. A talk recorded in F-2 on a day that F-1 also carries gets a card so it is claimed once, in F-2 or in F-1.

To download the same layout, go to **Bring in records → Upload files → Blank formats and templates to download → Category III on one tab** (*Blank stacked template* or *Current Category III rows*). If you upload the tab again, or upload it on its own as an individual annexure (under **Other ways to add records**, leaving *Work it out from the file*), nothing is doubled: the same rows are recognised, and an individual file replaces the Yellow Book's G-1 and F-2 rows only in the sessions it covers.

### The Not imported tab — what was left, and whether it matters

Cells the app did not make a row of are not a dead list. Every one of them gets its own card, which answers four things:

- **Cell** — what the cell says, in full, and where it is (file, sheet, cell, column).
- **Why** — already read in by an earlier upload, a repeat of another cell in the same file, a holiday note, the register's own bookkeeping. Where something else already carries it, that something is a link — the row it already made, or the cell it repeats.
- **Already** — the records that carry this work: the row this very cell created before, and anything else that day which reads like the same work, each cited (*the spreadsheet "…" , cell row 4*) and linked.
- **Adds** — what this file says that those records do not: a remark, a written time, an hours figure, a committee, a paper code, a proof link. Each one comes with a button that puts it on the row that already exists, instead of creating a second row. The row's note then says which file and cell it came from.

The tab leads with the count worth acting on — *2 of these 59 set-aside cells say something your records don't have* — and the cards that add something are shown first. Where the two records give different hours, the card says so in red and calls it a disagreement, not an addition.

### The cards stay — Your uploads → the upload

Pressing **Accept** no longer throws the cards away. Every cell an upload did not turn into a row — the ones not imported, the ones the app wasn't sure about, the ones you left unticked — is kept with the upload itself and survives an accept, a browser refresh and a restore from backup.

**Bring in records → Your uploads** now says how many cells are still undecided, and each upload has an **Open — N to decide** button. Inside, the same cards are grouped as *Not imported · Not sure · Couldn't read · Unticked*, with a **To decide** and a **Decided** view. Each card ends with:

- **Bring it in now** — creates the row there and then, as part of that same upload, so it carries the same provenance and removing the upload still takes it away. Where your file already records that work, the button says *Bring it in as a second row* and asks you to confirm, because the hours would count twice.
- **Leave it out** — puts the card away under *Decided*. Nothing is deleted, and **Reopen** brings it back.
- **Leave out all N shown** — for a long tail of holiday notes and register bookkeeping you never want to see again.

A card is never silently closed: it sits there until you decide, and it re-reads itself each time you open it, so if you have since added those words to the row by hand it will say *Nothing new* and you can leave it out with confidence.

Uploads made before this existed keep working — their *not imported* cells still appear as cards. To get the full set of cards for an old upload, upload the file again: everything already imported is not read in twice, and each card says whether the file adds anything to what you have.

**To remove an upload:** Bring in records → **Your uploads** → **Remove upload**. It deletes the rows that upload created and counts again any Yellow Book rows it had replaced.

## Step 3 — Individual annexures and spreadsheets of work

**An individual annexure replaces the Yellow Book** for one category where you have a fuller or more accurate record — an invigilation annexure, an evaluation list, an OIC duty list.

1. **Upload files → Other ways to add records → An individual annexure**. Pick the annexure (e.g. *B-2 Exam conduct, Invigilation & OIC / JOIC work*), or leave *Work it out from the file*. SP's Word formats, Excel/CSV tables and the app's **templates** (under *Blank formats and templates to download*, or **Excel template** on any annexure page) all work.
2. In the review, check each table's **Annexure** and **Columns**.
3. Under **What this file overrides in the Yellow Book**, choose *Only the annexures in this file* or *The whole category*. Untick a session to add the file's rows alongside instead.

**A spreadsheet of work adds alongside** and replaces nothing — use it for a list of work from any year, a few rows or many (for example work from 2023-24 onwards). **Upload files → Other ways to add records → A spreadsheet of work**. Each row needs a date and a description; the app sorts every row into its annexure from its text, and you review before anything is added.

**A pasted list** (for example a TickTick export, one activity per line with the date in brackets) also adds rows.

**Annexures → *Where each annexure's rows come from*** shows, for every annexure and session, the rows and hours from each source, and marks sessions with nothing yet.

## Step 4 — To check: work through the cards

The page shows **one kind of card at a time**, starting with what isn't counted yet. Pick another kind from the buttons, or *Show every card*. A day with both more than 10 h and more work than your time on campus is **one card**. Everything about printing is under **For the print**. The downloads for the Claude project are under *Questions and lists for the Claude project*.

Every flag is a **card**, and every card is laid out the same way, so you always find the same thing in the same place:

| | |
|---|---|
| **Record** | What is recorded, in full — the description, the particulars, the level, the counts, your own note, the proof reference, and **the source's own words** as they were written. Nothing is trimmed away to keep the card short. |
| **Source** | Who says so — *your Yellow Book (sheet "2020-2021", cell V70)*, *the spreadsheet "…xlsx" (sheet "Evidence ledger", cell row 381)*, *the Evidence Ledger (WhatsApp, msg 14)*. **Both halves are links**: the name opens that upload's own report (or the ledger item, or the workbook), the cell opens the cell in Google Sheets. |
| **Issue** | One sentence: what was found, and the rule that says so — e.g. *the JDPI rule for setting a question paper — UG 5 h per paper for up to 50 candidates, 8 h above*. |
| **Likely** | What it probably is, read from records already in your file: the same work recorded on other dates, how much of that day is unaccounted, the stretch of the day nothing is written in, an Evidence Ledger item on that date, your usual hours for that kind of work, whether the words read like a different annexure. Each line names what it was read from — the app never invents a figure. |
| **Do** | The fixes, right on the card. A **★** marks the one your own records point to. |

If the answer isn't anywhere in your file — a time nobody ever wrote down — the card offers **Ask the Claude project** instead, which copies a ready-made question to paste beside your raw sources (see Step 6).

Every card names its source that way, and so does every row on the annexure pages, in Days, in the score lists and in the Evidence Ledger. **The cell reference is always a link**: with that year's tab address pasted in Setup it opens the exact cell; with any other tab pasted it opens the workbook at that cell and offers *link this tab* to make it exact; with nothing pasted yet it reads *open this cell ↗* and takes you straight to that year's box in Setup → **Yellow Book links**. *Upload report* opens what that file brought in.

To set them up: open your Yellow Book in Google Sheets, click a year's tab, copy the address from the browser bar (it ends in `#gid=…`), and paste it beside that year. One tab is enough to start — every other year then opens the workbook at the right cell — and each tab you paste makes its own year exact.

Cards come in three groups:

- **Not counted yet** — hours missing, no date, dated outside the period. Where a rule works the hours out from a number (scripts, papers, classes, pages), the card asks for **that number first** — it is the proper fix, and typed-in hours are only the fallback. Otherwise: use the hours **the same work took on another date**, **your usual time** for that work, or **the day's unaccounted time on campus** (all marked *estimated*); type a time or the hours yourself; or **leave the row out**. An *Hours missing* card always says how much of that day is still unaccounted — *on campus 11:00–17:00 (6 h), 3.5 h recorded, 2.5 h still unaccounted* — and, when the day's other rows carry times, which stretch of it has nothing written in; if there is no arrival/departure time for that day it says so instead. A date typed one year out is offered as a correction. Words that read like a different annexure get a **move it** button.
- **Worth checking** — two figures differ (the sheet's hours against a rule or a written time), **two sources differ**, a possible duplicate, work on a leave day, a class length to confirm, an earlier total that isn't counted, a day with more work than time on campus, days with time no record explains.

**Two sources differ** is raised when two uploads describe the same piece of work and do not say the same thing — one carries more detail, they give different hours, or they count a different number of classes. The card quotes each one, names the source with its exact cell, and shows the text as it was written. If both are being counted it warns that the hours are being counted twice. You can **keep the fuller record only**, mark either one *don't count this one*, delete one, or say **they are different work — keep both**. Rows not counted because an annexure file replaced them are compared too, so you can see what the file changed row by row.

**Batch split over days** (new in v5.9) is about evaluation. The JDPI rate depends on the size of the **whole batch** you were given — UG 0.3 h per script for 50 scripts or fewer, 0.5 h above — not on how many you happened to mark on one day. When the same paper and exam appear on several days in one session, the days add up to more than 50 scripts, and none of those rows says how big the batch was, the app lists it. There is **one such card per session**, listing every batch it suspects. For each one you can write the batch size on just those rows — **★ One batch of 153** uses the days' total, or type the figure from the Statement of Marks — or say **they are separate batches** and leave them as counted. Nothing is changed until you press a button. The better fix is at the source: write **(batch 153)** beside the entry in the Yellow Book, and the card will not appear again.

**Duplicate?** names every source that carries a copy — whether one upload repeated itself or two different uploads both hold the work — and says how many of the copies are actually being counted.
- **Category III cards (v6)** — *Author count missing* (not counted until you give the number), *UGC list to confirm* (counted at the lower figure until the IQAC answers), *To confirm* (a reading the importer made, such as a type), and *Talk in F-2 and F-1?*.
- **For your information** — rows replaced by an annexure file, the 75% cut-off, a committee with nothing recorded, an IQAC confirmation.

Fixing a row clears its card. **Mark as checked** (or *Keep 5 h*, *Both are right*, *They're different — keep both*) puts a card away; it comes back by itself if its figures change. **Checked** at the top shows the cards you've put away, each with **Reopen**. Filter by session or by kind of card.

## Step 5 — Class length

Setup → **Sessions & class length** (or the *Class length* card on To check).

- If the Yellow Book's own hours show a different length — or a change during the year, such as 45-minute classes and then 1-hour online classes from the lockdown — it says *sheet hours suggest …* with a **use** button.
- **+ changes from a date** lets you add such a change yourself.
- Tick **Confirmed** once it is right.

## Step 6 — Annexures: check and complete your rows

Open **Annexures** and any annexure. Rows are grouped by session, one line each: date, work and hours. **Click a line** to open its form; every change saves as you type.

- **Hours** shows where the figure comes from: *rule*, *time* (a recorded time slot), *sheet* (hours written in the upload), *default*, *rest of day* (see Days), or *typed* (your own number, which always wins). A row with no hours offers **your usual** time for that work.
- **College work with no written time** (Annexure D-3) gets **your default hours** for its kind of work — a notice 1 h, a Google Form 1.5 h, minutes 1.5 h, a report 3 h, scholarship applications 2 h and so on; a lesson plan (C-4) 1 h. The app works the kind out from the text, or choose it in the row's *Kind of work*. Change the figures in Setup → Hour rules.
- Each row says where it **counts** — e.g. *counts in I(b) Examination duties* (hover for how that head is scored) — and links to the Yellow Book cell it came from.
- **Details** holds the **proof** (link or reference), status (pending / attached / verified), *Estimated*, **Don't count this row** (kept for the record, counted nowhere), a note, **Where the work was done** (on campus / off campus / online), and **Belongs in another annexure?** — move the row; its date, hours, proof and source stay, and later uploads send the same text to the new annexure.
- **The day of the week** is shown with every date — *Wed 18 Aug 2021* in lists and tables, and above each date box as *DATE · WED* — so you can place a record at a glance. The assessment period and the session windows stay plain dates.
- **Evaluation (B-4) has two numbers.** *Scripts* is what you marked on that date; *Batch (whole allotment)* is the size of the whole batch, from the Statement of Marks, when you marked it over several days. The rate follows the batch, and the row's hours say which it used — *5 scripts × 0.5 h (UG, batch 153 > 50)*. Leave *Batch* empty when the row is the whole batch. In the Yellow Book, write it as **(batch 153)** anywhere in the entry, e.g. *ENGA Paper 6\*5 scripts [TH evaluated] (batch 153)*; in an annexure file, use the *Batch* column; in an Evidence Ledger, put *(batch 153)* in Details.
- **Quizzes (C-3) count 3 h each** by default; a time written on the line, e.g. `[C-3; 3 h]` in the Yellow Book, wins over any default. Change the 3 in Setup → Hour rules (*Quiz — hours per quiz*). Other e-content, videos and presentations keep 5 h.
- **Invigilation is part of B-2** (it was Annexure B-3): *Exam conduct, Invigilation & OIC / JOIC work*, with the role *Invigilation* — it still counts hour for hour from the time written on the row. Old backups, files and tags that say B-3 are carried over as B-2 rows with that role. The Yellow Book's invigilation-hours column (T) is read as B-2 invigilation too; if the same day also has an invigilation line elsewhere, the column's hours count once and the line is set aside with that reason.
- **Videos (C-2) and e-content (C-3) have a Link column.** A YouTube address written in a line (`… youtu.be/rc7sO2Q5NjQ`) goes to *Link*, not into the title, and prints in the Link column of Annexure C-2.
- **The title column is *Title/Particulars*** on screen, in templates, exports and print.
- **The class log (A-1) prints one row per class day** — consecutive days are never joined into a date range.
- **“Examiner's meet / meeting” lines are exam meetings (B-7)**, not D-2 meetings.
- **Hour rules** are in Setup.

## Step 7 — Scores

**Whole period** shows Category I in every session (hours → points per head, and whether each session clears), Category II added up over the period, **Category III** (publications, projects, guidance, awards, talks — scored on the points table and added up over the period, with the lecture cap, UGC-list and IQAC checks), Category II + III, and work that is counted once. **II + III is a sum, so Category II alone can carry it past 90 while Category III is still 0** — the figure is shown, but it turns green only when Category III has met its own minimum of 20 too; until then it is amber (*II+III clears on Category II alone — Category III minimum 20 still unmet*) and the printed summary says the same. A last line, **Stage 1 → Stage 2 minimums**, is green only when Category I (every session; the two partial ones as chosen in Setup), Category II, Category III and II + III all clear.

Pick a **session** for its own page: **Category I** (each head as *"(a) Direct teaching · 117.25h ÷ 7.5 = 15.63 · cap 70 · at least 50 needed here · short by …"* with the annexures behind it, and why the Yellow Book's TOTAL row differs), **Category II**, **Category III**, **Days** and **To check** for that session.

## Step 8 — Days: time on campus

Scores → a session → **Days** lists each day: arrival–departure, classes, every activity with its hours, and the balance.

- A **meeting with no recorded duration gets the rest of the day**: time on campus minus classes and everything else recorded that day. Classes allotted but not taken that day are read as missed because of the meeting.
- **Needs review** shows days with **unaccounted time** (from 1 h, adjustable in Hour rules) and days with **more work than time on campus**.
- Evaluation, question setting, presentations, and anything marked off campus or online are not held against campus time.
- **Teaching-mode periods — online / hybrid** are set in Setup: add the dates teaching went online (COVID) and any hybrid stretch. *Month by month* shows what your records say, to help set the dates.

## Step 9 — Evidence Ledger: messages, e-mails, minutes, flyers

Much of your work is recorded only in WhatsApp groups, e-mails, minutes and notices. **Bring in records → Evidence Ledger** brings it in and checks it.

1. Bring the Yellow Book and any annexure files in first.
2. **Download the brief for the Claude project.** It lists what is recorded, where the file is thin (shortfalls, years with little recorded, work recorded one year but missing another, days with unaccounted time) and the exact **evidence ledger** format.
3. **Download the open questions.** This is the other half of the brief. The app first settles every card it can from your own records — a rule, the day's unaccounted time, the same work on another date, your usual hours, the ledger. What is left is where the answer was **never written down**, and only a raw source has it: times nobody recorded, missing dates, two sources that disagree, committees whose meetings were never logged, days with unexplained time on campus. They come out numbered, each with the record, its source and exactly what is needed. (The same button sits at *Questions and lists for the Claude project* on **To check**, and a single card's question can be copied with **Ask the Claude project**.)
4. In Claude, open your CAS Promotion project, attach the brief, the questions and your sources, and ask: *"Prepare the evidence ledger from these sources, following the brief, and answer the numbered questions."* (Set-up text for the project: `docs/CLAUDE-PROJECT.md` in the development folder.)
5. Back in the app, **Choose the ledger file** (or paste Claude's table) → **Add … and check them**. Bring in more ledger files whenever you like — items already in the ledger are skipped. An item is recognised by what it says (its date, activity, details, annexure and source reference) or by a **Ledger ID** if the file gives one, never by which sheet or row it sat on, so two ledger files may both have a sheet called "Evidence ledger" without being taken for each other, and a corrected version of a row lands on the item it corrects.
6. Before anything is added, the page says what it found: how many are new, how many are **already in the ledger**, how many are **outside the assessment period**, and any **Duplicate?** cards — two or more rows of that one file describing the same work on the same date under the same annexure, shown together so you keep whichever says most instead of counting the hours twice. Untick or re-tick any of them.
7. Each item then gets a verdict — **Not recorded** (add it as a row), **Recorded, not fully**, **More than the source shows**, **On another date?**, **Recorded** (use it as the row's proof). **Dismiss** anything irrelevant. A notice calling all HoDs to a meeting while you were head is marked **HoD then — presumed present**; adding it records the meeting with that note.
8. Work dated **outside the assessment period** is kept but scores nothing, so it is filed behind one line — *3 items outside the period, not counted* — with **Show them** when you want to look. Nothing is deleted.

Nothing is ever added to an existing row across a date that doesn't match. Where a ledger item and the row it is linked to carry different dates, the card reads **On another date?** and says which two dates disagree, rather than quietly merging one into the other.

If a ledger names the **Kind of work** for college work that carries no written time — minutes, a notice drafted, a Google Form, scholarship applications, magazine editing — that goes straight onto the row and decides which of your default hours applies (Setup → Hour rules). Where the column is blank the app works the kind out from the item's **Activity and Details only**: a quoted message, a note or a source reference never decides it.

### The college's own calendar

Holidays, closures, suspended classes, online-teaching spells, exam windows, session starts and ends and routine changes go in separately, under **Calendar records** on the same tab. It wants an `.xlsx` with one sheet named **Calendar records** and the columns *Date · Date to · Kind · Classes affected · Details · Source reference · Quote · Confidence*; **Calendar template (.xlsx)** beside the button gives you the shape. **Kind** must be one of nine: Holiday · College closed · Classes suspended · Online teaching · Exam period · Routine changed · Session start · Session end · Other. Anything else is shown to you and left out rather than guessed at, and so is a row with no date.

Each record becomes an **Annexure H-2** row and **scores nothing**. What it does is this: wherever you have recorded a class, duty or meeting on a day the college was *closed* or classes were *suspended*, **To check** raises a card showing **both** records with their sources side by side. It offers no button that changes anything — only *Both are right — I can explain it*, and links to open either record yourself. A **Holiday** deliberately raises nothing: evaluation, question setting and meetings on holidays are ordinary.

For a few items at a time, **Hand a few messages, screenshots or flyers over for reading** downloads them together with a short note — who you are, which record they belong to, and the exact ledger format to send back — so the whole set can be handed to whoever reads them. The app itself reads nothing and sends nothing anywhere.

## Step 10 — Print & submit

- **Checklist & complete file:** the dossier checklist, all annexures, or the complete file (proforma, summary, then every annexure).
- **Proforma** (Annexure B) and **Summary of API scores**: print (Save as PDF) or download Word.
- In the checklist, **Print** beside an annexure prints that one. For Word, open the annexure.
- Any single annexure also prints from its own page, with signature lines for the Incumbent, IQAC Coordinator and Principal.

---

## Troubleshooting

**My Yellow Book rows for an annexure aren't counted.** An individual annexure you uploaded overrides them. See Annexures → *Where each annexure's rows come from*; to restore them, remove that upload (Bring in records → *Your uploads* → **Remove upload**).

**A session's score fell after an update.** A total typed before the annexures existed is kept but not counted where annexure rows hold the same head. Its *Earlier total* card on To check lets you count it as well — only if it is different work — or delete it.

**Days shows nothing to check.** The session has no arrival/departure times. Upload the Yellow Book again to bring them in, or add them in Annexure H-7.

**My data disappeared.** Browser data is cleared by clearing browsing data, private windows, or another browser or computer. Restore your latest backup.

**"Save failed — edit to retry".** Make a small edit; if it persists, download a backup and reload.

**Is this official?** No — it follows the published rules; your college's committee certifies the final score.

---

*Created by Ritwik Balo. Based on G.O. 1373-Edn(CS) dt. 07.12.2017 and UGC Regulations 2016 (4th Amendment).*
