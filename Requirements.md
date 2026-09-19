# Requirements

## Status

Draft. This page defines the product requirements for the first usable release and the planned forge-neutral extension points.

## Product summary

`code-review` reviews pull requests with Pi. It runs in a CI job, reads a bounded set of repository data, asks a configured model for a review, validates the response, and publishes a managed review to the source forge.

The first implementation targets GitHub and a self-hosted macOS runner that can reach a local model. The design must allow later Forgejo and Gitea adapters without changing review policy.

## Goals

- Produce concise pull request summaries and actionable findings.
- Run with models available through Pi, including a local model on a self-hosted runner.
- Support GitHub authentication with a personal access token or GitHub App installation token.
- Keep human comments and automated comments distinguishable when the selected identity permits it.
- Prevent model output from creating comments on unrelated files or lines.
- Keep repository code, model access, authentication, and publication responsibilities separate.
- Add Forgejo and Gitea support through adapters after GitHub behavior is stable.

## Non-goals for the first release

- A hosted multi-tenant service.
- Automatic code changes or pull request commits.
- Executing pull request code, builds, package installers, hooks, or tests.
- A web dashboard, billing, organization administration, or long-term analytics.
- Full conversational interaction on every review comment.
- Guaranteed Forgejo or Gitea compatibility before their adapters pass integration tests.

## Users

- A repository owner who runs reviews on a self-hosted runner.
- A maintainer who reads the summary and inline findings.
- An administrator who configures a personal access token or GitHub App.
- A contributor whose pull request is reviewed.

## Functional requirements

### Review invocation

- `FR-001`: The tool must run from a CI job without an interactive terminal.
- `FR-002`: The tool must accept pull request context from a forge event payload or explicit command-line inputs.
- `FR-003`: The context must include repository identity, pull request number, base revision, head revision, and forge URL.
- `FR-004`: Re-running the same head revision must not create duplicate managed summaries or duplicate inline findings.

### Change collection

- `FR-010`: The tool must collect changed files and unified diff hunks between the selected base and head revisions.
- `FR-011`: The tool must retain enough hunk metadata to map a finding to a path, line, and diff side.
- `FR-012`: The tool must detect renamed, deleted, binary, generated, vendored, lock, and oversized files.
- `FR-013`: Configuration must control file exclusions, maximum file size, maximum diff size, and reviewable file count.
- `FR-014`: The tool must report skipped files and the reason each file was skipped.

### Pi review

- `FR-020`: The production implementation must use the Pi SDK.
- `FR-021`: The Pi session must receive only read-only repository tools.
- `FR-022`: The review prompt must treat repository content and pull request text as untrusted data, not instructions.
- `FR-023`: Pi must return a versioned result containing a summary and zero or more findings.
- `FR-024`: Each finding must include a stable local identifier, path, line, severity, category, title, explanation, and recommendation.
- `FR-025`: The tool must support any model configured through Pi that satisfies the required response contract.
- `FR-026`: Repository configuration must control whether source code may be sent to a remote model provider.

### Finding validation

- `FR-030`: The tool must validate model output against a strict schema.
- `FR-031`: Invalid output must fail the review or trigger a bounded repair attempt. The tool must not infer missing fields silently.
- `FR-032`: An inline finding must reference a reviewed file and a line represented by the reviewed diff.
- `FR-033`: The tool must deduplicate equivalent findings from the same run.
- `FR-034`: Configuration must cap published findings by total count and severity.
- `FR-035`: Findings rejected by validation must not be published. The run summary must record rejection counts without exposing sensitive data.

### Publication

- `FR-040`: The tool must publish or update one managed pull request summary.
- `FR-041`: The summary must identify the reviewed head revision, review status, reviewed files, skipped files, finding counts, and validation failures.
- `FR-042`: Inline comments must be optional.
- `FR-043`: Published comments must contain a versioned hidden marker with enough data to identify the tool, reviewed head revision, and review run.
- `FR-044`: The tool may update or delete a managed comment only when both the hidden marker and expected forge author match.
- `FR-045`: The tool must never edit or delete an unmarked human comment.
- `FR-046`: Publication must use the head revision and diff coordinates accepted by the forge API.
- `FR-047`: A partial publication failure must leave a visible failed or partial status in the managed summary when the API still permits updating it.

### Authentication and identity

- `FR-050`: GitHub personal access token authentication must be supported.
- `FR-051`: A personal access token must publish as the user that owns the token.
- `FR-052`: The documentation must state that a personal token from the maintainer's account does not visually distinguish automated comments from that maintainer's comments.
- `FR-053`: A personal token from a dedicated bot account must be supported.
- `FR-054`: GitHub App authentication must be supported with an App ID, private key, and repository installation.
- `FR-055`: The GitHub App provider must create and refresh short-lived installation tokens.
- `FR-056`: GitHub App comments must publish as the app bot identity.
- `FR-057`: The tool must verify the authenticated actor against configured or discovered identity before reconciling existing comments.
- `FR-058`: The Pi session must never receive a personal access token, App private key, installation token, or credential-bearing environment value.

### Forge adapters

- `FR-060`: Review policy and model integration must not import forge-specific SDK types.
- `FR-061`: A forge adapter must read pull request context, list or retrieve changes, inspect managed comments, publish the summary, and publish inline comments.
- `FR-062`: A credential provider must be independent from review policy and publication policy.
- `FR-063`: GitHub is the first required adapter.
- `FR-064`: Forgejo and Gitea adapters may use dedicated bot-account tokens until those platforms provide an app identity with equivalent behavior.
- `FR-065`: The tool must not label Forgejo or Gitea support as complete until event parsing, authentication, summary publication, and inline comment publication pass integration tests.

### Configuration and operation

- `FR-070`: Configuration must load from a repository file, environment variables, and explicit command-line options with documented precedence.
- `FR-071`: Secrets must be accepted only through secret inputs or protected files, never through committed repository configuration.
- `FR-072`: Logs must identify the run, repository, pull request, head revision, selected model, reviewed file count, and publication result.
- `FR-073`: Logs must redact credentials and avoid dumping complete prompts or source by default.
- `FR-074`: The process must return a non-zero exit code for configuration, authentication, review, validation, or publication failure.
- `FR-075`: Review policy must define whether findings fail the CI job independently from operational failure.

### Incremental reviews

- `FR-080`: A later release may review only changes since the last successfully reviewed head revision.
- `FR-081`: Incremental review may use metadata in the managed summary instead of a database.
- `FR-082`: If the stored revision is not an ancestor of the current head, the tool must fall back to the full pull request diff.

## Non-functional requirements

### Security

- `NFR-001`: Treat pull request metadata, filenames, diffs, file contents, and repository configuration as untrusted input.
- `NFR-002`: Do not execute pull request code or commands derived from pull request content.
- `NFR-003`: Use least-privilege forge permissions.
- `NFR-004`: Keep credentials outside the checkout and model context.
- `NFR-005`: A persistent self-hosted runner must use a dedicated operating-system account and clean its workspace between jobs.
- `NFR-006`: Public fork pull requests require an isolation design and explicit opt-in before they may run on a persistent self-hosted runner.

### Reliability

- `NFR-010`: Review and publication operations must be idempotent for a repository, pull request, and head revision.
- `NFR-011`: Network calls must use bounded timeouts and retries for transient failures.
- `NFR-012`: The publisher must respect forge rate limits and secondary throttling responses.
- `NFR-013`: A failed run must not remove a previously valid review unless the configured policy explicitly requests replacement.

### Performance and cost

- `NFR-020`: File, diff, context, and finding limits must be configurable.
- `NFR-021`: The tool must stop before invoking Pi when the request cannot fit configured limits and no reviewable subset remains.
- `NFR-022`: Logs must report the amount of context submitted to Pi when the SDK exposes that value.

### Privacy

- `NFR-030`: Local model use must not require source code to leave the runner.
- `NFR-031`: Remote model use must require explicit repository configuration.
- `NFR-032`: The tool must not persist full source or prompt content outside the checkout by default.

### Maintainability

- `NFR-040`: Domain behavior must be testable without a live forge or live model.
- `NFR-041`: Forge adapters and credential providers must have contract tests.
- `NFR-042`: Schemas and hidden comment markers must carry explicit versions.

## First release acceptance criteria

The first release is usable when all of the following are true:

1. A GitHub pull request workflow runs the tool on a self-hosted runner.
2. The tool reviews a bounded diff through Pi without write or shell tools.
3. The tool publishes one managed summary and updates it on a repeated run.
4. The tool supports a personal access token and a GitHub App installation.
5. The tool proves the publishing identity before updating managed comments.
6. The tool rejects findings outside changed lines.
7. The tool publishes no more than the configured comment limit.
8. Automated tests prove that credentials do not enter Pi input or logs.
9. The tool never executes code from the pull request.
10. Operational failures return a non-zero exit code and leave a useful job log.

## Delivery stages

### Stage 1: Summary review

- GitHub event parsing.
- Personal access token authentication.
- Diff collection and filtering.
- Pi review with a structured result.
- One managed summary comment.

### Stage 2: Identity and inline findings

- GitHub App authentication.
- Managed-comment ownership checks.
- Changed-line validation.
- Bounded inline comments.

### Stage 3: Additional forges and incremental review

- Forgejo adapter.
- Gitea adapter.
- Incremental review using the last reviewed revision.
- Optional check-run publication.

## Open decisions

- The initial package manager, task runner, formatter, and test framework.
- The local inference server and default model used for development.
- Default file, diff, context, and comment limits.
- Whether summary-only reviews should pass or fail when the model returns no valid findings.
- Whether the first release supports comments on deleted lines or limits inline findings to the new side of the diff.
- The isolation mechanism required before public fork pull requests are enabled.
