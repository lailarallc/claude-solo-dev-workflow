# claude-solo-dev-workflow — Failure Log

What was attempted that didn't work, why it didn't work, and what was
tried next. Lower bar than DECISIONS.md: capture failures even when
they didn't produce a durable rule.

---

## Entries

### 2026-12-16 — `sed -i` rewrote CRLF files as LF

**Attempted:** Renaming /ce:* commands across nine package files with
`sed -i` in Git Bash.

**Why it didn't work:** Most package files are stored with CRLF in the
index. Git Bash's `sed -i` wrote them back with LF, so every line of
eight files showed as changed (1317 lines for a 30-line edit).

**What we tried instead:** Restored the files (uncommitted, own edit
only) and redid the rename with `perl -pi`, which leaves `\r` alone.
Checked with `git ls-files --eol` and `file` before each commit. Note
that Git Bash `grep -c $'\r'` reports 0 on CRLF files, so it can't be
used to detect them.

**Status:** Resolved

**Tags:** line endings, crlf, sed, git bash, windows

---
