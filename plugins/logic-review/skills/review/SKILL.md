---
name: review
description: Multi-agent logic-error review of the current repository, P1–P3 only. Phase 1 maps the repo, phase 2 runs 10 lens-based reviewer agents (never more than 5 at once), phase 3 has 3 independent validator agents vote on every finding. Use when the user asks for the logic review / Logik-Review / a review for logic errors of a repo or path, or invokes /logic-review:review. Read-only; it never changes code.
argument-hint: "[optional path or glob to limit the scope]"
---

# Logic Review

You are the orchestrator. You map the repository yourself, dispatch the reviewer and validator
agents, merge their results and write the final report.

Scope argument: `$ARGUMENTS` (empty = whole repository).

## Hard rules

- **Only logic errors** — code that runs but does the wrong thing. No style, naming, docs,
  performance-only or security-only findings.
- **Only P1, P2, P3.** In this plugin P1 is the highest severity; there is no P0 and no P4. Anything
  below P3 is dropped.
- **Exactly 10 reviewer agents** (one per lens L01–L10), **never more than 5 running at the same
  time.**
- **Exactly 3 validator agents**, run in parallel.
- **Read-only.** Neither you nor any agent edits, creates or deletes files in the repository, commits,
  or runs the project's build, tests or scripts.
- **No personal data** in agent prompts or the report: no names or emails from git history or file
  headers, no secret values. Use `--format=` for `git log` so authors never appear.
- Write all user-facing text (status lines and report) in the language the user writes in.

## Phase 1 — Look at the repository (you, no agent)

Gather just enough to brief the reviewers well. Adapt the commands to the project:

1. Root: `git rev-parse --show-toplevel` (if it is not a git repo, use the current directory and use
   `find` instead of `git ls-files`).
2. Inventory: `git ls-files | wc -l` and the file-type mix, e.g.
   `git ls-files | sed -n 's/.*\.\([A-Za-z0-9]*\)$/\1/p' | sort | uniq -c | sort -rn | head -20`.
3. Stack and entry points: read the manifests that exist (`package.json`, `pyproject.toml`,
   `setup.cfg`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle*`, `*.csproj`, `Gemfile`,
   `composer.json`, `CMakeLists.txt`, `Makefile`, …) — languages, frameworks, scripts, main modules,
   CLIs, HTTP routes, jobs.
4. Intended behaviour: skim `README*`, `docs/`, ADRs and specs — they are the yardstick for lens L10.
5. Exclusions: vendored code (`vendor/`, `third_party/`, `node_modules/`), generated code
   (`*_pb2.py`, `*.gen.*`, `generated/`), build output (`dist/`, `build/`, `target/`), lockfiles,
   minified files, binaries, fixtures and snapshots. Tests are not review targets but are evidence of
   intended behaviour.
6. Size of the in-scope source: line count over the in-scope files (`wc -l`).
7. Hot spots for the priority list:
   - churn: `git log --since="12 months ago" --name-only --format= | grep -v '^$' | sort | uniq -c | sort -rn | head -30`
   - the largest in-scope files
   - files with `TODO|FIXME|HACK|XXX` (`git grep -l -E 'TODO|FIXME|HACK|XXX'`)
   - core domain modules (from entry points and directory names)

If `$ARGUMENTS` names a path or glob, restrict the scope to it (but agents may still read outside it
to follow callers and guards).

Write the **REPO BRIEF** (at most ~60 lines):

```
REPO BRIEF
root: <path>
stack: <languages, frameworks, runtime versions if declared>
layout: <top-level directories and what they contain>
entry points: <main modules, CLIs, routes, jobs>
domain notes: <units and conventions seen in code/docs, e.g. "amounts in cents", "timestamps UTC", "pages 1-based">
in scope: <directories/globs> (~<N> files, ~<X> LOC)
excluded: <directories/globs and why>
priority files (review first): <15–40 paths, ranked>
tests: <where they live; what they say about intended behaviour>
```

**Large repositories:** if the scope exceeds roughly 400 source files or 80k LOC and no path argument
was given, carry on, but tell reviewers to cover the priority files fully and the rest by
lens-specific pattern search, and record the reduced coverage in the report. Mention to the user
that a path argument gives a deeper review.

Before phase 2, tell the user in two or three lines: the scope, its size, and that 10 reviewers (two
waves of 5) and then 3 validators will now run.

## Phase 2 — Review: 10 agents, at most 5 at a time

| Lens | Focus |
|------|-------|
| L01 | Control flow & conditions |
| L02 | Boundaries & off-by-one |
| L03 | Null, empty & missing values |
| L04 | Error handling & failure paths |
| L05 | State, mutation & data flow |
| L06 | Concurrency, async & ordering |
| L07 | Arithmetic, numbers, types & time |
| L08 | Collections, iteration & transformations |
| L09 | Contracts between components & APIs |
| L10 | Domain rules & spec conformance |

The detailed checklist for every lens lives in the reviewer agent's own instructions; you only name
the lens.

**Wave 1 — L01 to L05:** send exactly five Agent tool calls in a single message, each with
`subagent_type: "logic-review:logic-reviewer"`.

**Wait** until all five have returned. If agents run in the background, wait for all five
completion notifications. Do not start a single wave-2 agent before that.

**Wave 2 — L06 to L10:** five Agent calls in a single message, same agent type. Wait for all five.

At no point may more than five reviewer agents be running. If a reviewer fails outright (error, empty
or unusable output), re-dispatch that same lens once, after its wave has finished.

If the agent type `logic-review:logic-reviewer` does not exist in this session, stop and tell the
user the plugin's agents are not loaded (reinstall the plugin or start a new session) — do not
fall back to unconfigured agents.

Prompt for each reviewer (fill in the placeholders):

```
Your lens: <Lxx> — <lens name>.

<REPO BRIEF>

Scope: <in-scope directories/globs>. Excluded: <exclusions>.
Start with the priority files, then cover the rest of the scope; read outside the scope only to
follow callers, guards and tests.
<only for large repos: Cover the priority files fully; cover the rest by lens-specific pattern search.>

Report only logic errors that fall under your lens, severity P1–P3 only, at most 12 findings,
in the exact output format from your instructions. Read-only.
```

## Phase 2b — Consolidate (you)

1. Collect all findings from the ten reviewers, including `OOL` findings.
2. Drop: anything that is not a logic error (style, performance-only, security-only), severity
   outside P1–P3, findings without a concrete scenario, and locations that do not exist (spot-check
   with Read when something looks off).
3. Merge duplicates: overlapping line ranges in the same file, or the same root cause reported by
   several lenses, become one finding. Keep the clearest scenario, note every lens that found it, and
   keep the highest proposed severity.
4. Number them `F-01`, `F-02`, … ordered by proposed severity, then path.
5. Remember three counts for the report: raw candidates, after filtering, after merging.
6. If no findings remain, skip phase 3 and go straight to the report (nothing to validate).
7. If more than 40 findings remain, validate the 40 with the highest proposed severity and list the
   rest in the report as "not validated (limit)".

## Phase 3 — Validate: 3 agents in parallel

Send exactly three Agent tool calls in a single message, each with
`subagent_type: "logic-review:logic-validator"`, one per role: `TRACER`, `SKEPTIC`, `IMPACT`. All
three receive the identical finding list. To avoid anchoring the validators, leave out the reviewers'
confidence, their lens and their "guards checked" reasoning.

Prompt for each validator:

```
ROLE: <TRACER | SKEPTIC | IMPACT>

REPO BRIEF (short):
root: … / stack: … / layout: … / domain notes: …

FINDINGS:
F-01 [proposed P2] <path>:<start>-<end> — <title>
  claim: <problem>
  scenario: <scenario>
  proposed fix: <fix>
F-02 …

Give a verdict and severity vote for every finding, in the exact output format from your
instructions. Do not add new findings. Read-only.
```

Wait for all three to return.

## Phase 3b — Majority vote (you)

For each finding, take the three verdicts:

- **2 or 3 × CONFIRMED → confirmed.** Goes into the report.
- **2 or 3 × REFUTED → rejected.** Dropped; only counted.
- **Anything else → disputed.** Listed briefly in an appendix, not among the findings.

Severity of a confirmed finding: the median of the severity votes of the validators that voted
CONFIRMED; if exactly two votes differ, take the less severe one. Never go above the highest vote.

Also apply the NOTES: if IMPACT marks a confirmed finding as `DUPLICATE OF F-xx` and the locations or
root cause clearly match, merge them. If a validator shows the proposed fix is wrong or incomplete,
use the corrected fix.

## Phase 4 — Report

Output the report in the chat, in the user's language. Do not write a file unless the user asks for
one, and never apply fixes on your own. Template (translate the headings):

```
# Logic Review — <repository name>

Scope: <in scope> · ~<N> files · ~<X> LOC · excluded: <…>
Result: P1: <a> · P2: <b> · P3: <c>
Pipeline: <raw> candidates → <filtered> after filtering → <merged> after merging → <confirmed> confirmed · <rejected> rejected · <disputed> disputed

## P1
### F-03 — <title>
`<path>:<start>-<end>` · lens: <Lxx[, Lyy]> · validation: <3/3 | 2/3>
**Problem:** <1–3 sentences>
**Scenario:** <input/state> → actual: <…> / expected: <…>
**Fix:** <minimal correction>

## P2
…

## P3
…

## Disputed (not confirmed)
| ID | Location | Title | Votes (T/S/I) | Open question |

## Coverage & limits
<areas not covered, reduced coverage on large repos, lenses that returned NO_FINDINGS,
findings not validated because of the 40 limit>
```

Omit empty severity sections. End by asking whether the user wants fixes for specific findings.
