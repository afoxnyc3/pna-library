---
name: wrap
description: >
  End-of-session routine. Collects deterministic session facts, writes the session summary (with
  lessons learned and a resume prompt), routes each lesson to CLAUDE.md / an ADR / memory / an
  issue / a skill fix (shared files only with approval), refreshes the floorplan map, commits and
  pushes this session's changes (never someone else's), and saves a handoff that the next /prime
  picks up automatically. ClaudeClaw sessions (or --publish) also
  publish to pna-sessions and notify via Telegram. Invoke with /wrap at the end of any session.
version: 2.1.0
argument-hint: "[--publish] [--unattended] [--since 3h] [--no-save]"
tags: [session, summary, lessons, commit, handoff, publish]
requires: [skill:session-state, skill:agent-session-summary, skill:lessons-router]
---

# Wrap

Close the loop: what this session did, what it learned, and exactly where the next session should start. `/prime` reads the handoff this writes.

Arguments: $ARGUMENTS
- `--publish`: also publish to pna-sessions (always on when `$CLAUDECLAW_AGENT_ID` is set)
- `--unattended`: no questions; apply memory only and leave everything else as proposals. **Always on when `$CLAUDECLAW_AGENT_ID` is set.** ClaudeClaw can't relay questions to Telegram, so never ask there.
- `--since <3h|2d|ISO>`: override the session window (default: the marker from `/prime`, else the last 12h)
- `--no-save`: skip step 5 (commit and push); the report then leads with the unsaved-work warning

**Agent ID:** `$CLAUDECLAW_AGENT_ID`, else `main`. Common values: `main` (Clarke), `principal_architect`, `principal_engineer`, `principal_strategy`, `principal_pipeline`, `principal_delivery`. Use this exact value in filenames, titles and tags.

## Step 1: Facts (deterministic)
`python3 ~/.claude/skills/session-state/scripts/session.py facts --root <repo> [--since …]`

**`<repo>` is the root of the repo this session actually worked in,** not necessarily the current folder. ClaudeClaw agents run from inside `~/.claudeclaw` (a config repo), so pass the worked repo explicitly. If the session spanned several repos, run `facts` once per repo. If it spanned none, omit `--root`.

This output is the source of truth for Completed and Files Changed. Use it to correct your memory of the conversation, not the other way round. Uncommitted and unpushed work is handled in step 5.

## Step 2: Summary
Fill `~/.claude/skills/agent-session-summary/template.md` (follow the **agent-session-summary** skill's rules: be specific, use paths and commit refs, write "None" for empty sections, never leave placeholders). Leave **Lessons Learned** for step 3. The **Resume prompt** is one paste-ready paragraph that starts the next session cold: goal, branch, first file, first command.

## Step 3: Lessons
Invoke **lessons-router** (pass `--unattended` per the rules above), giving it the facts' **ADRs** line so new ADRs get the right folder, naming and number. If facts reports the map as **stale**, add one extra row to its approval table: **"Update the floorplan map: describe the N changed files and mark this session's work"** (N = the changed-file count from facts). Unless `--no-save`, run step 5's `save-plan` **before** asking, so this one approval question also carries the commit-and-push rows. Put its final routing table in the summary's **Lessons Learned** section.

## Step 4: Map
Only if session-state reports a floorplan map (`state: map`):
- Always run `node ~/.claude/skills/floorplan/scripts/refresh.mjs <root>`. It costs no tokens and keeps the map's structure current.
- If refresh lists new or flagged items **and** that row was approved in step 3, invoke the **floorplan** skill to update the map. For the recent-work notes, the "why" is this session's goal. Unattended: refresh only.

## Step 5: Save (commit and push)
Every repo this session changed ends with its work committed and pushed, including the CLAUDE.md, ADR and skill edits approved in step 3. Skip only with `--no-save`.

**1. Plan (deterministic).** For each worked repo: `python3 ~/.claude/skills/session-state/scripts/session.py save-plan --root <repo>`. `/prime` recorded every file that was already uncommitted, so the plan sorts each change:

| Group | Meaning | Action |
|---|---|---|
| Commit | Changed during this session | Commit |
| Ask | Already uncommitted at start and changed again, a new file in a folder that already had uncommitted files, a separate git repo nested inside, or no `/prime` record at all | Interactive: list them in the approval question. Unattended: leave them |
| Leave alone | Uncommitted before the session, untouched since | Never commit; it's someone else's work |
| Never commit | Secret-like names (`.env`, `*.env`, `.envrc`, keys, credentials, service-account JSON, `settings.local.json`; templates like `.env.example` are allowed), build junk, files over 5 MB | Never commit, even if asked in the approval question; name them in the report |
| Submodules: save inside first | Only the submodule's contents changed | Save that repo first, then re-run `save-plan` here so the new pointer lands in **Commit** |

**Then check the Commit list against the conversation.** Drop any file you didn't touch and can't explain, such as files written by a background process or a hook. Move it to Ask rather than commit it silently.

**2. Approve.** Interactive: these rows ride in step 3's approval question (ask now only if step 3 asked nothing). The counts are from before steps 3–4; approved lesson edits get added when step 5.3 re-runs the plan. One row per repo: `Commit + push <repo>: N files on <branch>` plus any Ask items by number, and say if the push also sends earlier unpushed commits. Unattended: no question. Commit the Commit group only.

**3. Commit**, per repo, inner submodules first. Re-run `save-plan` now, so edits from steps 3–4 show up, and check its Commit list against the conversation again. Write the message to a file, then pass **every reviewed path explicitly**:
```bash
python3 ~/.claude/skills/session-state/scripts/session.py commit --root <repo> -F <msg file> \
  --path <Commit path you confirmed> … --path <approved Ask path> …
```
Only the listed paths are committed. A file you dropped from the list, or one that appeared after your check, stays out. So does anything someone else already staged. Paths outside the Commit and Ask groups are refused: leave-alone, never-commit, and save-inside-first. The new commit is then scanned with gitleaks.
- **Message:** conventional (`feat(skills): …`, `docs: …`), describing this session's change in that repo, ending with the attribution trailer the environment specifies.
- **Exit codes:** `0` committed, ready to push. `3` nothing to commit. `2` refused a `--path` (the error names the group it's in). `1` git error; if a pre-commit hook failed, fix the cause and run it again, never `--no-verify`. `4` **gitleaks found a secret** in the new commit: don't push, and report the finding. Interactive: ask whether to undo it with `git -C <repo> reset --soft HEAD~1`. Unattended: leave it local.
- After a submodule commit, re-run `save-plan` on its parent so the new pointer lands in Commit.

**4. Push**, with every command scoped to the repo (`git -C <repo> …`); ClaudeClaw agents run from inside `~/.claudeclaw`.
- `git -C <repo> push`, or `git -C <repo> push -u origin <branch>` when there's no upstream. Never force.
- **Rejected as behind:** run `git -C <repo> pull --rebase --autostash` once, then push again. The autostash is needed because leftover uncommitted files are expected. On a rebase conflict: `git -C <repo> rebase --abort`, leave the commit local, and report it. If the autostash can't be re-applied, git keeps it in the stash list: say so and never drop it.
- **Rejected by branch protection:** leave the commit local and report that the change needs a branch and PR (`/next` handles that flow).
- **Unattended on the default branch:** commit, but don't push. Report "committed, not pushed (default branch)". Agents push only their own feature branches.

Re-run `facts` afterwards so the summary's **Completed** and **Files Changed** cite the new commit SHAs.

## Step 6: Handoff
1. `python3 ~/.claude/skills/session-state/scripts/session.py handoff-path --root <repo> --slug <project-slug>` prints a new, non-colliding path under `~/.claude/handoffs/<owner>-<repo>/`.
2. Write the completed summary there. This is what the next `/prime` shows.

**Project slug:** the repo you worked in (e.g. `operator-aws`). For a session that spans no single repo, use a short topic slug (`triage`).

## Step 7: Publish (ClaudeClaw, or `--publish`)
Skip this step unless `$CLAUDECLAW_AGENT_ID` is set or `--publish` was passed.

1. **Copy the summary for ClaudeClaw** to `~/dev/projects/rnd/deepagents/sessions/YYYY-MM-DD-<agent-id>-<project-slug>-summary.md`.
   - Always include the project slug. Two sessions by the same agent on the same day are common, and an unscoped name makes them **silently overwrite each other**.
   - **Check whether the target exists first.** If it holds another session's content, pick a more specific slug. Leave legacy unscoped files alone; never adopt them.
2. **Title:** `<agent-id> session — <project-slug> — YYYY-MM-DD` (e.g. `principal_architect session — custodian-aws — 2026-04-19`). The publish script refuses a duplicate title for the same day.
3. **Publish:**
   ```bash
   bash ~/dev/projects/pna-sessions/scripts/publish_session.sh \
     --title "<session title>" \
     --agent "<agent-id>" \
     --body-md "<path to the summary .md>" \
     --type session \
     --tags "<agent-id>,<project-slug>,$(date +%Y-%m-%d)"
   ```
   If it refuses as a duplicate, **change the title**; that's the primary fix.
   - `--slug` and `--mission-id` are *identity* flags that **overwrite the existing artifact in place**. Use them only to revise **your own** earlier publish.
   - `--force` appends a new timestamped artifact and never overwrites, but it leaves near-duplicate titles. Use it only when the two really are separate artifacts.
4. **URL:** the last line of stdout, `URL: https://pna-sessions.vercel.app/sessions/<slug>`.
5. **Telegram:** if `$CLAUDECLAW_AGENT_ID` is set, run `~/dev/claudeclaw/scripts/notify.sh "Session archived: <URL>"`.

## Step 8: Report (under 200 words)
- **Saved:** per repo, the commit SHA and whether it was pushed. Then, first and explicitly, anything still unsaved: Ask items you didn't commit, files left alone, Never-commit files, rejected pushes, gitleaks hits.
- Handoff path (plus the published URL if step 7 ran).
- Lessons: counts of applied / proposed / dropped, and where the applied ones went. List any CLAUDE.md, ADR or skill edits left in working trees for review.
- The resume prompt, verbatim, so it's ready to paste.

Commit only what step 5 classified as this session's. Never force-push, never `--no-verify`, never commit files left alone or never-commit files.
