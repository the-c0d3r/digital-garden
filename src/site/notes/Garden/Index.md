---
{"dg-publish":true,"permalink":"/garden/index/","tags":["gardenEntry"],"created":"2026-01-05 21:28","updated":"2026-01-22 16:03","ctime":"2026-02-22T14:12:05.676+08:00","mtime":"2026-12-23T15:14:28.960+08:00","dg-note-properties":{"modified_date":"2026-01-22 16:03","creation_date":"2026-01-05 21:28"}}
---


# Index

## About me

Github: [the-c0d3r](https://github.com/the-c0d3r/)
LinkedIn: [linkedin.com/in/thuyeintun/](https://www.linkedin.com/in/thuyeintun/)

Welcome to my digital garden. This is where I publish my [[03-Resource/knowledge/Obsidian\|Obsidian]] notes.

The purpose of this site is to share my notes with the world and [[Garden/posts/Write in public\|Write in public]]. There might be links that seems dead, but those are my currently private notes that I am not publishing just yet, for a variety of reasons, maybe it is unpolished, maybe it contains sensitive data, etc. 

In general I have notes for like
- software development
- #linux 
- #hacking 
- #knowledge 
- Programming

## Projects
- my own obsidian plugin [[Garden/posts/Linked Note Exporter\|Linked Note Exporter]] 🚀
- my [dotfiles](https://github.com/the-c0d3r/dot-files) : recently I have been heavily into [[10-Inbox/Nix\|Nix]] to declaratively manage my packages, and dotfiles.
- projects I made for [[Garden/posts/Claude Code\|Claude Code]], such as custom skill for memory promotion, docker sandbox kit, and a few personal skills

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