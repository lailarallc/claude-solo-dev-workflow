# claude-solo-dev-workflow — Session Handoff

## 2026-05-16

**Started from:** User feedback on daily workflow friction points.

**Did:** Updated /wrap to auto-push, strengthened session start protocol to read all docs first, added "work on main, no worktrees" rule to templates and global CLAUDE.md. Created PR #5.

**State:** PR #5 open and ready to merge. Global CLAUDE.md and memory already active. Workflow-package changes take effect for new projects after merge.

**Next:** Merge PR #5. Consider whether existing projects need their CLAUDE.md updated manually or if a migration path is needed.

## 2026-10-06 13:01 (wrap)

**Started from:** 2026-10-05 command sync (60b178b, b4c72e5): installed commands match the package except commands.md and 12 setup-specific commands; /update-workflow only pulled.

**Did:** Rewrote the installed-only ~/.claude/commands/update-workflow.md: after pulling, it compares package slash-commands with installed ones (line endings ignored), copies missing ones, shows a diff and asks before overwriting differing ones (backup to ~/.claude/commands-backup/), skips a keep-local list (commands.md), never deletes or reads installed-only files, and has a dry-run mode. Fixed one instruction line to read "If the argument is dry-run". Dry run: 0 to copy, 0 differences, 12 identical, commands.md kept local. Old version in ~/.claude/commands-backup/20261006-1229/.

**State:** The package repo is unchanged this session (the command lives outside it; ~/.claude is not a git repo). Package clean and in sync with origin at b4c72e5.

**Next:**
1. workflow-package README.md and START-HERE.md still use MsShawnP URLs (2 each).
2. claude-solo-dev-project-improvement-workflow commands/add-workflow.md differs from the package copy; its install.ps1 -Force would overwrite the installed (package) version. Reconcile before running it.
3. Remaining content-gap-analysis follow-ups are in that repo's HANDOFF.

---

## 2026-12-16 (/improve batch)

**Branch / worktree:** `claude/improve-2026-12-16` at `C:\Users\mssha\projects\reference\claude-solo-dev-workflow-improve-2026-12-16`. Local commits only, not pushed.

**Did:** Renamed 30 stale /ce:* command references to the plugin's ce-* names (9 files). Pointed README/START-HERE clone URLs at lailarallc (closes item 1 of the 2026-10-06 Next list). init.md .gitignore now covers .env.*, *.env, *.pem, *.key, credentials.*, secrets.* with .env.example kept, and no longer ignores *.html; an existing .gitignore is checked with `git check-ignore` and appended to only on yes. init/log/wrap run a secret check before `git add -A`. commands.md says 13 steps. Created FAILURES.md. ce-code-review run (report-only); its 5 actionable findings fixed or logged.

**State:** No test suite or CI. Verification is a doc-consistency script (stale names, URLs, .gitignore behaviour via `git check-ignore` in a throwaway repo, identical secret-check text, links): 12 failing checks before, 0 after. gitleaks: 0 leaks in history and tree.

**Needs you:**
1. Merge `claude/improve-2026-12-16` (push + PR).
2. After merge, re-vendor `.claude/commands/init.md` into the 6 consumer repos that copy it.
3. Run /update-workflow to install the changed commands (init, log, wrap, commands, clarify, office-hours, plan-eng-review, pre-ship, qa) into ~/.claude/commands. Installed copies already differ from the package (DECISIONS 2026-10-05), so review each diff.
4. Rule on the conflict: DECISIONS 2026-05-16 says "no worktrees" for this workflow; the global rule (2026-11-11) says one worktree per change.
5. Branch `claude/objective-keller-31a3a5` holds 1 unmerged commit (d2e38cb, "wrap: full audit and beginner accessibility overhaul"): merge or delete.
6. Optional: narrow `credentials.*` / `secrets.*` in init's .gitignore to data extensions; as written they also ignore files like secrets.py.

**Next:** Item 1 above. Item 2 of the 2026-10-06 list (add-workflow.md drift in claude-solo-dev-project-improvement-workflow) is still open.

---

## 2026-12-20 18:50

**What changed:** Worktree rule, add-workflow commit, Step 3g reviewer and narrower secrets patterns fixed (PR #9, 27fb2a9)

**Why:** OPEN-ITEMS #43 (2026-12-20). The template contradicted the global worktree rule; add-workflow failed on missing paths; Step 3g named an uninstalled agent; credentials.*/secrets.* hid secrets.py.

**State:** Package fixed on main. Installed ~/.claude/commands copies unchanged. Consumer copies of init.md not yet re-vendored.

**Next:** Re-vendor init.md into the consumer repos (OPEN-ITEMS #44); Shawn runs /update-workflow (#28).

---

## 2026-12-20 19:11

**What changed:** init.md (27fb2a9) re-vendored into the 7 repos that track a copy

**Why:** OPEN-ITEMS #44. PRs: cost-of-saying-yes#14, edi-reconciliation-tool#30, monday-morning-report#9, product-master-data-model#14, retail-readiness-scorecard#7, where-the-money-comes-from#14, lailara-data-science-mcp#3.

**State:** All merged; every main run green; live sites 200. Branch claude/objective-keller-31a3a5 kept: its DECISIONS entry (Claude-Code-only, beginner-focused, zero-dependency) and 2026-05-16 audit HANDOFF entry are not on main.

**Next:** Shawn: bring the objective-keller entries onto main, or drop the branch.

---

## 2026-12-23 23:07

**What changed:** Voice v3 replaces the Economist style bullet.

**Why:** Shawn approved voice v3 on 2026-12-23; it replaces the Economist voice.

**State:** `workflow-package/templates/CLAUDE.md` only; no code or figure changed.

**Next:** Nothing open from this change.

---

## 2026-12-24 10:42

**What changed:** Voice v3 bullet moved out of the comment block.

**Why:** Shawn approved voice v3 on 2026-12-23; it replaces the Economist voice.

**State:** `workflow-package/templates/CLAUDE.md` only; no code or figure changed. The bullet was inside a commented-out block, so sessions never loaded it. It is live now.

**Next:** Nothing open from this change.

---
