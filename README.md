# Heaven for Cursor

[Heaven](https://heaven.dev) gives each coding agent an isolated Linux VM.
Run a test suite, disconnect and come back for the result. Save files in
`/work` for a fresh boot, or pause a standard sandbox to resume its processes.
Nested sandboxes support file saves only.

The skill helps the agent check the selected project's sandboxes, follow
queued work and confirm a save. Closing the conversation leaves a running
sandbox active until you stop it, its end time comes or it pauses because
nothing uses it.

The plugin includes the Heaven skill and the hosted MCP server at
`https://heaven.dev/mcp`. You choose a project during browser sign-in.

## Install

Install **Heaven** from
[Grok Build Directory](https://grok-build.directory/plugins/heaven), or put this repository in
`~/.cursor/plugins/local/heaven` and reload Cursor. The first time the agent
uses Heaven, Cursor opens heaven.dev to sign in. Nothing else to configure:
there are no keys to paste.

Choose your project in the browser as a member or owner. **Full access** is
selected, so the agent can run commands, change files, create, copy and
delete sandboxes, save snapshots and open private previews. Running
sandboxes use project credit. Choose **Read-only** to let it only look. To
change your choice later, reconnect. Existing installations need a new
sign-in, also for copies and previews.

## Try it

- Which sandboxes in my project are running?
- Create a sandbox and check its Linux version.
- Stop that sandbox and keep the files. You can end its running processes.
- Copy that stopped sandbox, then serve the app on port 3000 and show it to me.

## Links

- [MCP docs](https://heaven.dev/docs/mcp)
- [Pricing](https://heaven.dev/docs/spending)
- [Support](https://heaven.dev/docs/support): support@heaven.dev
- [Privacy](https://heaven.dev/privacy) and [terms](https://heaven.dev/terms)

## License

Apache 2.0. See `LICENSE`.
