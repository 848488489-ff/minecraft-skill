# Minecraft Skill

A Minecraft knowledge-base skill for AI coding agents, compatible with
OpenCode, OpenClaw, and other agent tools that follow the Anthropic Agent
Skills convention (`SKILL.md` + YAML frontmatter).

[简体中文](README.zh.md) | [English](README.md)

## What it does

When the skill is loaded, its body is injected into the agent's context as a
system prompt. It contains a curated Minecraft knowledge base:

- **Minecraft basics** — developer, creator, release date, sales, game modes
- **Java Edition vs Bedrock Edition** — platform, mods, mechanics, servers, performance
- **Pricing** — international & China regions, console, mobile
- **Minecraft cheat / anti-cheat community glossary** — cheat clients, obfuscators, anti-cheat terms, community slang

Two language versions are provided (same content; the Chinese version is the
higher-quality source-language edition):

- `SKILL.md` — **Chinese** (primary, loaded by the tool)
- `SKILL.en.md` — **English** (corresponding translation)

Use it to answer any Minecraft-related question from this knowledge base.

## License

Released under The Unlicense (public domain). See `LICENSE`.
