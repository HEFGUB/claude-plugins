# bizagra plugins for Claude Code

The Claude Code marketplace for bizagra. It holds one plugin, `bizagra`, which
connects Claude Code to a bizagra installation so Claude can build business apps
in the Studio and work cases in the Runtime, as you, in the organization you
choose.

```text
/plugin marketplace add HEFGUB/claude-plugins
/plugin install bizagra@bizagra
```

It needs [Bun](https://bun.sh) on your machine for its compile check.

Coming from the plugin's former name, `wasabi`? See [Moving from the former
plugin](plugins/bizagra/README.md#moving-from-the-former-plugin): it is
removed and `bizagra` installed and signed in from scratch.

See [plugins/bizagra](plugins/bizagra/README.md) for signing in and what the
plugin carries.

In claude.ai or Claude Desktop you need no plugin: add the installation's
servers as custom connectors, `https://<domain>/mcp/studio` and
`https://<domain>/mcp/runtime`.

The code is public so anyone can read and use it; it is not open source. See
[LICENSE](LICENSE): use it unmodified, do not distribute changed copies.
