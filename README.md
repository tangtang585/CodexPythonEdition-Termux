# Codex Python Edition — Termux

A Python-first, independent coding-agent CLI for Android Termux.

> This is not the official OpenAI Codex CLI and does not claim full feature parity.

## Source package

The full verified source package is being added to this repository. The project includes the CLI, Python agent runtime, ChatGPT sign-in bridge, Termux installer, and automated tests.

## Install

Once the source package is committed, download it from this repository and run:

```bash
chmod +x install.sh
./install.sh
```

The installer checks GitHub's latest published release before updating. No GitHub release is published yet; Android/Termux end-to-end testing is still pending.

## Verification status

The current 0.3.1 candidate passed 7 automated unit tests, Python compilation, Node syntax checking, Bash syntax checking, and ZIP integrity checking in a development container. This does not establish successful ChatGPT sign-in or full agent operation on a real Android/Termux device.

## Safety and limitations

- File writes and shell commands require approval by default.
- MCP stdio servers run locally with Termux permissions.
- The workspace boundary is an application-level restriction, not an OS sandbox.
- Delegated subagents run sequentially, not as parallel cloud workers.

This project is independent and is not affiliated with or endorsed by OpenAI.
