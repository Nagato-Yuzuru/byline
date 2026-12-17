# byline (Claude Code plugin)

Bundles the `byline` Linear MCP proxy configuration (`byline serve --app claude`), identity-routing guidance, and skills (`write-issue`, `work-issue`) so Claude Code acts as a dedicated Linear OAuth app rather than your personal account.

## Prerequisites and Setup

1. Install the `byline` CLI binary onto `PATH`.
2. Configure `[apps.claude]` in `$XDG_CONFIG_HOME/byline/config.toml` and mint an app token with `byline token refresh --app claude`. See the root [README.md](../../README.md) for OAuth app setup details.

## Install

```sh
/plugin install byline --marketplace Nagato-Yuzuru/byline
```
