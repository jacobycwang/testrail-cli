---
name: testrail-cli
description: Use the `testrail` CLI to read and search TestRail cases, build a regression scope from a diff or ticket keys, open test runs, and edit cases in bulk. Use whenever a task mentions TestRail, test cases, regression scope, or test runs.
---

## Setup check (run first)
```bash
testrail auth status || uv tool install git+ssh://git@github.com/jacobycwang/testrail-cli
```
- `configured: false` in the output -> stop and ask the user to run `testrail auth login` (or set `TESTRAIL_HOST`, `TESTRAIL_EMAIL`, `TESTRAIL_API_KEY` in CI). Never ask for the key in chat.
- `project_id: null` -> fine for `sync`/`search`/`scope` (they cover every project). Only `case get` and `run add` need a project: pass `--project ID` or ask the user which project.

## Hard rules
- Unsure about an endpoint/param -> `testrail docs TOPIC` or `testrail docs search QUERY`; read `testrail docs quirks` first.
- Talk to TestRail ONLY via `testrail api`. Never curl. Never pass the API key as a flag or put it in a file; it comes from `TESTRAIL_API_KEY` env or the keyring via `testrail auth login`.
- Finding related cases / building scope -> `testrail search` and `testrail scope` (local, need `testrail sync` first). Never use `get_cases?filter=` for content search (title-only).
- Opening a run -> `testrail run add ...` and inspect the dry-run payload; add `--commit` only when the user confirmed.
- Any `testrail api` write (add_/update_/close_) is dry-run unless `--commit`. `delete_*` is not available.
- stdout is JSON; large responses land in `~/.cache/tr/last.json` and stdout gives the path.

## Typical workflow
1. `testrail sync` once per session (incremental, cheap). With no `--project` it walks every active project; the first sync of a big instance takes a few minutes.
   Every sync removes cached cases marked as deleted. Use `testrail sync --full` to catch permanent
   deletions too. A full or first sync verifies missing cases individually. `--since` skips that
   check even with `--full`. Read `cases_removed` and `removed_case_ids` in the JSON summary.
2. Find candidates: `testrail search "<word from the change>"` and/or `testrail scope --diff pr.diff --refs KEY-1`.
3. Read the ones that matter: `testrail case get ID`.
4. Propose a run: `testrail run add --case-ids ... --name "..."`, show the payload, wait for a yes, then rerun with `--commit`.

## Editing cases in bulk
Use this instead of hand-written `update_case` calls whenever more than one case changes.
1. `testrail case snapshot C1,C2 -o edits.json` or `testrail case snapshot --section ID -o edits.json`
   (the section and every subsection). Report the per-section counts in `sections` before editing;
   an unexpected number usually means the wrong section.
2. Edit only `updates[].fields` in the file. Keep `before` and `base_*` untouched: `apply` sends
   only fields that differ from `before`, and blocks a case changed in TestRail since the snapshot.
   Steps and expected are HTML (`<ol><li>`); change the text you need and keep the rest byte-for-byte.
   Template 1 (Text) cases expose title, preconds, steps, expected. Template 2 (Steps) cases expose
   title, preconds and `custom_steps_separated`, a list of `{content, expected, additional_info, refs,
   ...}`; the whole list is sent, so you can edit, add, remove or reorder steps, but keep any step with
   `shared_step_id` exactly as it is (moving it is fine). Use only the keys the snapshot shows; an
   unknown key is `unsupported`, not dropped. A case where one shared set fills several steps in a
   row cannot have its steps edited here (title and preconds still can): say so and leave it for
   TestRail. Other templates expose the title only.
3. Optional new cases go in `adds[]`: `{"section_id": 12, "fields": {title, template_id: 1, type_id,
   priority_id, custom_preconds, custom_steps, custom_expected}}`. Keys are `A1`, `A2`, ... in file order.
4. `testrail case apply edits.json` prints the next batch of up to 10 `ready` cases (highest
   priority first) in `items`, with a diff per field, and `remaining` counts every `ready` case not
   yet written. Cases without edits are listed in `unchanged`; cases that cannot be written are in
   `blocked`. Show it, wait for a yes or a skip list, then `testrail case apply edits.json --commit
   [--skip C1,A2]`. Report the results, then run the same dry run again: written cases now read
   back as `unchanged`, so it shows the following batch. Keep passing the same `--skip` keys.
   Stop when `remaining` is 0.
5. Statuses: `ready` will be written; in `blocked`, `conflict` means snapshot again and redo
   that edit, and `unsupported`, `invalid`, `duplicate` are reported, never written. A case added
   by an earlier commit shows up as `duplicate` on later runs; that is expected. Two `adds` with
   the same title in one section: only the first is written, the rest are `duplicate`. `failed`
   in `blocked` means a lookup call failed; run apply again.
6. `--commit` writes `<file>.backup-<time>.json` with the old values first; TestRail has no undo.
   Afterwards run `testrail sync --project <project_id> --runs 0` (the id is in the change file) so
   the cache shows the new content; `--runs 0` skips the slow run scan and keeps the last statuses. Deleting is never possible:
   list cases to delete for the user to remove in TestRail.

## Quick recipes
- auth status: `testrail auth status`
- get one case (cache vs --fresh): `testrail case get 42` | `testrail case get 42 --fresh`
- sync every active project: `testrail sync`
- sync one project only: `testrail sync --project 10`
- search a word in steps with filters: `testrail search "payment" --type Regression --refs PAY-883`
- search inside one project: `testrail search "payment" --project 10`
- only failed cases: `testrail search "." --failed`
- scope from a diff file and from refs: `testrail scope --diff changes.diff --refs PAY-883`
- open a run dry-run then commit: `testrail run add --case-ids 1,2 --name "Smoke"` | `testrail run add --case-ids 1,2 --name "Smoke" --commit`
- raw api GET with --query and --paginate: `testrail api get_cases/10 --query suite_id=2,limit=250 --paginate`
- multi-value param (one param, comma list): `testrail api get_tests/88 --query status_id=4,5`
- api dry-run POST with --data: `testrail api add_case/2 --data case.json`

## Environment
- `TESTRAIL_HOST`, `TESTRAIL_EMAIL` — override config.yml.
- `TESTRAIL_PROJECT_ID` — narrows `sync`/`search`/`scope` to one project, and is the default project for `case get`/`run add`.
- config.yml `project_id` — default for `case get`/`run add` only; it never narrows `sync`/`search`/`scope`.
- `TESTRAIL_API_KEY` — the key (CI/headless); otherwise the keyring via `testrail auth login`.
- `TR_CONFIG`, `TR_CACHE_DIR`, `TR_DOCS_DIR` — config path, cache root, docs dir.
- Keyring service `testrail-cli`, account `{email}@{host}`. Never a flag, never a file.
- Full reference: `testrail docs auth`.

## Command contract
```
testrail auth login | status | logout
testrail api METHOD[/id] [--query k=v,k2=v2] [--data FILE] [--paginate] [--dry-run] [--commit] [--sleep S]
testrail docs [TOPIC] | testrail docs search QUERY
testrail sync [--project ID] [--since ISO] [--runs N] [--sleep SECONDS] [--full]
testrail search QUERY [--type T] [--refs KEY] [--failed] [--limit N] [--project ID] [--json]
testrail scope [--diff PATH] [--refs KEYS] [--failed] [--section] [--limit N] [--project ID]
testrail case get ID [--fresh] [--project ID]
testrail case snapshot [IDS] [--section ID] -o FILE [--force] [--sleep S]
testrail case apply FILE [--skip KEYS] [--commit] [--sleep S]
testrail run add --case-ids 1,2 --name "..." [--project ID] [--suite ID] [--description D]
            [--milestone ID] [--refs KEYS] [--commit]

On sync/search/scope, [--project ID] narrows to one project; default = all cached/active
projects, and every search hit carries "project" and "project_name".
On case get / run add a project is required: --project > TESTRAIL_PROJECT_ID > config
project_id, else exit 3.
```

## Exit codes
0 ok, 1 error, 2 usage, 3 auth/config, 4 HTTP/API, 5 not in cache (run testrail sync).
A refused `delete_*` call exits 2.
