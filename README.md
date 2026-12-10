# Right to Work Tracker

A compliance tracker for UK recruiters, staffing agencies and HR teams. It keeps a register of everyone you've placed or employed, works out when each person's follow-up right to work check is due, and flags any file that wouldn't protect you from a civil penalty today.

**Try it live:** [rsts24.github.io/right-to-work-tracker](https://rsts24.github.io/right-to-work-tracker/). Or open `index.html` in any browser. Sample data loads automatically.

## The problem

The penalty for employing someone without a valid right to work check is up to **£45,000 per worker for a first breach and £60,000 for a repeat breach**. Most breaches aren't deliberate. They come from admin gaps:

- **Missed follow-ups:** a time-limited permission expired and nobody re-checked.
- **Late checks:** the check was done after the person had already started work.
- **Missing evidence:** no dated copy of the check is on file, so the employer can't prove it happened.
- **New scope:** since **1 October 2026** the rules also cover people on worker contracts, individual subcontractors and platform workers, not just employees.

Agencies with hundreds of temps usually track this in a spreadsheet, which works until someone forgets to filter it.

## What it does

- **Next 90 days strip:** every follow-up check due in the next 90 days on a timeline. Overdue checks show as black dots.
- **Needs action cards:**
  - checks done after the start date
  - files with no evidence copy
  - missing expiry dates
  - follow-ups overdue or due within 28 days
  - leavers whose 2-year retention period is over, so their copies can be destroyed
- **Follow-up dates worked out from the check method:**

  | Check method | Follow-up |
  |---|---|
  | List A document / certified digital check (British or Irish passport) | None needed |
  | Home Office online check, settled status | None needed |
  | Home Office online check, time-limited permission | By the permission expiry date |
  | List B Group 1 document | By the permission expiry date |
  | List B Group 2 / Employer Checking Service (Positive Verification Notice) | Within 6 months of the check |

- **Reminder email:** one click copies an email asking the worker for a new share code before their deadline.
- **Register:** search, filter by status, and add, edit or delete records. Saved in the browser, with CSV export and import for backup.

## Sample data

`sample-data/register.csv` is a fictional register for a staffing agency, with 11 workers across care, warehousing, healthcare and platform delivery. Inside the app the sample dates move with today's date, so it always opens with live cases: an overdue follow-up, a check done after the start date, a missing evidence copy, and a leaver whose copies are due for destruction.

## Rules source

Home Office *Employer's guide to right to work checks* (1 October 2026 edition) and the illegal working code of practice. This is a reminder tool, not legal advice.

## Tech

One self-contained HTML file with plain JavaScript and no dependencies. Dates are handled as UTC day numbers, so timezone and daylight-saving changes can't shift a due date.
