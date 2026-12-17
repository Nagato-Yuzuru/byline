# byline

A personal control plane for coding agents built on Linear. It wraps Linear's hosted MCP (`https://mcp.linear.app/mcp`) in a local stdio proxy and bundles harness skills (`write-issue`, `work-issue`) so agents track work privately in Linear instead of publishing to GitHub.

- **App-only identity.** Agents act as Linear OAuth apps (one per harness) rather than your personal account, so Linear natively separates agent work from human decisions.
- **Self-contained tickets.** Issues carry enough context alongside the target repository and Linear links for any agent on any harness or device to pick up work without prior conversation memory.
- **Inbox-driven attention.** Routine progress stays quiet. Blockers, decisions, and final acceptance surface in your Linear Inbox via `@mention` comments.
- **Human-owned boundaries.** Deletion, external sharing or code-host actions, workspace structure, and top-level acceptance stay with you. Tools Linear adds later stay hidden until reviewed; `byline tools --app <app>` lists each tool with its decision.

## Install CLI

Download a release archive from GitHub Releases onto `PATH`, or install with Go:

```sh
go install github.com/Nagato-Yuzuru/byline/cmd/byline@latest
```

## Configure Linear OAuth Apps

Create one OAuth application per harness in **Linear Settings -> API -> OAuth Applications** and enable **Client credentials tokens** (`actor=app`, scopes `read,write,app:assignable,app:mentionable`).

Add each app's Client ID (and optional tool filter overrides) in `$XDG_CONFIG_HOME/byline/config.toml` (default `~/.config/byline/config.toml`):

```toml
[apps.agy]
client_id = "<antigravity-app-client-id>"

[apps.claude]
client_id = "<claude-app-client-id>"

[tools]
deny = []   # hides matching tools; outranks the catalog
allow = []  # exposes matching tools; outranks deny and the catalog
```

Check the resolved settings and mint a 30-day access token into `$XDG_STATE_HOME/byline/<app>.token` (`0600`):

```sh
byline config check --app agy
byline token refresh --app agy
```

`token refresh` reads the Client Secret from `--client-secret-file` (`-` for stdin), `BYLINE_CLIENT_SECRET`, or an interactive terminal prompt without echo. It writes the new token atomically before revoking the replaced token.

## Harness Plugins

Each plugin configures `byline serve --app <harness>`, identity-routing guidance, and two skills (`write-issue` and `work-issue`). The proxy appears to the agent as the `linear` MCP server. To let an agent act as you on request, add your personal connection under the name `linear-me` with `ask` permissions in the harness.

### Antigravity (`--app agy`)

```sh
agy plugin install https://github.com/Nagato-Yuzuru/byline/tree/main/plugins/agy
# or from a local checkout:
agy plugin install ./plugins/agy
```

### Claude Code (`--app claude`)

```sh
/plugin install byline --marketplace Nagato-Yuzuru/byline
```

## Development

Canonical skills live in `skills/`. Regenerate both plugin bundles after editing `skills/` or `internal/plugin`:

```sh
go generate ./...
go test -race -count=1 ./...
```
