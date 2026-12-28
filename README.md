<img src="assets/logo.svg" alt="" width="72">

# Doska skill

Teaches your AI assistant to use a [Doska](#what-is-doska) board the way a good teacher uses a whiteboard: one clear idea, a short story, a concrete example.

![A Doska board explaining why a payment is never charged twice: three cards for the problem, a card and a code block for the solution, and a one-line takeaway](assets/explain.png)

*Drawn from [`explain.json`](skills/doska/examples/explain.json) with a single `board_explain` call.*

## What is Doska?

Doska ("board" in Uzbek) is a shared whiteboard for people and AI assistants. The assistant connects through MCP, sees what you drew, and draws next to it.

This repository holds only the skill: the instructions that help the assistant explain well. You also need access to a Doska board.

## What your assistant learns

- **Explain** a topic with cards, text, code, images and arrows
- **Read** a board and answer questions about it
- **Edit** a diagram without disturbing what you drew
- **Add images** from a file, a link, or drawn as SVG
- **Check its own work** by looking at the rendered board before finishing

## Set up

### 1. Connect the Doska server

Replace `https://YOUR-DOSKA` with the address of your board. Ask the person who runs it if you don't know the address.

**Claude Code**

```sh
claude mcp add --transport http doska https://YOUR-DOSKA/mcp
```

Then type `/mcp` in Claude Code, choose `doska` and sign in.

**Claude (web and desktop):** open Settings → Connectors → Add custom connector and enter `https://YOUR-DOSKA/mcp`.

**Codex**

```sh
codex mcp add doska --url https://YOUR-DOSKA/mcp
codex mcp login doska
```

The sign-in opens a Doska page that asks you to allow access. You need to be signed in to Doska in that browser.

### 2. Install the skill

**Claude Code**, as a plugin. Type these in Claude Code:

```
/plugin marketplace add Begmamatov/doska-skill
/plugin install doska@doska-skill
```

**Any assistant that reads skills from a folder:** copy `skills/doska` there. The folder is `~/.claude/skills` for Claude Code and `~/.codex/skills` for Codex.

```sh
git clone https://github.com/Begmamatov/doska-skill.git
mkdir -p ~/.claude/skills
cp -R doska-skill/skills/doska ~/.claude/skills/
```

**Other assistants:** paste the contents of [`SKILL.md`](skills/doska/SKILL.md) into the project or custom instructions.

### 3. Try it

> Explain on the board how HTTPS keeps my password safe.

> What is on the board right now?

> Add a "lock the account" step after the password check.

> Put ~/Desktop/chart.png on the board and explain what it shows.

The assistant writes in the language you use.

## What's inside

| File | Contents |
| --- | --- |
| [`SKILL.md`](skills/doska/SKILL.md) | How to think, word and draw an explanation |
| [`references/tools.md`](skills/doska/references/tools.md) | All 21 tools and their limits |
| [`references/changes-apply.md`](skills/doska/references/changes-apply.md) | Precise edits and process diagrams |
| [`references/images.md`](skills/doska/references/images.md) | Uploading and captioning images |
| [`references/errors.md`](skills/doska/references/errors.md) | Error codes and what to do |
| [`examples/`](skills/doska/examples) | Working inputs for an explanation and a flowchart |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The assistant says it has no Doska tools | Check step 1, then start a new chat |
| `board_explain` is missing | The Doska server is an older version. Ask whoever runs it to update |
| Nothing appears on the board | The board may be in suggest mode. Accept the proposal on the board |
| "Not your turn" | Someone else is drawing. Wait until they finish |

Found a mistake or have an idea? [Open an issue](https://github.com/Begmamatov/doska-skill/issues).

## License

[MIT](LICENSE)
