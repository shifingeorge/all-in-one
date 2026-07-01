# write-master

A Claude Code plugin that packages the **Write Master** skill: a deliberate, multi-pass process for producing polished, high-impact written content — from high-traffic public posts to deeply personal letters.

## What's included

- **Skill** (`skills/write-master/`) — auto-triggers when you ask Claude to draft, rewrite, or polish written content, or when you invoke it by name. Includes a brand-voice reference overlay for public/brand content.
- **Slash command** (`/write-master`) — explicitly invoke the process with `/write-master <your writing task>`.

## Install

1. Copy this `write-master/` folder into your Claude Code plugins directory (or point Claude Code's plugin loader at it — check `claude --help` or your Claude Code settings for the exact plugin install path/command in your version).
2. Restart Claude Code (or reload plugins) so it picks up the new skill and command.
3. Confirm it loaded: run `/write-master` or ask Claude to "help me write a LinkedIn post" and check that it applies the multi-pass process (hook → structure → clarity pass → CTA → self-review).

## Usage

- **Automatic**: Ask for writing help naturally — "draft an email to...", "polish this blog post", "write a LinkedIn post about..." — and the skill triggers on its own for substantive writing tasks (not quick one-liners).
- **Explicit**: `/write-master write a cold outreach email to a potential design partner`

## Customizing brand voice

`skills/write-master/references/brand-voice.md` holds the brand voice guide (tone matrix, must-use/avoid terminology, examples) applied to public/brand content. Edit it to match your own brand, or delete the "Brand Voice Overlay" section in `SKILL.md` if you don't need it.

## Version

1.0.0
