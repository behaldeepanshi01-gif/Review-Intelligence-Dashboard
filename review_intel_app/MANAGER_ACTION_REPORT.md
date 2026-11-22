# Manager action report

## Where to find it

1. Select the saved dataset and locations in the sidebar.
2. Open **Export**, then **Manager action report**.
3. Sign in using your individual manager ID and password, then check the preview for private guest details.
4. Tick the privacy-check box and choose **Prepare secure report download**.
5. Open **Download manager action report (TXT)** and confirm the same manager ID
   and password. The link is single-use and expires in two minutes.

The download is disabled when there are no matching actions. Save an action in
Early warnings first, or select a file/location with saved actions.

## Contents and limits

- Only actions belonging to the selected dataset, or its explicitly linked legacy
  history, and selected locations are included.
- Active and completed actions are in separate sections. The report includes
  action, owner, status, start date, due date and overdue status.
- Dashboard date and Action tracker status filters do not limit the export.
- Follow-up uses the full current dataset, counts reviews strictly after the
  action start date, and requires at least five newer reviews.
- Comparisons are withheld if rules/manager-decision provenance changed or is
  unknown. Historical baselines are not rewritten.
- Review identity fields, raw review records and replies are not exported.
  Known reviewer names and copied passages in manager fields are redacted.
  Redaction cannot recognize every partial quotation or unknown person's name.
  Managers must inspect the preview before downloading or sharing it.
- Report preview and download require an individual manager account with explicit
  grants for the current dataset ID and EVERY selected location. Mixed allowed and
  denied selections are refused entirely. Filenames and legacy IDs do not grant access.
  The old shared password is no longer accepted. There are no default accounts.
  Access expires after 30 minutes. Password/grant replacement and account removal
  revoke sessions on the next check. Use **Lock manager report** to log out.
  The same account assignments now protect calendar reads, timezone edits, and
  calendar renames. Calendar-dependent views require sign-in first. This is not
  complete access control for dataset management, ordinary exports, or all Action
  tracker operations. Do not share the full app with untrusted users.
  Downloaded files cannot be revoked; previously rendered content cannot be recalled.
  Report downloads are served through an authenticated endpoint, not Streamlit media.
  Each retrieval checks the original login's expiry, current account revision and
  every selected location grant, then checks the confirming manager's credentials.
  Locking either the dashboard or report, or signing in again, invalidates its links.
  Copied links alone cannot retrieve files, and a different manager is refused even
  if they have the same location grants.
  Downloaded copies must stay private.
- When the date range has no reviews, the report panel remains below the warning.
- Trends are not proof that an action caused a change.

## Verification

Launch with `python serve_dashboard.py` (Streamlit 1.66.x). Running `streamlit run
app.py` directly does not mount the protected endpoint and must not be used.
Reports are kept only in bounded process memory; restart discards all pending links.
Use one server process. This local mechanism is not designed for multiple workers.
Old public Streamlit media URLs from before this change are removed by restarting
the dashboard; neither cached browser content nor downloaded files can be recalled.

Run from the workspace:

```sh
cd review_intel_app
python -B -m unittest test_report_downloads test_manager_identity test_action_report -v
python -B -m unittest test_dashboard_server -v
```

The UI test uses Streamlit AppTest in a temporary copy with synthetic reviews
and mocked actions; it does not drive a browser or change real action logs.
The server test launches an unchanged copy of `serve_dashboard.py` on a temporary
port with isolated synthetic accounts and report inputs. It drives the real report
UI over Streamlit's WebSocket, checks protected HTTP delivery and public-media
exclusion, and restarts the process to verify pending links are invalidated.
It does not exercise the external reverse proxy or the full dashboard.

## Undo this update

The pre-update entry point and its SHA-256 manifest are in
`backups/manager_report_20261105T215814174424Z/`.
If no later changes have been made to `app.py`, restore that backed-up `app.py`
and restart Streamlit. Otherwise reverse only the `manager_report_ui` import,
the manager report block at the beginning of the Export tab, and the manager
report call and action-loading block in the empty-date-filter branch.
The added report helper and tests may remain unused.
Do not restore or delete datasets, corrections, action logs, or history registries.
This workspace change does not update a separate laptop copy or published app.

## Individual account setup (app owner only)

This is local, single-instance access control, not a hosted identity service.
No package installation or paid API is needed. Shell/project editors are trusted
administrators and can change all grants. Do not give managers project edit access.

1. Read **Dataset identity** in the sidebar and the exact restaurant names.
2. Create `data/manager_permissions_alice.json` privately, for example:
   `{"EXACT-DATASET-ID": ["EXACT RESTAURANT NAME"]}`. No wildcard permissions.
3. In a terminal in `review_intel_app`, run:
   `python manage_managers.py set alice --permissions data/manager_permissions_alice.json`
4. Enter and confirm a unique password (16 or more characters) at the hidden prompts.
   Never put passwords in chat, a command argument, or the permissions file.
5. Give that manager their ID/password privately. Open Export to sign in.

Repeat with a different ID for each manager. Running `set` again replaces ALL
grants and the password for that ID and invalidates its sessions. For immediate
removal run `python manage_managers.py remove alice`. To temporarily revoke all
permissions, set the account with an empty permissions object `{}`.

Account hashes and exact grants are stored in `data/manager_accounts.sqlite`,
excluded from Git and deployment along with `data/manager_permissions*.json`.
Protect backups of this database as credentials. Do not copy development accounts
into public demo assets. No real manager accounts were created by this update.
Login throttling is process-local (10 attempts/minute across users), not distributed
protection against a public attacker.

`manager_identity.current_account(session)` and `permits(session, dataset_id, locations)`
are the shared identity/authorization interface for the timezone-authorization work.
Do not create a second identity store. This change does not grant timezone editing.

### Undo individual accounts safely

Backups: `backups/manager_identity_20261106T171241Z/` with SHA-256 manifest.
Restoring `manager_report_access.py`, `manager_report_ui.py`, `test_action_report.py`
and this document reverts this change; reconcile later edits before restoring.
Restart Streamlit to discard sessions. This restores the weaker shared-password
policy, so do not undo in a shared environment without reviewing that consequence.
Leave uploads, corrections, histories and the private account database untouched.

## Other dashboard exports

Original upload CSVs, upload validation reports, analyzed reviews, early warnings,
weekly owner summaries, pre-shift huddle sheets, and kept unsaved action references
use the same protected delivery service as action reports. No ordinary download
in `app.py` registers private bytes with Streamlit public media.

Check the privacy acknowledgment for the specific file, prepare its secure link,
then confirm the same manager ID and password in the download page. Links last at
most two minutes, are single-use, and require the original dashboard login to
remain valid. Preparing another export replaces the previous link. Logout, account
replacement/removal, and permission changes invalidate outstanding links. Retrieval
rechecks exact dataset and restaurant grants; filenames never confer access.
Files already delivered cannot be recalled.

Review CSVs and warning CSVs retain the dashboard filters. Weekly summaries retain
their existing review filters and location-scoped action context. Pre-shift huddle
sheets prioritize overdue action plans first, format a compact 2-column shift briefing
with rising complaint watchlists and praised staff recognition, and enforce strict
1-page print pagination. Upload exports preserve original bytes (including rejected
rows) and require grants for every uploaded location in the selected target dataset.
Draft references contain only the kept editable fields and context for their specific
action. Raw review records, guest names, and reply drafts are excluded from all
printable reports.

Exports remain ephemeral, single-process deliveries, limited to 2 MB. Select fewer
reviews/restaurants for oversized analyzed exports; oversized originals cannot be
downloaded through this service. No new login store or persistent file store is used.

Synthetic coverage: `test_dashboard_exports`, `test_report_downloads`,
`test_upload_validation`, and the existing dashboard/correction/draft suites.
