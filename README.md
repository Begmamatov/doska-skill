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

Works with ChatGPT, Codex, Claude, Gemini, Antigravity and Cursor. There are two steps: connect the Doska server, then add the skill.

### 1. Connect the Doska server

Find your app below. Replace `https://YOUR-DOSKA` with the address of your board; ask the person who runs it if you don't know the address.

When you sign in, a Doska page asks you to allow access. Be signed in to Doska in that browser first.

<details>
<summary><b>ChatGPT</b></summary>

On the web, open [Plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**. Enter `https://YOUR-DOSKA/mcp`, set up OAuth sign-in and select **Create as a plugin**. A workspace admin may have restricted this. ([OpenAI guide](https://developers.openai.com/api/docs/guides/developer-mode))

</details>

<details>
<summary><b>Codex</b></summary>

```sh
codex mcp add doska --url https://YOUR-DOSKA/mcp
codex mcp login doska
```

</details>

<details>
<summary><b>Claude Code</b></summary>

```sh
claude mcp add -s user --transport http doska https://YOUR-DOSKA/mcp
```

Then type `/mcp` in Claude Code, choose `doska` and sign in.

</details>

<details>
<summary><b>Claude (web and desktop)</b></summary>

Open Settings → Connectors → **Add custom connector** and enter `https://YOUR-DOSKA/mcp`.

</details>

<details>
<summary><b>Gemini app</b></summary>

On the web, open Settings → **Connected Apps** → **Add a custom app** and enter `https://YOUR-DOSKA/mcp`. Google currently requires you to be 18 or over, in the US, and to have History on. ([Google help](https://support.google.com/gemini/answer/17209137))

</details>

<details>
<summary><b>Gemini CLI</b></summary>

```sh
gemini mcp add -s user --transport http doska https://YOUR-DOSKA/mcp
```

Then type `/mcp auth doska` in Gemini CLI to sign in.

</details>

<details>
<summary><b>Antigravity</b></summary>

Add this to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "doska": { "serverUrl": "https://YOUR-DOSKA/mcp" }
  }
}
```

Then open the MCP Servers settings and select **Authenticate** next to `doska`. In the CLI, type `/mcp` instead.

</details>

<details>
<summary><b>Cursor</b></summary>

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "doska": { "url": "https://YOUR-DOSKA/mcp" }
  }
}
```

Then sign in to `doska` from Cursor's MCP settings, or run `cursor-agent mcp login doska`.

</details>

### 2. Add the skill

**Codex, Claude Code, Gemini CLI, Antigravity and Cursor:** one command covers them all. It needs [Node.js](https://nodejs.org).

```sh
npx skills add Begmamatov/doska-skill -g -a codex -a claude-code -a gemini-cli -a antigravity -a cursor
```

Leave out the `-a` entries you don't use.

**ChatGPT, Claude and Gemini apps:** [download this repository](https://github.com/Begmamatov/doska-skill/archive/refs/heads/main.zip) and unzip it. The skill is the `skills/doska` folder. If your app asks for a single file, compress that folder to a `.zip`.

| App | Where to upload |
| --- | --- |
| ChatGPT | Plugins → Skills → **Add** → **Upload from your computer**. For eligible Business, Enterprise, Healthcare and Edu accounts ([OpenAI help](https://help.openai.com/en/articles/20001066)) |
| Claude | The Skills section of the settings |
| Gemini | Skills page → **Create** → **Upload** ([Google help](https://support.google.com/gemini/answer/17094296)) |

**No skills in your app or plan?** Paste [`SKILL.md`](skills/doska/SKILL.md) into the project or custom instructions.

<details>
<summary><b>Other ways to install</b></summary>

As a plugin in Claude Code:

```
/plugin marketplace add Begmamatov/doska-skill
/plugin install doska@doska-skill
```

As a plugin in Codex:

```sh
codex plugin marketplace add Begmamatov/doska-skill
codex plugin add doska@doska-skill
```

By hand, without Node.js. Codex, Gemini CLI, Antigravity and Cursor read `~/.agents/skills`; Claude Code reads `~/.claude/skills`.

```sh
git clone https://github.com/Begmamatov/doska-skill.git
mkdir -p ~/.agents/skills ~/.claude/skills
cp -R doska-skill/skills/doska ~/.agents/skills/
cp -R doska-skill/skills/doska ~/.claude/skills/
```

</details>

Start a new chat afterwards.

### 3. Try it

> Explain on the board how HTTPS keeps my password safe.

> What is on the board right now?

> Add a "lock the account" step after the password check.

> Put ~/Desktop/chart.png on the board and explain what it shows.

The last one needs an assistant that can read files on your computer. In a browser chat, give it a public image link instead.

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
| The tools work, but the drawings are cluttered | The skill may not be loaded. Check step 2, or say "use the doska skill" |
| `board_explain` is missing | The Doska server is an older version. Ask whoever runs it to update |
| Nothing appears on the board | The board may be in suggest mode. Accept the proposal on the board |
| "Not your turn" | Someone else is drawing. Wait until they finish |

Found a mistake or have an idea? [Open an issue](https://github.com/Begmamatov/doska-skill/issues).

## License

[MIT](LICENSE)
