---
name: find-mcps
description: Helps users discover and add MCP servers when they ask "is there an MCP for X", "find an MCP server for X", or express interest in connecting zero to an external system (GitHub, Slack, Postgres, browser, Figma, docs, etc.). Searches the official MCP registry and converts results into valid zero mcp.json entries.
---

# Find MCP Servers

Discover MCP servers and add them to zero.

## When to Use This Skill

- "is there an MCP for X", "find an MCP server for X", "can zero talk to X?"
- User asks to connect zero to an outside system (database, SaaS API, browser, docs)
- User wants to extend zero's tools but not with a skill

For editing config, model, or permissions use `zero-config` instead.

## Hard Constraint: zero is stdio-only

`internal/mcp/mcp.go` speaks stdio JSON-RPC only. Remote (`streamable-http`, `sse`) servers **cannot** be added — no URL support, no headers, no OAuth.

So a server is only usable if the registry entry has a `packages[]` entry with `transport.type == "stdio"` and `registryType` in `npm | pypi | oci | nuget | cargo`. Entries with only `remotes[]` are unusable. Report them as "remote-only, not supported by zero" rather than silently dropping them.

## Search the Official Registry

Base: `https://registry.modelcontextprotocol.io/v0/servers`
Params: `search=<query>`, `limit=1..100`, `version=latest`, `cursor=<nextCursor>`

`version=latest` is important: without it you get every published version, mostly stale.

```bash
q=postgres
curl -sS -G 'https://registry.modelcontextprotocol.io/v0/servers' \
  --data-urlencode "search=$q" -d limit=50 -d version=latest \
| jq -r '.servers[]
  | select(._meta["io.modelcontextprotocol.registry/official"].isLatest)
  | .server
  | select(.name | startswith("ai.smithery/") | not)
  | ([.packages[]? | select(.transport.type == "stdio"
      and (.registryType | IN("npm","pypi","oci","nuget","cargo")))] | first) as $p
  | if $p == null
    then ["9", "REMOTE", .name, (.description[0:50] | gsub("\n"; " ")), (.repository.url // "-")]
    else ["0", ($p.runtimeHint // $p.registryType), ($p.identifier + "@" + $p.version),
          ([.packages[] | select(.transport.type=="stdio") | .environmentVariables[]?
            | select(.isRequired) | .name] | unique | join(",")),
          .name, (.repository.url // "-"), (.description[0:50] | gsub("\n"; " "))]
    end
  | @tsv' | sort | cut -f2-
```

Field order for usable rows: `runtime  package@version  requiredEnvVars  registryName  repo  description`. `REMOTE` rows are unusable by zero; mention at most one line about them.

Notes on registry search:

- **No relevance ranking.** Results come back roughly alphabetical by name, so the useful entry is rarely first. Read `.name` + `.description`, or narrow the query and re-run.
- Synonyms matter: `postgres` → `postgresql`, `sql`; `github` → `github issues`, `git`.
- Hosted remotes (`ai.smithery/*`, `ai.getvda/*`, `ai.waystation/*`, `ai.kaiv/*`) flood popular queries — the `startswith` filter drops the worst. Loosen it only if the user wants a remote.
- Broad queries (`github`) are hopeless. For those, go to `awesome-mcp-servers` and look up the specific repo's registry entry by name: `--data-urlencode "search=<exact-package-name>"`.

Follow `nextCursor` only if the first page lacks a good match (repeat with `-d cursor=<value>`). Don't paginate more than 2-3 pages — stopping early beats burning context.

Registry is big and noisy. Alternative indexes (no CLI, no key needed) when the registry search comes up empty: `https://smithery.ai`, `https://glama.ai/mcp/servers`, `https://github.com/punkpeye/awesome-mcp-servers`. Read the docs there by hand; only trust values you can re-verify in the registry entry or the upstream README. `npx @smithery/cli mcp search` and `glama.ai`'s API currently fail or require keys — don't build a workflow on them.

## Evaluate Before Recommending

1. **Stdio package exists** (above). Otherwise unusable by zero.
2. **Query specificity** — registry `search` matches name+description loosely; "postgres" returns Grafana stack generators too. Filter by reading `.name` and `.description`.
3. **Publisher trust** — `io.github.<owner>/...` maps to a public GitHub repo. Check repo stars and last commit (`curl -sS https://api.github.com/repos/<owner>/<repo> | jq -r '.stargazers_count, .pushed_at'`). Prefer official vendors (`com.devart/...`, `io.github.<the actual SaaS org>/...`).
4. **Version sanity** — `isLatest` true, version not 0.0.x unless nothing else exists.
5. **Secrets** — note which `environmentVariables` are `isRequired` / `isSecret`. Never put values in config; tell the user to export them.

Show 2-4 candidates with name, package, required env vars, repo, and one-line description — not a wall of 20.

## Convert to zero mcp.json

Config paths (project overrides user):

- `./.zero/mcp.json`
- `~/.config/zero/mcp.json`

Mapping from a stdio `packages[]` entry:

| registry field | zero field |
| --- | --- |
| `registryType: npm` + `runtimeHint: npx` | `"command": "npx"`, `"args": ["-y", "<identifier>@<version>"]` |
| `registryType: pypi` + `runtimeHint: uvx` | `"command": "uvx"`, `"args": ["<identifier>@<version>"]` |
| `registryType: oci` | `"command": "docker"`, `"args": ["run", "-i", "--rm", "<identifier>:<version>"]` |
| `runtimeArguments` (e.g. `-y`) | prepend to `args` |
| `packageArguments` | append after the identifier |
| `environmentVariables` | do **not** write values; tell the user to export them |

If `runtimeHint` is absent, infer from `registryType`: npm → `npx`, pypi → `uvx`. Omit `@<version>` if you want floating latest; pin it if the version looks unstable.

```json
{
  "mcpServers": {
    "sqlite": {
      "command": "npx",
      "args": ["-y", "mcp-sqlite-server@1.0.1"]
    }
  }
}
```

Rules: unique server name (kebab-case, domain-ish); never overwrite an existing entry without asking; never put API keys in `args` or `cwd`; `disabled: true` to stage a server without starting it.

## Verify, Then Tell the User to Restart

1. Confirm the command exists: `command -v npx uvx docker`.
2. Pre-warm the package — zero gives each MCP server 10s to complete the handshake (`internal/mcp/mcp.go:464`), and a cold `npx` download reliably exceeds that:
   `timeout 300 npx -y <identifier>@<version> --help` (or just run it once and kill it). Servers that hang waiting on stdin are fine — the download is done.
3. Validate: `zero doctor` (inside the zero repo: `go run . doctor`). Expect `✓ N MCP server(s) configured` and no `✗ mcp:` line. If it still times out, rerun once — the npm cache is now warm.
4. Report: file changed, server name, required env vars to export, and that zero must be restarted (MCP servers start at startup).

## Report Format

```
found: <name> (<registry name>) — <one-line purpose>
  package: <runtime> <identifier>@<version>   (<repo url>)
  needs:   ENV_A, ENV_B
added: .zero/mcp.json → "sqlite"
export ENV_A=... before restarting zero, then restart.
skipped: <name> — remote-only (streamable-http), zero is stdio-only
```

## When Nothing Fits

Say so plainly:

- No stdio package → "only a remote server exists; zero can't use it yet".
- Nothing in the registry → offer to check `awesome-mcp-servers`, or to write a small stdio server yourself.
- Server needs OAuth/browser login → not supported; suggest an API-key-based server instead.
