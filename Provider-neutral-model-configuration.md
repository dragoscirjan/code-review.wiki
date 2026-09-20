# Provider-neutral model configuration

## Status

Approved implementation target tracked by [issue #12](https://github.com/dragoscirjan/code-review/issues/12); not released yet. This page supersedes the fixed OpenRouter POC profile and the earlier inline-auth/model-registry proposal for the existing-endpoint milestone. The release README is authoritative for supported inputs.

## Contract

Replace `openrouter-api-key` and `model` with required non-secret `model-config` JSON and optional secret `model-credentials` JSON. One invocation selects one provider/model. A workflow matrix can select different configurations. `model-config-file` is deferred; this milestone accepts inline JSON or a trusted repository variable. The JSON documents are limited to 32,000 bytes each; at most 16 credentials, with tokens limited to 8,192 printable non-whitespace ASCII characters. Unknown fields fail closed. Do not accept raw Pi/OpenCode configuration, arbitrary headers, executable commands, arbitrary environment references or repository-relative credential files.

Example `model-config`:

```json
{
  "version": 1,
  "provider": {
    "api": "openai-completions",
    "baseUrl": "https://openrouter.ai/api/v1",
    "network": "remote",
    "credential": "review-provider"
  },
  "model": {
    "id": "z-ai/glm-5.3-flash",
    "contextWindow": 131072,
    "maxOutputTokens": 8192
  }
}
```

`network: remote` explicitly authorizes transmission of review source to the configured remote endpoint and requires HTTPS. `network: private` explicitly permits an existing private-network model endpoint, including HTTP, and requires a private address. DNS/address checks are preflight checks, not an egress firewall. Public/private address classification must fail closed for unsupported or reserved addresses. Container loopback does not mean the runner host.

Supported API/auth combinations: OpenAI Chat Completions and Responses with bearer credentials or no credential; Anthropic Messages with `api-key` credentials. `api-key` means Anthropic's x-api-key authentication, not an arbitrary configurable header. Tokens containing `sk-ant-oat` are rejected because Pi would reinterpret them as OAuth. Anthropic baseUrl excludes `/v1`; translation accounts for the different SDK conventions. Keyless OpenAI-compatible endpoints must tolerate a non-secret placeholder Authorization key required by some harnesses/SDKs. OAuth login/refresh, cloud identity, Google/Azure-specific APIs, arbitrary provider-native options and managed runtime lifecycle are unsupported in this milestone.

The separate GitHub Actions secret `REVIEW_MODEL_CREDENTIALS` contains:

```json
{"review-provider":{"type":"bearer","value":"REPLACE_WITH_OPENROUTER_KEY"}}
```

Pass it as `model-credentials: ${{ secrets.REVIEW_MODEL_CREDENTIALS }}`. Keep `GH_TOKEN` separately for publication. The existing OpenRouter key can be reused; it is only its storage/wiring that changes. Never commit this credential JSON. For a keyless local server omit `provider.credential` and `model-credentials`.

## OpenRouter workflow migration

Create `REVIEW_MODEL_CREDENTIALS` under **Settings → Secrets and variables → Actions**, using the secret JSON above with your real existing OpenRouter key. Keep `GH_TOKEN`. Remove the old `openrouter-api-key` and `model` inputs. Do not remove your old secret until other workflows no longer use it.

Use an immutable trusted commit containing the implementation (the milestone is not released yet):

```yaml
name: Code review
on:
  pull_request_target:
    types: [opened, synchronize, reopened, ready_for_review]
permissions: {}
jobs:
  review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: dragoscirjan/code-review@REPLACE_WITH_REVIEWED_COMMIT_SHA
        with:
          github-token: ${{ secrets.GH_TOKEN }}
          backend: pi # or opencode
          model-config: |
            {
              "version": 1,
              "provider": {
                "api": "openai-completions",
                "baseUrl": "https://openrouter.ai/api/v1",
                "network": "remote",
                "credential": "review-provider"
              },
              "model": {
                "id": "z-ai/glm-5.3-flash",
                "contextWindow": 131072,
                "maxOutputTokens": 8192
              }
            }
          model-credentials: ${{ secrets.REVIEW_MODEL_CREDENTIALS }}
```

Do not add a PR checkout or execute PR code. Do not change the action pin to an untrusted PR revision. Update action revision and inputs together: these inputs are incompatible with older action commits. The project workflow remains pinned to its older trusted revision until a reviewed implementation commit is published.

## Harness translation

The action validates a bounded versioned schema with unknown-field rejection. It generates only the selected provider/model configuration. The disposable container writes ephemeral Pi `models.json` or OpenCode JSON into tmpfs before launching the pinned harness. No persistent host configuration or mounts are used. Selected credentials enter through container environment, never process arguments or prompt; unused credentials and GitHub tokens remain outside. Fixed tool denial and project/resource discovery restrictions cannot be overridden. Escape harness interpolation syntax rather than treating JSON serialization alone as sufficient protection. Use a fixed internal provider name to avoid built-in provider auto-configuration.

## Security limits

The model container still needs network access for npm installation and model inference. There is no enforced destination allowlist, protocol gateway or cross-origin redirect guarantee. DNS can change after validation. Trust the configured provider and its redirect behavior. HTTP private endpoints expose traffic to that private network; prefer TLS. These constraints must remain visible in documentation, not be presented as an SSRF-proof or credential-free harness.

A later gateway can retain real provider credentials outside the harness, enforce destination/model/authentication policy and restrict container egress. A later runtime manager can start/load/unload only owned resources. Both are separate work.

GitHub-hosted runners remain the supported action environment. A private endpoint must be explicitly reachable from the runner/container through trusted networking. A server on a user's laptop is not reachable automatically. Do not weaken the sandbox with host networking. Self-hosted deployment and public fork isolation require separate review.

## Migration and validation

Old provider-specific inputs fail with migration guidance; no implicit OpenRouter/free-model fallback. Keep legacy managed-comment markers readable so migration updates the existing backend comment. Cover schema limits, unknown keys, credential selection/redaction, protocol/auth compatibility, endpoint permissions, harness interpolation, both backend translations and sandbox startup. Add opt-in controlled-model container tests and retain opt-in real OpenRouter checks. No live provider key is needed for ordinary validation.
