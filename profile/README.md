<h1><picture><source media="(max-width: 600px)" srcset="assets/profile/hero-mobile.svg" /><img src="assets/profile/hero.svg" width="100%" alt="OpenCoven: AI that can stay." /></picture></h1>

**A home for your AI familiars.**

OpenCoven builds local-first tools for working with AI agents that have a name, a purpose, memory, and clear boundaries. Our goal is continuity: keeping the familiar and the work yours as models, tools, and sessions change.

<p align="center"><a href="https://opencoven.ai"><picture><source media="(max-width: 600px)" srcset="assets/profile/website-mobile.svg" /><img src="assets/profile/website.svg" width="50%" alt="Website. start here." /></picture></a><a href="https://docs.opencoven.ai"><picture><source media="(max-width: 600px)" srcset="assets/profile/docs-mobile.svg" /><img src="assets/profile/docs.svg" width="50%" alt="Documentation. read the guides." /></picture></a><br /><a href="https://discord.gg/opencoven"><picture><source media="(max-width: 600px)" srcset="assets/profile/discord-mobile.svg" /><img src="assets/profile/discord.svg" width="50%" alt="Discord. join the community." /></picture></a><a href="https://x.com/OpenCvn"><picture><source media="(max-width: 600px)" srcset="assets/profile/x-mobile.svg" /><img src="assets/profile/x.svg" width="50%" alt="X / @OpenCvn. follow updates." /></picture></a></p>

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/start-mobile.svg" /><img src="assets/profile/start.svg" width="100%" alt="Find your starting point" /></picture></h2>

<p align="center"><a href="https://github.com/OpenCoven/coven"><picture><source media="(max-width: 600px)" srcset="assets/profile/coven-mobile.svg" /><img src="assets/profile/coven.svg" width="50%" alt="Coven: Run coding agents in your project from the terminal.." /></picture></a><a href="https://github.com/OpenCoven/coven-cave"><picture><source media="(max-width: 600px)" srcset="assets/profile/cave-mobile.svg" /><img src="assets/profile/cave.svg" width="50%" alt="Coven Cave: Manage familiar chats, tasks, and agent work.." /></picture></a><br /><a href="https://github.com/OpenCoven/chat"><picture><source media="(max-width: 600px)" srcset="assets/profile/chat-mobile.svg" /><img src="assets/profile/chat.svg" width="50%" alt="Coven Chat: Chat with familiars through the local Coven CLI.." /></picture></a><a href="https://github.com/OpenCoven/open-sesame"><picture><source media="(max-width: 600px)" srcset="assets/profile/sesame-mobile.svg" /><img src="assets/profile/sesame.svg" width="50%" alt="Open Sesame: Bring notes, tasks, tools, and terminals together.." /></picture></a></p>

Coven works with Codex, Claude Code, and GitHub Copilot CLI. Cave has a native iOS companion. Open Sesame includes a macOS companion and a PTY/SSH bridge.

> [!NOTE]
> OpenCoven is in active development. Platform support, installation requirements, and readiness differ by project. Follow each repository's current README and release notes; a preview or source build is not a promise of a finished integration.

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/cli-mobile.svg" /><img src="assets/profile/cli.svg" width="100%" alt="Start with Coven" /></picture></h2>

Install the CLI and check your environment:

```bash
npm install -g @opencoven/cli
coven doctor
```

Then launch a coding session inside your project:

```bash
cd my-project
coven setup codex
coven daemon start
coven run codex "fix the failing tests"
coven sessions
```

The CLI supports macOS, glibc-based Linux x64, and Windows x64. Provider login and harness setup are separate from installing Coven. See the [installation guide](https://docs.opencoven.ai/docs/guide/install).

Prefer an app? Follow the installation instructions for [Cave](https://github.com/OpenCoven/coven-cave#install), [Chat](https://github.com/OpenCoven/chat), or [Open Sesame](https://github.com/OpenCoven/open-sesame). Open Sesame's native host is currently macOS; its browser preview does not provide local machine access.

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/architecture-mobile.svg" /><img src="assets/profile/architecture.svg" width="100%" alt="What holds it together" /></picture></h2>

- **Identity with continuity.** The [Familiar Contract](https://github.com/OpenCoven/familiar-contract) is a draft open specification for named identity, defined purpose, bounded authority, persistent memory, and a protected relationship with a person.
- **Authority outside the agent.** Coven's local daemon owns session boundaries. [Threads](https://github.com/OpenCoven/coven-threads) supplies protected-authority validation contracts; full conformance remains subject to its documented limits.
- **Visible work.** Project-scoped sessions, durable records, and inspectable activity make agent work easier to follow and steer.
- **Choice of harness.** Coven provides shared session infrastructure rather than replacing every coding tool with a single provider.

Explore the [documentation](https://docs.opencoven.ai), [brand system](https://github.com/OpenCoven/brand), or [full repository collection](https://github.com/orgs/OpenCoven/repositories).

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/contribute-mobile.svg" /><img src="assets/profile/contribute.svg" width="100%" alt="Build with us" /></picture></h2>

Start with the repository you use. Read its contribution instructions, pick a focused issue, and tell us what you tested.

- [Find good first issues](https://github.com/search?q=org%3AOpenCoven+label%3A%22good+first+issue%22+state%3Aopen&type=issues)
- Read the [contribution guide](https://github.com/OpenCoven/.github/blob/main/CONTRIBUTING.md), including DCO sign-off
- [Join the Discord](https://discord.gg/opencoven) to discuss ideas and share your work
- Report vulnerabilities **privately** through the [security policy](https://github.com/OpenCoven/.github/blob/main/SECURITY.md), not a public issue

Our [code of conduct](https://github.com/OpenCoven/.github/blob/main/CODE_OF_CONDUCT.md) applies across OpenCoven spaces. For help, see [support](https://github.com/OpenCoven/.github/blob/main/SUPPORT.md).
