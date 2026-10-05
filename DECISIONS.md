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
