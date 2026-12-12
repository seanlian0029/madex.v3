# MADEx 2026 Registration — Team Sync Build

This is the GitHub Pages version of the MADEx registration portal. It retains the Google OAuth Web Client ID, browser API key, Google Identity Services token flow, and spreadsheet ID from the latest ZIP you supplied.

## Files to upload

Upload these files to the root of your existing GitHub repository:

- `index.html`
- `style.css`
- `script.js`
- `api.js`
- `auth.js`
- `config.js`

## 1. Google Spreadsheet configuration

The existing `config.js` retains the Spreadsheet ID from your uploaded project. If you need to change spreadsheets, replace only `spreadsheetId` with the ID between `/d/` and `/edit` in the Google Sheets URL.

Required tabs:
- `RECORD`
- `INFORMATION`
- One manually-created Team tab for each Team name you intend to use (for example, COMPASSION, COURAGEOUS, or FAITH).

The website does not create Team tabs.

## 2. RECORD tab — student lookup

| Column | Field |
|---|---|
| A | Student Number |
| B | Student Name |
| C | Course |

## 3. INFORMATION tab — master registration database

| Column | Field |
|---|---|
| A | Student Number |
| B | Student Name |
| C | Course |
| D | Section |
| E | Gender |
| F | Age |
| G | Contact Number |
| H | Batch |
| I | Payment Status |
| J | 1st Payment Amount |
| K | 1st Payment Date |
| L | 2nd Payment Amount |
| M | 2nd Payment Date |
| N | 3rd Payment Amount |
| O | 3rd Payment Date |
| P | Left untouched by this website |
| Q | Bus No. |
| R | Team |
| S | Other Remarks |

**Column P is intentionally not written during SUBMIT or UPDATE.** The website updates `A:O` and `Q:S` as separate ranges.

## 4. Team dropdown and manually-created Team tabs

- The Team dropdown has no hardcoded team list.
- It loads unique, non-empty Team names from `INFORMATION!R2:R`.
- The dropdown includes `Other` so you can enter the first student/team name.
- Before saving a student under a new Team, manually create a Google Sheets tab with the same name as the Team.
- The saved Team name is matched to the existing tab (case-insensitive); the exact tab title is saved back into `INFORMATION!R`.
- After a successful save, the new Team name is available in the dropdown because it now exists in INFORMATION.
- If the Team tab does not exist, the website stops before saving and explains that you must create it manually.
- If the selected Batch section does not exist in that Team tab, the website stops before saving and asks you to add the section manually.
- If the last student assigned to a Team is removed or reassigned, the Team name no longer appears in the dropdown after the Team value is no longer present in INFORMATION.

### Required Team tab layout

Use the following structure in columns A:J on every Team tab:

| Column | Field |
|---|---|
| A | No. (automatic sequential number) |
| B | Student No. |
| C | Student Name |
| D | Course |
| E | Section |
| F | Gender |
| G | Age |
| H | Contact No. |
| I | Bus |
| J | Team |

Each Batch section must contain:
1. A merged/title row with the batch name (for example, `Batch 1`).
2. A header row with `No.`, `Student No.`, `Student Name`, `Course`, `Section`, `Gender`, `Age`, `Contact no.`, `Bus`, and `Team`.
3. At least one blank, formatted student row immediately below the headers. The first row may have `1` in Column A and the other cells blank, as in your screenshot.

Keep one blank spacer row between Batch sections, as shown in your template. You can add additional Batch sections manually when needed.

## 5. What happens on SUBMIT

1. The website searches the Student Number in `RECORD!A:C`.
2. It checks that the selected Team tab exists.
3. It checks that the selected Batch section exists in that Team tab.
4. It saves the master record in `INFORMATION`.
5. It adds the student to the correct Team tab and Batch section.
6. It numbers students sequentially in Column A.
7. When a Batch section runs out of its formatted student rows, the website inserts another row and copies the previous student row's formatting.

The Team roster columns are populated from INFORMATION:
- B: Student Number
- C: Student Name
- D: Course
- E: Section
- F: Gender
- G: Age
- H: Contact Number
- I: Bus No.
- J: Team

## 6. What happens on UPDATE

- Changes to student details update both INFORMATION and the Team roster.
- If the Batch changes, the student is removed from the old Batch section and added to the new Batch section.
- If the Team changes, the student is removed from the old Team tab and added to the new Team tab in the selected Batch.
- The old Batch is compacted and its No. column is renumbered.
- The destination Batch is numbered sequentially.
- Payment information and payment dates remain in INFORMATION; Team tabs contain the roster fields only.
- The student is identified by Student Number in Team tab Column B, so students with the same name are not confused.
- If the old Team tab is missing, the website stops and asks you to restore it before updating.

When a student is moved out of a Batch, their roster entry is removed and the remaining entries shift up. The last row is kept as a blank entry row for the next student; the physical sheet row is not deleted.

## 7. Bus count

**Total Inside the Bus** is read-only and counts students with the same Batch AND Bus No. in `INFORMATION` (Batch in Column H, Bus No. in Column Q). It does not combine different batches.

Example:
- Batch 1, Bus 1: 7 students → displays 7 when Batch 1 and Bus 1 are selected.
- Batch 2, Bus 1: 4 students → displays 4 when Batch 2 and Bus 1 are selected.

The current student being registered is included in the preview count. For an existing record, the count includes that student only when the selected Batch + Bus matches the student's currently saved Batch + Bus. The count refreshes when Batch or Bus No. changes and after a successful save.

## 8. Other website behavior

- When Google is disconnected, the registration form stays hidden.
- Student Number formatting automatically inserts hyphens as `YYYY-MM-NNNNN`.
- Student Name and Course are retrieved from RECORD columns B and C.
- Existing INFORMATION records load as UPDATE; new registrations load as SUBMIT.
- After a successful SUBMIT or UPDATE, the form clears and confirms `[Student Name] is Recorded.` or `[Student Name] is Updated.`
- The total-in-information counter counts non-empty Student Numbers in `INFORMATION!A2:A`.
- Total Amount Paid adds the three payment amounts in J, L, and N.
- Payment dates are not editable in the website. A date is added when a payment amount is newly entered or changed; unchanged payment amounts retain their original dates.

## 9. Deploy on GitHub Pages

1. Extract the ZIP.
2. Replace the six website files in the root of your existing GitHub repository.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
5. Open the published GitHub Pages website over HTTPS.
6. Connect Google and test using a copy of your spreadsheet first.
7. After updating files, use `Ctrl + Shift + R` to force-refresh the website.

## 10. Google Cloud checks

The existing API key and OAuth Web Client ID are retained.

- Google Sheets API must be enabled in the Google Cloud project.
- The GitHub Pages origin must be listed under OAuth Web Client **Authorized JavaScript origins**.
- If the API key has HTTP referrer restrictions, allow your GitHub Pages origin.
- The signed-in Google account must have Editor access to the spreadsheet.
- The allowed email is still `scholarship@grc.edu.ph` in `config.js`.

Do not place OAuth client secrets, access tokens, or service-account private keys in GitHub. The browser API key and OAuth Client ID are public client identifiers. The frontend email allowlist is not a substitute for Google account and spreadsheet permissions.

## 11. Important testing note

The website uses Google Sheets `batchUpdate` requests to apply the master-record and roster changes together. This prevents a partial write if Google rejects a request, but simultaneous submissions by different staff can still race because this is a browser-only application without a server-side lock.

Before using live student records, test on a copy of the spreadsheet:
- Submit a new student.
- Submit a second student to the same Team and Batch (confirm a new formatted row is inserted).
- Update ordinary details.
- Move a student to another Batch.
- Move a student to another Team.
- Confirm payment amounts and dates remain correct.
- Confirm Column P is unchanged.
- Confirm Bus count includes all batches.
