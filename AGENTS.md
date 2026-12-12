# AGENTS.md

lmcode-go is the Go runtime for lmscript `_lmcode_` bytecode: loader, verifier, stack VM and typed host registry in package `lmcode` (Go 1.26+, standard library only, no third-party dependencies).

## Relationships

```repo-map
repo: lmctl-ai/lmcode-go
depends_on: lmctl-ai/lmcode, lmctl-ai/lmcode-cpp
# 16 dependents declare depends_on themselves (not listed)
```

## Start here

- Read [durable-memory/index.md](durable-memory/index.md) first; it is the durable project memory (purpose, decisions, build/test, gotchas, status).
- Then read [README.md](README.md) for the usage overview and the entry points named there.

## Build and test

- `go test ./...` runs unit tests; `go run ./cmd/conformance conformance/vectors` runs the shared conformance vectors.
- `./test.sh` runs the full lmscript-driven gate (Tests are driven by lmscript: `./test.sh` runs `test.lms` through the compiler named by `LMSCRIPT_BIN` (default `lmscript` on PATH; install with `npm install -g @lmctl-ai/lmctl` or point at a mono-main build when the pins require it).)
- Keep `CGO_ENABLED=0` builds working and do not add a `require` to `go.mod`.

## Rules for agents

- Pinned and vendored content (`*.lock` files, `std/`, `sample-suite/`, `vendor/`, conformance vectors) is canonical elsewhere. Do not hand-edit it; update it through the repo's sync scripts and check the lock afterwards.
- The bytecode format is DSLB v6 only; older versions are refused on purpose.
- Do not edit CI workflows (`.github/workflows/`) as a side effect of other work.
- Never commit secrets, tokens or transcripts. Keep durable-memory Markdown only, one h1 per file, no emoji.
- Keep changes small and update the matching durable-memory chapter when behavior or status changes.
