# Running a Valkey Release

## Standard release

1. Finish the selected backports for the release.
2. Run [Prepare Release][prepare-release].
3. Review and merge the preparation PR.
4. Approve `release` in `valkey-ci-agent`.
5. Approve `release-publish` in `valkey-release-automation`.
6. Merge the downstream PRs, verify the published artifacts, and close the
   release tracker.

Prepare creates or reuses a `Release <tag>` tracker that links the release
runs and follow-up work.

## Access and safety

- Be an active member of [`valkey-committers`][team-committers] or
  [`valkey-release`][team-release]. Access should already be configured; if any
  workflow, approval, rerun, or downstream merge is unavailable, stop and
  report access drift.
- Do not manually create or move the release tag or GitHub Release.
- Do not use this process for an embargoed security release.
- Do not edit `src/version.h` or push to the bot-owned preparation branch.
- Do not run [Cut Release Notes][cut-release-notes] or
  [Cut Release Notes (Advanced)][cut-release-notes-advanced] unless you intend
  to regenerate the preparation PR and discard its current edits.
- Do not edit or delete the bot-owned tracker status comment; the tracker is
  informational and editing it does not advance the release.
- After merging the preparation PR, do not merge anything else into `M.m`
  until the GitHub Release is published.
- Do not prepare two releases for the same branch at the same time.

## Register a new release line

Complete these steps before RC1:

1. Create the `M.m` branch from the agreed `unstable` cutoff.
2. Create the `Valkey M.m` project if needed. Its `Status` field must contain:
   `RC1 blocker`, `To be backported`, and `Done`.
3. Configure the project workflow so PRs merged into `unstable` move to
   `To be backported`. Move existing merged project items there as well.
4. In [`release_policy.yml`][release-policy], append the quoted branch to the
   top-level `branches` list:

   ```yaml
   - "M.m"
   ```

5. In [`repos.yml`][backport-registry], append this entry under the
   `valkey-io/valkey` `branches` list:

   ```yaml
   - branch: "M.m"
     project_number: <N>
   ```

   Get `<N>` from the project URL (`.../projects/<N>`). Do not change the
   existing build or validation settings.

6. Get normal maintainer review for this `release_policy.yml` and `repos.yml`
   change, then merge it.
7. Run or wait for [Backport Mark Done Poll][backport-mark-done], which moves
   `To be backported` items to `Done` only after finding their PR on `M.m`.
   Investigate items listed as `unverified` in the Mark Done run output, and
   move one manually only after confirming its change is on the branch.

Keep version-like branch names quoted: YAML otherwise parses names such as
`9.3` as numbers.

## Prepare the branch

In the `Valkey M.m` project:

- For RC1, resolve or defer every `status:"RC1 blocker"` item.
- For later releases, choose the fixes to ship from
  `status:"To be backported"`.

For each selected fix, confirm the merged source PR is in the project with
status `To be backported`. Review and merge the rolling
`[backport] Backport sweep for M.m` PR, including its `Applied`, `Skipped`, and
`Needs attention` sections. For an immediate full refresh, run
[Backport Sweep][backport-sweep] with `repo=valkey-io/valkey`,
`project_number=<N>`, `max_candidates=0`, and `dry_run=false`. Use
[Manual Backport][manual-backport] instead for a one-off.

Confirm every selected change is on `M.m`, and move anything not shipping out
of `To be backported`.

## Run the release

### 1. Prepare

Open [Prepare Release][prepare-release] and set:

| Input | Value |
| --- | --- |
| `branch` | Release line, such as `9.2` |
| `intent` | `rc`: next RC before a final; `ga`: `M.m.0` after an RC; `patch`: next patch after a final |
| `urgency` | `LOW`, `MODERATE`, `HIGH`, `CRITICAL`, or `SECURITY` |
| `dry_run` | `false` |

Review the derived version. If a non-security urgency is wrong, rerun Prepare
before anyone edits the preparation PR.

<details>
<summary>Public security release</summary>

Use this only for already-public fixes:

1. Run Prepare with `urgency=SECURITY`.
2. Wait for its **Open release preparation PR** job to finish.
3. Run [Cut Release Notes (Advanced)][cut-release-notes-advanced] with the same
   version, `repo=valkey`, `urgency=SECURITY`, and `dry_run=false`. Supply
   `security_fixes` or enable `security_from_advisories`. For an RC or GA, use
   the same `stage`; for a patch, leave `stage` empty.
4. Review the regenerated PR and confirm that the security hold is cleared.

Do not mark a security-held draft ready manually.

</details>

### 2. Review and merge the preparation PR

Check:

- the notes range, omissions, and warnings;
- the dated `00-RELEASENOTES` section;
- the `src/version.h` change; and
- the contributor footer.

Correct every security hold through the public security release procedure
above. A reviewed non-security hold may instead be accepted by marking the PR
ready.

To change release-note wording, leave an inline comment on the line to change
in the current dated section. In an unresolved, current thread, the latest
human comment must come from an active
[`contributors`][team-contributors] member.

Rerunning Prepare or either Cut Release Notes workflow regenerates the PR and
may discard review-poller edits.

Merge the PR, then freeze `M.m` until the GitHub Release is published.

### 3. Approve publication

Approve the `release` environment. This creates the tag and GitHub Release. You can find the notification to approve the release in your github account. 

If there is no notification present, please run the [Refresh Release Progress][refresh-release] workflow to start [Publish Release][publish-release] for the merged commit. Wait for qualification to pass, then verify the tag, candidate SHA, release type, and latest-release choice.

### 4. Approve artifact publishing

The GitHub Release starts [Build Release][build-release] as
`Build Release <tag> (prod)`. Confirm the tag and that `process-inputs` passed,
then approve `release-publish`.

The approver is @mentioned once on each applicable downstream PR as its release
reviewer.

### 5. Finish

1. Merge the container PR and verify the exact public image.
2. Review and merge the linked documentation, website, Helm, and Bundle PRs
   that apply. Mark a Helm PR ready only after the exact image exists.
3. Verify the expected hashes, archives, packages, images, documentation,
   website, Bundle, and Try Valkey updates are live.
4. If Bundle times out waiting for images, rerun it after both the
   `${VERSION}-alpine` and `${VERSION}-trixie` tags exist.
5. Close the tracker.

RCs publish hashes, archives, and a container PR. GA and patch releases add
RPM/DEB packages and a website PR; Helm opens a PR only when `appVersion`
advances. GA opens a documentation PR, while a patch creates a documentation
tag. Try Valkey updates only for the newest stable release. Bundle applies to
Valkey 8.1 and later.

## Recovery

<details>
<summary>Common failures</summary>

- **Prepare fails:** check the error, team membership, `release_policy.yml`,
  the `M.m` branch, and existing tags. If you are not retrying, follow
  **Stop a release** and close the tracker.
- **Qualification fails without a candidate change:** fix the transient or
  external problem and rerun Publish for the same commit.
- **The candidate must change after preparation merged:** cancel publication,
  revert only the preparation merge result while preserving later source
  fixes, merge any other required fixes, then run Prepare again. Do not rerun
  Prepare before the revert.
- **Publish becomes stale:** [Refresh Release Progress][refresh-release]
  cancels it and starts a replacement; review and approve the new run.
- **Build Release becomes stale or does not start:** reject or cancel any stale
  run first. Then run [Trigger Build Release][trigger-build-release] with
  `version=<tag>` and `environment=prod`.
- **Production fails:** fix the earliest failed job and use
  **Re-run failed jobs**. If the fix changes `valkey-release-automation`,
  cancel the run and start a new one with Trigger Build Release; reruns use the
  original automation revision.

Whenever a run reaches a protected approval, the approver must be an eligible
human other than that run's triggering actor. Rerunning only downstream failed
jobs may not reach the approval again.

</details>

<details>
<summary>Stop a release</summary>

- **Before the tag exists:** close the tracker first, then cancel Prepare, both
  Cut Release Notes workflows, and Publish; reject any waiting approval and
  close the unmerged preparation PR. If preparation was merged, revert that
  merge result. Do not rerun Prepare unless resuming the release; it reopens the
  tracker.
- **Tag exists but the GitHub Release does not:** if `M.m` is still at the
  original candidate, rerun Publish with the branch and original lowercase
  40-character SHA. If the branch moved, stop and escalate; do not move the
  tag.
- **GitHub Release exists:** reject or cancel Build Release to stop additional
  writes. This cannot undo completed writes; fix forward and finish the
  release.

</details>

[prepare-release]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/release-prepare.yml
[cut-release-notes]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/release-notes-cut.yml
[cut-release-notes-advanced]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/release-notes-cut-advanced.yml
[refresh-release]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/release-progress.yml
[publish-release]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/release-publish.yml
[build-release]: https://github.com/valkey-io/valkey-release-automation/actions/workflows/build-release.yml
[trigger-build-release]: https://github.com/valkey-io/valkey/actions/workflows/trigger-build-release.yml
[team-committers]: https://github.com/orgs/valkey-io/teams/valkey-committers
[team-release]: https://github.com/orgs/valkey-io/teams/valkey-release
[team-contributors]: https://github.com/orgs/valkey-io/teams/contributors
[release-policy]: https://github.com/valkey-io/valkey-ci-agent/blob/main/release_policy.yml
[backport-registry]: https://github.com/valkey-io/valkey-ci-agent/blob/main/repos.yml
[backport-sweep]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/backport-sweep.yml
[backport-mark-done]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/backport-mark-done-poll.yml
[manual-backport]: https://github.com/valkey-io/valkey-ci-agent/actions/workflows/manual-backport.yml
