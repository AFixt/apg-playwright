# apg-playwright — Backlog plan

As of 2026-11-28. Tier 5 (product registry: Honu/Revenant ecosystem). Tracker: GitHub AFixt/apg-playwright.
Sources read: 1 open issue, 0 open PRs, `claude-memory/memory/backlog/github/AFixt__apg-playwright.md`,
README, package.json scripts, `origin/main`@ea3e9d2 (2026-09-10) and `origin/develop`@f8d5e91
(2026-11-29). Re-checked against origin on 2026-12-01: apg-react `main`@a988298 (2026-09-10),
apg-react `develop`@afaf917 (2026-11-30), 35 commits ahead of `main`.

## Goal

The suite is green against apg-react `main`, and #67 is closed. No code change is needed here.

## Definition of Done

- [ ] apg-react `main` carries AFixt/apg-react#251, the fix for AFixt/apg-react#250 (Decision 1).
- [ ] `npm run test:engines`, run against apg-react `main`, reports 0 failures.
- [ ] #67 is closed with that run's counts in a comment.

Nothing outside this list is required for Done.

## Current state

- measured (#67, 2026-11-20): `specs/button.spec.js:216` fails on 3 engines against apg-react
  `main` (975 passed, 3 failed). Against apg-react `develop` it is 978 passed, 0 failed.
- measured (#67, re-checked 2026-12-01): cause is apg-react#250, fixed by apg-react#251. That fix
  is on apg-react `develop` only.
- measured (memory 2026-11-22): `ci.yml` checks out apg-react `main` on purpose (commit 9d816d1).
- measured (2026-12-01): `develop` CI run 46329962488 at f8d5e91 fails only the Playwright step,
  975 passed, 3 failed: the #67 spec. Origin has no branches besides `main`, `develop` and this
  plan's branch.

## Finish first: existing work

No open PRs. WIP rule: at most 1 open PR.

## Work items (in order)

### Milestone 1: verify after the apg-react release

| Ref | Done when                                      | Verify                                                        | Size | Depends on |
| --- | ---------------------------------------------- | ------------------------------------------------------------- | ---- | ---------- |
| #67 | 978 passed, 0 failed against apg-react `main`. | `npm run test:engines` with the apg-react `main` demos served | S    | Decision 1 |

## Close or defer (not in this plan)

None. #67 is the only item.

## Decisions needed from Karl

1. How does #67 clear? **Recommended: A, release apg-react `develop` -> `main`.** B is pinning
   `ci.yml` to apg-react `develop`, which #67 and commit 9d816d1 reject. Blocks every Done line.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block a Done line.
  They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line stating why.
- Stop condition: when every Done line is checked, stop and report. Do not keep polishing.
- Do not re-pin `ci.yml` to apg-react `develop` (#67 body).
- Do not mark `button.spec.js:216` as `test.fail()` to turn the run green.

## Risks

- measured (2026-12-01): GitHub Actions runs in this repo, and the `Lint & Playwright` check is red
  on `develop` only because of #67. It is not a separate work item. Mitigation: confirm Done with a
  local `test:engines` run against apg-react `main`.
- hypothesis: the apg-react release carries other demo changes that break other specs.
  Mitigation: run the full `test:engines`, not only the button spec.

## Change log

- 2026-11-28: Created from the backlog (1 issue, 0 PRs, no Jira).
- 2026-12-01: Refs re-checked against origin; apg-react#251 named as the fix; branch and CI facts
  corrected (PR review round 1).
