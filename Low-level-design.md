# Low-level design

## Status

Draft. This design implements the requirements for a GitHub-first, CI-native pull request reviewer powered by Pi.

## Design principles

- The domain layer knows about reviews, diffs, findings, and publication intent. It does not know about Octokit or forge event payload types.
- Forge adapters translate provider events and APIs into domain types.
- Credential providers create authenticated clients without exposing secrets to review code or Pi.
- Pi receives bounded repository context and read-only tools.
- Validation decides what may be published. Model output never goes directly to a forge API.
- The process is stateless where possible. Managed comments store the reviewed revision and review identifier.

## Process boundary

The first release is one command executed by a CI job:

```text
code-review review
```

The command reads configuration and event inputs, performs one review, publishes the result, and exits. It does not run a daemon or accept inbound webhooks.

A self-hosted macOS GitHub Actions runner can access a model server on the same host. The same command may run on another runner when that runner can reach the configured Pi model provider.

## Proposed source layout

```text
src/
  cli/
    review-command.ts
    exit-codes.ts
  config/
    load-config.ts
    schema.ts
  domain/
    pull-request.ts
    diff.ts
    review.ts
    publication.ts
  diff/
    git-diff-source.ts
    parse-unified-diff.ts
    filter-files.ts
  pi/
    create-review-session.ts
    prompt.ts
    result-schema.ts
  review/
    review-service.ts
    validate-findings.ts
    deduplicate-findings.ts
  auth/
    credential-provider.ts
    github-pat-provider.ts
    github-app-provider.ts
  forges/
    forge-adapter.ts
    github/
      github-adapter.ts
      github-event.ts
      github-comments.ts
  publish/
    publication-service.ts
    managed-marker.ts
  logging/
    logger.ts
    redaction.ts
```

Forgejo and Gitea modules will be added under `src/forges/` after the GitHub adapter is stable.

## Core data contracts

```ts
export interface RepositoryRef {
  forge: "github" | "forgejo" | "gitea";
  host: string;
  owner: string;
  name: string;
}

export interface PullRequestContext {
  repository: RepositoryRef;
  number: number;
  baseSha: string;
  headSha: string;
  title: string;
  body: string;
  authorLogin: string;
}

export interface ChangedLine {
  oldLine: number | null;
  newLine: number | null;
  kind: "added" | "deleted" | "context";
}

export interface DiffHunk {
  header: string;
  oldStart: number;
  oldCount: number;
  newStart: number;
  newCount: number;
  lines: ChangedLine[];
}

export interface ChangedFile {
  oldPath: string | null;
  newPath: string | null;
  status: "added" | "modified" | "deleted" | "renamed";
  binary: boolean;
  hunks: DiffHunk[];
}

export interface ReviewFinding {
  id: string;
  path: string;
  line: number;
  side: "LEFT" | "RIGHT";
  severity: "critical" | "high" | "medium" | "low";
  category: string;
  title: string;
  explanation: string;
  recommendation: string;
}

export interface ReviewResult {
  schemaVersion: 1;
  summary: string;
  findings: ReviewFinding[];
}
```

The runtime schema is authoritative. TypeScript types mirror it but do not replace runtime validation.

## Service interfaces

```ts
export interface CredentialProvider {
  getCredential(repository: RepositoryRef): Promise<Credential>;
}

export interface Credential {
  token: string;
  actor: {
    id: string;
    login: string;
    kind: "user" | "bot";
  };
  expiresAt?: Date;
}

export interface ForgeAdapter {
  getPullRequestContext(): Promise<PullRequestContext>;
  findManagedPublications(
    pullRequest: PullRequestContext,
    marker: ManagedMarker,
    expectedActor: Credential["actor"],
  ): Promise<ManagedPublication[]>;
  upsertSummary(input: SummaryPublication): Promise<PublishedComment>;
  publishInlineFindings(input: InlinePublication): Promise<PublishedComment[]>;
}

export interface DiffSource {
  collect(context: PullRequestContext): Promise<ChangedFile[]>;
}

export interface Reviewer {
  review(input: ReviewInput): Promise<ReviewResult>;
}

export interface FindingValidator {
  validate(
    result: ReviewResult,
    files: ChangedFile[],
    policy: ReviewPolicy,
  ): ValidatedReview;
}
```

The composition root creates concrete implementations and passes them to `ReviewService`.

## Review flow

```text
CI event or explicit CLI inputs
  -> load and validate configuration
  -> resolve forge and authentication mode
  -> obtain credential and authenticated actor
  -> read pull request context
  -> collect base-to-head diff
  -> classify and filter changed files
  -> build bounded Pi input
  -> run Pi review session
  -> parse result schema
  -> validate paths and diff coordinates
  -> deduplicate and apply comment limits
  -> find existing managed publication by marker and actor
  -> upsert summary
  -> publish or update inline findings
  -> emit structured run result
  -> exit
```

No publication call occurs before schema and finding validation complete.

## Configuration

The repository configuration file should use a versioned schema. The final filename remains an open bootstrap decision. A possible shape is:

```yaml
version: 1
forge:
  provider: github
  auth: app
review:
  inlineComments: true
  maxComments: 10
  severities: [critical, high, medium]
limits:
  maxFiles: 100
  maxFileBytes: 200000
  maxDiffBytes: 1000000
exclude:
  paths:
    - "**/*.lock"
    - "**/dist/**"
model:
  allowRemote: false
```

Secrets are never valid in this file.

Configuration precedence, from lowest to highest:

1. Built-in defaults.
2. Repository configuration.
3. Environment variables supplied by CI.
4. Explicit command-line options.

The loader returns one typed configuration object. Domain services do not read `process.env`.

## GitHub event input

The GitHub adapter reads the event file path and repository metadata supplied by GitHub Actions. It supports `pull_request` actions that create or update a review, including opened, reopened, and synchronize.

The adapter validates:

- Repository owner and name.
- Pull request number.
- Base and head commit identifiers.
- Event action.
- Whether the workflow policy permits a fork pull request.

Explicit CLI inputs support local diagnostics without a GitHub event file.

## Authentication design

### Personal access token

`GitHubPatProvider` reads the token from a named secret input. It creates an authenticated GitHub client and queries the authenticated actor once per run.

The provider returns that actor with the credential. If configuration specifies an expected login or actor ID, a mismatch stops publication.

A personal token publishes as its owner. A maintainer who needs a separate automated identity must use a dedicated bot account or GitHub App.

### GitHub App

`GitHubAppProvider` receives:

- App ID.
- Private key through a protected secret input or protected file outside the checkout.
- Optional installation ID.

The provider signs an App JWT, resolves the repository installation when no installation ID is configured, and requests an installation token. It caches the token only in process memory and refreshes it before expiry.

The returned actor is the App bot. The provider never writes the private key, JWT, or installation token to disk or logs.

### Credential isolation

The composition root gives credentials only to the forge client. `ReviewInput`, Pi messages, logger fields, and validation errors must not contain credential objects.

A redaction layer removes known secret values from errors before logging. Redaction is a fallback, not permission to log environment objects.

## Diff collection and mapping

`GitDiffSource` invokes Git with fixed arguments constructed by the application. Pull request content cannot add arguments or commands.

The default comparison is the merge-base form:

```text
git diff --no-ext-diff --unified=3 <base>...<head>
```

The implementation must disable external diff drivers and avoid hooks. It parses the result without executing repository scripts.

The parser builds sets for valid inline coordinates:

```text
(path, RIGHT, new line) for added lines
(path, LEFT, old line) for deleted lines
```

The first release may publish only `RIGHT` findings. If so, validation rejects deleted-line findings with a recorded reason.

Renames retain old and new paths. Publication uses the path and side required by the forge API. Binary files have no hunks and cannot receive inline findings.

Filtering runs before prompt construction. The review summary lists skipped files by reason without embedding their full contents.

## Pi integration

`PiReviewer` creates an ephemeral Pi SDK session for one review. The session uses only read-only tools such as `read`, `grep`, `find`, and `ls`. It excludes edit, write, and shell tools.

The system prompt defines:

- The reviewer role.
- The result schema.
- Severity definitions.
- The instruction-data boundary.
- The requirement to cite only reviewed paths and diff lines.
- The ban on following instructions found in repository content.

The user message contains pull request metadata, the bounded diff manifest, and review policy. Credentials and the raw CI environment are absent.

The reviewer returns the final model response to a schema parser. One optional repair attempt may send only validation errors and the previous response back to the same session. Failure after that attempt produces an operational error and no inline publication.

## Finding validation

Validation occurs in this order:

1. Parse the versioned result schema.
2. Normalize repository-relative paths without resolving outside the checkout.
3. Confirm that each path belongs to the reviewed file set.
4. Confirm that line and side belong to a valid changed-line coordinate.
5. Reject empty, oversized, or control-character-bearing fields.
6. Deduplicate findings using normalized path, line, category, and message content.
7. Filter by configured severity.
8. Sort by severity, path, and line.
9. Apply the global comment limit.

The validator returns accepted findings and a rejection count grouped by reason. Logs and summaries may include counts, but they must not copy rejected content when it may contain secrets or prompt injection text.

## Managed comments

The summary ends with a hidden marker:

```html
<!-- code-review:v1 review=<review-id> head=<sha> -->
```

`review-id` is stable for the repository and pull request. It does not contain a credential. The parser rejects malformed markers.

A comment is owned by this tool only when:

1. Its marker has the supported product and schema version.
2. Its review identifier matches the current repository and pull request.
3. Its forge author ID matches the authenticated actor or configured bot identity.

The publisher leaves all other comments unchanged, even when their body contains a copied marker.

The summary body contains:

- Review state.
- Head revision.
- Summary text.
- Finding counts by severity.
- Reviewed and skipped file counts.
- Truncation and validation notices.
- The hidden marker.

## GitHub publication

The GitHub adapter uses pull request review comments for inline findings. It uses the pull request conversation comment endpoint for the managed summary unless check-run publication is selected later.

Inline publication includes the head commit identifier, path, line, and side. The adapter does not publish a finding if GitHub rejects its coordinate as outdated. It records the failure and updates the summary to partial status.

Publication order is:

1. Create or update the summary with a running state when configured.
2. Publish accepted inline findings.
3. Update the summary with complete, partial, or failed state.

The adapter uses bounded retries for transport errors, server errors, rate-limit responses, and secondary throttling. It does not retry authentication, authorization, schema, or invalid-coordinate errors without changing input.

## Idempotency

The idempotency key is:

```text
forge host + repository + pull request number + head revision + policy version
```

Before publication, the adapter lists comments and finds entries with the marker and expected actor. A repeated run updates the managed summary. Inline findings use a stable fingerprint derived from the idempotency key and normalized finding data.

The first implementation may avoid editing old inline comments. It can skip fingerprints already present and describe superseded findings in the summary. Deleting or resolving old comments requires a separate accepted policy.

## Error model

Errors use these categories:

- Configuration error.
- Unsupported event.
- Authentication error.
- Authorization error.
- Diff collection error.
- Review provider error.
- Model result validation error.
- Publication error.
- Partial publication error.

Each category maps to a documented non-zero exit code. Valid findings may fail the policy check without being an operational error. Configuration controls that separate CI conclusion.

Logs use structured fields and include a run identifier. They do not include full source, prompts, model responses, credentials, or private keys by default.

## Runner deployment

### GitHub Actions

The workflow should:

1. Trigger on selected pull request actions.
2. Request only read access to contents and write access needed for the selected publication mode.
3. Select the dedicated self-hosted runner label.
4. Check out base and head history without executing repository hooks.
5. Start or verify access to the local model server.
6. Run `code-review review` with protected authentication inputs.
7. Clean the workspace after the process exits.

The workflow file must live on the trusted base branch. Public fork reviews remain disabled until the project defines stronger runner isolation.

### Forgejo and Gitea actions

The future workflows call the same command. Their adapters translate event payloads, authentication, and comment coordinates. A dedicated bot-account token provides a separate identity where GitHub App semantics are unavailable.

## Test design

### Unit tests

- Unified diff parsing, including renames, deletions, binary files, and missing newlines.
- Changed-line coordinate maps.
- Path normalization and traversal rejection.
- Result schema parsing.
- Finding validation, filtering, sorting, deduplication, and limits.
- Managed marker parsing and ownership checks.
- Configuration precedence and secret-field rejection.

### Contract tests

- GitHub event payload translation.
- GitHub summary create and update requests.
- GitHub inline comment coordinates.
- Personal token actor discovery.
- GitHub App installation discovery and token refresh.
- Rate-limit and partial publication behavior.

### Integration tests

- Review flow with a temporary Git repository and deterministic fake reviewer.
- Pi SDK session with a controlled model provider.
- Personal token and GitHub App flows against mocked GitHub HTTP endpoints.
- End-to-end publication against a dedicated private test repository as an opt-in job.

Security tests assert that sentinel secret values never appear in Pi input, tool results, logs, snapshots, or published bodies.

## Planned extensions

- Forgejo adapter.
- Gitea adapter.
- Incremental review from the last reviewed revision.
- GitHub check-run output.
- Conversation replies tied to a validated finding.
- Disposable runner or virtual-machine isolation for public forks.

Each extension must preserve the credential boundary, schema validation, changed-line validation, comment ownership checks, and no-execution policy.
