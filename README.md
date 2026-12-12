# Monthly Report Checker
**Team:** Team-Future
**Problem:** Sensitive records, Track A (monthly partner reports)
**Built at:** Houston Claude Code Impact Lab, December 12, 2026
📖 **Full guide:** [GUIDE.md](GUIDE.md) (how to use it, every check, how the code works, and the demo script)
## Introduction
The Programs Manager drops in the month's Airtable exports and, in seconds, gets a list of partner reports that look wrong (with the reason for each) and the partners who haven't reported yet.
## Who it's for
The **Programs Manager, Programs Facilitator and Senior Manager of Programs** at Montgomery County Food Bank. Each month they check about 90 partner reports by eye for typos and numbers that don't add up, and chase the partners who haven't reported, before totals go to leadership by the 8th, Houston Food Bank's survey by the 10th, and the ZIP file by the 15th. With this tool, they start from a short list of reports to look at instead of all 90.
## What it does
It reads the monthly report exports and runs common-sense checks on every report. Each suspicious report gets a plain-English reason, and when the rest of the form points to the right number, the tool suggests it. Staff review each flag, mark what they decided, copy reminder drafts for missing partners, and download the results as a spreadsheet.
**The tool never changes anything.** It doesn't write to Airtable or Link2Feed and doesn't send messages. A person decides every fix and sends every reminder.
## How to try it
1. Double-click `report-checker.html`. It opens in Chrome or Edge. Nothing to install, no internet needed.
2. Drag the CSV files from the `sample-data/` folder onto the page (all at once is fine). The tool recognises each file by its columns:
   - `p4a_partner_reports_nov.csv`: monthly reports (**required**)
   - `p4a_partner_reports_nov_by_zip.csv`: people by ZIP
   - `p4a_expected_reports_nov.csv`: who owes a report
   - `shared_partners.csv`: partner list (type, usual size)
   - `shared_zip_codes.csv`: service-area ZIP codes
   - `p4a_visits_deidentified.csv`: Link2Feed visits with a random code per person and no names (for the People by ZIP tab)
   - `partner_emails_MADE_UP.csv`: **invented** partner emails (`@example.org`) that fill in the To: line on email drafts. Optional.
   If a file has different column names, the tool matches them loosely ("Total Individuals" = `total_individuals`). If it still can't tell, it asks which column is which and remembers your answer.
3. Click **Check reports**.
4. Work through the **Problems** tab. Each report is one line (IDs · Urgency · Issue). Click to expand it and see the details, the related fields (✅/❗ with the expected number), and a decision box.
   The **Simple list** tab shows one line per problem (Report · Partner · Issue · Detail), including missing reports.
5. **📧 Email summary** (Problems or Simple list tab) drafts **one email with everything**: counts, every likely mistake, every item worth a check, the missing partners, and what's been reviewed. Set who receives it once in ⚙️ Settings, for example the Programs Manager. **📋 Copy summary** is for Teams or chat.
6. Open the **Missing reports** tab: click **✉️ Email draft** (or 📋 Copy for a text), check it, send it yourself, and tick "Sent". On a problem card, **✉️ Email partner to confirm** drafts a note listing what looks wrong.
7. **People by ZIP** tab: different people per ZIP code, each person counted once (from the visits file).
8. Click **Download** to save the full list, the simple list, the missing list or the ZIP counts as a spreadsheet.
Decisions, notes, settings and the reminder text are saved in this browser on this computer, so staff can close the page and pick up where they left off.
## The checks
| Level             | Check                                                                                                             |
| ----------------- | ----------------------------------------------------------------------------------------------------------------- |
| 🔴 Likely mistake | Age groups don't add up to total people                                                                           |
| 🔴                | Ethnicity groups don't add up to total people                                                                     |
| 🔴                | People-by-ZIP doesn't add up to total people                                                                      |
| 🔴                | More families than people (and spots when the two look swapped)                                                   |
| 🔴                | Too many people per family (default: more than 8, e.g. extra zeros typed)                                         |
| 🔴                | More veterans than people or adults                                                                               |
| 🔴                | Percent of food from MCFB outside 0–100                                                                           |
| 🔴                | Same partner sent more than one report                                                                            |
| 🟡 Worth a check  | Numbers left blank                                                                                                |
| 🟡                | People exactly equals families even though children are listed                                                    |
| 🟡                | ZIP code outside MCFB's service area                                                                              |
| 🟡                | Form report with no ZIP breakdown                                                                                 |
| 🟡                | Much bigger or smaller than the partner's usual size                                                              |
| 🟡                | Partner not on the expected list, a different report type than expected, or a Link2Feed partner who used the form |
| 🟡                | Mobile market date missing, outside the month, or on a holiday                                                    |
| 🟡                | Meals served filled in for a non-meal site, or blank for a meal site                                              |
| ⚪ For your info  | Sent after the due date (the 3rd of the next month by default)                                                    |
| 📋 Missing        | Partner owed a report but none came in                                                                            |
Thresholds (people per family, how big counts as unusual, the due date, and how far off a total must be to count as a likely mistake) can be changed under **⚙️ Settings** without touching code.
## Tested against the answer key
The food bank planted 15 issues in the sample data. **The checker catches all 15**, and it also flags 2 more reports worth a look (R30177 and R30178, where people equals families even though children are listed). Details are in [GUIDE.md](GUIDE.md#7-what-it-finds-in-the-sample-data).
## What's real and what's faked
**What Works today:**
- Every check above, on the sample exports
- Review decisions and notes, filters and search
- Missing-report list with editable reminder drafts
- **Email drafts** open in the staff member's own email app (a standard `mailto:` link). No email server, no password, and nothing is sent until a person presses Send.
- **Flexible columns:** loose name matching, a column-matching screen for unrecognised files (remembered for next time), and a warning when a column is missing and a check had to be skipped
- People by ZIP with each person counted once, from de-identified visits
- Expandable issue cards, and a simple one-line-per-problem list
- CSV downloads that open in Excel
**Faked or stubbed for the demo:**
- Data is the food bank's invented sample data (from the event pack), copied into `sample-data/`
- "Usual size" comes from the partner list's `families_per_week`, not from past months' reports
- Partner emails are invented (`@example.org`). Real partner contact details are private and aren't in the sample data. Staff can type the address in their email app, or keep a local `partner_id, email` file.
**Data:** Sample files only, in [`sample-data/`](sample-data/). No names of people served are used anywhere. Reports are by partner ID and totals.
## How it works
It's a single HTML file with plain JavaScript and no libraries. The browser reads the CSVs locally; nothing is uploaded. The check rules are in the `<script id="engine">` block, one numbered rule after another, so someone can read or change a rule in a few minutes. Claude Code was used to build the tool. The tool itself doesn't call any AI, so it runs with no API key, no account and no internet.
## What the food bank would need to use this
- **Exports from Airtable** each month, with the same column names as the sample files: monthly reports, people by ZIP, and the "who owes a report" checklist. If the real column names differ, change the `need` lists in `FILE_TYPES` at the top of the engine, or rename the columns in the export.
- **Link2Feed partners:** paste their numbers into the same reports export, as staff do today.
- **An owner:** the Programs Manager runs it after the reporting deadline (the 3rd) and again before totals go out on the 8th.
- **Where to keep it:** a shared drive. To share an update, replace the one HTML file.
## What we'd build next
1. **Compare with last month:** load the previous month's export and flag big jumps for each partner.
2. **Totals sheet:** a one-click summary of the cleaned totals for leadership (the 8th) and Houston (the 10th).
## Team
- [Ganesh Kota], [Builder, Idea person]
- [Bin Nguyen], [Idea person ]
- [Srikar Narayanan Srihari], [Idea person, tester]
- [Tejas Haveri], [design]
