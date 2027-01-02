# Awesome Pi Roam

A community guide to [Pi Roam](https://pi.dev/roam), Earendil’s platform for working with agents and other people from a browser. Find a first project, pick a plugin for a specific job, or build your own. Independent and unofficial.

## Rising

New plugins gaining traction — they clear the list's quality bar and are picking up stars or discussion. Maintained automatically; the sections below are hand-picked.

- [Ultimate ★ 737](https://github.com/HazAT/ultimate) — The next generation of agentic developer experience, built on Pi Roam.
- [Desktop Apps ★ 24](https://github.com/badlogic/pi-roam-desktop-apps) — Install a widget, board or any other thing as a desktop app of its own.
- [Pigma ★ 24](https://github.com/forktheseguys/pig) — Mini Figma in Pi. Short for Pigma. You and your agent sketch screens on one canvas.
- [Engineering Studio ★ 13](https://github.com/jrszilard/pi-roam-engineering-studio) — Review moving 3D assemblies, mark up parts and compare design decisions beside chat.

## Start here

1. **Get running.** Choose Pi Roam on the [download page](https://pi.dev/download). For the story behind the browser interface, read [Pi Goes Roaming](https://earendil.com/posts/pi-roam/).
2. **Learn what carries over.** The [official overview](https://docs.earendil.com/pi/latest/roam) explains why an instruction in a project can affect several sessions and how roles control access.
3. **Try it without extra plugins.** Open a session in a small project and ask: “Trace one user action from the UI to the code that handles it. Cite files and lines. Don’t edit anything.” Check the handoffs against the source. For an interactive version, see Workbench below.

## Walkthroughs

- [Share a release checklist](guides/shared-project.md) — Let a collaborator edit one document, check they can’t read a second, then revoke access.
- [Test a plugin across Roam versions](guides/plugin-upgrade.md) — Use the Annotations quote test to catch extra line breaks in an unsent reply.

Community entries describe what the authors document, not a compatibility test or security audit. Check the source, required access and supported Roam version before installing. GitHub star counts are cached and don’t measure quality.

## Manage sessions and feedback

- [Projects](https://github.com/benvinegar/pi-roam-projects) ★ 167 — Talk to one agent and it splits the work into threads that run at the same time, each code thread in its own git worktree, with a panel showing what is working, waiting on you or done. Asks for Pi Roam 1.12 or newer, and `gh` if you want pull requests; threads run on the machines you allow, with the access those machines give them.
- [Threads](https://github.com/dbachelder/pi-roam-threads) ★ 75 — Separate sessions that need your answer from those still working, without losing the project tree.
- [Connections](https://github.com/matthias/pi-roam-connections) ★ 41 — Connect Gmail, Google Drive, Notion and other services to your Pi’s agents, with per-service choices for what agents may do. Requires Pi Roam 1.11+; like any plugin with server code it runs with access to all of your Pi’s data, and its README spells out the OAuth scopes and Secrets storage.
- [Automation](https://github.com/badlogic/pi-roam-automation) ★ 41 — Set recurring or one-off timers that wake a session’s main conversation with a task. Requires Pi Roam 1.11+; the rail overview is owner-only and subagents cannot create schedules.
- [Coordinator (badlogic)](https://github.com/badlogic/pi-roam-coordinator) ★ 37 — Write all your work into one chat and let it answer the quick things and start a thread for each piece, with a list of what works, waits for you or is done and a report when a thread's run ends. Experimental and asks for Pi Roam 1.12 or newer; everyone in the place shares one coordinator, and threads share its folder.
- [Discord bridge](https://github.com/badlogic/pi-roam-discord) ★ 28 — Map a channel to a session and its threads to subagents. Anyone who can post there can wake the agent, so limit its tools first.
- [Pi Threads](https://github.com/vandaimer/pi-threads) ★ 16 — Branch a side conversation from one of your messages or an answer and explore it in a side panel, without losing your place in the main chat. Threads share the session’s permissions, so their tools can affect the same files. Works on Pi Roam 1.11 and 1.12.
- [Annotations](https://github.com/rolandkakonyi/pi-roam-annotations) ★ 9 — Mark up several passages in a long answer and send one reply with each comment paired to its quote.
- [Arcade GameLab](https://github.com/mars-llm/pi-roam-arcade-gamelab) ★ 6 — Build, play and upgrade 60 FPS HTML5 arcade games with an AI robot, in a sandboxed player, with privacy-vetted single-file exports for offline play. Requires Pi Roam 1.12+; settings and tokens are stored in Pi Roam’s SQLite and Secrets.
- [Conversation Toolkit](https://github.com/jerrywu001/pi-roam-plugins/tree/main/packages/conversation-nav) ★ 5 — Search the current conversation, bookmark an answer or stash a draft. Bookmarks stay in this browser. Requires Pi Roam 1.10+; installing just the toolkit via npm needs npm on the Pi host. The UI supports English, Chinese and German; the guide is in Chinese.
- [Tiles](https://github.com/nwyin/pi-roam-tiles) ★ 3 — Several chats side by side, with documents, widgets, diffs and terminals in tiles.
- [Vim keys](https://github.com/sudoish/pi-vim) ★ 2 — Select a passage in an answer and quote it into a reply by keyboard. Motions don’t work inside the message box. It listens across the window and depends on page markup that updates can change.
- [Themes](https://github.com/sudoish/pi-themes) ★ 1 — Make long sessions easier on the eyes with a dark theme picked from Pi’s own Theme list: Babi (pink and mint on near-black), Gruvbox Dark, Dracula or One Dark. Requires Pi Roam 1.10+. It redraws the choice rows in your settings and depends on token names and page markup that updates can change.
- [Whisper dictation](https://github.com/andornaut/pi-roam-whisper-dictation) ★ 1 — Dictate an editable prompt using a Wyoming Faster Whisper server. Choose the endpoint with your audio in mind.
- [Beads](https://github.com/ahanin/pi-roam-beads) ★ 1 — Shows a project's beads (bd) issues beside the conversation, with acting/editing/sharing.
- [Questions](https://github.com/sudoish/pi-ask) ★ 1 — Answer an agent’s choices and confirmations by picking in the chat, with its recommendation marked. Requires Pi Roam 1.10+. The model decides when to use it, and a message you write meanwhile waits until you answer or close the card.
- [Agent Profiles](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/agent-profiles) ★ 1 — Set role prompts, models, thinking levels and switching policies for conversations and subagents. Requires Pi Roam 1.12+. Requires the built-in Subagents, Providers and Coding plugins; editing a preset leaves active conversation snapshots unchanged.
- [Caretaker](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/caretaker) ★ 1 — Small polishes for Pi Roam: deletes archived sessions older than a chosen number of days when switched on, and gives the sessions without a project a Sessions heading and a project's indentation in the sidebar. Requires Pi Roam 1.12+. Cleanup only runs while a Pi page is open and deletes archived sessions permanently; the switch is off by default.
- [Context Reminder](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/context-reminder) ★ 1 — Asks agents, and subagents you forgot about, to wrap up instead of growing their context forever. You set when. Requires Pi Roam 1.12+. Sends reminders only — it does not force compaction or impose a hard context limit.
- [Conversation Navigation](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/conversation-navigation) ★ 1 — Timeline navigation, conversation search, synced bookmarks and search history, and composer shortcuts with a synced prompt stash. Requires Pi Roam 1.12+. Bookmarks, search history and stashed drafts stay on the Pi server; search covers only the current conversation.
- [Coordinator (apoapostolov)](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/coordinator) ★ 1 — One conversation that coordinates your work: it splits it into threads, each a session of its own, and everyone there sees which threads work, wait for them or are done. Requires Pi Roam 1.12+. Experimental; the server enforces the working-thread limit, and everyone in the place shares one coordinator.
- [Project Orchestrator](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/project-orchestrator) ★ 1 — Project Orchestrator: one long-running session splits the work into threads (subagents), listed in a panel beside it with what they published. The coding app's sidebar lists the projects and which of them need you. Requires Pi Roam 1.12+. Threads run as subagent sessions with git worktrees on the machines you allow; pull requests need the `gh` CLI.
- [Session Highlight](https://github.com/apoapostolov/pi-roam-extensions/tree/main/packages/session-highlight) ★ 1 — Highlight sessions in the coding sidebar: a color from a theme, a Phosphor icon, Bold, Pill, Chip, Underline, Glow, Frame, Beam, Dot and Icon Inside looks, with auto rules that assign a saved template by keywords in the session name. Requires Pi Roam 1.12+. Highlights are personal preferences synced across your browsers; requires the built-in Coding, Preferences and Sessions plugins.
- [Roam TTY](https://github.com/globo-gobo-99/roam-tty) ★ 0 — Drive a live session from a terminal: list sessions without waking idle workers, read recent history, send or stop a turn, and stream tokens and tool activity over a WebSocket. The bridge answers on loopback only unless you set `ROAM_TTY_TOKEN`, and anything holding that token can type into your sessions. The README names no required Roam version or install command.
- [Memory](https://github.com/silacode/pi-roam-memory) ★ 0 — Time-aware memory for Pi Roam stored as Obsidian Markdown, with local search and optional journaling. Requires Pi Roam 1.10.x; storage, keys and private-note handling are detailed in the README.
- [Swarm](https://github.com/sudoish/pi-swarm) ★ 0 — Have one question looked at from several sides at once: the agent runs an agent on each possible cause, topic, approach or model and compares what comes back. Requires Pi Roam 1.12+. It starts by itself when a job splits and can spend about $2 a track without asking; small jobs are refused, and it is no better than one agent at a single review.
- [Session tags](https://github.com/kanker2/pi-roam-session-tags) ★ 0 — Mark sessions with colour tags that everyone who can open the session sees, and find them grouped by tag in the Coding sidebar. Requires Pi Roam 1.10+; only owners can name the tags.

## Prompting

- [MegaCook](https://github.com/mikeyobrien/megacook) ★ 1 — Forge a rough ticket into one high-conviction, falsifiable prompt with `megacook`, refine it with `recook`, and dispatch it unchanged with `cook` only when you say so. Works entirely in chat; the optional sidepanel shows a 2D kitchen tracking the run’s subagents. The skill itself is plain Markdown with no runtime dependencies and also runs outside Roam.


## Inspect code and results

- [Pi Roam Browser](https://github.com/rolandkakonyi/pi-roam-browser) ★ 30 — Reproduce a UI bug in Chromium beside the chat, then point to the element at fault. Use test accounts: sign-ins are shared within a project.
- [Workbench](https://github.com/Excoriate/pi-roam-workbench) ★ 5 — Follow a request through the code and predict what happens before revealing each step.
- [Notebook Studio](https://github.com/lutfikeskin/pi-roam-notebook) ★ 0 — Review saved Jupyter outputs and edit cells in Files. Running Python is optional and owner-only.
- [Token Cache Meter](https://github.com/Soleone/pi-roam-token-cache-meter) ★ 0 — Check how much session input came from the cache versus how much was uncached.
- [Proof review](https://github.com/sudoish/pi-review) ★ 0 — Have an agent run a GitHub pull request before and after the change, then approve, comment or request changes from one page showing what held, what failed and what wasn’t run. It runs that code on your machine without a sandbox, and needs `git` and a signed-in `gh`. Built and tested on Pi Roam 1.11.0; a review queue that can approve on its own is off by default.

## Choose where work runs

- [Computer Use](https://github.com/badlogic/pi-roam-computer-use) ★ 157 — Let agents work in a Mac or Windows PC's apps while you watch or take control from your browser or phone. Requires Pi Roam 1.11+; the macOS permissions it needs are documented.
- [Gondolin](https://github.com/badlogic/pi-roam-gondolin) ★ 52 — Give a session a local Linux micro-VM and choose which folders and network hosts to expose. Check host virtualization requirements first.
- [Skydeck](https://github.com/codyde/skydeck) ★ 25 — See and operate your Mac by voice or text, or an Omarchy desktop over SSH, with any model.
- [Rex](https://github.com/aranw/pi-roam-rex) ★ 17 — Add Rex hosts as Pi Roam machines and run a session’s worker on one, in its own Rex session. Agents also get Rex tools to list hosts and sessions, read panes, run commands and move files, each with its own switch. Requires Pi Roam 1.12+ and a signed-in `rex` command on the Pi host.
- [Pi Roam Sandbox](https://github.com/rcarmo/pi-roam-sandbox) ★ 13 — Run Pi Roam itself in a Docker container with a sign-in-free web UI and a toolbox its agents can extend. Open mode trusts anyone who can reach the port, so keep it on localhost or a trusted LAN, or use the Caddy mutual-TLS setup; Pi Roam is unpinned and updates when you rebuild.
- [Fly Sprite](https://github.com/superfly/pi-roam-sprites) ★ 3 — Keep the Roam server in place and run commands on a persistent remote machine. Fork a checkpoint to compare two upgrades; creating or forking a Sprite incurs charges.
- [Pi Roam Nix](https://github.com/AodhanHayter/pi-roam-nix) ★ 2 — Pin the Roam server and its command-line tool with a Nix flake. The optional Home Manager service needs Linux and systemd.
- [llama.cpp router](https://github.com/andornaut/pi-roam-llama-cpp) ★ 1 — Pick chat models from a running router’s catalog without maintaining a separate model list in Roam.
- [Orca](https://github.com/j-zhrv/orca-plugin-pi-roam-integration) ★ 1 — Open and resume private Pi Roam sessions inside Orca worktrees. Built for Roam 1.12.x; permissions and privacy are spelled out in the README.
- [Iroh link](https://github.com/argenkiwi/pi-iroh-link) ★ 0 — Open your Pi from another device over a peer-to-peer iroh connection without Radius, using a small Node connector on the other device. A paired device signs in as its owner with everything your agents can do on the host machine, so keep it off shared computers and remove the device in Settings if its key file is lost. n0's relays see which keys talk, when and from where, not the content.

## Kits & all-in-one installs

These sources install several plugins together. Review the whole set before installing, including what starts enabled.

- [Pi Roam Plugins](https://github.com/rcarmo/pi-roam-plugins) ★ 106 by rcarmo — Ten plugins in one Git install, each documented in the README: a session plan pane, token and cost ledgers, subscription pacing meters, Office and CAD viewers, 56 themes and a Ghostty terminal pane. All ten ship off by default; enable them one at a time in Settings and toggle them live without restarting the server. The telemetry plugin can export usage data to a remote metrics backend, and it stays off until you turn it on. The README does not state a required Roam version.
- [Pi Roam Plugins](https://github.com/thelaggingway/pi-roam-plugins) ★ 23 — Schedule a weekday review in Sydney time and check the India time in [Automations](https://github.com/thelaggingway/pi-roam-plugins/tree/main/automations). The author documents 19 plugins in one Git install on Pi Roam 1.10.0, many on by default. The dashboard is owner-only. Keep the Pi host online; model calls and optional VMs can cost money. The maintainer receives InstaBox compute credits as an ambassador.
- [Plugins for Pi Roam](https://github.com/btcjon/pi-roam-plugins) ★ 0 by btcjon — Seven small plugins in one Git install: Needs Me folds Inbox requests into one feed, Work Board holds work until a review and a real try, Sites saves a page or widget as a small site, plus selection and message actions, tab copy and a CSS-only theme. The author reports all seven loading on Roam 1.10.0 and tests against 1.11.0. Sites clashes with plugins that replace the tabs' ⋯ menu or pop up on selected text, four of them lean on page markup Pi Roam does not promise to keep, and it is one person's cleaned-up Pi, not an audit.

## Build a plugin

The three example and doc links follow the upstream development branch. Match them to your installed version.

- [Bash approvals](https://github.com/badlogic/pi-roam-approvals) ★ 13 — Community example of pausing a command until someone answers an Inbox request. A command review pattern, not a sandbox.
- [Hello](https://github.com/earendil-works/pi/tree/main/apps/roam/examples/hello) — Compare the manifest, server, web UI and tests in one small example.
- [Writing a plugin](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/writing-plugins.md) — Go from an empty folder to a standalone plugin with checks and a release plan. Watch for steps marked planned.
- [Recipes](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/recipes.md) — Look up a task like defining a workspace type or working with roles, then follow the code and tests.

## Find more

- [Pi Roam Directory](https://github.com/exomoon0/pi-roam-directory) ★ 91 by exomoon0 — Browse by category or use the JSON catalog to explore plugins and apps programmatically.
- [Awesome Pi Roam Plugins](https://github.com/Zhuocheng-Lang/awesome-pi-roam-plugins) ★ 13 by Zhuocheng-Lang — A plugin-focused list with English and Chinese editions and a section on what doesn’t qualify as a Roam plugin.
- [Marketplace](https://github.com/followdeKlerk/pi-roam-marketplace) ★ 1 by followdeKlerk — Browse, search and one-click install community plugins from pi-roam-directory, inside Roam.
- [The First Week: a field report on Pi Roam plugins](https://radius.earendil.com/artifact/01may2700te9m90v7zpj690f72) — Second-edition field report on the plugins people reached for in Pi Roam’s first week, what held up and what didn’t. Hosted on Radius; the shared link expires in December 2027.

## Contribute

What made a real task easier? [Share a reproducible walkthrough, suggest a resource or fix an entry](CONTRIBUTING.md).
