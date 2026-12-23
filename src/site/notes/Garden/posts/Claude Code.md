---
{"dg-publish":true,"permalink":"/garden/posts/claude-code/","created":"2026-12-17 22:10","updated":"2026-12-23 15:12","ctime":"2026-12-17T22:10:34.935+08:00","mtime":"2026-12-23T15:12:59.360+08:00","dg-note-properties":{"creation_date":"2026-12-17 22:10","modified_date":"2026-12-23 15:12"}}
---

# Claude Code

I have been using [[10-Inbox/claude\|claude]] a lot lately for work, and I have created a few things for my setup.

## Memory promotion skill

I realised that I have been repeating the same instruction to claude over multiple projects when I work with claude code in various projects, and whenever I instruct them to remember something, they did remember, but only in the project, and most of them are very project specific.

I have identified 4 different hierarchy that claude stores memory.

1. CLAUDE.md: this is where your general instructions is.
2. skills: this is loaded on demand when trigger phrases are detected.
3. memory.md: this is considered global memory, only loaded sometimes
4. project memory: this is only scoped to each project, so there is no cross project pollination of rules.

The higher it is in the hierarchy, the more it stays in the context and eats token. The lower it goes, the more isolated and scoped it becomes.

There are 2 problems that I am mainly trying to tackle.
1. How to make the instructions generic that can apply to other projects in general?
2. How to promote those instructions to higher level, so that other projects can also benefit from it.

So I made this [claude-skill-memory-promotion skill](https://github.com/the-c0d3r/claude-skill-memory-promotion).

This is triggered on demand. When triggered, it will go through all the project memories, try to distill those generic lessons or instructions, and promote them to either CLAUDE.md, memory, or skill. It will also try to merge and manage those instructions in different hierarchy.

## Personal Skills

These are my [personal AI skills](https://github.com/the-c0d3r/skills) that I ended up with after doing memory promotions. They are only triggered at different situations.

## Claude sandbox kit

I have been using claude code in a docker sandbox, and I found that my skills, memories, and claude.md are not carried inside, nor carried out when I exit the sandbox. Therefore I embarked to create this tool [claude-sandbox-kit](https://github.com/the-c0d3r/claude-sandbox-kit), this allows me to bring my claude related files into the sandbox microvm, and bring them back out when I exit them.

With my sandbox kit, your instructions, skills, memory, settings, plugins and MCP servers are applied to every Claude sandbox each time you start it with sandbox. Without this, a new sandbox starts with sbx's defaults.

This way, I was able to run claude code in a secure manner, and all lessons and memories and history are not stuck inside the sandbox.