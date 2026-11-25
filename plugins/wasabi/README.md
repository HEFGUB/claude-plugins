# wasabi for Claude Code

Build and run business apps on wasabi from Claude Code. wasabi has one MCP
server per platform app, and the plugin connects to two:

- **Studio** (`https://<domain>/mcp/studio`): building an app, its artifacts,
  workflows, decisions, integrations, reports and dashboards, compiled,
  published and released;
- **Runtime** (`https://<domain>/mcp/runtime`): working in the released apps,
  starting and working cases, reading records.

Each one signs you in with wasabi and acts in the one organization you choose,
as you, with your profiles and teams.

## Install

You need [Bun](https://bun.sh): the plugin's compile check runs with it.
Without it the plugin still works, but Claude Code shows a hook error after
every artifact write.

```text
/plugin marketplace add HEFGUB/claude-plugins
/plugin install wasabi@wasabi
```

It asks for one setting, your installation's domain (your wasabi administrator
knows it, it is the address wasabi opens at): with `example.com`, the
Studio's server is `https://example.com/mcp/studio` and the Runtime's
`https://example.com/mcp/runtime`. Change it later with `/plugin configure
wasabi@wasabi`.

**Upgrading from 0.3.x**: the servers moved from `studio.<domain>/mcp` and
`app.<domain>/mcp` to the paths above, with the whole installation, which now
answers at its domain alone. Authenticate both servers once more after the
update (`/mcp`, the server, authenticate); the old sign-ins were for the old
addresses.

## Sign in

Run `/mcp`, choose `plugin:wasabi:studio` (then `plugin:wasabi:runtime`) and
authenticate. The browser opens wasabi's login, asks which organization to
grant, then says which app the client connects to and what it will do there.
Each server signs in on its own; grant both the same organization.
`/wasabi:status` says where each one is connected.

**Switching organizations** is signing in again: `/mcp` → the server → clear
authentication, then authenticate and choose the other one.

## Who may connect

- Your profiles must allow "Conectar Claude", and open the app (the Studio
  for a builder, the Runtime for anyone working cases).
- The installation's license must include the app's module: `mcp.studio`,
  `mcp.runtime`.
- Revoking the connection in Administración, Organización
  (`https://<domain>/admin`), or losing
  either permission, disconnects Claude at its next call.

## What it carries

- the `studio` and `runtime` MCP servers, each with `whoami` and
  `platform_guide`, and the Studio's `build_app` prompt;
- `/wasabi:build`, the tool for each step of the authoring loop and what to
  read in each answer (the rules themselves come from the servers);
- `/wasabi:status`;
- a hook that stops on compiler errors after `create_artifact`,
  `write_artifact` or `patch_artifact` (it runs with Bun).

## Developing it

`claude --plugin-dir plugins/wasabi` loads this directory directly. It does
not prompt for the domain: set it once with `/plugin manage` → `wasabi` →
configure, or both servers are skipped ("Plugin option `domain` isn't set"
in the debug log).

Bump `version` in `.claude-plugin/plugin.json` for every change you want
installed copies to pick up: a pinned version is how Claude Code decides
there is an update.

The platform repo keeps a copy of every tool name the skills and the hook
name, and its tests fail when one is renamed or removed; a change there is
the signal to change this plugin too. New tools are not caught that way:
when the servers gain an area, add it to `/wasabi:build`.
