# Issue #9: Add reusable dependabot-automerge workflow

Issue: https://github.com/NimblePros/NimblePros.GitHub.Workflows/issues/9
Related: NimblePros/claude-plugins#26 (overall design), NimblePros/claude-plugins#20

## Goal

A reusable workflow, `.github/workflows/dependabot-automerge.yml` (`on: workflow_call`), that
turns on auto-merge for Dependabot PRs at or below a configured semver level, so they merge
once required checks pass. It fails, without enabling anything, when the base branch has no
required status checks.

## Assumptions

- **Who counts as Dependabot:** the PR author (`github.event.pull_request.user.login`) **and**
  the actor of the triggering event (`github.actor`) must both be `dependabot[bot]`. A person
  pushing to a Dependabot branch therefore doesn't enable auto-merge. `dependabot/fetch-metadata`
  also verifies the commit signature (its default).
- A first step decides the mode: a Dependabot PR on an event Dependabot caused is evaluated; a
  Dependabot PR changed by someone else turns auto-merge off; any other PR is skipped with the
  reason in the job summary; a trigger other than `pull_request` fails visibly. (Revised after
  review: an earlier job-level `if:` left auto-merge on after a human pushed to the branch, and
  wrote no skip reason.) The README caller filters on the PR author, not `github.actor`.
- **Grouped PRs:** `fetch-metadata`'s `update-type` is the highest change in the PR, so a group
  with any major update counts as major. Exclusions apply if any name in `dependency-names` is
  excluded.
- **Unknown update type**: skipped. That covers an empty `update-type`, and a grouped PR where
  any entry in `updated-dependencies-json` has no `updateType` (`update-type` only reports the
  largest *known* type). Empty metadata (fetch-metadata couldn't verify the PR) is reported as
  such.
- **Above the limit or excluded:** skip, and if auto-merge was enabled earlier (for example the
  PR was rebased and now contains a bigger update), turn it off again.
- **Required checks** are found in two places, using only the caller's token:
  - Rulesets: `GET /repos/{repo}/rules/branches/{base}`, rules of type `required_status_checks`
    with at least one check.
  - Classic branch protection: `GET /repos/{repo}/branches/{base}`, the `protection.required_status_checks`
    object, with enforcement not `off` and at least one context or check.
  None found → fail the job (the issue's decision). `require-checks: false` skips the guard
  with a warning (kept by the user's decision; documented as unsafe).
- **"Allow auto-merge"**: read `allow_auto_merge` from `GET /repos/{repo}`. `false` → fail with
  instructions. If the field is missing, fall through and translate the merge command's error.
- **Pinning:** `dependabot/fetch-metadata` is pinned to the v3.1.0 commit SHA with a version
  comment, as the issue requires. Existing workflows pin first-party actions by tag; that's left
  as is.
- **Required reviews:** if the base branch requires an approving review, auto-merge waits for
  one. Approving automatically is out of scope; the README says so.
- The skill's default verify command (`dotnet build/test/format`) doesn't apply: the repo has no
  .NET code. As in #6, verification is `actionlint` on all workflows plus local tests of the
  step scripts.
- End-to-end verification in a real repo and the `v1.1.0` release happen after the PR, by a
  maintainer (releases need an admin). The PR lists them as follow-ups.

## Phase 1: Workflow

- [x] Add `.github/workflows/dependabot-automerge.yml` with inputs `max-update-type` (default
      `minor`), `merge-method` (default `squash`), `exclude-dependencies` (default `''`),
      `require-checks` (default `true`), and a header comment covering caller requirements.
- [x] Validate inputs (unknown values fail with a clear error).
- [x] Dependabot identity check; skip otherwise.
- [x] `dependabot/fetch-metadata` pinned to a SHA.
- [x] Decide eligibility (update type vs. limit, exclusions); write the reason to the job summary.
- [x] Required-checks guard (rulesets + classic protection) that fails when none exist.
- [x] "Allow auto-merge" check.
- [x] `gh pr merge --auto --<method>`; turn auto-merge off for ineligible PRs.
- [x] All untrusted values passed through `env`, never interpolated into scripts.

## Phase 2: Documentation

- [x] README: add the workflow to the list, with what it does, inputs, the caller example,
      required permissions and repository settings, a sample `dependabot.yml` (patch and minor
      grouped, major updates individual), and the note on required reviews.

## Phase 3: Automated validation

No test projects exist in this repo (YAML only).

- [x] `actionlint` (with shellcheck) on `.github/workflows/*.yml` is clean.
- [x] The step scripts, extracted from the YAML, are tested locally with a fake `gh`:
      eligibility (patch/minor/major/empty vs. each limit, exclusions, grouped names),
      input validation, required checks (ruleset only, classic only, both, neither, classic with
      enforcement `off`, empty lists), `require-checks: false`, auto-merge disabled, merge
      command arguments per method, and disabling auto-merge on an ineligible PR.
      Result after review fixes: 67/67 pass (adds trigger modes, per-dependency unknown types,
      branch-name encoding, single-line notices, and error-hint matching). The harness (Python + a fake `gh` that serves JSON fixtures through
      real `jq`) lives outside the repo, as in #6. The job-level `if:` can't be run locally;
      it's covered by review and the end-to-end check after merge.
      `actionlint` also reports two existing style findings in `dotnet-format.yml` and
      `dotnet-test-coverage.yml`; they're out of scope and left alone.

## Phase 4: Review

- [x] Independent review of the full change set by a separate agent with fresh context.
      No blockers; 4 should-fix, 7 nits.
- [x] Address all significant findings, or record why one is skipped.
  - Fixed: auto-merge left on after a non-Dependabot push (now turned off); grouped PRs with an
    unknown per-dependency type (now skipped); no skip reason for non-Dependabot PRs and silent
    skip on a wrong trigger (now a summary line / a visible error); README note that
    auto-merged commits don't start `push` workflows.
  - Fixed nits: clearer reason when metadata can't be verified; reason kept to one line;
    base branch URL-encoded (slashes kept); error text says required workflows and code
    scanning rules don't count; setting hint only for "not allowed/disabled" errors; README
    notes on `max-update-type: patch` with grouped PRs and on ruleset bypass lists.
  - Not changed: counting org "required workflows" rules as required checks. The guard fails
    closed in that case, which is safe; the error message now explains it.
  - Not changed: step indentation, which already varies across the repo's workflows.

## Phase 5: Final verification

- [x] Re-run `actionlint` and the local script tests after the last change (clean; 67/67).
