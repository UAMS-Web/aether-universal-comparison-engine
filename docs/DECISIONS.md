# Decision log

The canonical record of **why** this repository is the way it is: the reasoning and the **rejected alternatives** behind decisions that have closed. It is the guard against silently relitigating a settled decision.

**Consult it before acting.** Before proposing a change, reopening a question, or picking an approach, check here first: the path under consideration may already be a decided-and-recorded one, or an explicitly rejected one. If it is, follow the record (or make the case to revisit it); do not quietly re-decide.

**When a seam closes, record the verdict in both places.** Capture the *what*, *why* and rejected alternatives **here** (the cross-ticket index) **and** in the GitHub issue's `## Decision` section (the per-ticket record), keeping the two in sync. This file does not replace the issue tracker, which stays the system of record for a single ticket's status.

See the [`design-decision-forks`](../.claude/rules/design-decision-forks.md) rule for how a fork is surfaced and driven to resolution before its verdict lands here.

## How to add an entry

Oldest first, one entry per closed decision, so **a new entry is appended to the end of the file**. Keep it terse; the issue carries the depth. Each entry is preceded by exactly one blank line, which `.claude/skills/decision-log/scripts/check-decision-log-order.mjs` enforces along with the date order. The file is marked `merge=union` in `.gitattributes`, so two branches that each append an entry merge without a conflict.

```markdown
## YYYY-MM-DD: <short decision title> (<#issue or area>)

**Decision.** <what was decided, in a sentence or two>

**Why.** <the reasoning that settled it>

**Rejected.** <the alternatives considered, and why each lost>

**Companion.** <link to the GitHub issue holding the full reasoning>
```

---

## 2026-12-05: A template repository skips the wiki currency check (#134)

**Decision.** `publish-wiki.yml` runs `check-wiki-current.mjs` before publishing, except where `github.event.repository.is_template` is true.

**Why.** The template's `docs/wiki/` pages are skeletons that hold placeholder text on purpose, so the check would fail every publish there. A generated repository is not a template, so its copy of the workflow runs the check with no edit. If the field were ever absent from the event, the check would run, which fails the publish and leaves the wiki as it was.

**Rejected.** A condition on the repository name: a rename of the template's name through a generated repository's files could carry the skip into it. Filling in the skeletons so that they pass: the placeholder text is what an add-on replaces. Removing the step from the template's copy: the add-ons would not inherit it.

**Companion.** `UAMS-Web/statamic-addon-template#134`.

## 2026-12-11: Started from the add-on template (repository setup)

**Decision.** `aether-universal-comparison-engine` (package `uams-web/aether-universal-comparison-engine`, namespace `UAMSWeb\Aether\UniversalComparisonEngine`) is its own add-on, started from `UAMS-Web/statamic-addon-template` at `541fc6d`. It has no `LICENSE`, and `composer.json` has no `license` field.

**Why.** The comparison engine is meant to be reused across the Aether add-ons and the site, so it is a package of its own rather than code inside one of them. The first sync of the new repository brings the template's copy of the synced files up to date. The license waits on the general decision from UAMS legal in `UAMS-Web/uams-statamic#261`.

**Rejected.** Defining operators in each consumer: that is the ad hoc work the proposal exists to remove. Copying a license from an existing add-on: legal has not decided which license applies.

**Companion.** `UAMS-Web/aether-universal-comparison-engine#1`.

## 2026-12-14: The `statamic/cms` floor is `^6.43.2` (#16)

**Decision.** `composer.json` requires `statamic/cms` `^6.43.2`, as every repository of the organization does.

**Why.** The repository owner decided it for every repository on 2026-12-14: `uams-web/patches-statamic-cms` pins an exact 6.43 release and the version in use is 6.43 or later.

**Rejected.** Keeping `^6.35`: the `Compatibility (lowest statamic/cms)` job did test `v6.35.0`, but no install in use runs a release that old.

**Companion.** `UAMS-Web/aether-universal-comparison-engine#16`.

## 2026-12-14: Pest also runs on Windows (#24)

**Decision.** The chain's `pest` job runs on `windows-latest` as well as `ubuntu-latest` (`windows-jobs: pest`), once the test base guards both parallel-worker failures. No job runs on macOS, and every other job stays on Linux. The ruling covers this repository only.

**Why.** Two failures of parallel Pest workers happen only on Windows (`UAMS-Web/aether-logo-list#89`, `UAMS-Web/aether-multisite-forms#126`), and Ubuntu cannot reproduce either.

**Rejected.** Linux only, which leaves both guards untested where they matter.

**Companion.** `UAMS-Web/aether-universal-comparison-engine#24`.
