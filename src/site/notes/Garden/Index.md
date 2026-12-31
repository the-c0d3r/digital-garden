---
{"dg-publish":true,"permalink":"/garden/index/","tags":["gardenEntry"],"created":"2026-01-05 21:28","updated":"2026-01-22 16:03","ctime":"2026-02-22T14:12:05.676+08:00","mtime":"2026-12-31T09:38:38.644+08:00","dg-note-properties":{"modified_date":"2026-01-22 16:03","creation_date":"2026-01-05 21:28"}}
---

# Home

![Index-1.png](/img/user/03-Resource/Attachments/Index-1.png)

I'm a software developer, and this is where I publish my Obsidian notes.

Most of these started as notes for myself. I publish the ones I can because [[Garden/posts/Write in public\|writing in public]] makes me write more carefully. Some links here won't open yet. They point to notes I'm keeping private for now, either because they're unfinished or because they have things in them I can't share.

GitHub: [the-c0d3r](https://github.com/the-c0d3r/) · LinkedIn: [linkedin.com/in/thuyeintun](https://www.linkedin.com/in/thuyeintun/)

## What you'll find here

- #linux 
- #hacking 
- #knowledge 
- how I take notes, learn and think
- software development and programming

## Things I've built

- [[Garden/posts/Linked Note Exporter\|Linked Note Exporter]], my Obsidian plugin.
- My [dotfiles](https://github.com/the-c0d3r/dot-files). Lately I've moved most of my setup to Nix, so my packages and dotfiles are declared in one place.

### AI tools

I use Claude Code a lot at work, and these came out of that. There's more on why I made each one in [[Garden/posts/Claude Code\|this post]].

- [claude-sandbox-kit](https://github.com/the-c0d3r/claude-sandbox-kit): I run Claude Code inside a Docker sandbox, but my settings, memory and skills didn't come in with me, and nothing it learned came back out. This carries them both ways.
- [claude-skill-memory-promotion](https://github.com/the-c0d3r/claude-skill-memory-promotion): Claude would remember what I taught it, but only in that one project, so I kept teaching it the same things. This skill looks through project memory for lessons that apply everywhere and moves them up to the global level.
- [obsidian-llm-wiki](https://github.com/the-c0d3r/obsidian-llm-wiki): a Claude Code plugin for keeping an LLM wiki in Obsidian. A second agent reviews every change before it reaches the vault, and only asks me when something looks wrong.
- [skills](https://github.com/the-c0d3r/skills): the personal skills I've collected along the way.

## Recently published

```base
views:
  - type: table
    name: Table
    filters:
      and:
        - file.inFolder("Garden")
    order:
      - file.name
      - file.ctime
    sort:
      - property: file.ctime
        direction: DESC
    limit: 30
```


---

This site is powered by [Digital Garden](https://dg-docs.ole.dev/).