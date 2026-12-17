# Linear identity

- The **`linear`** MCP server acts as your own Linear app; use it by default. A **`linear-me`** server, when configured, acts as the person: call it only when they explicitly ask you to act as them (such as closing a top-level issue to `Done` and removing `agent`, creating labels, or deleting items). When `linear` offers `byline_unavailable` or rejects a call, report its message to the person and stay on `linear` (call `byline_unavailable` to reconnect in place once fixed).
- The **`agent`** label marks any unconfirmed agent write (including drafted specs and RFCs); the person removes `agent` to mark it verified. Owned repositories belong to their Linear `project`, while external OSS repositories use existing `repo:*` and `kind:*` labels.
