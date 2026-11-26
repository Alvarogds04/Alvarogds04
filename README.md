<div align="center">

<picture>
<source srcset="assets/out/hero.svg" type="image/svg+xml" media="(prefers-reduced-motion: no-preference)">
<img src="assets/out/hero.png" alt="Hero: the name Alvaro Gonzalez set in display type, one word per line, with the introduction and the index of selected work beneath it and two layered captures of Koda to the right — an agent question with numbered options, and the list of running agents — plus the Koda pixel cat resting at the bottom left and a thin caption reading Applied AI, agentic tooling, local-first infrastructure." width="1000">
</picture>

</div>

<p align="center"><a href="#about">About</a> &nbsp;·&nbsp; <a href="#work">Selected work</a> &nbsp;·&nbsp; <a href="#stats">By the numbers</a> &nbsp;·&nbsp; <a href="#principles">Principles</a> &nbsp;·&nbsp; <a href="#capabilities">Capabilities</a> &nbsp;·&nbsp; <a href="#contact">Contact</a></p>

[Read the full CV](https://abitog.com/)

<a name="about"></a>
## About

I am Alvaro Gonzalez. I make AI systems people can watch — tools that do real work on a real machine, and stay legible while they do it. I work across applied AI: agents that run in parallel, models kept close to the data they read, interfaces that turn a long chain of automated decisions into something a person can read in a glance and stop in one move. Most of what I build starts from a friction I hit myself — four terminals and no idea which agent was stuck, a phone that could not answer one. The projects here are the answers I wanted to exist.

<a name="work"></a>
## Selected work

Three systems, one idea: keep the person in the loop. Each chapter is one large artboard with the honest text beneath it.

### 01 · Koda

<img src="assets/out/case-koda.png" alt="Case study 01, Koda: two real captures layered at a slight angle — an agent asking which editor to use, with numbered options and their consequences, and five running sessions in one list. Labels read Desktop, Tauri 2, Rust and 0.2.2 released, Linux, macOS and Windows." width="1000">

Claude Code, Codex and Pi in one floating surface: see what each agent is doing, and answer its questions where you see it.

**The problem.** Agent work happens in terminals. Knowing what four agents are doing means four windows, and every permission question interrupts whatever else you were reading. Most of the time nothing needs you. The hard part is the small fraction of the time when something does.

**The idea.** Put the agents in a surface that behaves like an island: always there, never in the way, small enough to forget and clear enough to answer in one glance. Questions arrive with their options, a recommendation and what each choice costs — refuse, allow, or step in.

**Stack** Tauri 2 · Rust · TypeScript · Claude Code · Codex · Pi<br>**Status** 0.2.2 released · Linux · macOS · Windows

<details>
<summary>How it works</summary>

1. A Tauri shell draws one frameless island on the desktop, with a tray icon and no window chrome.
2. A Rust core reads agent sessions and maps each process to the agent that owns it.
3. Questions are answered in place; the choice goes back to the agent that asked it.
4. When nothing needs attention, the island collapses to a pixel cat.

</details>

[Repository](https://github.com/Alvarogds04/koda) · [Releases](https://github.com/Alvarogds04/koda/releases)

<img src="assets/out/figure-system.png" alt="Diagram: Claude Code, Codex and Pi feed the Koda supervisor; Koda pairs over the local network with the Kenai phone; a person approves and answers from either one; macacoview reads what the machine writes, read-only." width="1000">

<p align="center"><sub>Figure — one system seen from three angles. Own diagram.</sub></p>

### 02 · Kenai

<img src="assets/out/case-kenai.png" alt="Case study 02, Kenai: a real capture from the Android app in a phone frame, with the note that the phone answers an agent over the local network without an account or a relay. Status: in daily use on a real phone; the capture comes from an emulator." width="1000">

Koda in your pocket: answer an agent over your own local network, without an account, an email or a cloud in the middle.

**The problem.** An agent that needs a decision idles until someone answers. Away from the desk, that decision waits — or the work is abandoned. Forwarding the question through a hosted service would mean sending work context to someone else's machine first.

**The idea.** A companion, not a second product: the phone shows the same agents the desktop shows, over the network already in the room. No account, no relay, nothing to sign into.

**Stack** Kotlin · Jetpack Compose · Android<br>**Status** In daily use · Public repo, running on a real phone

<details>
<summary>How it works</summary>

1. A Compose app pairs with the desktop island over the local network.
2. The island publishes the agents it can see; the phone renders the same list.
3. An answer is sent back to the agent that asked, and disappears once resolved.
4. Nothing is stored on a server, because there is no server.

</details>

[Repository](https://github.com/Alvarogds04/kenai) · [Releases](https://github.com/Alvarogds04/kenai/releases)

### 03 · macacoview

<img src="assets/out/case-macacoview.png" alt="Case study 03, macacoview: a drawn editorial illustration, not a capture — processor and memory bars, a token-usage line, a short port list and the agents writing transcripts — labelled Illustration, no capture yet. Status: 0.2 pre-release (rc3), Linux app and macOS daemon." width="1000">

Resources, token usage and running agents for a stack that lives on one computer — read-only, and honest about what it cannot see.

**The problem.** When everything runs on one machine, the usual monitoring story does not apply: no cluster, no cloud console, no overview screen that understands "the model is loading because an agent asked it something".

**The idea.** A window that watches and never steers. It reads what the machine already writes — transcripts, local model folders, process load — and refuses to send anything off the machine.

**Stack** Python · GTK4 · Rust · React<br>**Status** 0.2 pre-release (rc3) · Linux app · macOS daemon

<details>
<summary>How it works</summary>

1. A Python collector reads agent transcripts, local model folders and system load.
2. A small Rust daemon handles the fast-moving numbers for the macOS side.
3. A GTK4 and React surface shows resources, token usage and which agent is writing.
4. Nothing leaves the machine, and nothing in it can start or stop an agent.

</details>

[Repository](https://github.com/Alvarogds04/macacoview) · [Releases](https://github.com/Alvarogds04/macacoview/releases)

<a name="stats"></a>
## By the numbers

The public record behind the three chapters above, plus Abito, their predecessor: commits, releases and tags, the latest release, the last push and the language bytes, read once into a snapshot and drawn here — never fetched at render time.

Across the four: 694 commits, 15 published releases, and work active since 2026.

<img src="assets/out/stats.png" alt="Public record: one row each for Koda, Kenai, macacoview and Abito with commit counts, releases and tags, the latest release tag and its date, the last push and the two main languages; beneath them one combined language bar led by JavaScript and Rust, a legend with each share, and the line active since 2026 with the first commit date." width="1000">

<a name="principles"></a>
## Principles

<img src="assets/out/principles.png" alt="Principles as a typographic statement: autonomy you can watch; local first, cloud when it earns it; small surfaces, serious work; say what is not finished; the system should disappear." width="1000">

<a name="capabilities"></a>
## Capabilities

<img src="assets/out/capabilities.png" alt="Capabilities as a typographic list: agentic and multi-agent systems; LLM engineering; local-first AI infrastructure; applied AI product design; systems and desktop software; end-to-end building — each tied to Koda, Kenai or macacoview." width="1000">

<a name="contact"></a>
## Contact

<img src="assets/out/closing.png" alt="Closing: the line The work is public, with the GitHub handle github.com/Alvarogds04 and the pixel cat resting at the right." width="1000">

The work is public. Code, releases and the honest state of each project live on GitHub: [github.com/Alvarogds04](https://github.com/Alvarogds04).
