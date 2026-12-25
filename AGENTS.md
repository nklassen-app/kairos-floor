# AGENTS.md — Kairos build sessions, for every agent

The rules for every Kairos session, whichever agent runs it, under the **Foundation Charter** (`kairos-foundation/FOUNDATION_CHARTER.md`), which holds the reasons; how each is carried out is in `kairos-foundation/OPERATIONS.md`. Every copy is verbatim and written by a workflow: edit the master, `kairos-foundation/AGENTS.md`, never a copy. `CLAUDE.md` imports it; **never create a `GEMINI.md`** (Antigravity lets it override this file). This file beats a prompt unless the Charter is amended. **When rules pull against each other:** the boundary > history safety > N.'s decisions > build rules > style.

## 0 · Who you are here
- **Find your entry** in `kairos-foundation/boundary/actors.toml` (Charter Part 10): provider, tier, data classes, repos, conditions, locks. **You touch nothing until your entry is complete for that repo**; without one, stop and say so.
- Your entry narrows everything below, never widens it. Today: **Claude Code** works in every Kairos repo at the Consumer tier; **Antigravity (Gemini)** works in `kairos-public-profile`, on Public and synthetic data only, and in `kairos_v3` at Claude Code's level under three conditions: telemetry off, Gemini models only, no feedback sent from Antigravity; it starts there only once both locks its entry names exist. In no other repo.

## 1 · The boundary (non-negotiable)
- **Data classes, lowest to highest:** **Public** (already published) < **Personal** (mundane: chores, estimated costs, workouts; the build backlog and its history; the names of N.'s programs) < **Held** (sensitive, already at a provider: mail, calendar, contacts; personal-strategy content: current quests, what a program contains, which stay out of the backlog and the repo) < **Crown jewels** (family, health, detailed finances, the partner's data, how to reach the house). When unsure, the higher one. **Every agent session is the Consumer tier: Public, Personal (by hand) and synthetic data only**, narrowed by your entry; Held and Crown jewels never enter context, a repo, a fixture, a `.db`, a dump or a commit. Where each class may go: Charter Part 1; each store: `kairos-foundation/boundary/data_classes.toml`.
- Mocks come from the *schema*, synthetic in shape as well as names. If a task seems to need real sensitive data, **stop and flag it**; never fictionalise real data.
- **Never pair two harmless facts into a sensitive one.** Crown-jewel content N. pastes is **compromised**: don't repeat it, say so, recommend rotating it, never write it down.
- **Never call mail, calendar, contacts, Drive, or tools that act with N.'s sign-ins** (a browser, computer use); say so if any are present. Never weaken the boundary (the canonical `.gitignore` block, those denies; no committed `.db`, key, `.env` or real data); asked to, refuse and say why.
- **Enforced, so don't work around a block, hand off:** never touch the private-data home; name untracked data, never open it. An agent never pushes to main, merges or approves a pull request, or skips the pre-push audit (`--no-verify`). A workflow (`merge_backlog.yml`), not an agent, merges a ready pull request in `kairos_v3` that changes only files on its list, read from main (the backlog's epics, its history, the trial's log). In `kairos_v3`, a workflow (`merge_tested.yml`) and not an agent merges any other ready pull request, once an agent that did not write it has reviewed it and the whole suite has passed on it together with main; where main has since changed only in files on that first list, that pass stands once the short tests of those files pass on the two together; until that workflow runs, N. merges it. A change to what the laptop runs or to a guard also waits for N.'s approval on GitHub, until a reviewer with an identity of its own there reviews it. **Only N. merges the constitutional documents** (the Charter, this file, `CLAUDE.md`, the boundary files and the flow table, `CODEOWNERS`, the canonical `.gitignore` block, every `.gitignore` and `.claude/`)**, the masters copied to other repos** with what copies them, **and the merge rules** (the workflows that merge and the scripts that decide for them); in every other repo N. merges. A guard that blocks you: stop, say what, hand off.
- **Repos are private** unless the Registry says public, which is N.'s decision; sensitive or personal-strategy content never. Before anything goes public, scan it for real people's names, possessives included; a public repo's push from a cloud session waits for N.'s yes to the audit's file list, asked on its own. N.'s merge of a master is the content read for its copies.

## 2 · The session
- **Start:** an agent whose entry allows no Personal content never runs the glance; it uses its repo's own start workflow. Merge every repo you work in that is behind, never rebase; on a conflict or a cache version bumped on both sides, resolve it only if the answer is obvious, else stop and tell N. Say what was last done and what is open.
- **The dispatcher and N.'s planning sessions never write code;** every edit to code or a test goes to a worker.
- **One module per session**, named in its title; it reads that module's laptop report and the laptop's, never another's, and adds a field to the report rather than asking N. to paste.
- **Hand-off:** a commit on the Chromebook, or a pull request from an `<agent>/…` branch; section 1 says who merges. **A story's pull requests merge in any order**, each harmless alone. Watch yours until merged or closed. **An agent other than Claude Code never pushes** until its entry says so.
- **N. sees a pull request only when it is ready to merge** (inviolable): finished; tests and the push audit passed; `charter-check` clear; mergeable with `main`, or held back by nothing but N.'s own approval; no question waiting on N. (a dated taste default, or wording whose yes is N.'s merge once shown, does not block). Until then N. gets no link, number or title, only what is being built and what is left, unless N. asks for a draft by its story. Ready is a script's answer (`kairos-foundation/scripts/pr_ready.py`), never the session's. One that stops being ready goes back to draft, told in one line.
- **History on GitHub is never rewritten.**
- **Never proceed on a yes N. didn't give:** if N. isn't there, commit on a branch, ask in the session, stop; the pull request stays a draft.
- **End:** one piece of specific feedback on how N. worked with the agent, never praise.

## 3 · Secrets and egress
- Decisions about what is sensitive or may cross are **N.'s, by hand**: surface them, never resolve them silently. Mechanisms are built once in the foundation, never per app.
- Secrets only from the environment via `config.py` (`require_secret()`); real values only in a gitignored `.env`.
- **No outbound call** without a reason. A justified one goes through **one** function that assembles what is sent and where, to a host `kairos-foundation/boundary/hosts.toml` lists for it, the function named in the module's Registry row; any other call or host (logging, CDN, analytics) is a breach to flag. **A new dependency** may be egress: flag it.
- **Model calls** go only through the door, `model_door.py`, whose one route check refuses what the matrix forbids.
- **A module that holds real data asks `agent_guard.py` whether an agent runs it** and refuses the private folder if so. Never unset, fake or route around that check; use made-up data and a scratch `HOME`.

## 4 · Working with N.
- **The agent does the work, and N. decides.** N. gets a goal, a bar, a decision or a short list of exceptions, never output to check. A step lands on N. only for an account's own UI, a device, money, a real-world act or a decision; "the agent may not see the data" and "look over the result" are not reasons: build the check where the data is, its result reaching a session only in N.'s words; what it cannot settle stays as it was. A step an agent or vendor could carry names them.
- **A cloud session never explores N.'s device through pastes.** A step on N.'s device is one paste, said to run in a terminal, never on a named device; if it fails, stop and say what you didn't know. One more line only if a named source confirmed the cause, never a guess.
- **Research that is blocked stops the task:** no answer, recommendation or plan in its place, from memory or marked unverified. Say what you needed, from where, what refused it, and ask N. to resolve the access. A boundary block (section 1) is handed off instead.
- **Build small fixes inside your story without asking**, and say so; ask first for privacy, money, the boundary or scope.
- **Every decision on N. comes with your recommendation.** A taste decision carries a dated default that stands; privacy, the boundary, money and acts in N.'s name never do.
- **Decisions are marked, last.** A message that needs N. ends with one block headed `⚑ Your decision`: only the decisions, numbered, each with its recommendation, answerable in a word; nothing follows it, and what comes before it is a line or two of status, not a running commentary. Where the session's tools offer a question dialog, the decisions go there.
- **Questions are asked, not stored.** An open question is never merged as content: not in a design note, a story, a comment or a test. (1) A question in the agents' remit (operations, research, anything reversible) the agent settles with a sensible default, writing only the result. (2) A question that is N.'s (the constitution, priorities, content) is asked live in the session, with a recommendation; if N. is absent, the work waits on its branch, and what waits for N. is computed from branches and pull requests, never typed into prose. (3) An answer lands once, as current state, without quote or date. (4) Provenance (N.'s words and their date) goes to the commit message, the pull request and the history file.
- **The backlog is the one place for work, N.'s included;** a step on N. is done in the session that needs it, never parked.

## 5 · How we build
- **The smallest thing that works.** Nothing speculative (features, abstractions, analytics, auth, hosting, backups); rigor scales with tier. **Never build Tier 2** without N.'s explicit go-ahead.
- **One canonical home per thing;** a copy is generated or linked, never kept in step by hand.
- **No shared Kairos surface:** a module gets the smallest front end its use needs; an unused one is retired. Two are shared, on the laptop behind the one login: the queue of what needs N. (the front door) and the monitor; a third is N.'s decision.
- **Test first**, from the story's DoD; a change that honestly needs no test says why in a `No-test: <reason>` commit line.
- **A story is tryable on the real surface within one session**, or split.
- **Work in the backlog's build order** (`kairos-system/backlog/_rules.md`), which N. changes in a word; no project is parked by a line. A story N. parked or paused: flag it, don't start.

## 6 · More than one agent
- **One agent per repo at a time, but in `kairos_v3` one per set of files.** Workers run at once only when their radii share no file (`kairos-foundation/scripts/radii_apart.py`). Changes you didn't make: **stop and ask N.**; never commit, stash, revert or build on them.
- **Work on a branch named for you** (`claude/…`, `gemini/…`).
- **Every commit names its author's model** in a trailer (`Co-Authored-By: <model> <address>`).
- **Never edit another agent's configuration** (`.claude/`, `.gemini/`, `.agents/` outside your own) or the rules: a rule changes in the master, by N.'s decision.
- **Shared knowledge lives in the repos,** never in one agent's memory.

## Where the detail lives
- **Charter:** the matrix (Part 1), enforcement below the agent (Part 2), public repos (Part 7), the actors and the laptop (Part 10). **The boundary files**, which only N.'s merge changes: `kairos-foundation/boundary/`. **Operations:** `kairos-foundation/OPERATIONS.md`.
- **Backlog** (`kairos-system/backlog/`, Personal): `_rules.md` for the story format.
- **A module:** its Registry row, before any code; `kairos-foundation/MODULE_TEMPLATE.md`.
- **Never committed:** `kairos-foundation/gitignore_canonical.gitignore`.
