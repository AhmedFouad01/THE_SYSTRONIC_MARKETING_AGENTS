# Dash sprint: release plan 2 (two nights; decided 2026-11-29)

Status: **the shape is decided, nothing is deployed.** Ahmed, 2026-11-29: "ليلتين" (to: the release in four nights or two? two). The Lead had recommended four; the two-night form was the plan's named shorter option. Every night below still needs his own word in chat, on its day, naming the commit.
Live = `6a28ba3` (`main`, migrations up to 035; as recorded on the board). Everything built sits on `next` = `0177472` (348 commits ahead of live plus the two runbook updates, PR #100 and PR #102; the code is unchanged since `7a9a7ee`; migrations 036, 037, 038; the deploy script of F-09).
How a deploy and a rollback run is `docs/RUNBOOK.md` in the product repo, sections 4 and 5. This file says only what is specific to this release.
History of this file: written 2026-11-28 as a four-night proposal; checked by an independent reader against the script, the runbook and git (three blockers and a list of wrong statements, all taken in); rewritten for two nights on 2026-11-29. The four-night table is in git history (`6aa58a6`).

## Where the gate of `tickets/S6-03.md` section 4 stands
| Gate item | State |
|---|---|
| 1 Ahmed's word that day | open, per night |
| 2 a same-day backup | the pull works again from the Mac (run 2026-11-30 20:06, today's nightly copied and gzip-checked). For night 2 it must run again on that day. The scheduled job on the Windows machine is still not updated |
| 3 the rehearsal of 036 to 038 | **met except the first-start timing** (two runs: `evidence/S6-03-rehearsal-036-038.md` and `evidence/S6-03-rehearsal-2-writes-and-pages.md`). Done: restore, the three migrations together, the counts, the schema, the old code on the migrated database, the pages opened in a headless browser (errors counted, nothing looked at), writes through `next` and then night 1's release on the written database. Not possible on the Mac: the first-start time (the brand folders are not here). Not done: the suite's database tests on the copy; how the pages look |
| 4 runbook read-through, evaluation attached | done 2026-11-28: the evaluation (`evidence/S6-03-evaluation.md`, 5 of 10) and the whole read-through (PR #100: two readers, then a second round on the fixes; the second round's own fixes were not read a third time) |
| 5 checks green on the exact commit | night 1: green on the branch head `ae4865c`, to be run again on the merge commit. Night 2: open |
| 6 `main` at that commit by pull request | night 1: PR #101 open, not merged. Night 2: open |
| 7 SSH from the Mac | open, per night |
| 8 rollback written for this deploy | this file |

## The two nights
In the quiet hours (Cairo 01:00 to 06:00, decision 11), with at least a day between them.

| Night | `main` becomes | Carries | Migrations | Database after |
|---|---|---|---|---|
| **1 (step 0)**: **LIVE 2026-11-30 03:38 EET as `6ef3627c8`** | PR #101 merged: `main` + the 8 files of F-09 | the new deploy script, the read-only migration status, the runbook. **Nothing a user sees.** | none | 035 |
| **2 (the release)**: **LIVE 2026-11-30 20:43 EET as `ad2d65d61`** | a new merge of `next`'s tip at that time (today `0177472`) | everything else: F-06, F-07, all of S4, F-08, all of S5, S6 (325 files over night 1's tree) | **036, 037, 038** | 038 |

Checked by a dry run in a throwaway local worktree (2026-11-29; nothing pushed, the worktree is removed): merging `next` (`0177472`, repeated after PR #102 was merged) onto the step-0 branch (`c772275`) is clean and the result is identical to `next`'s tip. If `next` moves before night 2, the dry run is repeated.
The pull request for night 2 is opened only after night 1 is live and PR #101 is merged: the script stops while a ready pull request into `main` is open.

### Why night 1 exists
The new deploy script has never run on the real server (F-09's build record lists what a test cannot prove: the server's `sudo`, `systemctl`, `timeout`, GNU tools, the status call on the production database). Night 1 lets it run once with no migration and no visible change. It also puts the status mode into the release that night 2's rollback returns to.

### What two nights cost against four, and what they gain
- **Cost:** on night 2 the three migrations and every new screen arrive together. A problem seen the next day cannot be placed on S4, S5 or S6 by the night it came in, and the smoke list of that one night is the longest.
- **Gain:** night 2 is the case the rehearsal ran: 036, 037 and 038 applied together, and the old **app** code that a rollback returns to (step 0's release has the same app code as `6a28ba3`; only its migration runner and scripts differ). The four-night form had two states (037 only; S4's code on 038) that nothing rehearsed. Fewer nights also mean fewer same-day backups and merges to arrange.

## Before each night
1. Ahmed's word that day, naming the night and the commit.
2. The same-day backup (gate item 2). After night 1 the pull script needs the key, the host and the target passed to it (F-09 removed the defaults); the scheduled job on the Windows machine is Ahmed's to change. **It must work before night 2 at the latest; recommended before night 1.**
3. `main` at the night's commit by a pull request (his word for the merge too). GitHub CI is blocked by billing, so **the local run on that exact merge commit is the record**: the runbook's section 3 list in full. If a check fails after the merge, the night is off: `main` is then ahead of live with an unchecked commit, nothing is deployed, and the fix is a new commit.
4. The machine (runbook section 2): a clean checkout detached at `origin/main` (run `git fetch origin` yourself and see it succeed: the script's own check is silent when its fetch fails); root `npm ci` done; GNU `tar` and `grep` first on `PATH` (`echo a | grep -qP a && echo ok`: the script does not check); `gh` signed in (without it the open-PR check only warns); Node on the Mac is 22.23.1 while the project pins 24.18.0 (the earlier deploys ran the same way).
5. SSH from the Mac answers (`nc -z` on port 22). If not, Ahmed updates his address in the cloud rule; the session never touches the cloud account.
6. The portfolio file to upload is named. Every deploy installs it again and keeps the old one as `portfolio.yaml.previous`; every rollback puts the previous one back. `TSST/core/portfolio.yaml` in the owner repo has uncommitted changes today: Ahmed says whether that version ships.
7. For night 2: nobody is working in the Dash at that hour (036, 037 and 038 need short exclusive locks and each stops after 5 seconds if it cannot get them), and **the switches of each of the five clients were looked at** (Settings) so nobody gets a billing card by surprise.

## What each failure looks like, and the way back
The script's exact words are in the runbook (section 4 steps 4 to 9, section 5).

**If the migration itself fails ("MIGRATION FAILED - deploy aborted"): do NOT run `--rollback`.** Nothing was switched and the site is still on night 1's release. But the script has not written `last-failed` in this case, so `--rollback` is not refused: it would swap to `6a28ba3`, swap the portfolio file, and start that older code on a database where 036 (and 037) may already be applied. The right moves: read the printed error, leave the site as it is, fix forward with a new commit. The same commit cannot be run again (its pre-deploy dump exists and is kept; runbook section 4, "The same commit after a transient failure"). A lock timeout is the likely form; it leaves nothing behind for that file, but a file that ran before it stays applied.

| Night | If the health check fails after the switch (the script rolls back by itself) | A rollback by hand after a healthy deploy (`--rollback`) |
|---|---|---|
| 1 | Links back to `6a28ba3`, service restarted, "no migration ran": the site is as before. | Goes to `6a28ba3` and **ends "health check FAILED ... check by hand", exit 1, with the links swapped**: that release has no status mode. Truthful, not a broken rollback: smoke by hand. Its last printed line ("If a migration ran in the deploy being undone ...") does not apply: no migration ran. |
| 2 | Links back to night 1's release, and the block "THE DATABASE WAS MIGRATED AND THE CODE WAS ROLLED BACK" naming 036, 037 and 038. What the rehearsal showed for this case: the same app code started on a database holding 036 to 038; no status changed in 1,272 reads; all 892 client answers were identical; 51 team answers gained the new field names. Not run: night 1's release itself (same app code, changed migration runner). The new release may have served for up to three minutes before the rollback, so the stop point below applies. The site should serve: do the smoke, do not restore in a hurry. | Goes to night 1's release. The health check **fails by design** ("the database does not hold exactly this release's migrations", exit 1) while the site serves. Expected; smoke by hand. |

After **every** automatic rollback: the script does not ask the health check again (it says "do the smoke list"): do the smoke. `--rollback` is refused until a new commit deploys healthy (that clears `last-failed`). The fix-forward deploy after a failed night 2 will list 036 to 038 again under "NEW MIGRATION FILES" although they are applied; its migrate line then says `applied: none`.
Retention: the script keeps the 5 newest release folders (plus current and previous) and the 10 newest pre-deploy dumps, pruned only after a healthy deploy. Two healthy deploys prune nothing this plan relies on. Failed attempts leave their folders and count toward the 5: after two or more failures, check that the release a restore would need is still there before the next attempt.

### The stop point (after which code alone is not a clean way back)
**On `next`'s code every team decision and every decision by a client person is written with the new "who decided" fields; an item made by a user in the app gets a maker**, and the schedule can write a new event kind. (A decision through an old client link, and an item the folder sync makes for a job with no default maker, keep the old shape.) So the clean window after night 2 ends with the **first such decision or item**, the first submit or recall, the first maker, reviewer or approver set, the first week setting, goal, result or note saved; in practice the minutes between the deploy and the first real use, and a test approval by the team in the smoke crosses it. The runbook (section 5, "Decide first", item 3) gives the read-only counts that tell whether the window is still open; one of them (items with a maker) is taken once right after the deploy as the baseline. After that:
- **Rehearsed on 2026-11-29** (`evidence/S6-03-rehearsal-2-writes-and-pages.md`): after `next` had submitted, recalled, decided as the team, changed a maker, set a reviewer, saved the week setting, a goal, a result and a note, night 1's release started on that database, answered 1,232 reads with no server error, showed no new column to a client, opened its 50 pages with no script error, accepted a decision of its own, and `next` then started again on top with no status changed. One run, one copy, one row of each kind, a one-person team, and the old release was started by hand: **the script's own `--rollback` has never run on a server.** Read from the old code, not observed: while it runs it does not apply the review order, the maker or the goals, and does not touch those rows.
- **Still not exercised:** a decision by a client person, a new item or post made through `next`, the `schedule_exception` event, anything with real media files, a second team member. One click that sets a reviewer marks every open item of that client as submitted (17 on the copy), so that client crosses the stop point at once.
Past the stop point the choices are: stay on the new code and fix forward (preferred); run the old code, which the second rehearsal showed to be workable for the rows above, at the cost of the review order and the new screens while it runs; or restore the pre-deploy dump (runbook section 6), which loses everything written since the dump. Only Ahmed decides the restore.

## Second rehearsal: DONE 2026-11-29 (Ahmed's word "موافق على البروفة"), on the dump of 20 Nov again (no newer copy exists)
Result in `evidence/S6-03-rehearsal-2-writes-and-pages.md`. What it was asked to do:
1. What the ticket asked for and the first run did not do: the built web app opened against the copy and walked (Work, a job, the Week, a campaign page with goal and results, the client home and report); the first-start time after the migration.
2. Writes through `next` on the copy: submit and recall an item, a team decision and a client decision, a maker change, a goal and a result; then start the **old** code on that database and read the same pages and client answers. This is the stop point's question.
3. Night 1's release (not only `6a28ba3`) as the old code.
Also carried from the first rehearsal, outside this release: the live code wrote 44 item versions when it started on an empty brand folder root (finding 3). It does not block these nights (the server's brand folder is in place), but it is a reason never to start a release on the server while that folder is missing.

## What changes for people (say it to the team before night 2; night 1 changes nothing)
- **The team:** a new Home (today, mine and everyone), a Week page, Tasks, a new job page and Review page, the new-job dialog, client Settings with the review order; goal, results and the monthly note on a campaign page; the calendar on Work; "Share on WhatsApp" on an item. **Every item starts with no maker** (decided 2026-11-28: the backfill stays; on real data it assigns nobody); the first person to submit an item becomes its maker, or an owner sets it. No client has a reviewer, so review behaves as today until an owner sets one.
- **Clients:** the header band replaces the welcome line (drawn when the Package switch is on); a "My requests" card for every client that has a request; the "Need something?" card at the bottom is gone ("New request" stays at the top); the billing facts **at once for a client whose Billing and Package switches are both on and who has a main package**; a "What it produced" line only with the growth switch; a link to one item returns to that item after sign-in or PIN, and old links open as before. The report page stays hidden: that switch is off for all five clients.

## Live smoke per night (after `healthy: <name>`)
What the deploy output shows on success is `healthy: <name>` and the sentence about its limits; the migration status itself is printed only on a failure. The visible proof of the migrations is the migrate line.
The runbook's signed-out list is written for the final release: **on night 1 `/week` answers 404 and `/api/v1/calendar` answers 404 (not 401). That is correct there, not a failure.**

| Night | Migrate line | Prompt before upload | Signed out | Signed in |
|---|---|---|---|---|
| 1 | `applied: none; already applied: 35` | `no new migration files since the live release <name>` | `/login` 200; `/jobs`, `/clients` 200; `/week` 404; `/api/v1/me` 401 JSON; `/api/v1/calendar` 404 | one client page and one job open, as before |
| 2 | `applied: 036_makers_review_order.sql, 037_week_setting.sql, 038_goals_results.sql; already applied: 35` | `NEW MIGRATION FILES ...` naming the three | `/login`, `/jobs`, `/clients`, `/week` 200; `/api/v1/me` 401 JSON; `/api/v1/calendar` 401 | **First, before any write: the baseline count of items with a maker (runbook, section 5).** Then the team: Home, Week, Tasks, one job, Review, the calendar on Work open; an item shows no maker; a campaign page shows the goal card (save and delete on a test campaign only). A client link on a real phone: the header band, one item opens; a client Home with Billing off and one with it on; `/client/report` not reachable for a client; the share link of one item opens signed out and returns to the item after the PIN; one old PIN link and one password link still land on Home. Last, a test approval on a test brand only, **knowing it crosses the stop point** |

Not provable by any of this: Safari and other phones than the one used; nothing in the sprint was tested on a real phone before these nights.
After each night, the same day: the release name, the pre-deploy dump's name, the smoke result and what the first start cost go on the board (`BOARD.md`, Deploy table).

## Work before night 1
1. **DONE 2026-11-28: the runbook** (PR #100 merged into `next`, `03d60b7`, Ahmed's word "ادمج #100"): the rehearsal's answer, the `--rollback` warning, the whole read-through.
2. **BUILT 2026-11-28: step 0** (PR #101 into `main`, branch `release/step-0-deploy-script`, Ahmed's word "ابني ليلة 0"; head `c772275` since 2026-11-29: `ae4865c` plus the runbook text of PR #102, a docs-only commit). **Not merged, not deployed.** The runbook's whole check list is green on that commit (full suite 819 passed, 1 skipped; web 282). The merge needs his word, on the day of night 1, and the list is run again on the merge commit.
3. **OPEN, Ahmed's: the off-server pull works again.**
## Work before night 2
4. **DONE 2026-11-29: the second rehearsal** (passed, with its limits written down).
5. The pull request of `next`'s tip into `main`, its dry run and its whole check list, after night 1 is live.

## Questions still open for Ahmed
1. Which night is night 1, and which is night 2? [A day or more between them.]
2. Who types the deploy command? F-09 removed the host from the script, and this session has never held the host or opened `SERVER.md`. [Ahmed runs the one command in his own terminal and types `deploy`; the session prepares `main`, runs the checks, reads the output he shows, and does the smoke. Alternative: he gives the values to the session for that night in a way he chooses.]
4. Night 1 outside the quiet hours? [Possible at his word: it is code only, as step A of plan 1 was.]

## Not in this plan
The second sprint. Any fix found by the smoke (a new commit and its own small step). Monitoring between deploys. A staging server. Changing the script for the four limits the read-through found (a failed migration does not block `--rollback`; the latest-`main` check is silent when its fetch fails; the log masking is narrow; GNU `grep` is not enforced): a small follow-up to F-09 if Ahmed wants it; until then the runbook's warnings stand.
