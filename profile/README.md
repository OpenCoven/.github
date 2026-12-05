<h1><picture><source media="(max-width: 600px)" srcset="assets/profile/hero-mobile.svg" /><img src="assets/profile/hero.svg" width="100%" alt="OpenCoven: AI that can stay." /></picture></h1>

<picture><source media="(max-width: 600px)" srcset="assets/profile/field-guide-mobile.svg" /><img src="assets/profile/field-guide.svg" width="100%" alt="A home for your AI familiars. OpenCoven builds local-first tools for working with AI agents that have a name, a purpose, memory, and clear boundaries. Our goal is continuity: keeping the familiar and the work yours as models, tools, and sessions change." /></picture>

## In the spotlight

<p align="center"><a href="https://github.com/OpenCoven/coven"><picture><source media="(max-width: 600px)" srcset="assets/profile/spotlight-coven-mobile.svg" /><img src="assets/profile/spotlight-coven.svg" width="50%" alt="Coven: Run local agent sessions (start here)." /></picture></a><a href="https://github.com/OpenCoven/coven-cave"><picture><source media="(max-width: 600px)" srcset="assets/profile/spotlight-cave-mobile.svg" /><img src="assets/profile/spotlight-cave.svg" width="50%" alt="Coven Cave: Work with your familiars (desktop app)." /></picture></a><br /><a href="https://github.com/OpenCoven/coven-code"><picture><source media="(max-width: 600px)" srcset="assets/profile/spotlight-code-mobile.svg" /><img src="assets/profile/spotlight-code.svg" width="50%" alt="Coven Code: Explore the coding terminal (rust engine)." /></picture></a><a href="https://github.com/OpenCoven/psyche"><picture><source media="(max-width: 600px)" srcset="assets/profile/spotlight-psyche-mobile.svg" /><img src="assets/profile/spotlight-psyche.svg" width="50%" alt="Psyche: Inspect orchestration receipts (experimental)." /></picture></a></p>

**Ready to try:** [Coven quickstart](https://docs.opencoven.ai/docs/guide/install) · [Download Cave](https://github.com/OpenCoven/coven-cave/releases/latest) · [Coven Code releases](https://github.com/OpenCoven/coven-code/releases)

**Worth watching:** [Psyche’s two-worker recovery evidence](https://github.com/OpenCoven/psyche/issues/98#issuecomment-7427004733) shows receipt recovery without rerunning either worker on the tested macOS pair. It is experimental, not a general cancellation or deployment guarantee. [OpenCoven UI](https://github.com/OpenCoven/ui) also has a [published component archive](https://github.com/OpenCoven/ui/releases/tag/ui-v0.1.5) if you’re building an interface.

<p align="center"><a href="https://opencoven.ai"><picture><source media="(max-width: 600px)" srcset="assets/profile/website-mobile.svg" /><img src="assets/profile/website.svg" width="50%" alt="Website. start here." /></picture></a><a href="https://docs.opencoven.ai"><picture><source media="(max-width: 600px)" srcset="assets/profile/docs-mobile.svg" /><img src="assets/profile/docs.svg" width="50%" alt="Documentation. read the guides." /></picture></a><br /><a href="https://discord.gg/opencoven"><picture><source media="(max-width: 600px)" srcset="assets/profile/discord-mobile.svg" /><img src="assets/profile/discord.svg" width="50%" alt="Discord. join the community." /></picture></a><a href="https://x.com/OpenCvn"><picture><source media="(max-width: 600px)" srcset="assets/profile/x-mobile.svg" /><img src="assets/profile/x.svg" width="50%" alt="X / @OpenCvn. follow updates." /></picture></a></p>

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/start-mobile.svg" /><img src="assets/profile/start.svg" width="100%" alt="Find your starting point" /></picture></h2>

<p align="center"><a href="https://github.com/OpenCoven/coven"><picture><source media="(max-width: 600px)" srcset="assets/profile/coven-mobile.svg" /><img src="assets/profile/coven.svg" width="50%" alt="Coven: Run coding agents in your project from the terminal." /></picture></a><a href="https://github.com/OpenCoven/coven-cave"><picture><source media="(max-width: 600px)" srcset="assets/profile/cave-mobile.svg" /><img src="assets/profile/cave.svg" width="50%" alt="Coven Cave: Manage familiar chats, tasks, and agent work." /></picture></a><br /><a href="https://github.com/OpenCoven/chat"><picture><source media="(max-width: 600px)" srcset="assets/profile/chat-mobile.svg" /><img src="assets/profile/chat.svg" width="50%" alt="Coven Chat: Chat with familiars through the local Coven CLI." /></picture></a><a href="https://github.com/OpenCoven/open-sesame"><picture><source media="(max-width: 600px)" srcset="assets/profile/sesame-mobile.svg" /><img src="assets/profile/sesame.svg" width="50%" alt="Open Sesame: Bring notes, tasks, tools, and terminals together." /></picture></a></p>

Coven works with Codex, Claude Code, and GitHub Copilot CLI. Cave has a native iOS companion. Open Sesame includes a macOS companion and a PTY/SSH bridge.

> [!NOTE]
> OpenCoven is in active development. Platform support, installation requirements, and readiness differ by project. Follow each repository's current README and release notes; a preview or source build is not a promise of a finished integration.

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/cli-mobile.svg" /><img src="assets/profile/cli.svg" width="100%" alt="Start with Coven" /></picture></h2>

<h3><picture><source media="(max-width: 600px)" srcset="assets/profile/install-flow-mobile.svg" /><img src="assets/profile/install-flow.svg" width="100%" alt="Install and check the CLI." /></picture></h3>

```bash
npm install -g @opencoven/cli
coven doctor
```

<h3><picture><source media="(max-width: 600px)" srcset="assets/profile/launch-flow-mobile.svg" /><img src="assets/profile/launch-flow.svg" width="100%" alt="Launch a session in your project." /></picture></h3>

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

<p align="center"><a href="https://github.com/OpenCoven/familiar-contract"><picture><source media="(max-width: 600px)" srcset="assets/profile/identity-panel-mobile.svg" /><img src="assets/profile/identity-panel.svg" width="50%" alt="Familiar Contract: draft specification for named identity, defined purpose, bounded authority, persistent memory, and a protected relationship with a person." /></picture></a><a href="https://github.com/OpenCoven/coven-threads"><picture><source media="(max-width: 600px)" srcset="assets/profile/authority-panel-mobile.svg" /><img src="assets/profile/authority-panel.svg" width="50%" alt="Threads supplies protected-authority validation contracts. Coven’s daemon owns session boundaries. Conformance remains subject to documented limits." /></picture></a><br /><a href="https://docs.opencoven.ai"><picture><source media="(max-width: 600px)" srcset="assets/profile/evidence-panel-mobile.svg" /><img src="assets/profile/evidence-panel.svg" width="50%" alt="Visible work: read about project-scoped sessions, durable records, and inspectable activity." /></picture></a><a href="https://github.com/OpenCoven/coven"><picture><source media="(max-width: 600px)" srcset="assets/profile/harness-panel-mobile.svg" /><img src="assets/profile/harness-panel.svg" width="50%" alt="Choice of harness: Coven provides shared session infrastructure without replacing each coding tool." /></picture></a></p>

The Familiar Contract is a draft. Threads conformance remains subject to its documented limits.

Explore the [documentation](https://docs.opencoven.ai), [brand system](https://github.com/OpenCoven/brand), or [full repository collection](https://github.com/orgs/OpenCoven/repositories).

<h2><picture><source media="(max-width: 600px)" srcset="assets/profile/contribute-mobile.svg" /><img src="assets/profile/contribute.svg" width="100%" alt="Build with us" /></picture></h2>

Start with the repository you use. Read its contribution instructions, pick a focused issue, and tell us what you tested.

<p align="center"><a href="https://github.com/search?q=org%3AOpenCoven+label%3A%22good+first+issue%22+state%3Aopen&amp;type=issues"><picture><source media="(max-width: 600px)" srcset="assets/profile/issue-link-mobile.svg" /><img src="assets/profile/issue-link.svg" width="50%" alt="Find good first issues. Pick a focused task you can test." /></picture></a><a href="https://github.com/OpenCoven/.github/blob/main/CONTRIBUTING.md"><picture><source media="(max-width: 600px)" srcset="assets/profile/guide-link-mobile.svg" /><img src="assets/profile/guide-link.svg" width="50%" alt="Read the contribution guide, including DCO sign-off." /></picture></a><br /><a href="https://discord.gg/opencoven"><picture><source media="(max-width: 600px)" srcset="assets/profile/community-link-mobile.svg" /><img src="assets/profile/community-link.svg" width="50%" alt="Join the Discord to discuss ideas and share your work." /></picture></a><a href="https://github.com/OpenCoven/.github/blob/main/SECURITY.md"><picture><source media="(max-width: 600px)" srcset="assets/profile/security-link-mobile.svg" /><img src="assets/profile/security-link.svg" width="50%" alt="Report vulnerabilities privately through the security policy, not a public issue." /></picture></a></p>

Report vulnerabilities **privately**, not in public issues.

<p align="center"><a href="https://github.com/OpenCoven/.github/blob/main/CODE_OF_CONDUCT.md"><picture><source media="(max-width: 600px)" srcset="assets/profile/conduct-link-mobile.svg" /><img src="assets/profile/conduct-link.svg" width="50%" alt="Read the code of conduct, which applies across OpenCoven spaces." /></picture></a><a href="https://github.com/OpenCoven/.github/blob/main/SUPPORT.md"><picture><source media="(max-width: 600px)" srcset="assets/profile/support-link-mobile.svg" /><img src="assets/profile/support-link.svg" width="50%" alt="Get support for an OpenCoven project." /></picture></a></p>
