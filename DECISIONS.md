# claude-solo-dev-workflow — Decisions

Durable choices with rationale. These hold until explicitly reversed.

---

### 2026-05-16 — Solo dev workflow: minimal ceremony, no worktrees
- **Why:** Merge overhead, extra commands after wrap, and sessions ignoring context are all friction that outweighs the safety benefits for a solo developer.
- **Scope:** All workflow behavior — wrap, session start, branching strategy.
- **Do not:** Create worktrees automatically, require manual push after wrap, or begin work without reading project state files.

### 2026-10-05 — The package holds shared commands only; setup-specific commands stay installed
- **Why:** The package is public and used by others. Commands that reference the owner's tracker, folder layout or tools (commands.md, new-project, publish, health, next, handoff, ui-review, update-workflow, audit-*) would break or mislead elsewhere. On 2026-10-05 the two sides were reconciled: log, init, pre-ship, add-workflow installed from the package; wrap.md merged and identical in both places.
- **Scope:** workflow-package/slash-commands and ~/.claude/commands.
- **Do not:** Copy a command either way without comparing first (both sides drift). Do not put local machine paths or usernames in package files; state rules inline instead of pointing at local notes.

### 2026-10-06 — /update-workflow installs package commands: copy missing, ask on differences, never delete
- **Why:** It used to only pull, so installed commands and the package drifted in both directions until a manual sync on 2026-10-05. Copying blindly either way overwrites someone's newer edits.
- **Scope:** ~/.claude/commands/update-workflow.md (installed-only). Surfaces: package files missing locally (copied, no question); package files that differ (diff shown, asked one at a time, installed copy backed up to ~/.claude/commands-backup/ first); the keep-local list inside the command (never installed or asked about; starts with commands.md); installed-only files (never compared, changed or deleted, because the loop reads only package files). Line-ending-only differences count as the same.
- **Do not:** Overwrite a differing command without showing the diff and asking. Do not delete installed-only commands. Do not put backups inside ~/.claude/commands (any .md there becomes a command).

### 2026-12-16 — Package commands use the compound-engineering plugin's ce-* names
- **Why:** The plugin renamed /ce:review etc. to ce-code-review, ce-brainstorm, ce-plan, ce-work, ce-compound. PR #7 fixed one reference; the other 30 sent beginners to unknown commands.
- **Scope:** Every command name in workflow-package/ (README, START-HERE, slash-commands/*.md) and README.md. Mapping: ce:review → ce-code-review; ce:brainstorm, ce:plan, ce:work, ce:compound → same name with a hyphen.
- **Do not:** Write a /ce:* name in any package file. Check: `grep -rn '/ce:' workflow-package README.md` returns nothing.

### 2026-12-16 — init, log and wrap check for secrets files before `git add -A`
- **Why:** All three staged everything, and /wrap pushes right after. A repo whose .gitignore lacks .env would publish the key.
- **Scope:** The three `git add -A` sites: init.md Step 6, log.md Step 2, wrap.md Step 6. add-workflow.md stages named files only and needs no check. The pattern list (.env, .env.*, *.env, *.pem, *.key, credentials.*, secrets.*; .env.example exempt) matches the .gitignore block in init.md Step 5.
- **Do not:** Change the check text in one of the three files without the other two; it is kept word-for-word identical because each command is copied into projects on its own, so a shared reference file would not travel with it. Do not add a fourth `git add -A` site without the same check.

### 2026-12-16 — init's default .gitignore no longer ignores *.html
- **Why:** Ignoring *.html by default silently drops a web project's index.html from git. Quarto/R Markdown users lose less: rendered output gets committed until they uncomment the line, which is visible in `git status`.
- **Scope:** The .gitignore block in init.md Step 5 only. Existing .gitignore files are never rewritten; init checks them with `git check-ignore` and asks before appending.
- **Do not:** Re-add an active `*.html` line to the default block.

### 2026-12-16 — Safe defaults taken for the owner in the /improve batch
- **Why:** The batch runs without questions; these are owner-class, so the safe default is "don't change".
- **Scope:** (1) The 6 consumer repos that vendor init.md were not re-vendored. (2) Nothing was installed into ~/.claude/commands; /update-workflow is the owner's step. (3) The 2026-05-16 "no worktrees" decision conflicts with the owner's global worktree rule (2026-11-11); package text left unchanged pending a ruling. (4) Unmerged branch claude/objective-keller-31a3a5 (1 commit, d2e38cb) left alone. (5) credentials.* / secrets.* left broad although they also ignore source files like secrets.py.
- **Do not:** Treat any of these as decided; each is listed under Needs you in HANDOFF.md.

### 2026-12-20 — OPEN-ITEMS #43: worktree rule, add-workflow commit, Step 3g reviewer, narrower secrets patterns

- **Decision:** (1) templates/CLAUDE.md now says one worktree per change and defers to the global rule; this supersedes the 2026-05-16 "no worktrees" decision. (2) add-workflow Step 5 stages only the files Step 4 wrote, after dropping ignored ones (ported from claude-solo-dev-project-improvement-workflow). (3) improve.md Step 3g spawns a general-purpose reviewer subagent with the data checklist instead of naming the uninstalled data-science-reviewer. (4) init's .gitignore and the init/log/wrap secret checks name `credentials` and `secrets` with .json/.yml/.yaml/.toml only.
- **Why:** Shawn listed these under "code can do without me" (OPEN-ITEMS #43, 2026-12-20). The old `credentials.*` / `secrets.*` also ignored and blocked source files such as secrets.py.
- **Scope:** Installed copies in ~/.claude/commands are not touched; /update-workflow is the owner's step. The 7 consumer repos that vendor init.md are re-vendored under #44.
