## 👋 Hi, I'm Brenno

I build tooling for AI coding agents, and I build with them.

I'm a Senior iOS Engineer at [Trade Republic](https://traderepublic.com) in Berlin. Over a decade in mobile, most of it on Apple platforms: Swift and Objective-C across iOS and macOS, and before this the Apple low-level team at NordVPN.

### 🛠️ Tooling for agents

**🧠 [obsidian-mind](https://github.com/breferrari/obsidian-mind)**

An Obsidian vault that gives coding agents memory that survives between sessions. It started with a small problem: at review time I could never remember what I'd shipped. Hooks own the environment and the agent owns the content, and the vault runs as an MCP server, so a session in any other repo can search it and record back. Works with Claude Code, Codex CLI and Gemini CLI.

**👁️ [vigia](https://github.com/breferrari/vigia)**

A live diff monitor for the terminal pane beside your coding agent. It's a monitor, not a review tool: correct with no input from you, and cheap enough to leave open for a week. Click a line, type one sentence, and it goes to the agent that wrote that line. Under 50 ms to first paint and zero wakeups while idle, each with a test that fails the build. Pure Rust.

**🔭 [lens](https://github.com/breferrari/lens)**

When several agents run at once, one of them is usually stopped, waiting for an answer in a pane I'm not looking at. Lens is a pane for the [Rex](https://www.superlogical.com/rex) terminal that puts those questions at the top and types my answer into the right session. Every action is a button, so I can answer from my phone. There's no model in it, so watching costs no tokens. A prototype for now, in one JavaScript file.

**🧰 [xcrew](https://github.com/breferrari/xcrew)**

Xcode's three MCP servers (Apple's Xcode MCP, MobileBuildMCP and Sosumi for the docs) working as one crew inside Claude Code. On their own they overlap, misroute and bury the agent in output. With xcrew, a failing 961-test run reaches the agent as about 1,000 characters, each failure with its file and line, where the raw result was about 80,000. A Swift CLI plus a Claude Code plugin.

**📦 [shardmind](https://github.com/breferrari/shardmind)**

A package manager for Obsidian vault templates. It tracks which files you touched: untouched files upgrade silently, edited ones get a three-way merge you review, and files you created are never touched. 1.0 shipped in October 2026 with two shards: obsidian-mind and [wiki-mind](https://github.com/breferrari/wiki-mind), a research vault on the LLM-wiki pattern.

**🖼️ [mindframe](https://github.com/breferrari/mindframe)**

The agent layer for Obsidian vaults that work with Claude Code: hook scripts, a mod and an MCP server, built as a small core that each vault extends without editing it. The core owns what an extension must not get wrong: ordering, the session-start byte budget, and failure isolation. It generalizes the machinery obsidian-mind ships today. In progress: the extension API is being proven inside [wiki-mind](https://github.com/breferrari/wiki-mind) first.

### 📖 For e-ink readers

**🔀 [inkswitch](https://github.com/breferrari/inkswitch)**

Dual boot for e-ink readers. Trying another firmware usually means flashing back and forth. With inkswitch both stay on the reader, and a boot menu picks one: press Reset, then Power. Firmwares run as they are released, with no special builds, and sleep and wake go straight back to the book without passing the menu. The loader is under 32 KB of C, and a Rust installer makes and checks a full backup before it writes anything. Every command that writes is tested against power cuts on an emulated reader. Made for the Xteink X4 Pro first.

**🖋️ [inkslate](https://github.com/breferrari/inkslate)**

An e-ink reader on the desk that agents can draw on. Any reader running [CrossPoint](https://github.com/crosspoint-reader/crosspoint-reader) becomes a glanceable dock: widgets, generative art, and a feed of what the agents are doing. The reader stays a thin client. A host renders and dithers each frame for that exact panel, and a CLI and an MCP server drive it over Tailscale. The first two phases need no firmware fork: the reader pulls its latest frame when it sleeps, from any Wi-Fi that lets HTTPS out. What turns up along the way goes back [upstream to CrossPoint](https://github.com/crosspoint-reader/crosspoint-reader/pull/4904).

### 🥽 Built with agents

Two tools for the Steam Frame. I built both with AI from inside the headset: SteamOS desktop mode on ARM Linux, keyboard in my lap. Both started as my own problem.

**🎮 [frame-webapps](https://github.com/breferrari/frame-webapps)**

Any website as an app in the Steam library, with the controller working. Steam's controller layout never reaches a Flatpak browser window, so frame-webapps reads the controller inside the page instead. DRM streaming plays. Python.

**🔆 [vr-pixel-refresher](https://github.com/breferrari/vr-pixel-refresher)**

A pixel refresher and image-retention test for VR headsets. I left my Frame's displays on for 70 hours, and every fix I found was a video covering the middle of the view. This one fills both eyes edge to edge. C++, Vulkan and OpenXR, built in an afternoon.

### 🧪 How I work

Generated code is good at looking right. Deciding what right means, and proving it, is my part of the work.

- **An environment, not a chat.** The agent works inside something that re-grounds it every session: [lifecycle hooks](https://github.com/breferrari/obsidian-mind/tree/main/.claude), a vault it reads and writes, and a manual it reloads on every start. Each session ends by asking what rule would have prevented its mistakes, and that rule goes into the config.
- **Spec first.** Architecture, error cases and acceptance criteria land in a [spec](https://github.com/breferrari/vigia/blob/main/SPEC.md) before the agent implements anything. When something turns out ambiguous, the fix goes into the spec first.
- **Adversarial cases before the code.** Symlinks escaping the target directory, case-insensitive filesystems, force-moved tags, Windows path separators inside tarballs. Written as [fixtures](https://github.com/breferrari/shardmind/tree/main/tests/fixtures) first, then implemented against.
- **Invariants and oracles over examples.** A default shardmind install is byte-equivalent to a clone, and an update can only add. vigia's diff engine is checked against `git diff`. Startup time and frame time [fail CI](https://github.com/breferrari/vigia/blob/main/.github/workflows/ci.yml) when they regress.

### 🔗 Elsewhere

[brennoferrari.com](https://brennoferrari.com) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/brennoferrari) &nbsp;·&nbsp; [@brennoferrari (X)](https://x.com/brennoferrari)
