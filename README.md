# Awesome Pi Roam

A community guide to [Pi Roam](https://pi.dev/roam), Earendil’s platform for working with agents and other people from a browser. Find a first project, pick a plugin for a specific job, or build your own. Independent and unofficial.

## Start here

1. **Get running.** Choose Pi Roam on the [download page](https://pi.dev/download). For the story behind the browser interface, read [Pi Goes Roaming](https://earendil.com/posts/pi-roam/).
2. **Learn what carries over.** The [official overview](https://docs.earendil.com/pi/latest/roam) explains why an instruction in a project can affect several sessions and how roles control access.
3. **Try it without extra plugins.** Open a session in a small project and ask: “Trace one user action from the UI to the code that handles it. Cite files and lines. Don’t edit anything.” Check the handoffs against the source. For an interactive version, see Workbench below.

## Walkthroughs

- [Share a release checklist](guides/shared-project.md) — Let a collaborator edit one document, check they can’t read a second, then revoke access.
- [Test a plugin across Roam versions](guides/plugin-upgrade.md) — Use the Annotations quote test to catch extra line breaks in an unsent reply.

Community entries describe what the authors document, not a compatibility test or security audit. Check the source, required access and supported Roam version before installing. GitHub star counts are cached and don’t measure quality.

## Manage sessions and feedback

- [Threads](https://github.com/dbachelder/pi-roam-threads) — Separate sessions that need your answer from those still working, without losing the project tree. ![GitHub stars for Threads](https://img.shields.io/github/stars/dbachelder/pi-roam-threads?style=flat-square&label=stars)
- [Annotations](https://github.com/rolandkakonyi/pi-roam-annotations) — Mark up several passages in a long answer and send one reply with each comment paired to its quote. ![GitHub stars for Annotations](https://img.shields.io/github/stars/rolandkakonyi/pi-roam-annotations?style=flat-square&label=stars)
- [Conversation Toolkit](https://github.com/jerrywu001/pi-roam-plugins/tree/main/packages/conversation-nav) — Search the current conversation, bookmark an answer or stash a draft. Bookmarks stay in this browser. Requires Pi Roam 1.10+; installing just the toolkit via npm needs npm on the Pi host. The UI supports English, Chinese and German; the guide is in Chinese. ![GitHub stars for Conversation Toolkit](https://img.shields.io/github/stars/jerrywu001/pi-roam-plugins?style=flat-square&label=stars)
- [Whisper dictation](https://github.com/andornaut/pi-roam-whisper-dictation) — Dictate an editable prompt using a Wyoming Faster Whisper server. Choose the endpoint with your audio in mind. ![GitHub stars for Whisper dictation](https://img.shields.io/github/stars/andornaut/pi-roam-whisper-dictation?style=flat-square&label=stars)
- [Discord bridge](https://github.com/badlogic/pi-roam-discord) — Map a channel to a session and its threads to subagents. Anyone who can post there can wake the agent, so limit its tools first. ![GitHub stars for Discord bridge](https://img.shields.io/github/stars/badlogic/pi-roam-discord?style=flat-square&label=stars)
- [Automation](https://github.com/badlogic/pi-roam-automation) — Set recurring or one-off timers that wake a session’s main conversation with a task. Requires Pi Roam 1.11+; the rail overview is owner-only and subagents cannot create schedules. ![GitHub stars for Automation](https://img.shields.io/github/stars/badlogic/pi-roam-automation?style=flat-square&label=stars)
- [Vim keys](https://github.com/sudoish/pi-vim) — Select a passage in an answer and quote it into a reply by keyboard. Motions don’t work inside the message box. It listens across the window and depends on page markup that updates can change. ![GitHub stars for Vim keys](https://img.shields.io/github/stars/sudoish/pi-vim?style=flat-square&label=stars)
- [Tiles](https://github.com/nwyin/pi-roam-tiles) — Several chats side by side, with documents, widgets, diffs and terminals in tiles. ![GitHub stars for Tiles](https://img.shields.io/github/stars/nwyin/pi-roam-tiles?style=flat-square&label=stars)
- [Beads](https://github.com/ahanin/pi-roam-beads) — Shows a project's beads (bd) issues beside the conversation, with acting/editing/sharing. ![GitHub stars for Beads](https://img.shields.io/github/stars/ahanin/pi-roam-beads?style=flat-square&label=stars)
- [Coordinator](https://github.com/badlogic/pi-roam-coordinator) — Write all your work into one chat and let it answer the quick things and start a thread for each piece, with a list of what works, waits for you or is done and a report when a thread's run ends. Experimental and asks for Pi Roam 1.12 or newer; everyone in the place shares one coordinator, and threads share its folder. ![GitHub stars for Coordinator](https://img.shields.io/github/stars/badlogic/pi-roam-coordinator?style=flat-square&label=stars)
- [Roam TTY](https://github.com/globo-gobo-99/roam-tty) — Drive a live session from a terminal: list sessions without waking idle workers, read recent history, send or stop a turn, and stream tokens and tool activity over a WebSocket. The bridge answers on loopback only unless you set `ROAM_TTY_TOKEN`, and anything holding that token can type into your sessions. The README names no required Roam version or install command. ![GitHub stars for Roam TTY](https://img.shields.io/github/stars/globo-gobo-99/roam-tty?style=flat-square&label=stars)

## Prompting

- [MegaCook](https://github.com/mikeyobrien/megacook) — Forge a rough ticket into one high-conviction, falsifiable prompt with `megacook`, refine it with `recook`, and dispatch it unchanged with `cook` only when you say so. Works entirely in chat; the optional sidepanel shows a 2D kitchen tracking the run’s subagents. The skill itself is plain Markdown with no runtime dependencies and also runs outside Roam. ![GitHub stars for MegaCook](https://img.shields.io/github/stars/mikeyobrien/megacook?style=flat-square&label=stars)


## Inspect code and results

- [Workbench](https://github.com/Excoriate/pi-roam-workbench) — Follow a request through the code and predict what happens before revealing each step. ![GitHub stars for Workbench](https://img.shields.io/github/stars/Excoriate/pi-roam-workbench?style=flat-square&label=stars)
- [Pi Roam Browser](https://github.com/rolandkakonyi/pi-roam-browser) — Reproduce a UI bug in Chromium beside the chat, then point to the element at fault. Use test accounts: sign-ins are shared within a project. ![GitHub stars for Pi Roam Browser](https://img.shields.io/github/stars/rolandkakonyi/pi-roam-browser?style=flat-square&label=stars)
- [Notebook Studio](https://github.com/lutfikeskin/pi-roam-notebook) — Review saved Jupyter outputs and edit cells in Files. Running Python is optional and owner-only. ![GitHub stars for Notebook Studio](https://img.shields.io/github/stars/lutfikeskin/pi-roam-notebook?style=flat-square&label=stars)
- [Token Cache Meter](https://github.com/Soleone/pi-roam-token-cache-meter) — Check how much session input came from the cache versus how much was uncached. ![GitHub stars for Token Cache Meter](https://img.shields.io/github/stars/Soleone/pi-roam-token-cache-meter?style=flat-square&label=stars)

## Choose where work runs

- [Gondolin](https://github.com/badlogic/pi-roam-gondolin) — Give a session a local Linux micro-VM and choose which folders and network hosts to expose. Check host virtualization requirements first. ![GitHub stars for Gondolin](https://img.shields.io/github/stars/badlogic/pi-roam-gondolin?style=flat-square&label=stars)
- [Fly Sprite](https://github.com/superfly/pi-roam-sprites) — Keep the Roam server in place and run commands on a persistent remote machine. Fork a checkpoint to compare two upgrades; creating or forking a Sprite incurs charges. ![GitHub stars for Fly Sprite](https://img.shields.io/github/stars/superfly/pi-roam-sprites?style=flat-square&label=stars)
- [llama.cpp router](https://github.com/andornaut/pi-roam-llama-cpp) — Pick chat models from a running router’s catalog without maintaining a separate model list in Roam. ![GitHub stars for llama.cpp router](https://img.shields.io/github/stars/andornaut/pi-roam-llama-cpp?style=flat-square&label=stars)
- [Pi Roam Nix](https://github.com/AodhanHayter/pi-roam-nix) — Pin the Roam server and its command-line tool with a Nix flake. The optional Home Manager service needs Linux and systemd. ![GitHub stars for Pi Roam Nix](https://img.shields.io/github/stars/AodhanHayter/pi-roam-nix?style=flat-square&label=stars)
- [Pi Roam Sandbox](https://github.com/rcarmo/pi-roam-sandbox) — Run Pi Roam itself in a Docker container with a sign-in-free web UI and a toolbox its agents can extend. Open mode trusts anyone who can reach the port, so keep it on localhost or a trusted LAN, or use the Caddy mutual-TLS setup; Pi Roam is unpinned and updates when you rebuild. ![GitHub stars for Pi Roam Sandbox](https://img.shields.io/github/stars/rcarmo/pi-roam-sandbox?style=flat-square&label=stars)
- [Iroh link](https://github.com/argenkiwi/pi-iroh-link) — Open your Pi from another device over a peer-to-peer iroh connection without Radius, using a small Node connector on the other device. A paired device signs in as its owner with everything your agents can do on the host machine, so keep it off shared computers and remove the device in Settings if its key file is lost. n0's relays see which keys talk, when and from where, not the content. ![GitHub stars for Iroh link](https://img.shields.io/github/stars/argenkiwi/pi-iroh-link?style=flat-square&label=stars)

## Kits & all-in-one installs

These sources install several plugins together. Review the whole set before installing, including what starts enabled.

- [Pi Roam Plugins](https://github.com/thelaggingway/pi-roam-plugins) — Schedule a weekday review in Sydney time and check the India time in [Automations](https://github.com/thelaggingway/pi-roam-plugins/tree/main/automations). The author documents 19 plugins in one Git install on Pi Roam 1.10.0, many on by default. The dashboard is owner-only. Keep the Pi host online; model calls and optional VMs can cost money. The maintainer receives InstaBox compute credits as an ambassador. ![GitHub stars for Pi Roam Plugins](https://img.shields.io/github/stars/thelaggingway/pi-roam-plugins?style=flat-square&label=stars)
- [Pi Roam Plugins](https://github.com/rcarmo/pi-roam-plugins) by rcarmo — Ten plugins in one Git install, each documented in the README: a session plan pane, token and cost ledgers, subscription pacing meters, Office and CAD viewers, 56 themes and a Ghostty terminal pane. All ten ship off by default; enable them one at a time in Settings and toggle them live without restarting the server. The telemetry plugin can export usage data to a remote metrics backend, and it stays off until you turn it on. The README does not state a required Roam version. ![GitHub stars for Pi Roam Plugins (rcarmo)](https://img.shields.io/github/stars/rcarmo/pi-roam-plugins?style=flat-square&label=stars)
- [Plugins for Pi Roam](https://github.com/btcjon/pi-roam-plugins) by btcjon — Seven small plugins in one Git install: Needs Me folds Inbox requests into one feed, Work Board holds work until a review and a real try, Sites saves a page or widget as a small site, plus selection and message actions, tab copy and a CSS-only theme. The author reports all seven loading on Roam 1.10.0 and tests against 1.11.0. Sites clashes with plugins that replace the tabs' ⋯ menu or pop up on selected text, four of them lean on page markup Pi Roam does not promise to keep, and it is one person's cleaned-up Pi, not an audit. ![GitHub stars for Plugins for Pi Roam](https://img.shields.io/github/stars/btcjon/pi-roam-plugins?style=flat-square&label=stars)

## Build a plugin

The first three links follow the upstream development branch. Match them to your installed version.

- [Hello](https://github.com/earendil-works/pi/tree/main/apps/roam/examples/hello) — Compare the manifest, server, web UI and tests in one small example.
- [Writing a plugin](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/writing-plugins.md) — Go from an empty folder to a standalone plugin with checks and a release plan. Watch for steps marked planned.
- [Recipes](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/recipes.md) — Look up a task like defining a workspace type or working with roles, then follow the code and tests.
- [Bash approvals](https://github.com/badlogic/pi-roam-approvals) — Community example of pausing a command until someone answers an Inbox request. A command review pattern, not a sandbox. ![GitHub stars for Bash approvals](https://img.shields.io/github/stars/badlogic/pi-roam-approvals?style=flat-square&label=stars)

## Find more

- [Awesome Pi Roam Plugins](https://github.com/Zhuocheng-Lang/awesome-pi-roam-plugins) by Zhuocheng-Lang — A plugin-focused list with English and Chinese editions and a section on what doesn’t qualify as a Roam plugin. ![GitHub stars for Awesome Pi Roam Plugins](https://img.shields.io/github/stars/Zhuocheng-Lang/awesome-pi-roam-plugins?style=flat-square&label=stars)
- [Pi Roam Directory](https://github.com/exomoon0/pi-roam-directory) by exomoon0 — Browse by category or use the JSON catalog to explore plugins and apps programmatically. ![GitHub stars for Pi Roam Directory](https://img.shields.io/github/stars/exomoon0/pi-roam-directory?style=flat-square&label=stars)
- [Marketplace](https://github.com/followdeKlerk/pi-roam-marketplace) by followdeKlerk — Browse, search and one-click install community plugins from pi-roam-directory, inside Roam. ![GitHub stars for Marketplace](https://img.shields.io/github/stars/followdeKlerk/pi-roam-marketplace?style=flat-square&label=stars)

## Contribute

What made a real task easier? [Share a reproducible walkthrough, suggest a resource or fix an entry](CONTRIBUTING.md).
