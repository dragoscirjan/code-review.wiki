# Low-level design V2

## Status

Draft implementation for issue [#10](https://github.com/dragoscirjan/code-review/issues/10).

This document changes the code-context collection described in [[Low-level design]]. Sections not replaced here still follow V1.

## Changes from V1

V1 sends a bounded pull request diff to Pi or OpenCode. V2 may also build a code index for the exact base revision. The model receives bounded query results from that index. It never receives the database or direct access to an indexer.

The existing-endpoint milestone uses the [provider-neutral model-config and separate model-credentials contract](Provider-neutral-model-configuration), superseding V1's model registry and model-config-file proposal. Indexer processes do not receive that configuration or its credentials.

V2 adds these action inputs:

| Input | Default | Meaning |
| --- | --- | --- |
| `code-indexer` | `none` | Selects `none`, `cgc`, or `gitnexus`. |
| `code-index-cache-key` | `code-review-index-v1` | Prefix for GitHub Actions cache entries that store the index database. |
| `code-index-cache-ttl` | `24h` | Maximum age of a restored database before the action deletes it and rebuilds the index. |

The action pins CodeGraphContext to `0.6.13` and GitNexus to `1.6.12`. Workflow inputs cannot override these versions.

## Source acquisition

The action downloads the GitHub-generated archive for `pull_request.base.sha`. It does not request the head SHA, a pull request merge reference, submodules, or Git LFS objects.

The extraction stage:

- limits the compressed archive to 1 GB;
- limits extracted content to 100,000 regular files and 2 GB;
- rejects files larger than 20 MB;
- removes symbolic links and non-regular file types;
- extracts without restoring archive ownership or permissions;
- writes under the runner temporary directory.

The action does not execute files from the archive. The OpenCode and Pi containers do not mount the extracted source tree.

## Indexer adapters

The action installs only the selected indexer. Installation and indexing run with an environment allowlist. Forge credentials, model-provider credentials, action cache tokens, and ambient CI credentials are absent from indexer child environments.

### CodeGraphContext

The CGC adapter creates an isolated Python virtual environment and installs:

```text
codegraphcontext==0.6.13
```

It uses the embedded KuzuDB backend:

```text
cgc --database kuzudb --path <database> index <base-source> --no-progress
```

A run without a valid cache adds `--force`. A run with a valid cache lets CGC update the restored database.

The adapter queries bounded review context with:

```text
cgc --database kuzudb --path <database> find content <query>
```

`CGC_EMBEDDED_BUFFER_POOL_MB` is set to `512`.

### GitNexus

The GitNexus adapter installs the pinned npm package under the runner temporary directory. It sets `GITNEXUS_SKIP_OPTIONAL_GRAMMARS=1` during installation.

It indexes without writing `AGENTS.md`, `CLAUDE.md`, skills, or editor configuration:

```text
gitnexus analyze <base-source> --index-only --skip-git --name code-review-base
```

`GITNEXUS_STORAGE_PATH` points to the cacheable database directory. Source retention uses the `symbol` profile. The adapter queries at most five processes:

```text
gitnexus query <query> --repo code-review-base --limit 5
```

The adapter parses the returned JSON before adding it to review context.

## Search query

The action builds one search query from the trusted phrase `Pull request review`, the pull request title, and up to 20 changed paths found in the bounded diff. The query is limited to 1,000 characters.

The title and paths remain untrusted repository data. The action passes them as process arguments without a shell.

## Cache protocol

The action uses the GitHub Actions cache service through `@actions/cache`. After a cache miss or clean rebuild, it caches the complete database directory. It does not re-save a successful cache hit, so reading a database cannot renew its age.

A cache key contains:

```text
<input prefix>-<cache schema>-<indexer>-<indexer version>-<OS>-<architecture>-<repository hash>-<base SHA>-<TTL bucket>-<run generation>
```

The database contains a `code-review-cache.json` manifest with:

- creation time and cache schema;
- indexer and pinned version;
- repository owner and name;
- exact base SHA;
- operating system and architecture.

The action accepts a restored database only when every manifest field matches, the database directory contains index data, and its age does not exceed `code-index-cache-ttl`. It deletes a stale, malformed, or mismatched restore before invoking the indexer. If a valid restore fails during query, the adapter deletes it and retries once with an empty database.

GitNexus stores absolute repository and storage paths in its metadata and registry. After a restore, the adapter rewrites those paths to the current temporary directories before opening the database.

GitHub cache entries are immutable. A run-generation suffix lets a valid rebuild supersede an unusable entry in the same TTL bucket. Restore prefixes prefer the current bucket, then older generations for the same base revision. Manifest age remains authoritative, and successful hits are not promoted into a newer bucket. Restore prefixes never cross repositories, indexers, versions, platforms, architectures, or base SHAs.

Cache restore and save failures produce warnings. They do not stop indexing or review publication.

## Review input

The index query result is limited to 50,000 UTF-8 bytes. The prompt places it in a separate untrusted block:

```xml
<untrusted-code-index>
...
</untrusted-code-index>
```

The prompt tells the model to use this block only for symbol and relationship context. XML metacharacters are escaped before prompt construction. The existing `<untrusted-diff>` block remains unchanged.

The selected model backend still runs in the mount-free Docker or Podman sandbox. It receives the prompt through standard input.

## Execution flow

```text
load and validate inputs
  -> fetch authenticated actor and bounded pull request diff
  -> if code-indexer is none, skip indexing
  -> download and sanitize the exact base-revision archive
  -> restore and validate an index database cache
  -> install the pinned indexer
  -> index the base source
  -> query and bound index context
  -> on a miss or rebuild, save under a revision-, TTL-, and run-specific cache key
  -> build the prompt with untrusted index context and diff
  -> run Pi or OpenCode in Docker or Podman
  -> validate and publish the managed review comment
```

## POC limitations

CGC, GitNexus, pip, and npm run on the GitHub-hosted runner. The child environment omits known credentials, but this is not an operating-system isolation boundary. Installed code runs as the runner user and retains network access. Exact top-level versions do not lock every transitive dependency.

The action applies file-count and expanded-size checks after GNU tar extracts the GitHub-generated base archive. It trusts GitHub's archive generator to reject traversal and unsafe archive entries. The current implementation does not place extraction in a quota-limited filesystem.

These limits are accepted for the current POC. A later release may use verified tool artifacts and a separate indexer sandbox. That work does not change the Docker or Podman sandbox used for model execution.

## Failure behavior

An explicitly selected indexer is part of the requested review configuration. Installation, extraction, indexing, or query failure stops the review. The action does not silently continue with diff-only context.

Cache service failures are different. The action logs a warning, rebuilds locally when needed, and continues.

`code-indexer: none` preserves the V1 flow and does not download a repository archive or install an indexer.

## Outputs

V2 adds:

| Output | Meaning |
| --- | --- |
| `code-indexer` | The selected value from `code-indexer`. |
| `code-index-cache-hit` | `true` when the action restored and accepted a fresh index database. |

## Tests

Unit tests cover:

- indexer input and cache TTL validation;
- base archive download at the exact base SHA;
- installation and command construction for CGC and GitNexus;
- credential removal from indexer process environments;
- valid, stale, malformed, and partially restored cache data;
- cache key isolation and one clean rebuild after a restored database fails;
- GitNexus JSON parsing;
- ANSI removal and the 50,000-byte context limit;
- prompt escaping for index query output;
- process-group cleanup after an indexer timeout.

GitHub-hosted integration jobs install each pinned indexer, download a real repository archive, build an index, save the database, restore it under a new temporary root, and query it again. The existing CI job also verifies both Docker and Podman sandbox flags.
