# Monthly Report Checker: Full Guide

This guide explains the problem, what the tool does, how to use it step by step, how the code works, and what's needed to use it for real.

---

## Contents

1. [The problem](#1-the-problem)
2. [What the tool does](#2-what-the-tool-does)
3. [Who uses it](#3-who-uses-it)
4. [How to use it, step by step](#4-how-to-use-it-step-by-step)
5. [The screens](#5-the-screens)
6. [Every check, explained](#6-every-check-explained)
7. [What it finds in the sample data](#7-what-it-finds-in-the-sample-data)
8. [How it helps](#8-how-it-helps)
9. [Rules it follows](#9-rules-it-follows)
10. [Where the code is](#10-where-the-code-is)
11. [How to change it](#11-how-to-change-it)
12. [Using it for real](#12-using-it-for-real)
13. [Testing checklist](#13-testing-checklist)
14. [Demo script (90 seconds)](#14-demo-script-90-seconds)
15. [What to build next](#15-what-to-build-next)

---

## 1. The problem

### What happens today

1. Montgomery County Food Bank (MCFB) gives food to about **90 partners**: church pantries, school pantries, senior homes, shelters, meal sites and mobile markets.
2. Every month, each partner sends a **report** with numbers like:
   > "In November we served **191 families** and **672 people**: 244 kids, 283 adults, 145 seniors, 9 veterans. 511 people came from ZIP 77306..."
3. Most partners fill in an **Airtable form**. About 20 partners use **Link2Feed** (pantry software), and MCFB staff pull those numbers themselves.
4. MCFB staff (the **Programs Manager** and **Programs Facilitator**) collect all the reports and add them up.
5. The totals go out on strict deadlines:
   | Due | What goes out |
   |---|---|
   | 3rd of the month | Partners' reports due to MCFB |
   | 8th | Totals to MCFB leadership |
   | 10th | Houston Food Bank's survey |
   | 15th | ZIP code file to Houston Food Bank |

### What goes wrong

| Problem | Example from the sample data |
|---|---|
| **Typing mistakes.** Volunteers fill in the forms, and typos happen. | 540 families but **189,400 people** (should be 1,894) |
| **Numbers swapped.** Families typed in the people box and the other way round. | **1,488 families** but only **536 people** |
| **Parts don't add up.** Ages, ethnicity or ZIP codes don't match the total. | Ages add up to 1,706, but the total says 1,219 |
| **Sent twice.** The same report is submitted two times. | Partner P-051 sent identical reports R30150 and R30151 |
| **Missing reports.** Some partners never send one. | P-010, P-061 and P-081 |
| **Odd details.** A wrong ZIP, blank fields, a market on a holiday. | Mobile market dated Thanksgiving Day |

**Today, staff find all of this by eye**, opening reports one by one, under deadline. If they miss one, **a wrong number goes into an official report.**

---

## 2. What the tool does

```
  Airtable exports (CSV)           Report Checker                 Staff get
  ─────────────────────            ──────────────                 ──────────────────────────
  • Monthly reports         ──▶    runs ~20 checks on     ──▶     🔴 Likely mistakes + reason
  • People by ZIP                  every report                   🟡 Worth a check + reason
  • Who owes a report              finds missing partners         📋 Missing partners
  • Partner list                   suggests the right number      ✉️  Reminder drafts
  • Service-area ZIP codes                                        ⬇  Spreadsheet of results
```

In one sentence: **it reads the month's reports, flags the ones that look wrong with a plain reason, lists who hasn't reported, and lets staff record what they decided.**

What it does **not** do:
- ❌ It does not change anything in Airtable or Link2Feed.
- ❌ It does not send any message to partners.
- ❌ It does not upload data anywhere or use AI while running.

**A person makes every decision.**

---

## 3. Who uses it

| | |
|---|---|
| **Main user** | The **Programs Manager** at MCFB *(confirm the name with food bank staff)* |
| **Also useful for** | Programs Facilitator, Senior Manager of Programs |
| **When** | Each month, after reports are due (around the 4th), and again before totals go out on the 8th |
| **What they need** | A Windows or Mac computer with Chrome or Edge. Nothing to install. |

---

## 4. How to use it, step by step

### Step 1: Get the files

**For the demo:** use the 7 files in the `sample-data/` folder. Pick them **all at once** (Ctrl+A in the file picker).

**For real use:** export these from Airtable as CSV:

| File | What it is | Needed? |
|---|---|---|
| Monthly reports | One row per partner report | **Required** |
| People by ZIP | People served per ZIP code, per report | Recommended |
| Who owes a report | The checklist of partners expected to report | Recommended (finds missing reports) |
| Partner list | Partner type and usual size | Recommended (size checks) |
| Service-area ZIP codes | MCFB's 21 ZIP codes | Optional |
| Link2Feed visits (no names) | One row per visit, with a random code per person | Optional (People by ZIP tab) |
| Partner emails | `partner_id, email`, kept on your computer | Optional (fills in To: on email drafts) |

**Which file does each check need?** Only the monthly reports file is required. Each other file switches on more checks. If one is missing, the results page lists which checks were skipped.

| File | Checks and features it switches on |
|---|---|
| Monthly reports | Extra zeros, families/people swapped, ages and ethnicity add up, blanks, veterans, duplicates, market dates, late reports, totals |
| Reports by ZIP | ZIP total matches people, "no ZIP breakdown", the Houston ZIP file on the Totals tab |
| Service-area ZIPs | "ZIP outside service area", town names |
| Who owes a report | Missing reports and reminders, "not on the expected list", Link2Feed partner used the form |
| Partner list | "Much bigger or smaller than usual", meal-site checks, partner type and town on each card |
| Link2Feed visits | People by ZIP tab (each person counted once) |
| Partner emails | Fills in the To: line on email drafts |

The tool itself has **no software dependencies**: no install, no internet, no libraries, no API key. It needs a modern browser (Chrome or Edge), and the email buttons use the computer's default email app.

**Different column names?** The tool matches names loosely, so "Total Individuals", "total_individuals" and "TotalIndividuals" are all the same. If it still doesn't recognise a file, a yellow box asks *"What is this file?"* and *"Which column is total people?"* using drop-downs. Your answer is remembered for files with the same columns. If an optional column is missing, the results page says which check was skipped.

### Step 2: Open the tool

Double-click **`report-checker.html`**. It opens in your browser.

### Step 3: Add the files

- **Drag** all the CSV files onto the dashed box, **or click** the box and pick them (Ctrl+A selects all).
- Each file you add turns **green ✅**. The tool works out which file is which by itself.

### Step 4: Click **▶ Check reports**

### Step 5: Review the problems

- Look at the **summary tiles** at the top.
- The **⚠️ Problems** tab shows one short line per report: **IDs · Urgency · Issue**. Start with the red ones.
- **Click a line to expand it.** You'll see:
  - **Details:** what's wrong, in plain words, plus anything else noticed on that report
  - **Related fields:** total people, total families, and the age, ethnicity and ZIP checks, each marked ✅ or ❗ with the **expected** number when the tool can work it out
  - **See all numbers:** every field on the report
- Contact the partner if needed. **✉️ Email partner to confirm** opens a draft in your email app listing what looks wrong. Check it and press Send yourself.
- **Fix the number in Airtable yourself.**
- Pick a decision, add a note, and click **Save**:
  - *Mistake: contacting partner*
  - *Fixed in Airtable*
  - *Not a mistake*

### Step 5a: Send one summary email

**📧 Email summary** (on the Problems and Simple list tabs) opens **one** email draft with everything in it:
- the counts (received, likely mistakes, worth a check, missing, reviewed so far)
- every likely mistake and every item worth a check, one line each, with your decision and note if you've made one
- every missing partner, and whether a reminder was sent

Set who receives it once in **⚙️ Settings → Send the summary email to** (for example the Programs Manager). If the message is too long for a draft link, the tool copies it, and you press **Ctrl+V** in the draft. **📋 Copy summary** puts the same text on the clipboard for Teams or chat.

**Emails to partners** are one per partner. If a partner has problems on more than one report, the email lists all of them.

### Step 5b: The simple list

The **📄 Simple list** tab shows **one line per problem** (Report · Partner · Issue · Detail · Status), including missing reports. Use it for a quick overview or to share with your manager. **⬇ Download simple list** saves it as a spreadsheet.

### Step 6: Chase missing reports

- Open the **📋 Missing reports** tab.
- Edit the reminder text on the right if you want.
- Click **✉️ Email draft** to open the reminder in your email app (Outlook, Gmail...), or **📋 Copy** to paste it into a text. **Check it and send it yourself.**
- Tick **Sent**.

### Step 7: Download

- **⬇ Download problem list** saves every flag with your decisions and notes, and opens in Excel.
- **⬇ Download missing list** saves who's missing and whether a reminder was sent.

### Step 7b: People by ZIP (each person counted once)

If you added the Link2Feed visits file, the **📍 People by ZIP** tab shows, for the chosen month:
- **visits** vs. **different people**, since one person can visit many times
- for each ZIP: visits, different people, people in their households, and anonymous visits
- ZIPs outside the service area, and visits with no ZIP

Each person is a **random code**. No names are used. **⬇ Download ZIP counts** saves it for Houston's ZIP file.

### Step 7c: Totals for leadership and Houston

The **📊 Totals** tab shows every total (families, people, ages, veterans, ethnicity) **as reported** next to **after suggested fixes**. The second column leaves out duplicate reports and uses the likely-right number where the tool found one, unless you marked the report "Not a mistake". It updates as you make decisions. It also shows **people by ZIP from the form reports** for Houston's ZIP file. Both download as CSV.

> Fix the numbers in Airtable first. The Totals tab is there to check the effect and to plan, not to replace Airtable.

### Step 7d: Print, and share progress

- **🖨 Print summary** opens a one-page summary (counts, every problem and missing report with its status, and totals) to print or **save as PDF** for leadership.
- **💾 Save progress** saves your decisions, notes, "Sent" ticks and settings to a small file. A colleague (or you on another computer) opens it with **📂 Open progress**, then loads the same month's files and carries on.

### Step 8: Come back later

Your decisions, notes and settings are **saved in this browser**. Close it, come back tomorrow, load the same files, and pick up where you left off.

---

## 5. The screens

### Screen 1: Load files
```
┌──────────────────────────────────────────────────────────┐
│ 🍎 Monthly Report Checker                     ⚙️ Settings │
├──────────────────────────────────────────────────────────┤
│  1. Add this month's exports                             │
│  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐   │
│        📂 Drag files here or click to choose             │
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘   │
│  ✅ Monthly reports   ✅ Reports by ZIP   ✅ Who owes...   │
│  🔒 Your files stay on this computer.                     │
│  [ ▶ Check reports ]                                      │
└──────────────────────────────────────────────────────────┘
```

### Screen 2: Results
```
┌──────────────────────────────────────────────────────────┐
│  90 reports │ 🔴 10 likely │ 🟡 5 check │ 📋 3 missing │ 0/15│
│                                                          │
│ [⚠️ Problems] [📄 Simple] [📋 Missing] [📍 ZIP] [✅ Clean] │
│  [All levels ▾] [Not reviewed yet ▾] [🔎 search]  [⬇]     │
│                                                          │
│  🔴 R30113 · P-014 · Church pantry          Not reviewed │
│   • Too many people per family. 189,400 people for 540   │
│     families... other parts add up to 1,894.             │
│  🔴 R30129 · P-030 · Church pantry          Not reviewed │
│   • Families and people swapped? ...                     │
└──────────────────────────────────────────────────────────┘
```

### Screen 3: Report detail (click any report)
```
┌──────────────────────────────────────────────────────────┐
│  R30113 · Partner P-014                       ✕ Close    │
│  🔴 Too many people per family ...                        │
│  💡 Age, ethnicity and ZIP parts all agree on 1,894.      │
│                                                          │
│  Families ........... 540                                │
│  People ............. 189,400                            │
│  Ages added up ...... 1,894   ❌ doesn't match people     │
│  Ethnicity added up . 1,894   ❌ doesn't match people     │
│  ZIP codes added up . 1,894   ❌ doesn't match people     │
│                                                          │
│  Your decision: ( ) Mistake ( ) Fixed ( ) Not a mistake  │
│  Note: [ Called partner, real number is 1,894 ]  [Save]  │
└──────────────────────────────────────────────────────────┘
```

### Screen 4: Missing reports
```
┌───────────────────────────────┬──────────────────────────┐
│ 3 partners haven't reported   │ Reminder draft           │
│ P-010 Church   [📋 Copy] ☐Sent │ "Hi {partner} team, we   │
│ P-061 School   [📋 Copy] ☐Sent │  haven't received your   │
│ P-081 Shelter  [📋 Copy] ☐Sent │  {month} report yet..."  │
└───────────────────────────────┴──────────────────────────┘
```

---

## 6. Every check, explained

**Main issue vs. knock-on effects:** when one typo explains everything else (for example, extra zeros in total people make ages, ethnicity and ZIP codes all "not add up"), the card shows **one issue**, and the knock-on checks appear under *Related fields*. That stops one mistake from looking like four.

**Levels:**
- 🔴 **Likely mistake:** almost certainly wrong. Fix it before totals go out.
- 🟡 **Worth a check:** could be right, but a person should look.
- ⚪ **For your info:** not a problem with the numbers (for example, sent late).

| # | Check | Level | Why it matters | Example |
|---|---|---|---|---|
| 1 | Numbers left blank | 🟡 | Was it zero, or forgotten? | Veterans: blank |
| 2 | More families than people | 🔴 | Every family has at least one person | 1,488 families, 536 people |
| 2b | Families and people swapped | 🔴 | If the other parts add up to the families number, the two boxes were swapped | Parts add to 1,488 = families |
| 3 | Extra zeros in total people | 🔴 | Total people is exactly 10×, 100× ... what the rest of the form adds up to | 189,400 vs 1,894 |
| 3a | Too many people per family (> 8) | 🔴 | When it isn't a clean extra-zeros typo | |
| 3b | People equals families, but children are listed | 🟡 | Families may have been typed into the people box | 585 = 585, with 179 kids |
| 4 | Age groups ≠ total people | 🔴/🟡 | 0–17 + 18–64 + 65+ must equal total people | 1,706 vs 1,219 |
| 5 | Ethnicity groups ≠ total people | 🔴/🟡 | The five groups must equal total people | |
| 6 | ZIP code counts ≠ total people | 🔴/🟡 | Houston's ZIP file must match the totals | 516 vs 320 |
| 7a | No ZIP breakdown on a form report | 🟡 | Houston's ZIP file needs it | |
| 7b | ZIP outside the service area | 🟡 | Typo, or someone from outside the area | 77339 |
| 8 | More veterans than people or adults | 🔴 | Impossible | |
| 9a | % food from MCFB outside 0–100 | 🔴 | Impossible | 150% |
| 9b | Meals served on a non-meal site, or blank for a meal site | 🟡 | Wrong field filled in | |
| 10 | Duplicate submission | 🔴 | Counting both doubles the partner's people. The **first** report sent is kept (marked ⚪ "has a duplicate") and the later one is flagged 🔴 | R30151 repeats R30150 |
| 11 | Much bigger or smaller than usual (≥ 2× or ≤ 40%) | 🟡 | Compared with the partner's usual families per week | 2.6× usual |
| 12a | Not on the expected list | 🟡 | New partner, or wrong partner ID | |
| 12b | Different report type than expected | 🟡 | School vs. pantry mix-up | |
| 12c | Link2Feed partner used the form | 🟡 | Could be counted twice | |
| 13 | Mobile market date missing, outside the month, or on a holiday | 🟡 | Wrong date typed | Thanksgiving Day |
| 14 | Sent late (after the 3rd) | ⚪ | For follow-up, not a number problem | 1 day late |
| — | **Missing report** | 📋 | Partner owed a report and none came in | P-010 |

**"Off by" rule (checks 4–6):** if a total is off by **more than 2%**, it's 🔴. If it's off by less, it's 🟡. You can change this in Settings.

**Suggested number:** when ages, ethnicity and ZIP codes all add up to the **same** number but the total is different, the tool shows that number as the likely right one.

---

## 7. What it finds in the sample data

Using the 5 files in `sample-data/` (November 2026):

| Result | Count |
|---|---|
| Reports checked | 90 |
| 🔴 Likely mistakes | 9 reports |
| 🟡 Worth a check | 5 reports |
| ⚪ For your info only (sent late, or the kept copy of a duplicate) | 30 reports |
| ✅ Clean | 46 reports |
| 📋 Missing | 3 partners (P-010, P-061, P-081) |

**All flagged reports:**

| Report | Partner | What the tool says |
|---|---|---|
| R30113 | P-014 | 189,400 people for 540 families. Other parts say **1,894** |
| R30160 | P-060 | 31,100 people for 89 families. Other parts say **311** |
| R30129 | P-030 | Families and people **swapped** (1,488 / 536) |
| R30162 | P-063 | Families and people **swapped** (722 / 247) |
| R30148 | P-049 | Ages add up to 1,706, but the total says 1,219 |
| R30186 | P-091 | Ages add up to 1,258, but the total says 899 |
| R30145 | P-046 | ZIP codes add up to 516, but the total says 320 |
| R30181 | P-086 | ZIP codes add up to 4,299, but the total says 2,388 |
| R30151 | P-051 | **Duplicate submission**: same numbers as R30150 (keep R30150) |
| R30155 | P-055 | ZIP **77339** is outside the service area |
| R30158 | P-058 | Veterans and Asian left **blank** |
| R30177 | P-079 | People = families (585), but 179 children listed |
| R30178 | P-080 | People = families (358), but 136 children listed |
| R30184 | P-089 | Mobile market dated **Thanksgiving Day** |

### Checked against the food bank's answer key

The food bank planted **15 issues** in this data and listed them in an answer key (in the event repo, `data/answer-keys/`).

**Result: 15 of 15 caught.** ✅

| Answer key says | Our tool says |
|---|---|
| Extra zeros (R30113, R30160) | Extra zeros in total people |
| Households and individuals swapped (R30129, R30162) | Families and people swapped |
| ZIP total doesn't match individuals (R30145, R30181) | ZIP total doesn't match people |
| Age bands don't add up (R30148, R30186) | Age groups don't add up |
| Duplicate submission (R30151) | Duplicate submission |
| ZIP outside MCFB's service area (R30155) | ZIP outside service area |
| Blank instead of 0 (R30158) | Blank instead of 0? |
| Date matches no distribution (R30184) | Market date is a holiday (Thanksgiving) |
| No report by the 8th (P-010, P-061, P-081) | No report received |

**Found on top of the answer key:** R30177 and R30178, where people exactly equals families even though children are listed. That's worth a staff check. We also list 29 late reports for information, and a People by ZIP count from the visits file.

### People by ZIP (November 2026, sample visits file)

| | |
|---|---|
| Visits | 3,963 |
| Different people (counted once) | **1,814** |
| Visits per person | 2.1 |
| Anonymous visits | 193 |

Counting visits would more than double the number of people served.

---

## 8. How it helps

| Before | After |
|---|---|
| Opens **90 reports** one by one | Sees the **~15 that need attention**, sorted by how serious they are |
| Checks the math by eye | Every report gets **the same ~20 checks, every time** |
| A typo like 189,400 can reach Houston's report | It's caught, with the **likely right number** suggested |
| Works out what went wrong alone | A **plain reason** for every flag |
| Keeps a paper checklist of who reported | **Automatic missing list** with ready reminders |
| No record of what was checked | **Decisions and notes saved** and downloadable |

**Time:** hours of checking become about **20 minutes** of reviewing.
**Accuracy:** fewer wrong numbers reach **leadership, Houston Food Bank and funders**.

---

## 9. Rules it follows

These are the food bank's rules for this event, and the tool follows all of them.

| Rule | How the tool follows it |
|---|---|
| Start from an export that exists | It reads Airtable CSV exports. No live connection. |
| Hand back something usable on Monday | A screen plus Excel/CSV downloads |
| Nothing writes into Airtable or Link2Feed | It only reads files. Staff make every fix. |
| A person approves anything that goes out | Reminders are drafts that staff copy and send themselves |
| Know who runs it | Programs staff, on their own computer |
| Use IDs, not names | Partner IDs and totals only. No names of people served. |
| Name the owner | Programs Manager *(confirm the name)* |
| Show input and output | Demo: files in → flags out → person decides |
| Privacy | Files never leave the computer. No AI or internet needed to run it. |

---

## 10. Where the code is

Everything is in **one file: `report-checker.html`**. No libraries, no server, no API keys.

```
report-checker.html
├── Part 1: Screens (HTML + CSS)     ← what the user sees
│     • Load view (upload box, file list, Check button)
│     • Results view (tiles, tabs, problem list, missing list)
│     • Settings window
│     • Report detail window
│
├── Part 2: CHECK ENGINE  <script id="engine">   ← the brain
│     • DEFAULT_SETTINGS     the default limits (8 per family, 2%, ...)
│     • parseCSV()           reads a CSV file
│     • FILE_TYPES           how each file is recognised by its columns
│     • detectType()         picks the file type
│     • analyze()            ALL THE CHECKS, numbered 1–14, plus missing reports
│
└── Part 3: SCREEN CODE  <script>   ← clicks and buttons
      • readFiles()          loads dropped files
      • run()                runs the checks and shows results
      • renderTiles()        the summary numbers
      • renderProblems()     the problem list and filters
      • renderMissing()      missing list, copy reminder, "Sent" boxes
      • openDetail()         the report pop-up and decision form
      • download()           creates the CSV files
      • Settings             reads and saves the limits
```

**Where things are saved:** in the browser's local storage on that computer. Nothing goes to a server.

| Saved item | Key |
|---|---|
| Settings | `rc_settings` |
| Decisions and notes | `rc_review_<month>` |
| "Sent" ticks | `rc_sent_<month>` |
| Reminder text | `rc_reminder` |

---

## 11. How to change it

### Change a limit (no code)
Click **⚙️ Settings**. You can change:
- the due date,
- the most people per family,
- how big or small counts as "unusual",
- how far off a total must be to count as a likely mistake.

### Add a new check (a little code)
Inside `analyze()`, add a block like this next to the other numbered checks:

```js
// 15. Example: more children than people
if (n.age_0_17 !== null && ppl !== null && n.age_0_17 > ppl) {
  add(3, "More children than people", `${fmt(n.age_0_17)} children but only ${fmt(ppl)} people.`);
}
```
- `add(level, title, reason)` where level is `3` = 🔴, `2` = 🟡, `1` = ⚪
- `n.<column>` is the number from that column (or `null` if blank)

### If the real Airtable column names are different
Edit `FILE_TYPES` near the top of the engine. Each file type lists the columns it needs. Either change those names to match the real export, or rename the columns in the export.

---

## 12. Using it for real

### Ready now
- ✅ Nothing to install, no login, no internet
- ✅ Private: files stay on the computer
- ✅ One file that can live on a shared drive
- ✅ Limits can be changed without code
- ✅ Results download to Excel

### Confirm with food bank staff before Monday
| Question | Why |
|---|---|
| Are the real Airtable column names the same as in the sample files? | If not, update `FILE_TYPES` (5-minute fix) |
| Are these the checks you do by eye? Anything missing? | Add their rules |
| Is 8 people per family the right limit? Is the 3rd the right due date? | Adjust Settings |
| Who will own this tool? | Put their name in the README |

### Known limits
- Decisions are saved **per browser, per computer**. If two people share the work, use the downloaded spreadsheet as the shared record.
- "Usual size" comes from the partner list's *families per week*, not from last month's reports.
- Link2Feed numbers need to be pasted into the same export, as staff do today.

---

## 13. Testing checklist

Use the files in `sample-data/`.

- [ ] Open `report-checker.html`. The load screen appears.
- [ ] Add all 7 files. All 7 boxes turn green ✅.
- [ ] Add a CSV with unknown columns. A yellow box asks what it is and which column is which.
- [ ] Click **✉️ Email partner to confirm** on R30113. Your email app opens a draft. Nothing is sent.
- [ ] Click **Check reports**. The tiles show **90 / 9 / 5 / 3 / 0 of 14**.
- [ ] Click the **R30113** line. It expands: total people 189,400 ❗, Expected ~1,894, and the age, ethnicity and ZIP checks show "Does not match".
- [ ] Choose "Mistake: contacting partner", add a note, and click Save. The status changes and the tile shows **1/14**.
- [ ] Set the filter to "Reviewed". R30113 appears.
- [ ] Refresh, reload the files, and check again. The decision is still there.
- [ ] Missing tab shows **P-010, P-061, P-081**.
- [ ] **Copy reminder**, then paste into Notepad. The text includes the partner and "November 2026".
- [ ] Tick **Sent**, then refresh and reload. It's still ticked.
- [ ] **Download problem list** and open it in Excel. The decision and note are there.
- [ ] Settings: change max people per family to **4** and save. More reports are flagged. Then reset to defaults.
- [ ] Set the level filter to "All levels" and search "P-051". R30151 shows 🔴 Duplicate and R30150 shows ⚪ Has a duplicate.
- [ ] **Simple list** tab: 17 lines (14 reports + 3 missing).
- [ ] **People by ZIP** tab: November shows 3,963 visits and 1,814 different people.
- [ ] Load **only** the reports file. It still works, with fewer checks and a "missing" tile that asks for the file.

---

## 14. Demo script (90 seconds)

| Time | Say | Show |
|---|---|---|
| 0:00 | "Every month, MCFB's Programs Manager checks about 90 partner reports by eye before the numbers go to Houston Food Bank. Typos slip through." | Title screen |
| 0:15 | "They export from Airtable, as they do today, and drop the files in. Nothing is uploaded, and it works offline." | Drag the 5 files, ✅ |
| 0:25 | "In a second: 9 likely mistakes, 5 worth a check, 3 partners missing. It caught all 15 issues the food bank planted." | Tiles |
| 0:35 | "Like this one: 189,400 people. Everything else on the form says 1,894, so it's two extra zeros." | Expand R30113 |
| 0:50 | "The tool never changes Airtable. The staff member decides, fixes it, and records why." | Mark as mistake + note |
| 1:00 | "Missing partners get a ready reminder that staff send themselves." | Missing tab, Copy |
| 1:10 | "They download the results for the record. Owner: the Programs Manager. Usable Monday." | Download → Excel |
| 1:20 | "Hours of checking become 20 minutes, and fewer wrong numbers reach Houston." | Back to tiles |

---

## 15. What to build next

1. **Compare with last month:** load the previous export and flag big jumps for each partner.
3. **Totals sheet:** a one-click summary of the cleaned totals for leadership (the 8th) and Houston (the 10th).
