# FarsiRouter skills

Agent skills and an MCP server connection for [FarsiRouter](https://farsirouter.ir), a platform that gives Persian-speaking users the APIs of hundreds of AI models, many of them below the provider's official price, with payment in Toman.

The skills teach a coding agent how to connect tools to FarsiRouter, write code against its API, and move an existing project onto it. They are plain Markdown and work in any agent that reads the Agent Skills format. In Claude Code the repository installs as one plugin.

## Skills

| Skill | What the agent can do with it |
| --- | --- |
| [`farsirouter-setup`](skills/farsirouter-setup/SKILL.md) | Connect Claude Code, Codex CLI, OpenCode, Cursor, Aider, Cline, Roo Code, Kilo Code or Continue to FarsiRouter, test the connection, and fix 401, 402, 404 and 429 errors |
| [`farsirouter-api`](skills/farsirouter-api/SKILL.md) | Write and debug code that calls the API with the OpenAI SDK, Anthropic SDK, LangChain, LlamaIndex or the Vercel AI SDK: endpoints, model ids, prices, billing, errors and retries |
| [`farsirouter-migrate`](skills/farsirouter-migrate/SKILL.md) | Move a project from OpenAI, Anthropic or OpenRouter to FarsiRouter: base URL, key, model id mapping, unsupported features, cost comparison |

## Install in Claude Code

```
/plugin marketplace add farsirouter-ai/farsirouter-skills
/plugin install farsirouter@farsirouter
```

Or from a shell:

```bash
claude plugin marketplace add farsirouter-ai/farsirouter-skills
claude plugin install farsirouter@farsirouter
```

The plugin adds the three skills and connects the [FarsiRouter MCP server](https://github.com/farsirouter-ai/farsirouter-mcp), which gives the agent live model search, prices, cost estimates and the docs.

### The API key and the MCP server

The plugin's MCP configuration sends the header `Authorization: Bearer ${FARSIROUTER_API_KEY:-}` to `https://farsirouter.ir/mcp`.

- Without `FARSIROUTER_API_KEY` in the environment, the header is empty and the public tools (models, prices, cost estimates, docs) work as usual.
- With it set, the `get_balance` tool can also read the wallet balance of that key's account. The key goes only to FarsiRouter's own server.

No tool on the server sends a chat or image request, so the plugin cannot spend wallet credit on its own.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/farsirouter-ai/farsirouter-skills
```

The extension connects the MCP server and brings the three skills.

## Install in other agents

With the [skills](https://github.com/vercel-labs/skills) installer:

```bash
npx skills add farsirouter-ai/farsirouter-skills
```

Or by hand: copy the folders under [`skills/`](skills) into the directory your agent reads skills from (for example `~/.claude/skills/` or a project's `.claude/skills/`). Each skill is self-contained.

## What you need

A FarsiRouter account and an API key from [farsirouter.ir/keys](https://farsirouter.ir/keys). Keys start with `sk-fr-`. The model list and its prices are public: [farsirouter.ir/models](https://farsirouter.ir/models) or `GET https://api.farsirouter.ir/v1/models`.

## Links

- Website: https://farsirouter.ir
- Documentation (Persian): https://farsirouter.ir/docs
- Models and prices: https://farsirouter.ir/models
- CLI: https://github.com/FarsiRouter/farsirouter-cli
- MCP server: https://github.com/farsirouter-ai/farsirouter-mcp

## License

MIT. Product names such as Claude Code, Cursor, Codex and OpenCode belong to their owners; FarsiRouter is not affiliated with them.
