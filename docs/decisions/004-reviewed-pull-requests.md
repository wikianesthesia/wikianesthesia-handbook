# ADR 004 — Every change reaches `main` through a pull request the other maintainer can review

**Status:** proposed 2026-11-13 by Chris; revised 2026-12-03 after Jeffrey's review (who merges) and for enforcement on the Team plan; accepted when Jeffrey approves the pull request that adds it.
**Context:** WikiAnesthesia has two maintainers, Chris and Jeffrey, and four repositories: `wikianesthesia-web`, `wikianesthesia-app`, `wikianesthesia-ops` and this handbook. The organization's posture is persistence: the platform must be operable by a successor from the repositories alone. That needs more than documents. Whoever may take over the technical work has to have seen it change, as it changed.

`CONTRIBUTING.md` has always said "short-lived branches, pull requests into `main`", but only the app works that way. Its ADR 002 settled branches, merges and reviews there, and the two maintainers have reviewed each other's pull requests since. Most changes to the web repository, nearly all authored by agents on Chris's account, went straight to `main`, and ops had no rule. Each maintainer saw the other's codebase change only through Linear's summaries.

The organization is on GitHub's Team plan (web WEB-114), so GitHub can enforce this in the private repositories too. Rulesets are set up one repository at a time; rulesets across the organization need Enterprise. None is in force: the app has a ruleset, but it covers no branch.

---

## Decision

**Branches and pull requests.**
- Trunk-based: `main` is always releasable. Work happens on short-lived branches, and every change reaches `main` through a pull request. No long-lived or per-environment branches; a repository's own ADR may add a short-lived release branch (the app's `release/X.Y`).
- One pull request per piece of work, usually one Linear issue, not one per commit.
- **Nothing goes straight to `main`.** The agents' session relay, `.context/SESSION_HANDOFF.md`, lives on its own branch, `handoff`, which holds only that file and never merges. Each clone checks `handoff` out as a worktree at `.context/`, so the file keeps its path. Agents commit and push it there; each repository's `AGENTS.md` gives the commands.

**Reviews.**
- **The other maintainer reviews,** as a rule.
- **A review need not be line by line.** A maintainer outside a codebase's specialty reviews what the change does, why, and what could go wrong. The description is written for that reader: what changes for users or operators, the risk, and how it was verified, with result lines.
- **Either maintainer may merge their own pull request without review** when they judge it appropriate, an incident on production for one. They first write "Merging without review: <reason>" in it.
- **CI passes before merge,** either way, and clinical values keep their clinician's sign-off (`CONTRIBUTING.md`).

**Merges.**
- **The author merges, normally through auto-merge.** When a pull request is ready for review, its author turns on auto-merge, with a merge commit. The reviewer's approval is then the last step: GitHub merges once CI passes. An author who wants to be there for the merge leaves auto-merge off and merges after the approval. Where GitHub doesn't offer auto-merge, the author merges after the approval.
- **An approval stands through later pushes,** so merging a lower pull request's fix upward doesn't need a second one. An author who changes substance after an approval turns auto-merge off and asks for review again.
- **Merge commits only;** never squash or rebase, never force-push. One pull request is still one revert: `git revert -m 1 <merge>`.
- **Stacked pull requests merge bottom-up.**
  - **Before the lower one merges,** point the one above it at the lower one's base. Merging deletes the lower one's branch, automatically where a repository does that, and GitHub may then close a pull request still based on it instead of moving it: it closed app #65 on 2026-12-11.
  - **Turn on the upper one's auto-merge only after the lower one has merged,** so it can't land first with the lower one's changes.
  - **After each merge,** check the next one's remaining diff, and let CI run again.

**Agents.**
- Agents branch, commit, push their branch, open the pull request and request the other maintainer's review.
- **An agent never merges, approves or turns on auto-merge for a pull request without a maintainer's go-ahead for that pull request,** and never pushes to `main`.

**Enforcement.** Each repository has a ruleset on `main`:
- no deletion or force push;
- a pull request with one approving review, merged with a merge commit;
- the repository's CI checks pass, where it has CI: web's `tests` jobs and the app's `checks`;
- both maintainers, as repository admins, may bypass it on pull requests only. Either can merge their own pull request without review, and the pull request records it. Nobody pushes to `main` directly.

Release tags (`v*`) can't be moved or deleted, by anyone, and auto-merge is allowed. The maintainers apply these settings (web WEB-179); agents don't change repository settings.

GitHub's rules bind accounts, and agents act through a maintainer's account. The rules therefore stop accidents: a push to `main`, a merge before review or before CI. What an agent may do with a maintainer's account beyond that is set by its instructions.

## Rationale

- **Visibility is the point.** A pull request shows what changed and why, in order, to the person who may one day own it. A Linear status update summarizes; it doesn't show the change.
- **A second person sees every production-bound change** before it ships, even when the review is about intent rather than code.
- **The app's practice works:** 58 pull requests through October 2026, with stacked reviews, no force-pushes and a recorded way to self-merge.
- **The author merges** because the change is theirs to answer for once it lands. Auto-merge keeps that without a second visit: the author says it's ready, and the approval lands it. A merge deploys and releases nothing in any of the four repositories (a web deploy and an app release are separate acts by a person), so the author needn't be present at the moment it happens.
- **Bypass on pull requests only.** A bypass that always applies would let either maintainer, or an agent on their account, push to `main` with no pull request to show for it. On pull requests only, a self-merge still happens in the open.
- **Merge commits** keep stacked pull requests intact without rewriting anyone's branch, which the never-rebase, never-force-push rule needs anyway.
- **The relay on its own branch.** A ruleset can exempt a person but not a file, so keeping the relay on `main` would need a bypass that lets every other change through too.

## Alternatives considered

- **Direct pushes, with Linear status updates for visibility:** what web did. Summaries lag and omit, and the other maintainer never sees the change itself.
- **Required review with no self-merge:** an incident would wait for the other maintainer's time zone. The stated reason keeps the exception visible instead.
- **Squash merges and a linear history:** rejected in the app's ADR 002; they break stacked pull requests and force force-pushes.
- **The reviewer merges on approving:** the same single step as auto-merge, but the reviewer then lands a change they didn't write, at a time the author didn't choose.
- **Approvals dismissed by a new push, and branches required to be up to date:** every merge to `main` would send each open pull request back for a merge from `main` and another approval, and merging a fix upward through a stack would need an approval per pull request.
- **The relay through pull requests like any change:** web's agents rewrite it most sessions, and a review of each rewrite would be noise.

## Consequences

- **Each repository's agent instructions** require a pull request for every change, say how to read and push the relay where there is one, and say that an agent turns on auto-merge only with a go-ahead: web's `agent/workflow.md`, `agent/docs.md` and `AGENTS.md` (web WEB-178), the app's `AGENTS.md`, ops' `AGENTS.md`, and this handbook's `AGENTS.md`.
- **The app's ADR 002** keeps its app-specific rules (the pull-request template's checks, releases, signing) and defers to this record for branches, merges and reviews, which it already matched.
- **Web** gains a pull-request template written for a reviewer outside the codebase. Its release tooling is unaffected: a deploy ships only what `origin/main` holds and requires that commit's `tests` run to have passed.
- **The maintainers' repository settings:** merge commits only, with merged branches deleted automatically, in all four repositories; auto-merge allowed; the rulesets above (web WEB-179).
- **The app's `checks` becomes required** only once a pull request can neither pass with a failed check nor be blocked by a passed one: its CI leaves several results on a commit, one of them a skipped run, which GitHub counts as passing (app APP-88).
