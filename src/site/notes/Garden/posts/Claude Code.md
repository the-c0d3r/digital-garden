---
{"dg-publish":true,"permalink":"/garden/posts/claude-code/","created":"2026-12-17 22:10","updated":"2026-12-23 15:12","ctime":"2026-12-17T22:10:34.935+08:00","mtime":"2026-12-28T09:59:18.373+08:00","dg-note-properties":{"creation_date":"2026-12-17 22:10","modified_date":"2026-12-23 15:12"}}
---

# Claude Code

I use Claude Code a lot at work, and over time I've built a few things around it. This post explains what each one is for.

## Memory promotion

I kept giving Claude the same instructions in different projects. When I asked it to remember something, it did, but only inside that project. Most of what it saved was tied to that project, even when the lesson behind it applied everywhere.

Claude keeps instructions in a few different places, and each one is a trade-off between how widely it applies and how much context it costs:

1. `CLAUDE.md` (and `rules/*.md`): my global instructions. Loaded in full in every session.
2. My personal memory file, `MEMORY.md`: global notes Claude writes for itself. My `CLAUDE.md` imports it, so it's also there every session.
3. Skills: only the name and description sit in context. The rest loads when a task matches.
4. Project memory: only loaded in that one project, so its rules don't leak into others.

The further up the list, the more projects it reaches, and the more tokens it takes up in every session.

That left me with two problems:

1. How do I turn a project-specific instruction into a general one?
2. How do I move it up the list so other projects benefit too?

So I wrote [claude-skill-memory-promotion](https://github.com/the-c0d3r/claude-skill-memory-promotion). I run it when I want a clean-up. It reads through project memory, picks out lessons that apply beyond that project, and proposes where each should go: global instructions, personal memory, or a skill. It also merges duplicates across those places so the same rule doesn't live in three files.

## Personal skills

[skills](https://github.com/the-c0d3r/skills) is what I ended up with after a few rounds of memory promotion. Each one only kicks in for a particular kind of task.

## Claude sandbox kit

I run Claude Code in a Docker sandbox. The problem was that my skills, memory and `CLAUDE.md` didn't come into the sandbox with me, and anything Claude learned inside was lost when I left.

[claude-sandbox-kit](https://github.com/the-c0d3r/claude-sandbox-kit) fixes that. It copies my instructions, skills, memory, settings, plugins and MCP servers into every sandbox I start, and brings them back out when I exit. Without it, each new sandbox starts with the sandbox tool's defaults.

So I get to run Claude Code in isolation without leaving my memory and history stuck inside.

## LLM wiki

I came across Andrej Karpathy's [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) idea: let an AI agent do the tedious bookkeeping of a personal knowledge base. I tried a few implementations and settled on [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian), a Claude Code plugin for managing an Obsidian vault.

After using it for a while, I found it burned a lot of tokens on simple jobs like ingesting a file and linking it. Having Claude open a whole file just to add a few lines is expensive, so I started replacing steps like that with scripts. The patches kept piling up. I looked at moving to the plugin's newer version, but there were just too many changes.

So I wrote my own, [obsidian-llm-wiki](https://github.com/the-c0d3r/obsidian-llm-wiki). It's built from scratch, borrowing some of the design from the original.

The main thing I added is a review step. Every change the agent proposes goes to a second, read-only agent first. If the reviewer is happy, the change goes in. If it finds a problem, it stops and asks me. The wiki gets cross-checked, I don't have to do the upkeep myself, and I still hear about anything that looks wrong.
