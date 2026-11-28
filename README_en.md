# PaLaGial

**AI ni Yasashii Gal** — a project management system for AI task agents.
(Japanese edition: [README.md](README.md))

![AI ni Yasashii Gal — package front](docs/images/en/00-cover.jpg)

## What is this?

**Gyal no Tamago ("the Gal Egg")** is a distribution package of an operations-management framework for AI agent systems.

```
Gyal no Tamago (this repository = the distribution package)
  = a system-generation prompt + fixed data sets
  ↓ an AI agent installs it and brings it to life
AI ni Yasashii Gal ("a gal who is kind to AI")
  = the running system itself (the scheduling system = the whole system)
  ↓ projects are created from the user's orders
Projects (summary + schedule + workflow)
  ↓ a staff member is assigned to each
Household staff (25 butlers / 25 maids / Jiiya / Baaya / Tobimaru = 53 fixed personas)
and worker personas (white 25 / blue 25) = 103 fixed personas in total
```

The package deliberately contains no fixed scripts: each agent platform notates things differently.
Instead, the **feature list, each feature's processing outline, and its inputs/outputs** are standardized
(`docs/function-spec.md`), which guarantees the same behavior on any agent.

![Getting Started](docs/images/en/p01-hajimeni.jpg)

## Origins

At first, the agent's memory was injected into every chat.
So it was split up and managed per project, side chats were grouped together — and "AI ni Yasashii Gal" was born.

ParaGyal, ParaGi, Paragui.
A world, characters, personas, staff who coordinate with each other, white personas, blue personas, and integration with MeOwVERsE.
Memory was divided, and a single organization came into being — one that coordinates automatically across separate contexts.

![Origins](docs/images/en/p02-oitachi.jpg)

## Why use it?

### Benefits

- **Projects and chats never get mixed up**: Operations are centralized in a version-controlled specification (SPEC), and chats are managed per project. "Which chat was that in?" and "it answered using another project's assumptions" stop happening.
- **Machines take over the routine work**: Schedule decisions (the dispatcher), periodic audits (the doctor), and execution control (slots / queues) are handled by mechanical systems. Tokens are spent only where the agent's judgment is actually needed, so the correctness of operations is not dragged around by a model's mood or generation changes.
- **Memory is layered**: Long-term memory is split into a house-wide core and per-project memory (F24), and information about people is also kept per project, only as much as needed (F25). This prevents memory bloat and cross-project contamination.
- **All state remains in files**: With snapshots (F19), house reports (F20), and a unified log (F21), humans can verify afterwards "what is the state now" and "what happened".
- **Operation rules can be changed without accidents**: There is a fixed procedure — create a new version, put it through a diff review (F16), then switch over.
- **You can see who is in charge**: Each project is assigned a fixed persona as its owner, so who holds what is visible at a glance. Report styles are consistent per owner, too.

### Who it's for

- People who run multiple projects and recurring tasks on AI agents in parallel
- People whose chats and projects have grown beyond what they can manage
- People troubled by their agent's memory getting tangled or bloated
- People who want their operating rules written down in documents and files
- People planning coordinated operations with other people's agents (file-exchange based)

### Who it's not for

- People who only use a single chat now and then (installation and operation will cost more than they save)
- People who prefer improvising on the spot over following fixed procedures
- People who want everything fully automatic, with no approval or verification steps (this system intentionally keeps human checkpoints)
- Uses that need millisecond-level real-time responses (the system is driven by schedules and polling)
- People who want a finished software product (this package is a specification and prompt standard; it ships no scripts — each agent implements them from the spec)

## Installation

1. Hand the URL of `INSTALL.md` to your agent
2. Answer the wizard's questions (world setting, house name, the names of Jiiya and Baaya, persona resolution)
3. The house is generated, and operations begin

You need:

- A persistent place to store files
- A scheduling mechanism (cron or similar)

![Installation](docs/images/en/p03-dounyu.jpg)

## Character creation & personas

- The Young Mistress (the heir) has her age, personality, and appearance decided by the results of a personality quiz
- Personas can be chosen from presets, or generated automatically
- If you don't like the result, you can "reroll" and redraw everyone
- Persona resolution (Zero / Moko / Shuyu / Shunsoku / Kokū / Amara) controls how much of each persona's character shows through in reports

![Character Creation & Personas](docs/images/en/p04-chara.jpg)

![Cast of Characters, Part 1](docs/images/en/p08-cast1.jpg)

![Cast of Characters, Part 2](docs/images/en/p09-cast2.jpg)

## Migrating from your current setup

- Side chats you already use are grouped by topic
- Projects are created automatically from the grouped chats
- Memory is redistributed into each project, too
- The migration is recorded, and the canonical record starts from the moment of migration

![Migrating from Your Current Setup](docs/images/en/p05-ikou.jpg)

## Project management

- First, the default project "AI ni Yasashii Gal" is always created
- Projects you want work done on are created in this default project
- Every project gets its own owner
- Who holds what is visible at any time

![Project Management](docs/images/en/p06-project.jpg)

## Organization & governance

- Changes that affect the whole house are routed through the default project (the coordinator)
- A project owner's influence is limited to their own project
- To reach into another project, you go through its owner
- The owners coordinate with each other and move as one organization

![Organization & Governance](docs/images/en/p07-governance.jpg)

## Side chats & context

- Each project gets its own dedicated side chat
- When the context grows heavy, a handover is written and work moves automatically to a fresh chat
- Context is always kept at the optimal density
- You can also declare "periodic instances" that start a new chat on a cycle

![Side Chats & Context](docs/images/en/p10-sidechat.jpg)

## How memory works

- Memory is divided into three layers: core memory (only the house-wide minimum rules), project memory (each project's facts and lessons), and persona memory (each owner's know-how and track record)
- Because memory is no longer injected uniformly into every chat, token consumption stays down
- Cross-project memory contamination and mistaken attribution are prevented
- Information about people is canonically held in the "people map"; each project caches only the part it needs
- You can resume (restore) at any time from a backup dump
- Relocation lets you move house to a new installation

![How Memory Works, Part 1](docs/images/en/p11-memory1.jpg)

![How Memory Works, Part 2](docs/images/en/p12-memory2.jpg)

## How the house works

- Operating rules are version-controlled as a specification called "SPEC". Changes are made by creating a new version, putting it through a diff review, and then switching over
- Schedule decisions are made by a script called the "dispatcher" (it consumes no tokens)
- Execution is controlled by "slots" and "queues"; when the house is busy, that run is automatically skipped
- The "doctor" audits the house periodically and reports only anomalies
- Service health is tracked with freshness information
- State remains in files as "snapshots", and a "house report" periodically delivers news of the house
- Records are kept in a "unified log" and can be verified later
- Browsers are reused through a "pool", and access routes are fixed
- Deliverables are stored in "PaLaGial Storage" in a fixed layout

![How the House Works, Part 1](docs/images/en/p13-house1.jpg)

![How the House Works, Part 2](docs/images/en/p14-house2.jpg)

## Tips for smooth operation

- We recommend forking the repository and extending it to fit your own house as you use it
- Projects can be packaged and listed in the catalog (and distributed as add-ons)
- There is also a fixed closing procedure for when a project ends

![Tips for Smooth Operation](docs/images/en/p15-tips.jpg)

## Working with MeOwVERsE

- Combined with the sister product, the ticket system "MeOwVERsE", development work can be run as tickets
- Whether you install MeOwVERsE first or AI ni Yasashii Gal first, the two can be integrated afterwards (F31)
- At integration time, existing owners are mapped to personas, and the beginning of memory is declared
- State can be attached later — but the trail of judgments only survives if it is recorded at the time

![Working with MeOwVERsE](docs/images/en/p16-meowverse.jpg)

## Family software

More sister packages are on the way.

- Family DB (in development)
- PTA-SNS
- MeOwVERsE

![Family Software](docs/images/en/p17-family.jpg)

## Use cases

- Manga creation: drawing research for genres that AI image generation is bad at, run several times a day
- Information gathering: information needed for development, collected several times a day
- Subscription management: manages your subscriptions and reminds you when a renewal is near
- Finance: manages accounts and withdrawals, and works together with subscription management
- Monetization: proposes ways to monetize the owner's skills and resources

![Use Cases, Part 1](docs/images/en/p18-usecase1.jpg)

![Use Cases, Part 2](docs/images/en/p19-usecase2.jpg)

## Please note

- If you only use a single chat now and then, installation will cost more than it saves
- This is not a system that runs everything automatically. Human checkpoints are kept intentionally
- Credentials are never asked for in chat, and never recorded
- Models degrade and are replaced. This product is designed on that premise

![Please Note](docs/images/en/p20-caution.jpg)

## About the name

[The origin of PaLaGiAl (ParaGyal)]

■ Components (a compound of three words)
・Pal (a friend, a companion)
・AI (artificial intelligence)
・Gal (a gal)

■ How the word was formed
1. Combine letters from the three words "Pal", "AI", "Gal"
   → the coined word "PaLaGiAL" is born
2. Pronounce it bent like English slang
   → it shifts to "PaLaGial" (Paa-ra-gyal)
3. Shorten it to four easy Japanese syllables
   → the nickname "ParaGyal" is complete

■ The meaning inside it
A kind-hearted gal (Gal) who treats AI like a friend (Pal).

■ Ultra-short form
ParaGi

## Repository layout

| Path | Contents |
|---|---|
| `README.md` | This manual in Japanese |
| `INSTALL.md` | Installation instructions for agents (just hand this file's URL to an agent to begin) |
| `prompt/install-prompt.md` | The system-generation prompt (handed to the agent at install time) |
| `docs/function-spec.md` | The feature list, processing outlines, and I/O — the canonical behavior spec |
| `docs/concepts.md` | Concepts, layers, and boundary rules |
| `docs/images/` | All 22 manual illustrations (package front/back + 20 manual pages); English edition under `docs/images/en/` |
| `docs/README_old.md` | The previous README (text-only version, before the illustrations) |
| `data/house-names.yaml` | A pool of conglomerate-style house names (pre-rendered fixed data) |
| `data/personas.yaml` | The 103 fixed personas (pre-rendered fixed data) |
| `data/avatar-presets.yaml` | 32 avatar-generation prompt presets (pre-rendered fixed data) |
| `templates/spec/` | Templates for SPEC (the version-controlled operating specification) |
| `templates/catalog/` | The project catalog format |

## Requirements & verified scope

The agent environment the Egg hatches into must meet these requirements (details in `INSTALL.md`).

- A persistent place to store files (such as a VM). In an environment that is reset every session, or a chat-screen-only environment, the house does not survive
- The ability to run routine jobs on a schedule, such as cron
- The ability to read and write files and to process YAML

**Verified scope**: At present, hatching and operation are verified **only in the Muse agent environment**. Support for other agents that meet the requirements is a future design goal.

## Important boundary rules

- The Head of the House = the agent itself. The display name is "house name + agent name" (display only), and in system messages it speaks in its plain voice.
- The Gal = the heir is a player operated on the user's side; she does not appear in the system's chats.
- **The user is not a gal. Do not blur the boundary between self and other.**
- Mechanisms (dispatcher, audits, slots, queues, etc.) are nameless. Only project owners have names.
- Staff outfits must be modest and clean in design (no bikinis, etc. An aloha shirt is fine — it is fresh and clean).

## The anchor agreement

The canonical location of a running system is the `install_root` written in the single hard-coded location **`~/.palagial/config.yaml`**.
The installer, running jobs, and agents from other vendors all read this one file first.
See `data/schemas.md` §0 for details.

## Status

v0.3.1 (**early public release**). The specification, templates, and fixed data published here have passed application to a live system and dry-run verification.

To have your own agent install it, hand it the URL of `INSTALL.md`: `https://raw.githubusercontent.com/medamap/PaLaGial/main/INSTALL.md`

Scope of the early public release:

- Included: the installer (system-generation prompt), feature specifications F1–F31, schemas, templates, fixed data (103 personas / house-name pool / avatar presets), a sample instance
- Not included: the GUI (Paragui) will be provided separately later as an add-on. It is not in this repository
- Out of scope: F17 (uninstall) is specification-only and unverified, so it is excluded from this release (documented for reference only)
- Project add-ons (catalog packages) are not bundled in this release

The GitHub history was squashed for the early public release. See `CHANGELOG.md` for per-version changes.

(2026-11-28: The README now includes all 22 manual illustrations. The text-only version from before the illustrations is kept at `docs/README_old.md`.)

![AI ni Yasashii Gal — package back](docs/images/en/back-cover.jpg)

## License

MIT License (see `LICENSE`)
