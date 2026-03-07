---
theme: default
title: Claude Code
info: |
  A tech talk about Claude Code
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Claude Code

A new way to build software

---

# What is Claude Code?

- Anthropic's official CLI for Claude
- An agentic coding assistant that lives in your terminal
- Understands your codebase and can make changes across files

---
layout: two-cols
layoutClass: gap-8
---

# Anatomy of a Prompt

How Claude Code assembles each API request

**System Prompt**

<v-clicks>

1. **Base system prompt** <br> <small>Identity, tone, tool policies, security, env info</small>
2. **Tool definitions** <br> <small>18+ built-in tools (Bash, Read, Write, Edit, Glob, ...)</small>
3. **MCP tool definitions** <br> <small>From connected MCP servers</small>
4. **Skill descriptions** <br> <small>`~/.claude/skills/` and `.claude/skills/`</small>
5. **Appended system prompt** <br> <small>`--append-system-prompt` / SDK `append`</small>

</v-clicks>

<small>Note: `--system-prompt` replaces items 1-4 entirely</small>

::right::

<div class="mt-14"></div>

**Messages**

<v-clicks>

6. **CLAUDE.md** <br> <small>Loaded as user msg from `~/`, project root, `.claude/`</small>
7. **Conversation turns** <br> <small>User and assistant messages</small>
8. **Tool use / tool results** <br> <small>Interleaved in the conversation</small>
9. **System reminders** <br> <small>~40 types injected via `&lt;system-reminder&gt;` tags: current date, git status, plan mode, token usage, ...</small>

</v-clicks>

---

# Thank You!

Questions?
