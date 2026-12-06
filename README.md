# Heaven for Cursor

[Heaven (heaven.dev)](https://heaven.dev) gives you persistent Linux virtual
machines, called Computers, with root access. Ask Cursor's agent to create a
Computer, run commands in it, move files in and out, publish its website,
take and restore snapshots, and share it with people.

A Computer keeps its disk and keeps running after the conversation ends.
Computers in a pool share their CPU, memory and storage, and a Computer's
website is private until you open it to others.

## What it adds

- **MCP server:** Heaven's hosted server, `https://heaven.dev/mcp`. Each
  Heaven command is a tool, such as `view`, `create`, `exec` and
  `snapshot_create`.
- **Skill:** `heaven`, which tells the agent how to work with Computers:
  find them first, follow changes until they finish, and ask before
  anything that loses data or buys capacity.

## Install

Install **Heaven** from
[cursor.directory](https://cursor.directory/plugins/heaven), or put this repository in
`~/.cursor/plugins/local/heaven` and reload Cursor. The first time the agent
uses Heaven, Cursor opens heaven.dev to sign in. Nothing else to configure:
there are no keys to paste.

## Try it

- "List my Heaven Computers and which are running"
- "Create a Computer called scratch and show its Linux version"
- "Take a snapshot of my Computer before I change it"

A command run through the hosted server can take up to 30 seconds and
returns up to 1 MiB of output. For longer work, the agent starts it in the
background and checks on it.

## Links

- [MCP docs](https://heaven.dev/docs/mcp)
- [Pricing](https://heaven.dev/pricing)
- [Support](https://heaven.dev/docs/support): support@heaven.dev
- [Privacy](https://heaven.dev/privacy) and [terms](https://heaven.dev/terms)

## License

Apache 2.0. See [LICENSE](LICENSE).
