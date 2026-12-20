# Possible future improvements

## Supabase December 2026 update

- **Improve troubleshooting with Connected Logs and CLI v3.** Use Supabase logs to investigate checkout, kitchen updates, and assistant budget operations. If tracing across Cloudflare and Supabase is useful, capture the Supabase request ID alongside the Worker's request ID. [Connected Logs](https://supabase.com/blog/connected-logs-find-the-root-cause-faster) · [CLI logs](https://supabase.com/docs/guides/observability/cli-logs)
- **Evaluate scoped MCP access for debugging.** If Codex needs to inspect hosted logs, check whether the connection supports read-only access scoped to the Last Slice project. [Scoped MCP access](https://supabase.com/blog/scoped-access-for-supabase-mcp)
- **Revisit Realtime Replay if tracking needs faster updates or reconnect history.** The [tracking spec](007-customer-order-tracking/spec.md) uses 15-second foreground polling. Before adopting Replay, define per-order subscription authorization and event retention consistent with demo-order expiry. [Realtime Replay](https://supabase.com/features/realtime-replay)

Revisit Storage versioning if Last Slice starts storing assets in Supabase, Trusted Partner access if a partner needs database access, and the Flutter SDK if a future spec calls for direct client integration. [Launch Week 16](https://supabase.com/launch-week)
