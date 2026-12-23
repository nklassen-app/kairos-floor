# CLAUDE.md — Claude Code's way into the Kairos rules

The rules for every agent are in `AGENTS.md`, beside this file, imported here so Claude Code loads them. Every copy is verbatim: edit the master, `kairos-foundation/CLAUDE.md`, never a copy.

@AGENTS.md

## Claude Code only
- Your hooks and settings (`session_guard.py`, the deny rules) are a second layer; the first holds below the agent (Charter Part 2).
- Before a step goes to N., in chat or in the backlog, run the `step-check` skill, and N. gets only what it leaves.
- Before a hand-off (a pull request or `push_all.sh`), run the `charter-check` skill on the whole change; its one-line verdict goes first in what N. reads. A commit a reviewer reads is read against the Charter once, by that reviewer: a worker skips its own check only where `change_class.py` says its change is not `text`.
