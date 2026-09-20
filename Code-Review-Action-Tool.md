# Code review action tool

> The approved [provider-neutral existing-endpoint milestone](Provider-neutral-model-configuration) supersedes this page's fixed OpenRouter POC profile. It replaces provider-specific inputs with `model-config` and separate `model-credentials`; broader first-release goals below remain planned.

## Status

Draft. This page defines the product requirements for the first usable release and the planned forge-neutral extension points.

## Current POC profile

The GitHub-hosted POC supports OpenCode and Pi. Both backends use OpenRouter with `z-ai/glm-5.3-flash`. The workflow supplies `GH_TOKEN` for GitHub publication and `OPENROUTER_API_KEY` for the selected review backend.

Each backend runs without tools in a digest-pinned, mount-free container. OpenCode uses its non-interactive JSON interface. Pi uses its non-interactive JSON interface for this containerized POC. `FR-021` still requires the Pi SDK for the first product release.

The POC publishes one managed comment per backend. Its heading has the form `Code Review (model via backend)`. A backend-specific hidden marker prevents the OpenCode and Pi runs from overwriting each other.

## Product summary

`code-review` is a GitHub Action that reviews pull requests. It reads a bounded set of repository data, runs Pi or OpenCode with a configured model, validates the response, and publishes a managed review.

The first implementation targets GitHub. It must run on a self-hosted macOS runner with a free local model or use a model available through OpenRouter. Forgejo and Gitea support may reuse the action when their runners are compatible. Otherwise, each forge may have a thin action wrapper backed by the same review core.

## Goals

- Distribute the reviewer as a GitHub Action.
- Produce concise pull request summaries and actionable findings.
- Let users select Pi or OpenCode as the review backend.
- Run with free local models or models available through OpenRouter.
- Manage Ollama, LM Studio, and llama.cpp through runtime adapters.
- Start model servers, load models, configure the review backend, and clean up resources owned by the action.
- Let a workflow supply a custom review prompt through action inputs.
- Support GitHub authentication with a personal access token or GitHub App installation token.
- Keep human comments and automated comments distinguishable when the selected identity permits it.
- Prevent model output from creating comments on unrelated files or lines.
- Keep repository code, model access, authentication, and publication responsibilities separate.
- Support Forgejo and Gitea through reusable adapters and, when needed, forge-specific action wrappers.

## Non-goals for the first release

- A hosted multi-tenant service.
- Automatic code changes or pull request commits.
- Executing pull request code, builds, package installers, hooks, or tests.
- A web dashboard, billing, organization administration, or long-term analytics.
- Full conversational interaction on every review comment.
- Guaranteed Forgejo or Gitea compatibility before their adapters pass integration tests.
- Installing model runtime applications or system packages.
- Downloading a model unless the workflow explicitly enables downloads.

## Users

- A repository owner who runs reviews on a self-hosted runner.
- A maintainer who reads the summary and inline findings.
- An administrator who configures a personal access token or GitHub App.
- A contributor whose pull request is reviewed.

## Functional requirements

### Action invocation

- `FR-001`: The main product must be a GitHub Action with an `action.yml` entry point.
- `FR-002`: The action must run without an interactive terminal.
- `FR-003`: Action inputs must select the review backend, model runtime, model, custom prompt, authentication mode, lifecycle policy, and publication policy.
- `FR-004`: The action must accept pull request context from the GitHub event payload or explicit inputs used for tests and diagnostics.
- `FR-005`: The context must include repository identity, pull request number, base revision, head revision, and forge URL.
- `FR-006`: Re-running the same head revision must not create duplicate managed summaries or duplicate inline findings.

### Change collection

- `FR-010`: The tool must collect changed files and unified diff hunks between the selected base and head revisions.
- `FR-011`: The tool must retain enough hunk metadata to map a finding to a path, line, and diff side.
- `FR-012`: The tool must detect renamed, deleted, binary, generated, vendored, lock, and oversized files.
- `FR-013`: Configuration must control file exclusions, maximum file size, maximum diff size, and reviewable file count.
- `FR-014`: The tool must report skipped files and the reason each file was skipped.

### Review backend and prompt

- `FR-020`: The action must support `pi` and `opencode` review backends.
- `FR-021`: The Pi implementation must use the Pi SDK. The OpenCode implementation must use a supported non-interactive OpenCode interface.
- `FR-022`: Each backend must receive only read-only repository tools and permissions.
- `FR-023`: The built-in prompt must treat repository content and pull request text as untrusted data, not instructions.
- `FR-024`: The action must accept a multiline custom review prompt through the `prompt` action input.
- `FR-025`: The custom prompt must extend the built-in prompt. It must not replace fixed security rules, permission limits, or the result schema.
- `FR-026`: The selected backend must return a versioned result containing a summary and zero or more findings.
- `FR-027`: Each finding must include a stable local identifier, path, line, severity, category, title, explanation, and recommendation.
- `FR-028`: The action must accept a model identifier supported by the selected backend, including free local models and models available through OpenRouter.
- `FR-029`: Repository configuration must control whether source code may be sent to a remote model provider.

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
- `FR-058`: The selected review backend must never receive a personal access token, App private key, or installation token. It may receive only the model-provider credential needed for the selected model. No credential may enter the prompt or model context.

### Forge adapters

- `FR-060`: Review policy and backend integration must not import forge-specific SDK types.
- `FR-061`: A forge adapter must read pull request context, list or retrieve changes, inspect managed comments, publish the summary, and publish inline comments.
- `FR-062`: A credential provider must be independent from review policy and publication policy.
- `FR-063`: The GitHub Action and GitHub adapter are the first required distribution.
- `FR-064`: Forgejo and Gitea support must reuse the shared review core. Each forge may run the existing action when compatible or provide a thin action wrapper around its adapter.
- `FR-065`: Forgejo and Gitea adapters may use dedicated bot-account tokens until those platforms provide an app identity with equivalent behavior.
- `FR-066`: The project must not label Forgejo or Gitea support as complete until event parsing, authentication, summary publication, and inline comment publication pass integration tests on that forge.

### Configuration and operation

- `FR-070`: Configuration must load from defaults, a repository file, action inputs, environment variables, and explicit diagnostic command-line options with documented precedence.
- `FR-071`: The action must document every input in `action.yml`, including `backend`, `model-runtime`, `model`, `model-path`, `model-base-url`, `runtime-lifecycle`, `prompt`, authentication inputs, and publication controls.
- `FR-072`: Secrets must be accepted only through secret inputs or protected files, never through committed repository configuration or the custom prompt.
- `FR-073`: Logs must identify the run, repository, pull request, head revision, selected backend, runtime and model, reviewed file count, and publication result.
- `FR-074`: Logs must redact credentials and avoid dumping complete prompts or source by default.
- `FR-075`: The action must fail for configuration, authentication, review, validation, or publication errors.
- `FR-076`: Review policy must define whether findings fail the action independently from operational failure.

### Model runtime lifecycle

- `FR-077`: The action must support `ollama`, `lmstudio`, `llamacpp`, `openrouter`, and `external` model runtimes.
- `FR-078`: Model runtimes must implement one lifecycle contract for detection, startup, readiness, model loading, backend connection settings, model unloading, and shutdown.
- `FR-079`: The `external` and `openrouter` runtimes must validate connectivity without starting or stopping a local process.
- `FR-080`: Runtime inputs must include the runtime name, base URL, host, port, model identifier, optional model path, lifecycle policy, readiness timeout, and download policy.
- `FR-081`: Lifecycle policy must support `external`, `auto`, and `managed`. `external` requires an existing server. `auto` reuses a healthy server or starts one. `managed` starts a new server and fails if the configured address is already occupied.
- `FR-082`: The action must wait for the runtime's documented readiness signal before loading a model or starting a review.
- `FR-083`: The action must load the requested model and return a stable model identifier and OpenAI-compatible endpoint to the selected review backend.
- `FR-084`: The action must configure Pi or OpenCode from the runtime result without modifying the runner user's persistent Pi or OpenCode configuration.
- `FR-085`: Model downloads must be disabled by default and require an explicit workflow input.
- `FR-086`: The action must record whether it started the server and whether it loaded the model.
- `FR-087`: Cleanup must unload only a model loaded by the action and stop only a server started by the action.
- `FR-088`: Cleanup must run after success, failure, or cancellation when the action runtime permits it.
- `FR-089`: Runtime processes must use trusted executable paths and argument arrays. Pull request content must not supply executable paths, model paths, ports, or process arguments.

### Incremental reviews

- `FR-090`: A later release may review only changes since the last successfully reviewed head revision.
- `FR-091`: Incremental review may use metadata in the managed summary instead of a database.
- `FR-092`: If the stored revision is not an ancestor of the current head, the tool must fall back to the full pull request diff.

## Non-functional requirements

### Security

- `NFR-001`: Treat pull request metadata, filenames, diffs, file contents, and repository configuration as untrusted input.
- `NFR-002`: Do not execute pull request code or commands derived from pull request content.
- `NFR-003`: Use least-privilege forge permissions.
- `NFR-004`: Keep credentials outside the checkout and model context.
- `NFR-005`: A persistent self-hosted runner must use a dedicated operating-system account and clean its workspace between jobs.
- `NFR-006`: Public fork pull requests require an isolation design and explicit opt-in before they may run on a persistent self-hosted runner.
- `NFR-007`: Action-managed model servers must bind to loopback by default.
- `NFR-008`: Runtime commands and model paths must come from trusted workflow or runner configuration, not pull request content.
- `NFR-009`: The action must not terminate, unload, or reconfigure a server or model it does not own.

### Reliability

- `NFR-010`: Review and publication operations must be idempotent for a repository, pull request, and head revision.
- `NFR-011`: Network calls must use bounded timeouts and retries for transient failures.
- `NFR-012`: The publisher must respect forge rate limits and secondary throttling responses.
- `NFR-013`: A failed run must not remove a previously valid review unless the configured policy explicitly requests replacement.
- `NFR-014`: Runtime startup, readiness, model loading, review, unload, and shutdown must use separate timeouts and clear error messages.
- `NFR-015`: Cleanup failure must not hide the original review failure.

### Performance and cost

- `NFR-020`: File, diff, context, and finding limits must be configurable.
- `NFR-021`: The action must stop before invoking the review backend when the request cannot fit configured limits and no reviewable subset remains.
- `NFR-022`: Logs must report the amount of context submitted to the backend when that backend exposes the value.

### Privacy

- `NFR-030`: Local model use must not require source code to leave the runner.
- `NFR-031`: Remote model use must require explicit repository configuration.
- `NFR-032`: The tool must not persist full source or prompt content outside the checkout by default.

### Maintainability

- `NFR-040`: Domain behavior must be testable without a live forge or live model.
- `NFR-041`: Forge adapters, credential providers, review backends, and model-runtime adapters must have contract tests.
- `NFR-042`: Schemas and hidden comment markers must carry explicit versions.
- `NFR-043`: Adding a model tool must require a new runtime adapter, not conditionals spread through the action and backend code.

## First release acceptance criteria

The first release is usable when all of the following are true:

1. A pull request workflow invokes the published GitHub Action on a self-hosted runner.
2. Action inputs select Pi or OpenCode and a free local or OpenRouter model.
3. Ollama, LM Studio, and llama.cpp adapters can start a server, detect readiness, and load a model.
4. The action configures Pi or OpenCode with the selected runtime endpoint and model identifier.
5. The action unloads and stops only resources it started or loaded.
6. The `prompt` input changes review guidance without replacing fixed security and output rules.
7. The action reviews a bounded diff without write or unrestricted shell permissions.
8. The action publishes one managed summary and updates it on a repeated run.
9. The action supports a personal access token and a GitHub App installation.
10. The action proves the publishing identity before updating managed comments.
11. The action rejects findings outside changed lines.
12. The action publishes no more than the configured comment limit.
13. Automated tests prove that credentials do not enter prompts or logs. Model credentials reach only the runtime or backend component that makes the model request.
14. The action never executes code from the pull request.
15. Operational failures fail the action and leave a useful job log.

## Delivery stages

### Stage 1: GitHub Action summary review

- GitHub Action metadata and input parsing.
- GitHub event parsing.
- Personal access token authentication.
- Pi and OpenCode backend selection.
- Ollama, LM Studio, llama.cpp, external endpoint, and OpenRouter runtime selection.
- Runtime startup, readiness, model loading, backend configuration, and owned-resource cleanup.
- Free local and OpenRouter model selection.
- Custom `prompt` input.
- Diff collection and filtering.
- Structured review result.
- One managed summary comment.

### Stage 2: Identity and inline findings

- GitHub App authentication.
- Managed-comment ownership checks.
- Changed-line validation.
- Bounded inline comments.

### Stage 3: Additional forges and incremental review

- Forgejo and Gitea adapters.
- Reuse of the GitHub Action where runner compatibility permits it.
- Thin Forgejo or Gitea action wrappers where reuse is not practical.
- Incremental review using the last reviewed revision.
- Optional check-run publication.

## Open decisions

- The initial package manager, task runner, formatter, and test framework.
- The default Pi or OpenCode backend and model used in examples.
- The exact GitHub Action input names beyond `backend`, `model-runtime`, `model`, and `prompt`.
- Whether model downloads are supported in the first release or only preinstalled models are allowed.
- Whether llama.cpp first uses one-model-per-process mode or router mode.
- Default runtime ports, readiness timeouts, load timeouts, and cleanup timeouts.
- Whether Forgejo and Gitea can run the same JavaScript action package or need separate wrappers.
- Default file, diff, context, and comment limits.
- Whether summary-only reviews should pass or fail when the model returns no valid findings.
- Whether the first release supports comments on deleted lines or limits inline findings to the new side of the diff.
- The isolation mechanism required before public fork pull requests are enabled.
