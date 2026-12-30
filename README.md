# Configure Memory

Bring your memories, preferences and context to Claude, so you don't have to explain yourself again.

Configure keeps the preferences, projects, decisions and facts you choose in one profile you own. Connect it to Claude and to the other AI assistants you use, and each one can work from the same profile.

## Try it

- "Write a short intro email to a new client in my usual style."
- "Search my Configure memories for my current projects."
- "Remember in Configure that I prefer short answers with a concrete next step."
- "Save these to Configure: I use pnpm and I want dates written as YYYY-MM-DD."
- "Delete the pnpm memory you saved to Configure."

## Get started

1. Add the plugin and connect Configure when Claude asks.
2. Sign in with your phone number and a one-time code. A Configure account is free and is created as you sign in.
3. If you like, bring over what ChatGPT or another assistant already knows about you. That happens on Configure's own page.

## What it can do

The plugin holds one skill, which tells Claude when to look something up and when to save, and a connection to Configure's hosted server at `https://mcp-claude.configure.dev/mcp`. It runs nothing on your computer: no hooks, scripts or installs.

Claude looks something up when your saved preferences, projects or decisions could change its answer, such as writing in your voice, making a recommendation or planning something for you. It saves only what you ask it to keep, and it shows you a memory and waits for your yes before deleting it.

| Tool | What it does |
|---|---|
| `configure_memory_profile_read` | Shows your profile, or one part of it |
| `configure_memories_search` | Finds saved memories |
| `configure_memory_remember` | Saves one fact you ask Claude to keep |
| `configure_memories_remember_many` | Saves a list of facts you ask Claude to keep |
| `configure_memory_forget` | Deletes a memory Claude saved |

## Your data

Configure receives the facts you ask Claude to save, the words it searches for and the memories you ask it to delete. It does not receive your conversations or Claude's own memory, and this plugin cannot reach your email, calendar or files.

See, edit or delete anything, or disconnect Claude, at [configure.dev](https://configure.dev). Please keep passwords, payment and health details, government IDs and other people's private information out of it.

[Privacy policy](https://configure.dev/privacy.html) · [Terms](https://configure.dev/terms.html) · [Help](https://docs.configure.dev/mcp/claude) · support@configure.dev
