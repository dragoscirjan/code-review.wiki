# Low-level design

## Status

Draft. This design covers a GitHub Action that reviews pull requests through Pi or OpenCode. The selected backend may use a free local model or a model available through OpenRouter.

## Design principles

- The GitHub Action is the main product entry point.
- The domain layer knows about reviews, diffs, findings, and publication intent. It does not know about action runtimes, Octokit, or forge event payload types.
- Forge adapters translate provider events and APIs into domain types.
- Pi and OpenCode implement one review-backend interface.
- Credential providers create authenticated clients without exposing forge secrets to review code or model context.
- Each backend receives bounded repository context and read-only permissions.
- Validation decides what may be published. Model output never goes directly to a forge API.
- The process is stateless where possible. Managed comments store the reviewed revision and review identifier.

## Process boundary

The first release is a JavaScript GitHub Action declared in `action.yml`. The action loads its inputs, runs one review, publishes the result, and exits. It does not run a daemon or accept inbound webhooks.

The action calls a shared application service. A small diagnostic command may call the same service during local development, but the command is not the primary distribution.

A self-hosted macOS runner can access a free model server on the same host. The action may use OpenRouter when the workflow supplies an OpenRouter key and permits remote source processing.

## Proposed source layout

```text
action.yml
src/
  action/
    main.ts
    inputs.ts
    outputs.ts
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
  backends/
    review-backend.ts
    prompt-builder.ts
    result-schema.ts
    pi/
      pi-backend.ts
    opencode/
      opencode-backend.ts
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
    forgejo/
    gitea/
  publish/
    publication-service.ts
    managed-marker.ts
  logging/
    logger.ts
    redaction.ts
```

The project adds Forgejo and Gitea adapters after GitHub behavior is stable. It may package thin forge-specific action wrappers when their runners cannot execute the GitHub Action unchanged.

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

export interface ReviewBackend {
  readonly name: "pi" | "opencode";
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
GitHub Action event and action inputs
  -> load and validate configuration
  -> resolve forge, authentication mode, backend, and model
  -> obtain credential and authenticated actor
  -> read pull request context
  -> collect base-to-head diff
  -> classify and filter changed files
  -> combine fixed rules with the custom prompt
  -> build bounded backend input
  -> run the selected Pi or OpenCode backend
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
backend:
  name: pi
  model: local/qwen-coder
  allowRemote: false
review:
  prompt: "Focus on correctness, security, and missing tests."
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
```

Secrets are never valid in this file.

Configuration precedence, from lowest to highest:

1. Built-in defaults.
2. Repository configuration.
3. Environment variables supplied by CI.
4. GitHub Action inputs.
5. Explicit command-line options used for diagnostics.

`action.yml` documents at least these inputs:

- `backend`, with `pi` and `opencode` as valid values.
- `model`, using the identifier accepted by the selected backend.
- `prompt`, containing optional multiline review guidance.
- Authentication inputs for a personal access token or GitHub App.
- Publication controls such as inline comments and comment limits.

The loader returns one typed configuration object. Domain services do not read `process.env` or action inputs directly.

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

The composition root gives forge credentials only to the forge client. It gives model-provider credentials only to the selected backend. `ReviewInput`, backend messages, logger fields, and validation errors must not contain credential objects or values.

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

## Review backend integration

### Shared prompt construction

`PromptBuilder` creates the backend input in this order:

1. Fixed security, permission, and output-schema rules.
2. Default review criteria.
3. The optional `prompt` action input.
4. Pull request metadata and the bounded diff as untrusted data.

The custom prompt may change review focus, severity guidance, or requested checks. It cannot enable write tools, allow code execution, expose secrets, change publication ownership, or remove schema validation. The prompt contains no forge credentials, model keys, or raw CI environment.

### Pi

`PiBackend` creates an ephemeral Pi SDK session for one review. The session uses only read-only tools such as `read`, `grep`, `find`, and `ls`. It excludes edit, write, and shell tools. The backend selects the configured free local or OpenRouter model through Pi's model configuration.

### OpenCode

`OpenCodeBackend` starts a non-interactive `opencode run` process with JSON output and the selected `provider/model` identifier. It passes arguments as an array rather than building a shell command. OpenCode permissions deny edits and shell execution. The backend does not use auto-approval flags.

Each backend returns the final model response to the same schema parser. One optional repair attempt may send only validation errors and the previous response back to that backend. Failure after the repair attempt produces an operational error and no inline publication.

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

The repository publishes a versioned GitHub Action. A workflow should:

1. Trigger on selected pull request actions.
2. Request only read access to contents and write access needed for the selected publication mode.
3. Select the dedicated self-hosted runner label.
4. Check out base and head history without executing repository hooks.
5. Start or verify access to the free local model server, or provide an OpenRouter key through secrets.
6. Invoke the action with `backend`, `model`, `prompt`, authentication, and publication inputs.
7. Clean the workspace after the action exits.

Example:

```yaml
- uses: dragoscirjan/code-review@v1
  with:
    backend: opencode
    model: openrouter/example-model
    prompt: |
      Focus on correctness, security, and missing tests.
  env:
    OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
```

The workflow file must live on the trusted base branch. Public fork reviews remain disabled until the project defines stronger runner isolation.

### Forgejo and Gitea actions

The project first tests whether each runner can execute the published JavaScript action. If it can, the action selects the matching forge adapter from the event environment. If it cannot, the project publishes a thin wrapper for that forge. The wrapper loads forge-specific inputs and calls the same application service.

Forgejo and Gitea adapters translate event payloads, authentication, and comment coordinates. A dedicated bot-account token provides a separate identity where GitHub App semantics are unavailable.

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
- Pi SDK and OpenCode non-interactive runs with controlled model responses.
- Action input parsing for backend, model, prompt, authentication, and publication settings.
- Personal token and GitHub App flows against mocked GitHub HTTP endpoints.
- End-to-end publication against a dedicated private test repository as an opt-in job.

Security tests assert that sentinel forge secrets never appear in backend input, tool results, logs, snapshots, or published bodies. They also assert that model-provider secrets never appear in prompts, logs, snapshots, or published bodies.

## Planned extensions

- Forgejo adapter and action compatibility test.
- Gitea adapter and action compatibility test.
- Thin forge-specific action wrappers where compatibility tests fail.
- Incremental review from the last reviewed revision.
- GitHub check-run output.
- Conversation replies tied to a validated finding.
- Disposable runner or virtual-machine isolation for public forks.

Each extension must preserve the credential boundary, schema validation, changed-line validation, comment ownership checks, and no-execution policy.
