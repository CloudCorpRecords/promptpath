# promptpath

Search a published AI-video catalogue: find videos, series, learning paths, and open creator topics. promptpath is a local forwarding client for the hosted MCP service at intotheprompt.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`find_videos`** — Search Into the Prompt's short practical AI videos (ChatGPT, Claude, NotebookLM, prompting, using AI responsibly, studying, personal finance and RAG: how AI answers from your own documents) for a topic or question, in the person's own words. Required: `query`.
- **`learning_path`** — Suggest a short, ordered list of Into the Prompt videos for a goal or a person, such as "I'm a student new to AI", "I'm a teacher", "I run a small business" or "I want to use AI at work".
- **`list_series`** — List every live Into the Prompt video series: what it teaches, where it sits on the map, and how many videos it has.
- **`creator_program`** — How the Into the Prompt Community Creator Program works: each ITP Trainer owns a whole Series of 10 to 30 short videos, the four types of Series, the pay per approved video, how to record, the seven steps from applying to being paid, and where to apply.
- **`open_topics`** — Which topics or Series Into the Prompt is looking for creators to make, and how to apply.
- **`search`** — Search Into the Prompt's videos and series for a question. Required: `query`.
- **`fetch`** — Fetch one Into the Prompt record by the id a search returned: a video (its key, such as "claude-1-2"), a series ("series:claude") or the creator programme ("creator-program"). Required: `id`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/promptpath mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "promptpath": {
      "command": "npx",
      "args": ["-y", "@reneturcios/promptpath", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/promptpath
docker run --rm ghcr.io/cloudcorprecords/promptpath find_videos '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
promptpath find_videos '{"query":"test query"}'
promptpath learning_path '{}'
promptpath --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://intotheprompt.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so promptpath sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `promptpath error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
