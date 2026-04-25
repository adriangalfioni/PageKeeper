---
description: Look up a section of the PageKeeper Milestone-1 spec by name or keyword.
allowed-tools: Read, Grep, Skill
argument-hint: "<section-or-keyword>  e.g. /pk-spec selection-mode | /pk-spec Search | /pk-spec import"
---

Invoke the **pk-spec** skill, then:

1. If `$1` is empty → list the section index from `pk-spec` and stop.
2. If `$1` matches a known section heading (case-insensitive contains), read that section from `claude/docs/feature/Milestone-1.md` and quote it verbatim.
3. Otherwise grep the spec for `$1` (case-insensitive) and show each match with 5 lines of context. Cite line numbers as clickable markdown links to `claude/docs/feature/Milestone-1.md`.
4. End with a one-line pointer to any related hard contracts (copy strings, icon names) from `pk-spec`.

Don't paraphrase user-visible text — quote it.
