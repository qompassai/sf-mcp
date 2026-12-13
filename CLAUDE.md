# CLAUDE.md — sf-mcp

Read `AGENTS.md` first: it is the primary instruction file for this
repo. Do not assume another instruction file was auto-loaded. If
anything here conflicts with `AGENTS.md`, surface the conflict instead
of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills discovery: Claude Code skills, if added for this repo, live
  under `.claude/skills/`. The evidence pack shows no such directory
  today, so do not assume repo-local skills exist.
- Memory: repo memory belongs under `.agents/memory/` (see
  `AGENTS.md`).
- Preferred verification route, per the evidence: `nix flake check`
  (evaluates the devShell — the hermetic gate this stack supports
  today, per `flake.nix`).
- Keep the client/server distinction from `AGENTS.md` exact: this is
  a client module speaking JSON-RPC over HTTPS to Salesforce-hosted
  servers; it is not a server and spawns none. Never log a token, and
  keep the `:SfMcpCall` confirmation behaviour intact.
