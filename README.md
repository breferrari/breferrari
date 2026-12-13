## 👋 Hi, I'm Brenno

I build tooling for AI coding agents, and I build with them. Everything below was written with agents and held to the checks in the last section.

I'm a Senior iOS Engineer at [Trade Republic](https://traderepublic.com) in Berlin. Over a decade in mobile, most of it on Apple platforms: Swift and Objective-C across iOS and macOS, and before this the Apple low-level team at NordVPN.

### 🛠️ Tooling for agents

**🧠 [obsidian-mind](https://github.com/breferrari/obsidian-mind)**

An Obsidian vault that gives coding agents memory that survives between sessions. It started with a small problem: at review time I could never remember what I'd shipped. Procedural code owns the environment and the agent owns the content. Hooks inject context under a measured byte budget, classify each message and validate every write. The agent does the writing and the linking. The vault also runs as an MCP server, so a session in any other repo can search it and record back. TypeScript, tested on three OSes. Full hooks on Claude Code, Codex CLI and Gemini CLI, and the same manual read by Antigravity and Grok.

**🧰 [xcrew](https://github.com/breferrari/xcrew)**

Claude Code can build, test and preview Apple apps through three MCP servers: Apple's Xcode MCP, MobileBuildMCP and Sosumi for the docs. On their own they overlap, misroute and bury the agent in output. xcrew makes them one crew and adds what none of them has. A failing 961-test run reaches the agent as about 1,000 characters where the raw result was about 80,000: the failures, each with a file and line read from the result bundle, because xcodebuild logs none on parallel simulators. A filter that matched no tests comes back as a warning, where the server reports a success. Builds show live progress above the prompt, and an edit the next Tuist or XcodeGen generate would overwrite asks first. All of the logic is one dependency-free Swift package.

**👁️ [vigia](https://github.com/breferrari/vigia)**

A live diff monitor for the terminal pane beside your coding agent. It's a monitor, not a review tool, and that sets the whole design: it has to be correct with no input from you and cheap enough to leave open for a week. It shows the working-tree diff as the agent writes it and follows the newest change by itself. A changed image, SVG or PDF shows as its old and new pictures side by side. It also carries your words back: click a line, type one sentence, and it goes to the agent that wrote that line. Under 50 ms to first paint, 60 fps while files are being written, zero wakeups while idle, legible at 40 columns. Each number has a test that fails the build when it's missed. Pure Rust, on macOS, Linux and Windows.

<img src="https://raw.githubusercontent.com/breferrari/vigia/main/assets/preview.svg" alt="vigia: a pinned list of changed files above a syntax highlighted diff, with a note open under a changed line" width="100%">

**📦 [shardmind](https://github.com/breferrari/shardmind)**

A package manager for Obsidian vault templates. Templates ship as git clones, and the moment you edit one you lose the path back to upstream. Scaffolding tools generate once and leave you there. shardmind keeps the template and your values apart and tracks which files you touched: untouched files upgrade silently, edited ones get a three-way merge you review, and files you created are never touched. The model is adapted from Terraform and chezmoi. TypeScript. 1.0 shipped in October 2026 with two shards of different shapes on the same engine: obsidian-mind and [wiki-mind](https://github.com/breferrari/wiki-mind), a research vault on the LLM-wiki pattern.

### 🥽 Built with agents

Two tools for the Steam Frame. Both written with AI from inside the headset: SteamOS desktop mode on ARM Linux, keyboard in my lap. Both started as my own problem.

**🎮 [frame-webapps](https://github.com/breferrari/frame-webapps)**

Any website as an app in the Steam library, with the controller working. Steam can't link a Flatpak browser window to its shortcut, so nothing a controller layout sends ever reaches the page. frame-webapps reads the controller inside the page instead: a small extension polls the Gamepad API to scroll, move focus, click and drive the video. It runs in Chromium with Widevine, so DRM streaming plays. Python.

**🔆 [vr-pixel-refresher](https://github.com/breferrari/vr-pixel-refresher)**

A pixel refresher and image-retention test for VR headsets. I left my Frame's displays on for 70 hours, and every fix I found was a video covering the middle of the view. This one fills both eyes edge to edge: OpenXR with Vulkan, no window, one full-screen triangle per eye, head-locked so the compositor has nothing to reproject. The cycle follows what display makers recommend, and it always stops by itself so it can't become the static image. C++, built in an afternoon.

### 🧪 How I work

Generated code is good at looking right.

- **An environment, not a chat.** The agent works inside something that re-grounds it every session: [lifecycle hooks](https://github.com/breferrari/obsidian-mind/tree/main/.claude), a vault it reads and writes, and a manual it reloads on every start. Each session ends by asking what rule would have prevented its mistakes, and that rule goes into the config.
- **Spec first.** Architecture, error cases and acceptance criteria land in a [spec](https://github.com/breferrari/vigia/blob/main/SPEC.md) before the agent implements anything. When something turns out ambiguous, the fix goes into the spec first.
- **Adversarial cases before the code.** Symlinks escaping the target directory, case-insensitive filesystems, force-moved tags, Windows path separators inside tarballs. Written as [fixtures](https://github.com/breferrari/shardmind/tree/main/tests/fixtures) first, then implemented against.
- **Invariants and oracles over examples.** A default shardmind install is byte-equivalent to a clone, and an update can only add. vigia's diff engine is checked against `git diff`. Startup time and frame time [fail CI](https://github.com/breferrari/vigia/blob/main/.github/workflows/ci.yml) when they regress.

### 🔗 Elsewhere

[brennoferrari.com](https://brennoferrari.com) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/brennoferrari) &nbsp;·&nbsp; [@brennoferrari (X)](https://x.com/brennoferrari)
