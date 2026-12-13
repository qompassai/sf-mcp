# AGENTS.md — sf-mcp

## What this repo is

sf-mcp is a Salesforce Hosted MCP client for Neovim, written in Lua.
Salesforce hosts the MCP servers; this module is the **client**. It
connects Neovim to the hosted servers over Streamable HTTP (MCP
protocol `2025-06-18`), lists their tools, and calls them as the
signed-in Salesforce user — SObject reads and writes, Flows, Apex
invocable actions, Data 360, Prompt Builder, and API discovery —
without leaving the editor.

This is not an MCP server, and it does not spawn one: a remote hosted
server cannot be started locally, so the module speaks JSON-RPC over
HTTPS directly instead of the stdio transport used for local MCP
servers.

Status per `README.md`: built and validated as a module. Org-side
activation is not yet done — connecting to a live org still requires
the one-time Salesforce setup in `SETUP.md`, and nothing in this
repository has been run against a production org.

## Layout

- `lua/` — the Lua module
- `tris/` — TRIS worksheets/material at the repo root (per the root
  listing)
- `README.md` — overview, auth, bounds, and the known-servers table
- `SETUP.md` — the one-time org-side setup (activating a hosted MCP
  server, creating an External Client App with the `mcp_api` scope,
  completing the browser OAuth flow once, Flex Credits)

Known servers named in the README: `api-catalog`, `data-360`, `flows`,
`invocable-actions`, `prompt-builder`, `sobject-all`,
`sobject-deletes`, `sobject-mutations`.

## Conventions the evidence states

- **Auth:** OAuth 2.0 + PKCE through a Salesforce External Client App
  (Connected Apps are rejected by the MCP gateway). JWT-based access
  tokens, refreshed automatically. Credentials live in `pass`; the
  module never stores a client secret and never logs a token. (The
  specific `pass` entry names are in `README.md` — read them there,
  do not copy them into code or logs.)
- **Confirmation:** `:SfMcpCall` always asks for confirmation before
  executing a tool.
- **Bounds:** responses are capped at 8 MiB, HTTP calls time out at
  30 s, and tool results are truncated for display.

## Build / verification

`flake.nix` provides the dev environment (Lua 5.4 + luarocks in the
devShell, per the flake's package list):

- `nix develop` — dev shell with the pinned toolchain (inputs pinned
  in `flake.lock`)
- `nix flake check` — evaluates the shell; in the flake's words, "the
  hermetic gate this stack supports today"

The evidence pack shows no test runner or Neovim command beyond
`:SfMcpCall`; do not invent others.

## Memory and skills

- Repo memory, if present, belongs under `.agents/memory/`; check
  there before starting work.
- Skills slots: `.agents/skills/` for agent skills in this repo's
  layout; the evidence pack shows no repo-local skills directory, so
  look before relying on one.
