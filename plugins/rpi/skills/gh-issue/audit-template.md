# Audit ticket

An audit ticket sets the frame, not a goal: it names the area to look at and how to look, and holds nothing else. A defect, an example or a done criterion written into it turns the audit into that one fix, and the worker sets out to reproduce it instead of sweeping the area.

```markdown
Title: Audit <the area> against <the standard>

Repository: `<repo>`

## Scope

This audit looks at <the area>, and asks one question of every part of it: <the question>.

## How

Read <the standard> first. Then go through <the area> one <unit> at a time, and check each against the standard. Where a <unit> falls short of it, bring it up to the standard.
```

The title is one sentence saying what is done, where and against what: "Audit the desktop clients against their UI frameworks' documentation".
