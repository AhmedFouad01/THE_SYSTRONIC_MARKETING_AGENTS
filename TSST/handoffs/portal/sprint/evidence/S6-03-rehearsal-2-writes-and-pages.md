# Second rehearsal: pages in a browser, writes through `next`, then the old release on the written database (2026-11-29)

**Verdict: passed, with stated limits.** After `next` had written rows in the new shape, night 1's release started on that database, answered every read without a server error, showed no new column to a client, opened every page, accepted a decision of its own, and `next` then started again on top of it. The stop point of the release plan now has an answer for the cases below; it is not "not known" any more for them.

Approval: Ahmed, 2026-11-29, "موافق على البروفة" (to: do the second rehearsal before night 2; it needs a restored production copy). Terms as the first (`evidence/S6-03-rehearsal-036-038.md`, `tickets/S1-02.md`): one locked folder on the Mac, a throwaway PostgreSQL 16 on a Unix socket, counts and names only, no row value in chat or in any file here, no screenshot, same-day clean-up (Ahmed deletes the folder by hand). Nothing on the server was read or written.

## Source and set-up
- **The same dump as the first rehearsal**: `2026-11-20.sql.gz` (sha256 `994ad929…58cea`), because the off-server copy has no newer one (`LAST_RUN.txt` still reads 2026-11-21 00:01). The plan asked for a newer dump; the questions of this run are about the code, so the age of the data matters less than in a migration rehearsal, but it is a limit.
- Folder `~/tsst-rehearsal-2026-11-29.noindex`, mode 700. Cluster on a socket only. App processes with a clean environment (no `.env`, no production secret, no mail provider), empty brand, media and thumbnail folders.
- **Old code = night 1's release** (`ae4865c`, the head of PR #101: the live app code plus the F-09 files), not `6a28ba3` as in the first run. New code = `next` at `03d60b7`. Each with its own live web build (the old one from the step-0 branch, the new one from `next`'s tree). Node 22.23.1.
- Restore: exit 0, 48 tables, 1,084 rows, migrations 001 to 035, as before.
- A throwaway owner made with the old release's `user:add`; client reads through the owner's "view as client".

## The sequence, as night 2 would go
1. **Old release serving, before the migration**: 380 team reads and 852 client reads; statuses as in the first rehearsal (team 332 × 200; client 127 × 200; the rest 400 / 404 / 409 / 410 by route shape).
2. **`next`'s migrate while the old release served**: "applied: 036, 037, 038; already applied: 35", exit 0, 0.2 s. No existing row count changed.
3. **The status mode on real data**: asked from night 1's release it answers `unknown to this release (3)`, `migration status: NOT OK`, exit 1; asked from `next`, `migration status: OK`. This is the "fails by design" of the plan's rollback table, seen for real.
4. The old release, still running, after the migration: no status changed, client answers identical, 51 team answers gained the new field names, **0 client answers carry a new-column name**.
5. **`next` started**: ready (the ping answers) after 0.8 s. **This is not the server's first-start time**: the brand folders are empty here, and the first start on the server syncs every job from them. The timing the ticket asks for cannot be measured on the Mac.
6. The runbook's counts right after the deploy (section 5, "Decide first", item 3): **all zero**, as the runbook says they should be before any write. (The maker count is 0 on this data because the backfill assigns nobody.)

## The pages of `next`, in a browser
Headless Chrome against the local server. Per page only: the document status, the number of console errors, page errors and API answers of 400 or more, and the size of the page. No screenshot and no text was read.
- **55 pages**: the team's Home, Work, Review, Clients, Requests, Reports, client Settings, the Week, 4 job pages, the 5 client pages, the 8 campaign pages; and for each of the 5 clients (through "view as client") Home, Work, For your review, Plan, Requests and the report page.
- Every document 200. **Page errors (a script that throws): 0. API answers of 500 or more: 0.**
- Console errors: 29, **all of one kind: a resource that answered 404** (22 thumbnails, 1 file, and the API reads of the one job whose folder is missing). They come from the empty media folders here, not from the code.
- Not seen: what the pages look like. A page that draws wrongly but throws no error passes this check.

## Writes through `next` (on existing rows of the copy; status codes only)
| Step | Answer |
|---|---|
| submit an existing unsent item | 200 |
| recall it | 200 |
| submit it again | 200 |
| team decision "approved" | 200 |
| set its maker to a real user | 200 |
| set a reviewer on that client | 200 |
| save the week setting (same values) | 200 |
| save a goal (the first stage the campaign has), a result, a note | 200, 200, 200 |
| a client decision through "view as client" | **403, "Preview is read only"**: by design. A decision by a client person was therefore **not** exercised (it needs a real client sign-in by email code, and no mail provider is configured). |
| make a new item | not possible here: the one job that is not a posts job has no folder (404), and a post needs media files |

The runbook's counts after the writes: items with a maker 1; items submitted 18; decisions with "who decided" 1; events of a new kind 22 (`submitted` 19, `maker_changed` 2, `recalled` 1); client settings with a review order 1; jobs with a default maker 0 (none was set); week setting rows 1; goals + results + notes 3 (so seven of the eight counts rose). **Setting the reviewer marked 17 more items of that client as submitted** (the switch-on's system mark, by design): one click on a client writes many new-shape rows, so the stop point is crossed for that whole client at once.
After the writes `next` answered 472 team reads and 857 client reads with no 5xx.

## The old release on the written database (the rollback after real use)
- It **starts**: ready after 0.8 s, nothing on stderr; its own start-up migrate leaves the 38 rows alone.
- **1,232 reads** (380 team, 852 client): **no 5xx, no failed call.** Against its own answers before the migration: 2 statuses changed, both the client reads of the item that the team approved through `next` (404 to 200: it is now with the client, and `next` answers 200 for the same two reads). Nothing else changed status.
- **Client answers that carry a new-column name: 0.** The team answers carry them, as in the first rehearsal.
- **Its web app over that database: 50 pages, every document 200, 0 page errors, 0 API 5xx**, console errors all "resource 404" (missing media). The job page of the item `next` wrote opens (its event list now holds `submitted`, `recalled`, `maker_changed`).
- **A write by the old release on that item**: a team decision "approved" is accepted (200); the row has no "who decided" (the old shape). (A first try with the word "changes" was refused 422: my wrong status word, the old API's word is `changes_requested`.)
- What the old release does **not** do with the new rows, by reading its behaviour here and its code: it ignores the reviewer and the review order (anyone on the team may decide, as today), it does not know "submitted" or the maker, and it has no goal or result pages. Nothing is lost from the database; those rows wait for the new code.

## Rolling forward again
`next` started once more on the database the old release had written to: status OK, 472 + 857 reads with no 5xx and **no status different** from its answers before the rollback, 56 pages with 0 page errors.

## What this answers, and what it does not
- **Answered:** after submit, recall, a team decision, a maker change, a reviewer, the week setting, a goal, a result and a note written by `next`, a rollback to night 1's release by code alone **serves**, shows clients nothing new, and can be followed by going forward again. So past the stop point "run the old code" is a workable choice for these rows; what it costs is the review order and the new screens while it runs, not data.
- **Still not exercised:** a decision by a client person; a new item made through `next` (and a post); an item made by the folder sync for a job with a default maker; the `schedule_exception` event; archived or deleted rows of the new tables; anything with real media files; a second team member (the one-person "self decided" and "stand in" flags were written only as the database default).
- **Still not covered:** the real server, Node 24, data since 2026-11-20, real traffic during the migration, the first-start time, how any page looks, a real phone, Safari.

## Clean-up
- The server and the cluster are stopped: no postgres process, nothing listening on 3199, no headless browser left, no socket file. The cluster log has one error line, the expected "role exists" of the restore; the app's stderr was empty in every start.
- The folder (287 MB) is for Ahmed to delete by hand the same day: `rm -rf ~/tsst-rehearsal-2026-11-29.noindex`. The session checks afterwards that it is gone.
- Nothing from the copy was written outside that folder: this file holds counts, status codes, table, column and route names only.
- **Checked on 2026-11-29 at 02:10 EET, after Ahmed ran the `rm -rf` himself:** the folder is gone, no folder of that name pattern is left in the home folder, no postgres process, nothing listens on 3199, no headless browser, no dump or answer file in the session's scratch folder.
