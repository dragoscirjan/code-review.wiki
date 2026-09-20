# Low-level design

> For the existing-endpoint milestone, [Provider-neutral model configuration](Provider-neutral-model-configuration) supersedes the fixed OpenRouter POC and the registry/inline-auth/model-config-file proposals here. Runtime management, inline findings and the broader adapter architecture remain future work.

V2 adds CGC and GitNexus indexing with database caching. See [[Low-level design V2|Low-level-design-v2]].

## Status

Draft. This design covers a GitHub Action that reviews pull requests through Pi or OpenCode. The selected backend may use a local model, a hosted provider, or an external compatible endpoint.

## Current POC implementation

The GitHub-hosted POC selects `opencode` or `pi` through an action input. Its current implementation uses OpenRouter with `z-ai/glm-5.3-flash`. That provider-specific interface is transitional. The action will replace the `openrouter-api-key` and fixed-model inputs with the provider-neutral model configuration defined below.

The GitHub PAT remains in the action process. The selected backend container receives only the credential for the selected model provider.

Both backends run in the same digest-pinned Node container with no host mounts. The root filesystem is read-only. The container drops Linux capabilities, disallows added privileges, and has process, memory, and CPU limits. OpenCode runs with `--pure` and wildcard-deny permissions. Pi runs through its non-interactive CLI with tools and resource discovery disabled. The product implementation still uses the Pi SDK as required by `FR-021`.

The POC passes the prompt through standard input. It does not place the diff or credential in process arguments. OpenCode and Pi have separate managed-comment markers, so a workflow matrix can publish and update one comment from each backend.

## Design principles

- The GitHub Action is the main product entry point.
- The domain layer knows about reviews, diffs, findings, and publication intent. It does not know about action runtimes, Octokit, or forge event payload types.
- Forge adapters translate provider events and APIs into domain types.
- Pi and OpenCode implement one review-backend interface.
- Ollama, LM Studio, llama.cpp, hosted providers, and external endpoints implement one model-runtime interface.
- Credential providers create authenticated clients without exposing forge secrets to review code or model context.
- Each backend receives bounded repository context and read-only permissions.
- The action unloads or stops only model resources it owns.
- Validation decides what may be published. Model output never goes directly to a forge API.
- The process is stateless where possible. Managed comments store the reviewed revision and review identifier.

## Process boundary

The first release is a JavaScript GitHub Action declared in `action.yml`. The action loads its inputs, runs one review, publishes the result, and exits. It does not run a daemon or accept inbound webhooks.

The action calls a shared application service. A small diagnostic command may call the same service during local development, but the command is not the primary distribution.

A model-runtime adapter may connect to an existing server or manage one for the duration of the action. A self-hosted macOS runner can host Ollama, LM Studio, or llama.cpp. The action may use a hosted provider when the model registry supplies its credential and permits remote source processing.

## Proposed source layout

```text
action.yml
src/
  action/
    main.ts
    post.ts
    inputs.ts
    outputs.ts
    state.ts
  cli/
    review-command.ts
    exit-codes.ts
  config/
    load-config.ts
    schema.ts
    model-config-schema.ts
    credential-store.ts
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
    backend-model-config.ts
    prompt-builder.ts
    result-schema.ts
    pi/
      pi-backend.ts
    opencode/
      opencode-backend.ts
  runtimes/
    model-runtime.ts
    runtime-manager.ts
    process-owner.ts
    ollama-runtime.ts
    lmstudio-runtime.ts
    llamacpp-runtime.ts
    hosted-runtime.ts
    external-runtime.ts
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

export type ModelRuntimeName =
  | "ollama"
  | "lmstudio"
  | "llamacpp"
  | "hosted"
  | "external";

export interface ModelRuntimeConfig {
  name: ModelRuntimeName;
  lifecycle: "external" | "auto" | "managed";
  model: string;
  modelPath?: string;
  baseUrl?: string;
  host: string;
  port: number;
  allowDownload: boolean;
  readinessTimeoutMs: number;
  loadTimeoutMs: number;
  cleanupTimeoutMs: number;
}

export type ModelApi =
  | "openai-completions"
  | "openai-responses"
  | "anthropic-messages";

export interface ModelProviderConfig {
  id: string;
  api: ModelApi;
  baseUrl: string;
  credentialId?: string;
  headers: Record<string, string>;
}

export interface ModelDefinition {
  provider: string;
  modelId: string;
  contextWindow?: number;
  maxOutputTokens?: number;
  temperature?: number;
}

export interface ModelConfiguration {
  selectedModel: string;
  providers: Record<string, ModelProviderConfig>;
  models: Record<string, ModelDefinition>;
}

export interface ModelConnection {
  providerId: string;
  modelId: string;
  baseUrl: string;
  api: ModelApi;
  credentialId?: string;
  headers: Record<string, string>;
}

export interface RuntimeLease {
  connection: ModelConnection;
  serverStartedByAction: boolean;
  modelLoadedByAction: boolean;
  processId?: number;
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

export interface ModelRuntimeAdapter {
  readonly name: ModelRuntimeName;
  probe(config: ModelRuntimeConfig): Promise<RuntimeProbe>;
  start(config: ModelRuntimeConfig): Promise<RuntimeProcess>;
  waitUntilReady(config: ModelRuntimeConfig): Promise<void>;
  loadModel(config: ModelRuntimeConfig): Promise<LoadedModel>;
  connection(config: ModelRuntimeConfig, model: LoadedModel): ModelConnection;
  unloadModel(model: LoadedModel): Promise<void>;
  stop(process: RuntimeProcess): Promise<void>;
}

export interface ReviewBackend {
  readonly name: "pi" | "opencode";
  review(input: ReviewInput, model: ModelConnection): Promise<ReviewResult>;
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
  -> resolve forge, authentication mode, review backend, model runtime, and model
  -> obtain forge credential and authenticated actor
  -> probe the configured model endpoint
  -> reuse or start the model server according to lifecycle policy
  -> wait for runtime readiness
  -> reuse or load the requested model
  -> derive backend connection settings
  -> read pull request context
  -> collect base-to-head diff
  -> classify and filter changed files
  -> combine fixed rules with the custom prompt
  -> build bounded backend input
  -> configure and run the selected Pi or OpenCode backend
  -> unload and stop only resources owned by the action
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
model:
  selectedModel: review
  providers:
    local:
      api: openai-completions
      baseUrl: http://127.0.0.1:11434/v1
      auth:
        type: none
      runtime:
        name: ollama
        lifecycle: auto
        allowDownload: false
        readinessTimeoutMs: 30000
        loadTimeoutMs: 120000
        cleanupTimeoutMs: 15000
  models:
    review:
      provider: local
      modelId: qwen-coder
      contextWindow: 131072
      maxOutputTokens: 8192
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

The action reads repository configuration from the trusted base revision, not from the pull request working tree. Runtime executable paths, model file paths, download permission, bind addresses, ports, and lifecycle policy may come only from trusted action inputs or runner configuration.

### Provider and model configuration

The action accepts a versioned provider and model registry instead of provider-specific action inputs. `model-config` contains the JSON document. `model-config-file` points to a file created by a trusted earlier step under the runner temporary directory. The inputs are mutually exclusive.

A complete configuration may come from one protected secret:

```json
{
  "version": 1,
  "selectedModel": "review",
  "providers": {
    "router": {
      "api": "openai-completions",
      "baseUrl": "https://openrouter.ai/api/v1",
      "auth": {
        "type": "bearer",
        "token": "<secret>"
      },
      "headers": {
        "HTTP-Referer": "https://github.com/example/repository"
      }
    }
  },
  "models": {
    "review": {
      "provider": "router",
      "modelId": "z-ai/glm-5.3-flash",
      "contextWindow": 131072,
      "maxOutputTokens": 8192,
      "temperature": 0.1
    }
  }
}
```

The same schema supports Ollama, LM Studio, llama.cpp, OpenRouter, and external endpoints. A provider may define `runtime` settings when the action manages a local server. Hosted and existing endpoints omit that block.

The `auth` object accepts `none`, an inline bearer token inside a protected configuration, or an environment reference. Environment references must start with `MODEL_PROVIDER_`. The loader rejects references to `GITHUB_TOKEN`, `ACTIONS_*`, and other ambient variables. A trusted credential-broker step may write `model-config-file` after exchanging GitHub's OIDC token for a short-lived provider credential.

The schema does not accept backend-native Pi or OpenCode configuration. It has no fields for plugins, tools, commands, executable paths, arbitrary environment forwarding, or checkout-relative files. The validator rejects unknown fields. It also bounds the document size, provider and model counts, header counts, token limits, and string lengths. Remote base URLs require HTTPS. Loopback endpoints may use HTTP.

After parsing, the loader removes inline secrets from the typed configuration and stores them in an in-memory credential store. `credentialId` links a provider to its secret. The selected runtime and backend receive only that credential. The action redacts every loaded credential value from errors and child output.

Configuration precedence, from lowest to highest:

1. Built-in defaults.
2. Repository configuration.
3. Environment variables supplied by CI.
4. GitHub Action inputs.
5. Explicit command-line options used for diagnostics.

`action.yml` documents at least these inputs:

- `backend`, with `pi` and `opencode` as valid values.
- `model-config`, containing the versioned provider and model registry.
- `model-config-file`, pointing to the same schema in a protected temporary file.
- `prompt`, containing optional multiline review guidance.
- Authentication inputs for a personal access token or GitHub App.
- Publication controls such as inline comments and comment limits.

The action does not define `openrouter-api-key` or another provider-specific credential input. Runtime lifecycle and model settings belong to the provider and model registry.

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

The composition root gives forge credentials only to the forge client. It gives model-provider credentials only to the runtime or backend component that makes the model request. `ReviewInput`, backend messages, lifecycle state, logger fields, and validation errors must not contain credential objects or values.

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

## Model runtime integration

### Runtime manager

`RuntimeManager.acquire()` selects the adapter and returns a `RuntimeLease`. It applies lifecycle policy as follows:

- `external` requires a healthy server at the configured base URL. The action does not start, load, unload, or stop anything.
- `auto` reuses a healthy server. If none exists, the adapter starts one. It loads the model only when the runtime does not already have it loaded.
- `managed` requires the configured address to be free, starts a new server, and owns that process.

The lease records separate ownership flags for the server and model. A reused server may still receive a model loaded by the action. In that case cleanup unloads the model but leaves the server running.

`RuntimeManager.release()` cleans up in reverse order. It unloads an owned model, then stops an owned server. It first sends the runtime's normal stop request or a termination signal. It may force-stop only the process ID stored in the lease after the cleanup timeout expires.

The main action calls release in a `finally` block. `action.yml` also declares `post.ts` as a backup cleanup entry point. The action stores only runtime name, ownership flags, process ID, endpoint, and model identifier in action state. It does not store secrets there.

The action writes runtime logs and generated configuration under the runner temporary directory, not the checkout. It binds managed servers to `127.0.0.1` by default.

### Ollama

`OllamaRuntime` uses `http://127.0.0.1:11434` unless the workflow overrides it.

- Probe the Ollama API before starting a process.
- Start an owned server with `ollama serve` and trusted environment settings such as `OLLAMA_HOST`.
- Check local and loaded model state before changing it. Run `ollama pull <model>` only when `allow-model-download` is true.
- Preload with `POST /api/generate` using the model identifier and `keep_alive: -1` only when the model is not already loaded.
- Expose the OpenAI-compatible base URL ending in `/v1`.
- Unload an owned model with `keep_alive: 0` or `ollama stop <model>`.
- Stop the server process only when the action started it.

### LM Studio

`LmStudioRuntime` requires the `lms` CLI and an LM Studio installation that has completed its first-run setup.

- Probe the configured OpenAI-compatible endpoint before starting the server.
- Start an owned server with `lms server start`.
- Inspect loaded models with `lms ps`.
- Load with `lms load <model> --identifier=<stable-id>`. Optional GPU and context settings come from trusted action inputs.
- Return the stable identifier to the review backend.
- Unload an owned model with `lms unload <stable-id>`.
- Stop an owned server with `lms server stop`.

The default OpenAI-compatible base URL is `http://127.0.0.1:1234/v1`.

### llama.cpp

The first llama.cpp implementation uses one model per `llama-server` process.

- `managed` mode starts `llama-server` with an absolute GGUF model path, `--alias <model-id>`, `--host 127.0.0.1`, and the configured port.
- The adapter polls `GET /health`. HTTP 503 means the model is still loading. HTTP 200 with `{"status":"ok"}` means the server is ready.
- The backend uses the `/v1` OpenAI-compatible API and the alias returned by `GET /v1/models`.
- Loading occurs during process startup. Unloading therefore means stopping the owned process.
- `external` mode checks `/health` and `/v1/models` but never changes the process.

Router mode, dynamic model loading, and model presets are later additions. They require separate contract tests because their ownership rules differ from one-model-per-process mode.

### Hosted providers

`HostedRuntime` manages no local process. It reads the selected provider and model definitions from `ModelConfiguration`, validates the endpoint and remote-use policy, and resolves the provider's credential ID through the in-memory store. It returns a connection for the configured API. OpenRouter is one supported registry configuration rather than a separate action interface. Cleanup is a no-op.

### External OpenAI-compatible server

`ExternalRuntime` accepts a trusted base URL and model identifier. It verifies readiness through `/v1/models` or a configured health path. It never starts a server, downloads a model, unloads a model, or stops a process.

## Review backend integration

### Shared prompt construction

`PromptBuilder` creates the backend input in this order:

1. Fixed security, permission, and output-schema rules.
2. Default review criteria.
3. The optional `prompt` action input.
4. Pull request metadata and the bounded diff as untrusted data.

The default review criteria require each finding to propose the smallest practical fix. The model includes a patch or code example when the supplied context is sufficient. Otherwise it describes the exact change needed.

The custom prompt may change review focus, severity guidance, or requested checks. It cannot enable write tools, allow code execution, expose secrets, change publication ownership, or remove schema validation. The prompt contains no forge credentials, model keys, or raw CI environment.

### Pi

`PiBackend` creates an ephemeral Pi SDK session for one review. The session uses only read-only tools such as `read`, `grep`, `find`, and `ls`. It excludes edit, write, and shell tools.

The current containerized POC uses Pi's non-interactive JSON mode instead of the SDK. It disables all tools, extensions, skills, prompt templates, context files, and session persistence. This exception keeps the POC package installation and execution isolated inside the review container. The first product release must replace this CLI adapter with the SDK implementation above.

The action writes a temporary Pi model configuration under the runner temporary directory. It translates `ModelConnection.api`, `baseUrl`, `headers`, and `modelId` into Pi's provider and model format. Keyless local servers receive a non-secret placeholder only when Pi requires one. Provider credentials stay in the in-memory credential store. The action creates Pi's `ModelRuntime` with the temporary model path and does not edit the runner user's Pi files.

The Pi resource loader must not treat checkout files as trusted system instructions. The action supplies its own prompt and resource configuration.

### OpenCode

`OpenCodeBackend` creates a temporary OpenCode configuration. It translates the selected `ModelConnection` into the matching OpenCode provider settings and model identifier. The action points OpenCode at the trusted configuration through `OPENCODE_CONFIG` or `OPENCODE_CONFIG_DIR`.

Neither backend receives the original registry document. The action generates the smallest configuration needed for the selected provider and model. It passes only the selected credential into the backend process or container.

The backend starts a non-interactive `opencode run` process with JSON output. It passes arguments as an array rather than building a shell command. OpenCode permissions deny edits and shell execution. The backend does not use auto-approval flags.

Checkout-local OpenCode configuration must not weaken the trusted permission and provider settings. If the installed OpenCode version cannot disable untrusted project configuration, the backend runs from a temporary review directory and provides only the bounded review bundle.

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
- Runtime executable error.
- Runtime startup or readiness error.
- Model download or load error.
- Backend configuration error.
- Review provider error.
- Model result validation error.
- Runtime cleanup error.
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
5. Invoke the action with the review backend, provider and model configuration, prompt, forge authentication, and publication inputs.
6. Let the action reuse or manage the configured model server.
7. Run the action's post step so owned resources are cleaned up.
8. Clean the workspace after the action exits.

A workflow may supply one protected registry document:

```yaml
- uses: dragoscirjan/code-review@v1
  with:
    backend: pi
    model-config: ${{ secrets.CODE_REVIEW_MODEL_CONFIG }}
    prompt: |
      Focus on correctness, security, and missing tests.
```

A workflow that uses OIDC or an external secret manager may generate a file instead:

```yaml
- id: model-credentials
  uses: example/model-credential-broker@<immutable-sha>

- uses: dragoscirjan/code-review@v1
  with:
    backend: pi
    model-config-file: ${{ steps.model-credentials.outputs.config-file }}
```

The reusable workflow option keeps credential wiring in one trusted repository. Calling repositories can use `secrets: inherit` and do not need provider-specific secret names. GitHub Models may use the workflow token when the workflow grants `models: read`. A self-hosted runner may use a keyless loopback endpoint or short-lived workload identity.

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
- Configuration precedence and rejection of secrets in repository configuration.
- Provider and model schema validation, unknown-field rejection, and size limits.
- Credential extraction, environment-name restrictions, and redaction.
- Runtime lifecycle state and ownership transitions.
- Cleanup ordering and primary-error preservation.

### Contract tests

- GitHub event payload translation.
- GitHub summary create and update requests.
- GitHub inline comment coordinates.
- Personal token actor discovery.
- GitHub App installation discovery and token refresh.
- Rate-limit and partial publication behavior.
- Ollama probe, serve, optional pull, preload, unload, and owned-process shutdown.
- LM Studio probe, server start, model list, load, unload, and owned-server stop.
- llama.cpp process arguments, 503 loading response, 200 readiness response, model alias, and shutdown.
- Hosted and external endpoint validation with no local lifecycle calls.
- Translation of one `ModelConnection` into Pi and OpenCode configuration.

### Integration tests

- Review flow with a temporary Git repository and deterministic fake reviewer.
- POC smoke tests that run OpenCode and Pi through OpenRouter with `z-ai/glm-5.3-flash`.
- Pi SDK and OpenCode non-interactive runs with controlled model responses for the first product release.
- Action input parsing for backend, `model-config`, `model-config-file`, prompt, forge authentication, and publication settings.
- Runtime manager flows with fake executables and HTTP servers.
- Cleanup after successful review, review failure, startup failure, and cancellation when the action runtime runs its post step.
- Pi and OpenCode configuration generated from the same `ModelConnection`.
- Inline secret, environment reference, keyless endpoint, and broker-generated file flows.
- Personal token and GitHub App flows against mocked GitHub HTTP endpoints.
- End-to-end publication against a dedicated private test repository as an opt-in job.

Security tests assert that sentinel forge secrets never appear in backend input, tool results, logs, snapshots, or published bodies. They also assert that model-provider secrets never appear in prompts, logs, snapshots, or published bodies.

## Planned extensions

- Forgejo adapter and action compatibility test.
- Gitea adapter and action compatibility test.
- Thin forge-specific action wrappers where compatibility tests fail.
- llama.cpp router mode and dynamic model loading.
- Additional model-runtime adapters that implement the same ownership contract.
- Incremental review from the last reviewed revision.
- GitHub check-run output.
- Conversation replies tied to a validated finding.
- Disposable runner or virtual-machine isolation for public forks.

Each extension must preserve the credential boundary, schema validation, changed-line validation, comment ownership checks, and no-execution policy.
