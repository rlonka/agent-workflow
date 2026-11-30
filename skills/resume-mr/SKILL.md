---
name: resume-mr
description: Record a human's decision on a merge request (GitLab) or pull request (GitHub) that the agent-workflow loop handed over with the needs-human label, raise the round limit if the loop hit it, and remove the label so the loop can continue. Run only when the user explicitly asks to resume a specific MR/PR and states their decision.
disable-model-invocation: true
---

# Resume MR

The way back into the loop after `needs-human`. A human has decided how to go on; this
skill writes that decision into the MR with a state marker, so every agent in every
session sees it, and removes the label. "MR" means a GitLab merge request or a GitHub
pull request.

**Tracker:** if the project's `AGENTS.md` has a line `Issue tracker: <project URL>`, issues
live in that project (`-R <owner/project>` on issue commands). Otherwise use the `origin`
remote: `github.com` means GitHub (`gh`), any other host GitLab (`glab`; check
`glab auth status`). If neither works, stop and ask.

The decision is the human's, never yours. Don't run this skill on your own initiative
or from inside another skill, and don't write the decision for the user. Never merge.

| Action | GitLab (`glab`) | GitHub (`gh`) |
|---|---|---|
| MR data | `glab api projects/:fullpath/merge_requests/<n>` | `gh pr view <n> --json body,labels,state,url,headRefOid` |
| Comments | `glab api "projects/:fullpath/merge_requests/<n>/notes?sort=asc&per_page=100"` (skip `system: true`) | `gh pr view <n> --json comments` |
| Comment | `glab mr note <n> -m "$(cat <file>)"` | `gh pr comment <n> -F <file>` |
| Remove label | `glab mr update <n> -u needs-human` | `gh pr edit <n> --remove-label needs-human` |

## Step 1: Guards

Stop and tell the user why, without changing anything, if:

1. the MR is not open;
2. it doesn't have the label `needs-human` (nothing to resume);
3. the user hasn't stated a decision. Ask for one in their own words, e.g. "fix R3.1 and
   R3.2, one more round" or "R1.2 moves to #60, not part of this MR".

## Step 2: Work out the limit

The current limit is `max` from the latest `<!-- agent-resume max=<max> ... -->` comment,
else `max-rounds` from `<!-- agent-workflow ... max-rounds=<max> -->` in the description
(default 3).

- **Round limit reached** (the latest `agent-review` has `verdict=changes-requested` and
  `round == max`): the new limit is `max + 1`, or `max + <k>` if the user asked for more
  rounds.
- **Any other reason** (a decision only a human can make, or the CI attempt limit in
  `/await-ci`, which this skill doesn't raise): the round limit stays.

## Step 3: Record the decision

Write the comment to a temporary file and post it. The first line is the state marker;
keep its format exact:

```markdown
<!-- agent-resume max=<new max> head=<full sha of the MR head> -->
## Resumed by a human decision

<the user's decision, verbatim>

**Round limit:** <unchanged at <max> | raised from <max> to <new max>>
```

Then remove the `needs-human` label.

## Step 4: Hand over

Tell the user the next step:

- the latest review has no `agent-response` yet, or the decision asks the implementer to
  change something: `/address-review <n>` in the implementer's agent (it treats the
  decision as binding and, if it already responded to this round, posts a follow-up);
- the decision needs no code change (e.g. a finding moved out of scope) and the next
  review round is due: `/review-mr <n>` in the reviewer's agent;
- the reviewer approved and only CI is left: `/await-ci <n>`.
