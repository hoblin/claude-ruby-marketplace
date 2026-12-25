---
name: self-reviewed-feature-delivery
description: Finish a pull request through blind self-review by reviewer subagents, from the first review to the merge. Use when the repository's CLAUDE.md or the human says a pull request is finished with self-review.
---

# Self-reviewed feature delivery

The implementation is written; this loop brings the pull request to the merge with reviewer subagents, run by `rpi:review-pr` in its self-review mode. They read the change cold, without the decisions and reasons you carry, so their review is advice to weigh, not a gate to pass. That same blindness is their value: free of your assumptions, they see what you've stopped seeing, and even a wrong finding points at a place worth a second look. With the review skill you verify each finding against the code and fix what you accept.

## The reviewers

Each reviewer reads the diff, the ticket and the history, and nothing of yours. A reviewer told what to look for, or what another reviewer found, sees through your eyes and misses what you missed. When the repository's `CLAUDE.md` names the reviewers for a change, run those, and give each generic reviewer only its own domain and focus, without introducing any bias or passing on your assumptions.

## The loop

The pull request stays a draft until the loop ends.

1. **Run `/rpi:review-pr self-review <number>`.** One pass reviews the change, judges the findings, fixes what you accept, pushes and runs `pr-wait` as a Monitor. Don't wait on `pr-wait`: go to step 2; a CI failure or a conflict reaches you through it, with what to do next.
2. **Run it again with only the reviewers who brought a [major] or many [minor] findings that you accepted and fixed,** and repeat. A reviewer that finds a big problem gives it all its attention and may miss other things in its area; with that problem fixed, it checks its area again. A reviewer with only a small finding or two is done once those are fixed. Only what you accepted counts, at the severity you judged it: a finding you declined brings no repeat, whatever severity the reviewer gave it. Each reviewer that runs again gets the same prompt it had the first time: a reviewer told what was found or fixed last time looks through your eyes again. So name the reviewers to `/rpi:review-pr`, a generic one by its domain, without saying why: its additional instructions reach every reviewer, and your list is the explicit skip it asks for, ticket delivery included.
3. **The loop ends when no reviewer is left to run again.** A pass's verdict doesn't decide this: it counts minors across all reviewers.

## The merge

Mark the pull request ready (`gh pr ready <number>`) and run `pr-wait <number>` as a Monitor with its longest timeout, armed again when that expires, unless one is still running. When the repository or the human asks for a person's review, it comes now, while CI runs: the agents have already brought the pull request in order, so the person's attention goes to what only they can judge. What they point out is fixed. The merge waits for both: `pr-wait` saying CI clears the merge and, when a person reviews, their approval. Then merge as the repository's `CLAUDE.md` says: a squash, with the pull request's title and body.
