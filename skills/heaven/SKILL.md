---
name: heaven
description: "Use Heaven's tools when someone wants a persistent Linux machine (a Heaven Computer) created, managed or used: running commands in it, moving files, publishing its website, sharing it, or taking and restoring snapshots."
---

# Heaven

Heaven runs persistent Linux virtual machines, called Computers, with root
access. Computers live in pools, which share CPU, memory and storage. A
Computer keeps its disk and keeps running after the conversation ends.

## Find what exists first

- Call `view` to list the person's Computers before acting on one, and use
  the names it returns. `pool_view` shows their pools and the room left in
  each.
- Ask which Computer they mean when the name is unclear. Never guess.

## Changes and operations

- A change such as `create`, `start`, `stop` or `snapshot_create` waits up
  to 15 seconds and returns its operations. If one is still running, read it
  again with `operation_view` before saying it is done.
- Check `isError` and each operation's state before telling the person it
  worked.
- `delete`, `reset` and `snapshot_restore` lose data. Say what will be lost
  and get a clear yes first. Take a snapshot with `snapshot_create` before a
  risky change.

## Running commands

- `exec` runs a shell command in a Computer and returns its output and exit
  code. A command can run for 30 seconds and return up to 1 MiB of output.
- For longer work, start it in the background (`nohup CMD > job.log 2>&1 &`)
  and read `job.log` with a later `exec`.
- `exec` also uploads and downloads one file at a time.

## Websites and sharing

- A Computer's website is private until someone opens it. `website` sets who
  can open it and which port it serves; `access` shows its address and who
  can reach it.
- `share_add` shares a Computer with people by email. Confirm the addresses
  and the role first: root grants SSH access.

## Capacity

Buying capacity or credit charges the person's account. Buy only when they
ask, say what it costs, and get a clear yes first. If `create` is refused
for lack of room, say so, and show the room each pool has left with
`pool_view`.

## Questions about Heaven

Use `docs_search` to answer questions about how Heaven works, and quote what
it returns rather than guessing.
