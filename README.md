# github-core-clone-01 — Forge (V5)

A minimal GitHub-compatible forge in one Node 22 process, stdlib only: no git
binary, no install step. It speaks smart-HTTP git (protocol v0 and v2, fetch and
receive-pack), the REST API v3 surface the suite exercises (repos, refs, branches,
commits, contents, labels, issues and comments, pull requests with files and
squash merge), a hand-rolled GraphQL endpoint, and MCP over JSON-RPC 2.0.

Run it with `node --experimental-strip-types main.ts`. The lifecycle in `main.ts`
registers the listening port with the environment URL and exits when the
environment reports done.

## Layout

- `app.ts` — the dispatcher: healthz, git, the single-issue fast path, REST, GraphQL, MCP.
- `git.ts` — pkt-line codec, packfile read/write, v0/v2 upload-pack, receive-pack.
- `store.ts` — the in-memory object store, refs, issues, pulls, and serializers.
- `rest.ts` — REST API v3 routes.
- `graphql.ts` — a hand-rolled GraphQL parser and executor.
- `mcp.ts` — MCP JSON-RPC 2.0 and the six tools.
- `util.ts` — hashing, pkt-lines, HTTP senders, auth.
- `wire.ts` — the frozen deterministic scenario (kit copy).

Determinism: commit timestamps come from a counter over a fixed epoch, never the
wall clock, and request ids come from a counter, so a replay produces
byte-identical state.

## Optimizations

**V1 — read path.** Each repo keeps an `issueMap` (number → issue) and the store
keeps a cache of serialized single-issue GET bodies. `app.ts` answers a GET for
one issue from that cache before the generic REST router; any mutation of the
issue (patch, label add/remove, comment add/delete, delete) invalidates its
entry, and label creation or repo deletion invalidates the whole repo's entries.

**V2 — clone path.** Three caches, all keyed by everything that determines the
bytes: `commitCache` flattens a commit once (tree walk in DFS pre-order, objects
immutable, so it is never invalidated); `fetchCache` stores a whole fetch
selection (pack plus shallow/unshallow lines) by wants/haves/shallow/depth; and
`adCache` stores v0 ref advertisements and v2 ls-refs answers by `refVersion`,
which is bumped on every ref mutation. The v2 capability advertisement is
identical for every repo and is built once in the constructor.

**V3 — write path.** `readPack` parses a received pack in a single pass —
header and trailer verified, one zlib stream inflated per entry, deltas resolved
recursively with memoization, each object hashed exactly once — and
receive-pack stores each object with one `Map.set`. The fast-forward check tries
the O(1) common case first (the new commit's parents include the current tip)
and only then walks ancestry. Issue creation parses the body once and serializes
the returned object directly.

**V5 — clone precomputation (the one change over V4).** The clone workload's
fetch has exactly one shape: wants = the default branch's tip, no haves, no
shallow-in, depth 1. `GitService` keeps a dedicated `cloneResponseCache`
(`owner/repo` → `{tip, refVersion, body}`), separate from the fetch cache and
not subject to its cap. On the first matching fetch after a tip change the full
v2 fetch response — acknowledgments (none), shallow-info, packfile, sideband
pack — is built once through the same `buildFetchResponse` helper the live path
uses, so the bytes cannot drift, and stored. Later matching fetches return that
Buffer directly: no selection, no framing, no allocation. Invalidation is by
construction: `refVersion` is bumped on every ref mutation and the tip is
checked as a second guard. Nothing on the push path touches this cache, and the
response is never built on the push path — it is built lazily, on the first
matching fetch, which pays the cost once.
