---
description: How findings are communicated, for reviewer and author alike — one complete fix shape, majors self-verified before posting, errors conceded on the record, device evidence once on the final HEAD, gating the merge
---

# Review discipline — symmetric, for author and reviewer alike

These rules apply in both directions: today's reviewer is tomorrow's author. Multi-round review
dances are almost always caused by process, not by hard code, and each rule below is named after
the failure it prevents. What a finding rests on is `review.md`; what the author does with
one is `respond-to-pr-review`. This rule is about how a finding is communicated.

## Reviewer side

- **State the invariant first, then the finding.** A comment that only describes a failure
  scenario invites a patch scoped to that scenario: the invariant is the requirement, the
  scenario is evidence. A fix satisfying the invariant closes every scenario; a fix satisfying
  the scenario spawns the next round.
- **Give one complete fix shape, and no minimal variant beside it.** A quick fix offered next to
  the correct one is the one that ends up in the branch, and the difference comes back as the
  next round's major; the reviewer names the correct shape only. Signatures over prose where
  possible.
- **Self-verify every major-class claim before posting** — by a direct read at the branch head,
  or by a minimal compile or run reproduction. A refuted major costs the author a round and the
  reviewer trust. A subagent's finding is a hypothesis until verified.
- **Concede errors on the record.** A wrong suggestion, once discovered, is corrected explicitly
  in the next review — never silently dropped.

## Author side

- **Reply in-thread before pushing a fix for a major**: restate the invariant you understood
  and the fix shape you intend. Minutes of asynchronous dialogue replace whole rounds spent
  discovering a misunderstanding after the code exists.
- **Device or hardware evidence belongs to the author, and is gathered before the pull request
  opens.** Behaviour the simulator or CI cannot exercise (offline media, real transport drops,
  sensor paths) is verified on hardware, on the head that opens the pull request, with the
  evidence in the PR body: it is one of the conditions for opening one (`git-discipline.md`), so
  a PR never opens with that evidence owed. Sequence it last among the local steps: local review
  rounds resolved, the history final, then the device pass. A review round that changes what the
  evidence covered invalidates it, and the pass is repeated once, on the final head, after every
  round is resolved — never mid-loop, where each further change costs someone's hardware time
  again.

## Both sides

- Findings are resolved or explicitly acknowledged — never silently dropped.
- Anything resting on undocumented platform behaviour in a load-bearing path is a design
  finding, not a style note: design it away or demonstrate it empirically. The demonstration
  is recorded in the PR body and as a comment at the site, never in a document.
