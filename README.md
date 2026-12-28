# Orchestrator

Conduct your coding agents, from plan to merge.

Orchestrator is a free desktop app for Mac. You describe a task and an agent writes a plan. Once you approve it, agents implement, test and review the change on a branch of its own, and you merge the result. It works with Claude Code, Codex, GitHub Copilot and Grok Build, and each role can run on a different one. The app is in English and Polish.

![The board: tasks in the columns Queued, Planning, Needs you, Implementing and Testing](screenshots/board.webp)

This page holds the app, its licences and its issues. Orchestrator isn't open source, so the code isn't here; the "Source code" archives that GitHub adds to every release hold only these files.

## What you need

- A Mac with Apple silicon (M1 or newer).
- Git. On a Mac, `xcode-select --install` in a terminal installs it.
- At least one of these command-line tools, installed and signed in, with an account at its provider: Claude Code (`claude`), Codex (`codex`), GitHub Copilot (`copilot`), Grok Build (`grok`).

## Install

1. Download the `.dmg` file of the newest version from [Releases](https://github.com/felislynx-silae/orchestrator/releases).
2. Open it and drag Orchestrator into Applications.
3. Start Orchestrator. The first screen shows which agents it found.

If macOS says it can't check the app, read the release notes of your version: they say whether it is signed, and what to do if it isn't.

To check the download, compare the output of `shasum -a 256 <the .dmg file>` with the `.sha256` file next to it.

The app doesn't look for updates. App settings > **About** shows your version and links to the releases here. To update, replace the app in Applications; your settings and tasks stay.

## Your first task

1. Add a project: a folder with a git repository that has at least one commit.
2. Create a task: a title and what you want. In the same form you can choose the agents and set a test command, such as `npm test`.
3. The task waits under **Needs you** when the plan is ready. Read it, edit it if you like, and approve it, or say what should change.
4. Agents implement, test and review. Questions and refused commands come to you.
5. When the task is ready, look at its branch and merge it, in the app or with your own git tool.

![A plan waiting for approval](screenshots/plan.webp)

## Where your data is

| What | Where |
|---|---|
| Settings, list of projects, logs | `~/Library/Application Support/Orchestrator/` |
| Plans, prompts, reviews and logs of tasks | `.orchestrator/tasks/` in the project |
| Project settings | `.orchestrator/` in the project |
| Working folders of tasks | `<project>.worktrees/` next to the project |

Orchestrator itself sends nothing anywhere and collects no data. The agents do send data: your task, their prompts and the project files they read go to the provider of the agent (Anthropic, OpenAI, GitHub or xAI), under your own account and that provider's terms. MCP servers you tick and your test command can use the network too.

To remove the app, delete it from Applications, and delete the folders above if you don't want to keep your tasks. Clean up a task's worktree in the app first, so git forgets it too.

## Problems and ideas

Open an [issue](https://github.com/felislynx-silae/orchestrator/issues). Issues are public: leave out code, names and logs that shouldn't be.

Found a security hole? Don't open an issue. Use **Security** > **Report a vulnerability** on this page, which only we can read.

## Licence

© 2026 LynxIT. Free to use for private and commercial work, all rights reserved: see [LICENSE](LICENSE). The components from others are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Claude Code, Codex, GitHub Copilot and Grok Build are products of their owners. LynxIT isn't connected to these companies.
