# OpenCoven field guide

[Back to the illustrated organization profile](https://github.com/OpenCoven).

A home for your AI familiars. OpenCoven builds local-first tools for working with AI agents that have a name, a purpose, memory, and clear boundaries. Our goal is continuity: keeping the familiar and the work yours as models, tools, and sessions change.

## In the spotlight

- [Coven: Run local agent sessions (start here).](https://github.com/OpenCoven/coven)

- [Coven Cave: Work with your familiars (desktop app).](https://github.com/OpenCoven/coven-cave)

- [Coven Code: Explore the coding terminal (rust engine).](https://github.com/OpenCoven/coven-code)

- [Psyche: Inspect orchestration receipts (experimental).](https://github.com/OpenCoven/psyche)

**Ready to try:** [Coven quickstart](https://docs.opencoven.ai/docs/guide/install) · [Download Cave](https://github.com/OpenCoven/coven-cave/releases/latest) · [Coven Code releases](https://github.com/OpenCoven/coven-code/releases)

**Worth watching:** [Psyche’s two-worker recovery evidence](https://github.com/OpenCoven/psyche/issues/98#issuecomment-7427004733) shows receipt recovery without rerunning either worker on the tested macOS pair. It is experimental, not a general cancellation or deployment guarantee. [OpenCoven UI](https://github.com/OpenCoven/ui) also has a [published component archive](https://github.com/OpenCoven/ui/releases/tag/ui-v0.1.5) if you’re building an interface.

- [Website. start here.](https://opencoven.ai)

- [Documentation. read the guides.](https://docs.opencoven.ai)

- [Discord. join the community.](https://discord.gg/opencoven)

- [X / @OpenCvn. follow updates.](https://x.com/OpenCvn)

## Find your starting point

- [Coven: Run coding agents in your project from the terminal.](https://github.com/OpenCoven/coven)

- [Coven Cave: Manage familiar chats, tasks, and agent work.](https://github.com/OpenCoven/coven-cave)

- [Coven Chat: Chat with familiars through the local Coven CLI.](https://github.com/OpenCoven/chat)

- [Open Sesame: Bring notes, tasks, tools, and terminals together.](https://github.com/OpenCoven/open-sesame)

Coven works with Codex, Claude Code, and GitHub Copilot CLI. Cave has a native iOS companion. Open Sesame includes a macOS companion and a PTY/SSH bridge.

> [!NOTE]
> OpenCoven is in active development. Platform support, installation requirements, and readiness differ by project. Follow each repository's current README and release notes; a preview or source build is not a promise of a finished integration.

## Start with Coven

### Install and check the CLI.

```bash
npm install -g @opencoven/cli
coven doctor
```

### Launch a session in your project.

```bash
cd my-project
coven setup codex
coven daemon start
coven run codex "fix the failing tests"
coven sessions
```

The CLI supports macOS, glibc-based Linux x64, and Windows x64. Provider login and harness setup are separate from installing Coven. See the [installation guide](https://docs.opencoven.ai/docs/guide/install).

Prefer an app? Follow the installation instructions for [Cave](https://github.com/OpenCoven/coven-cave#install), [Chat](https://github.com/OpenCoven/chat), or [Open Sesame](https://github.com/OpenCoven/open-sesame). Open Sesame's native host is currently macOS; its browser preview does not provide local machine access.

## What holds it together

- [Familiar Contract: draft specification for named identity, defined purpose, bounded authority, persistent memory, and a protected relationship with a person.](https://github.com/OpenCoven/familiar-contract)

- [Threads supplies protected-authority validation contracts. Coven’s daemon owns session boundaries. Conformance remains subject to documented limits.](https://github.com/OpenCoven/coven-threads)

- [Visible work: read about project-scoped sessions, durable records, and inspectable activity.](https://docs.opencoven.ai)

- [Choice of harness: Coven provides shared session infrastructure without replacing each coding tool.](https://github.com/OpenCoven/coven)

The Familiar Contract is a draft. Threads conformance remains subject to its documented limits.

Explore the [documentation](https://docs.opencoven.ai), [brand system](https://github.com/OpenCoven/brand), or [full repository collection](https://github.com/orgs/OpenCoven/repositories).

## Build with us

Start with the repository you use. Read its contribution instructions, pick a focused issue, and tell us what you tested.

- [Find good first issues. Pick a focused task you can test.](https://github.com/search?q=org%3AOpenCoven+label%3A%22good+first+issue%22+state%3Aopen&type=issues)

- [Read the contribution guide, including DCO sign-off.](https://github.com/OpenCoven/.github/blob/main/CONTRIBUTING.md)

- [Join the Discord to discuss ideas and share your work.](https://discord.gg/opencoven)

- [Report vulnerabilities privately through the security policy, not a public issue.](https://github.com/OpenCoven/.github/blob/main/SECURITY.md)

Report vulnerabilities **privately**, not in public issues.

- [Read the code of conduct, which applies across OpenCoven spaces.](https://github.com/OpenCoven/.github/blob/main/CODE_OF_CONDUCT.md)

- [Get support for an OpenCoven project.](https://github.com/OpenCoven/.github/blob/main/SUPPORT.md)

