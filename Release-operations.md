# Release operations

## Status

Implemented by issues [#39](https://github.com/dragoscirjan/code-review/issues/39), [#40](https://github.com/dragoscirjan/code-review/issues/40), and [#57](https://github.com/dragoscirjan/code-review/issues/57). The first stable release is `v1.0.0`.

This page is the operator runbook for `.github/workflows/release.yml`.

## Supported action references

Consumers should use the moving major compatibility tag:

```yaml
- uses: dragoscirjan/code-review@v1
```

Consumers that require an immutable release should pin the full stable version:

```yaml
- uses: dragoscirjan/code-review@v1.0.0
```

Only canonical `vMAJOR.MINOR.PATCH` and `vMAJOR` tags are supported release channels. Branches such as `main`, pull request refs, abbreviated tags, prerelease tags, and arbitrary commit references are not supported channels.

## Release invariants

- A full `vMAJOR.MINOR.PATCH` tag is immutable and points directly to one commit.
- The matching `vMAJOR` alias points directly to the newest validated stable release in that major line.
- The GitHub Release is published and stable; drafts and prereleases do not establish release history.
- Immediately before its first mutation, the publisher revalidates that the captured target is the exact current `main` SHA.
- Once mutation starts, that invocation remains bound to the captured version and target and may complete if `main` advances concurrently.
- The immutable tag and moving major alias are pushed atomically with explicit leases.
- Same-revision reruns are idempotent.
- Only the uniquely expected orphan immutable tag may be recovered after a partial write.
- A later dispatch or failed-job rerun never publishes the captured target after `main` advances.
- Tags and Releases are never created, moved, deleted, or repaired manually.

## Trust boundaries

The workflow has empty top-level permissions. Preflight receives `contents: read`, checks out the exact dispatched `main` revision, installs the locked development dependencies, runs the complete validation task, rebuilds committed bundles, and proves `dist/` is clean. It derives an exact version but performs no write.

The publisher is serialized and gated by the protected `release` environment. It receives only `contents: write`, sparsely checks out `dist/action-release.js` at the validated SHA, and runs that reviewed bundle directly. It does not run npm, mise, repository hooks, source TypeScript, pull request code, or arbitrary configuration. It checks current `main` again before any write. After the first write, verification intentionally uses the captured target so an unrelated concurrent `main` advance cannot strand that authorized in-flight release.

The publisher uses isolated temporary bare repositories, fixed Git argument arrays, disabled inherited Git configuration and hooks, strict direct-commit ref checks, bounded subprocess output and deadlines, atomic pushes, and explicit leases for `main`, the immutable version tag, and the moving major alias. GitHub API requests use fixed hosts, bounded normalized responses, timeouts, redirect rejection, and suppressed error bodies. The token is scoped only to publication and is never placed in command arguments.

## One-time repository setup

Complete this before dispatching a release:

1. Under **Settings → Environments**, create `release` explicitly.
2. Add required reviewers, limit deployment branches to `main`, and choose the administrator-bypass policy deliberately. If the environment does not exist, GitHub can auto-create it without protection when the workflow first references it.
3. Under **Settings → Rules → Rulesets**, protect the `v*` tag namespace. Block deletion and unreviewed updates to immutable full-version tags.
4. Permit only the trusted release publisher to create full-version tags and advance `vMAJOR`. Ensure the rules do not accidentally make the intended major-alias update impossible.
5. Confirm the `main` branch ruleset and required CI/review checks are active.
6. Confirm `.github/workflows/release.yml` on `main` has no dispatch inputs and that its action pins are immutable full SHAs.

Repository rules and environment policy are external configuration. A green repository test suite does not prove they are configured.

## Version derivation

Operators do not select `patch`, `minor`, `major`, or a full version. Preflight starts from the highest validated published stable release and inspects non-merge commits through the exact current `main` revision.

| Commit history                                           | Selected increment |
| -------------------------------------------------------- | ------------------ |
| `type!:` or `type(scope)!:`                              | Major              |
| Trailing `BREAKING CHANGE:` or `BREAKING-CHANGE:` footer | Major              |
| Any `feat` commit, without a breaking change             | Minor              |
| All other valid Conventional Commits                     | Patch              |
| A commit whose subject is not a Conventional Commit      | No increment (patch floor) |
| No existing stable release                               | Exactly `v1.0.0`   |

Non-conventional commit subjects — for example quick administrative workflow edits merged through the forge UI — contribute no increment through their subject. Breaking change signals are honored regardless of the subject: a valid trailing `BREAKING CHANGE:` footer still selects Major, and an uninterpretable footer (control characters, empty value) fails closed, so an intended major bump is never silently downgraded. The plan records the non-conventional count as `nonConventionalCommits`, which the operator reviews before dispatching the publish job.

Only contiguous trailing footer paragraphs are interpreted as footers. A marker shown as ordinary body text does not create a major release; later sign-off or co-author trailer paragraphs do not hide a valid breaking footer. Merge commits are excluded, while their non-merge branch commits remain in the range.

Malformed, empty, excessive, oversized, non-ancestor, orphaned, inconsistent, or ambiguous history fails closed.

## Dispatch runbook

### 1. Confirm readiness

- All intended changes are merged into `main`.
- Required checks on current `main` are green.
- The release environment and tag rules are configured.
- No unexpected semantic tags or draft/prerelease GitHub Releases exist.
- The operator understands the increment implied by commits since the latest release.

A read-only local plan may be run from a trusted clean checkout built from current `main`:

```bash
node dist/action-release.js plan \
  --repository dragoscirjan/code-review \
  --expected-main-sha "$(git rev-parse HEAD)"
```

Do not supply a version or bump to normal preflight.

### 2. Dispatch

In GitHub, open **Actions → Release versioned action → Run workflow**, select `main`, and run it. There are no inputs.

CLI equivalent:

```bash
gh workflow run release.yml --repo dragoscirjan/code-review --ref main
```

Record the run ID:

```bash
gh run list --repo dragoscirjan/code-review \
  --workflow release.yml --limit 5
```

### 3. Review preflight

Preflight must:

- validate the dispatched SHA is still current `main`;
- pass `mise run validate`;
- prove generated bundles are committed and clean;
- print a plan containing the canonical version, exact target SHA, and intended writes.

Do not approve publication if the selected version or target is unexpected.

### 4. Approve publication

Approve the `release` environment deployment using the repository's required-reviewer process. Do not bypass the environment because preflight is green.

### 5. Monitor completion

```bash
gh run watch RUN_ID --repo dragoscirjan/code-review --exit-status
```

The publisher may create the immutable tag, advance `vMAJOR`, create the GitHub Release, and then verify the complete remote state. Writes can succeed before a later verification reports a failure, so never assume failure means no mutation occurred.

### 6. Verify remote state

Use the version from preflight:

```bash
git ls-remote https://github.com/dragoscirjan/code-review.git \
  refs/tags/v1 refs/tags/v1.0.0

gh release view v1.0.0 --repo dragoscirjan/code-review \
  --json tagName,isDraft,isPrerelease,publishedAt,targetCommitish,url
```

The immutable full-version tag must always point directly to the validated `main` commit. The GitHub Release must be published, stable, and associated with that tag. Immediately after publication, `vMAJOR` must point to the same commit; if a later same-major release has since shipped, it must instead point to that latest validated stable release.

## Failure and retry procedure

1. Record the run ID, selected version, validated SHA, and exact fixed error message.
2. Inspect the immutable tag, major alias, and GitHub Release before retrying or changing anything.
3. Confirm `main` still equals the validated SHA.
4. If the remote state is absent or is the uniquely expected partial state, rerun failed jobs:

   ```bash
   gh run rerun RUN_ID --repo dragoscirjan/code-review --failed
   ```

5. Verify the completed state again.

GitHub API visibility may lag after successful tag or Release writes. The first `v1.0.0` publication created both tags and the stable Release, but immediate final verification temporarily reported `final remote state is incomplete`; an idempotent failed-job rerun against unchanged `main` succeeded. This is the expected recovery path. Do not manually recreate the Release or force a tag.

Stop and investigate instead of retrying when:

- `main` advanced;
- any release ref targets another commit;
- an unexpected orphan, draft, prerelease, or higher version exists;
- the run was dispatched from a non-`main` ref;
- the environment or tag rules were bypassed or changed;
- the failure cannot be reconciled with one uniquely expected partial state.

## Rollback limitations

There is no destructive rollback for a published stable action release. Do not delete or move `vMAJOR.MINOR.PATCH`, retarget its GitHub Release, or move `vMAJOR` backward. Merge a reviewed fix and publish a new version. Consumers that need a fixed artifact should use the immutable full-version tag; consumers on `vMAJOR` receive the newest validated stable release in that major line.

If a release may have exposed credentials or shipped a security defect, follow the repository's incident process, rotate affected credentials, publish a fix-forward release, and communicate the affected immutable versions. Immutability preserves provenance and auditability.

## Operator checklist

- [ ] Current `main` is the intended release target.
- [ ] Required checks are green.
- [ ] `release` environment protection is active.
- [ ] Tag rules and publisher authorization are active.
- [ ] Dispatch uses `main` and has no inputs.
- [ ] Preflight version and SHA are expected.
- [ ] Environment approval followed the required-reviewer process.
- [ ] Workflow completed successfully, or a failed run was reconciled before retry.
- [ ] Immutable tag and GitHub Release target the released SHA; the major alias targets the latest stable release in that major line.
- [ ] Run URL, version, and target SHA are recorded in the release issue.
