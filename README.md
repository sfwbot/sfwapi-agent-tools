# sfwapi-agent-tools

Plugin, MCP configuration and rule files for using the [SFW API](https://sfwapi.dev) (NSFW and nudity detection for images, GIFs and videos) from Claude Code, Codex, Cursor and other coding agents.

Media is scored across four content levels (`0` Everyday, `1` Revealing, `2` Implied nudity, `3` Explicit) with `art` and `sex_object` flags and an optional blocking policy. Everything is processed in memory and never stored. 500 free credits a month at [sfwapi.dev/console](https://sfwapi.dev/console).

## Claude Code

```bash
claude plugin marketplace add sfwbot/sfwapi-agent-tools
claude plugin install sfwapi@sfwapi-agent-tools
```

Inside a session: `/plugin marketplace add sfwbot/sfwapi-agent-tools` then `/plugin install sfwapi@sfwapi-agent-tools`. The plugin ships one skill, `sfwapi`, that activates when you ask for nudity detection, an NSFW filter or upload moderation. Third-party marketplaces do not auto-update by default; turn it on under `/plugin` if you want new versions.

The plugin also connects the hosted SFW API MCP server (`https://api.sfwapi.dev/mcp`), so Claude can check media itself with `analyze_url` and `get_account`. It reads your key from the environment variable `SFWAPI_API_KEY`; set it before you start Claude Code. Without the key the skill still works and only the MCP server stays disconnected.

## MCP server without the plugin

```bash
# hosted, nothing to install
claude mcp add --transport http sfwapi https://api.sfwapi.dev/mcp --header "Authorization: Bearer $SFWAPI_API_KEY"

# local stdio server, adds analyze_file for files on your machine
claude mcp add sfwapi -e SFWAPI_API_KEY=$SFWAPI_API_KEY -- npx -y @sfwapi/mcp
```

Setup for Cursor, VS Code, Codex and Claude Desktop: [sfwapi.dev/mcp](https://sfwapi.dev/mcp). Tool reference: [sfwapi.dev/docs/mcp](https://sfwapi.dev/docs/mcp).

## Codex

Copy the `## Image moderation` block from [`AGENTS.md`](AGENTS.md) into your repository's `AGENTS.md`.

## Cursor

Copy [`.cursor/rules/sfwapi.mdc`](.cursor/rules/sfwapi.mdc) into your project. Cursor also reads `AGENTS.md` and `.claude/skills/`, so either of the files above works too.

## Official SDKs

| Language | Package | Install | Reference |
|---|---|---|---|
| TypeScript / JavaScript | [`@sfwapi/sdk`](https://www.npmjs.com/package/@sfwapi/sdk) | `npm install @sfwapi/sdk` | [sfwapi.dev/docs/sdks/typescript](https://sfwapi.dev/docs/sdks/typescript) |
| Python | [`sfwapi`](https://pypi.org/project/sfwapi/) | `pip install sfwapi` | [sfwapi.dev/docs/sdks/python](https://sfwapi.dev/docs/sdks/python) |
| .NET / C# | [`SfwApi`](https://www.nuget.org/packages/SfwApi) | `dotnet add package SfwApi` | [sfwapi.dev/docs/sdks/dotnet](https://sfwapi.dev/docs/sdks/dotnet) |
| MCP server | [`@sfwapi/mcp`](https://www.npmjs.com/package/@sfwapi/mcp) | `npx -y @sfwapi/mcp` | [sfwapi.dev/docs/mcp](https://sfwapi.dev/docs/mcp) |

## Anything else

Paste this prompt into your agent:

> Add nudity moderation to image uploads using the SFW API. Read https://sfwapi.dev/llms-full.txt first. Use
> the official SDK if one exists for this language (npm `@sfwapi/sdk`, pip `sfwapi`, NuGet `SfwApi`), otherwise POST to
> https://api.sfwapi.dev/v1/analyze. Block at level 2 and above by default and make the level configurable.
> Keep the API key in the environment variable `SFWAPI_API_KEY` on the server and never send it to the
> browser. Retry only on 429 and 503, using the Retry-After header.

## Docs for agents

| Resource | URL |
|---|---|
| Index for agents | https://sfwapi.dev/llms.txt |
| Every docs page in one file | https://sfwapi.dev/llms-full.txt |
| Any docs page as Markdown | `https://sfwapi.dev/md/<page>`, for example https://sfwapi.dev/md/quickstart |
| OpenAPI 3.1 | https://sfwapi.dev/openapi.json |
| Interactive playground | https://api.sfwapi.dev/playground |

## Layout

```
.claude-plugin/plugin.json       plugin manifest
.claude-plugin/marketplace.json  marketplace manifest (the plugin lives at the repo root)
.mcp.json                        MCP server the plugin connects (hosted endpoint)
skills/sfwapi/SKILL.md           the skill
skills/sfwapi/reference.md       offline API reference, generated
AGENTS.md                        Codex / Cursor recipe, generated
.cursor/rules/sfwapi.mdc         Cursor project rule, generated
```

The generated files are built from the docs at [sfwapi.dev](https://sfwapi.dev), so edit them there rather than here.

## License

MIT
