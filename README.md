# code-wrapper

code-wrapper is a Node.js module for apps that run an AI coding agent's command-line tool as a subprocess: Claude Code (`claude`), the GitHub Copilot CLI (`copilot`), the Gemini CLI (`gemini`) or Cursor's CLI (`agent`). It is for developers building servers, bots and orchestrators on top of those CLIs, and handles the part every such app repeats: launching the CLI, turning its output into one typed event stream, and keeping session ids so the next turn resumes the conversation.

**Field guide: [tinkermonkey.github.io/code-wrapper](https://tinkermonkey.github.io/code-wrapper/)**: the idea, one turn traced through the wrapper, what each CLI supports, and where the project stands.

It also ships as a standalone `code-wrapper` binary that prints the same events as NDJSON, and a Python client for that binary, [py-code-wrapper](./py-code-wrapper/README.md).

## Install

Node.js 20 or later, and at least one of the CLIs on your `PATH`, signed in:

- `claude`: [Claude Code](https://code.claude.com/docs/en/cli-reference). The wrapper passes `CLAUDE_CODE_OAUTH_TOKEN` if set, otherwise `ANTHROPIC_API_KEY`.
- `copilot`: the [GitHub Copilot CLI](https://github.com/github/copilot-cli) (`npm install -g @github/copilot`).
- `gemini`: Google's [Gemini CLI](https://github.com/google-gemini/gemini-cli).
- `agent`: [Cursor's CLI](https://cursor.com/cli).

The package isn't published to npm yet. Install it from GitHub; its `prepare` script builds it on install:

```sh
npm install github:tinkermonkey/code-wrapper
```

## Example

One turn with Claude, keeping the session for the next turn:

```typescript
import { CliProcess, SessionManager } from '@tinkermonkey/code-wrapper';

const proc = new CliProcess('claude');            // or 'copilot', 'gemini', 'cursor'
const sessions = new SessionManager({ persistPath: './sessions.json' });
const session = sessions.resumeSession('thread-42') ?? sessions.newSession('thread-42');

for await (const event of proc.run({
  cwd: '/path/to/project',
  prompt: 'Read the README and summarize it',
  sessionId: session.cliSessionId,                // undefined on the first turn
  isFirstMessage: session.isFirst,
})) {
  console.log(event.seq, event.type);
  if (event.type === 'done') sessions.recordCliSessionId('thread-42', event.sessionId);
  if (event.type === 'error' && event.code === 'stale_session') sessions.clearSession('thread-42');
}
```

Run against the stand-in `claude` that the test suite uses ([fake-claude.mjs](./src/__tests__/fixtures/fake-claude.mjs), `golden-path` scenario), the loop yields these events (timestamps left out):

```json
{"seq":0,"type":"progress","elapsed":0}
{"seq":1,"type":"ready","sessionId":"sess-abc123","model":"claude-sonnet-4-6","tools":["Read","Write"]}
{"seq":2,"type":"text","text":"Hello from the agent!"}
{"seq":3,"type":"tool_use","id":"tu-1","name":"Read","input":{"path":"/test/file"}}
{"seq":4,"type":"tool_result","toolUseId":"tu-1","isError":false,"output":"file contents here"}
{"seq":5,"type":"done","sessionId":"sess-abc123","usage":{"inputTokens":100,"outputTokens":50,"cacheReadInputTokens":10,"cacheCreationInputTokens":5}}
```

The next turn passes `--resume sess-abc123` to `claude`. To clear a stale session and retry once automatically, iterate `runWithRecovery(proc, sessions, 'thread-42', options)` instead of `proc.run(options)`.

## Reference

### Import paths

| Import | Exports |
|---|---|
| `@tinkermonkey/code-wrapper` | Everything below |
| `@tinkermonkey/code-wrapper/process` | `CliProcess`, `runWithRecovery`, `ProcessOptions`, `CliBackend` |
| `@tinkermonkey/code-wrapper/events` | `parseCliLine`, `createCopilotAcpParser`, `createGeminiStreamParser`, `createCursorStreamParser`, the `ClaudeEvent` union and its event types |
| `@tinkermonkey/code-wrapper/sessions` | `SessionManager`, `createSessionStore`, `ISessionStore`, `Session` |

### ProcessOptions

| Field | Default | Description |
|---|---|---|
| `cwd` | required | Working directory for the CLI |
| `prompt` | required | Sent on stdin (Claude, Gemini), as an ACP `session/prompt` message (Copilot) or as `-p` (Cursor, up to 32 KB) |
| `skipPermissions` | `false` | Claude `--permission-mode bypassPermissions`, Copilot `--allow-all-tools`, Gemini `--dangerously-skip-permissions`, Cursor `--force` |
| `agent` | none | `--agent <name>` |
| `mcpConfigPath` | none | `--mcp-config <path>`, Claude only |
| `sessionId` | none | CLI session id to continue |
| `isFirstMessage` | `true` | Claude: `true` passes `--session-id`, `false` passes `--resume`. Other CLIs resume only when `false` |
| `idleTimeout` | `300` | Seconds without stdout before the process is stopped |
| `maxTimeout` | `3600` | Wall-clock ceiling in seconds |
| `signal` | none | `AbortSignal`; cancelling yields `error { code: 'aborted' }` |

The ten event types, the thirteen error codes and what each CLI supports are in the field guide's [event stream](https://tinkermonkey.github.io/code-wrapper/#events) and [backends](https://tinkermonkey.github.io/code-wrapper/#backends) sections, and in [src/events/types.ts](./src/events/types.ts).

### More documentation

- [ARCHITECTURE.md](./ARCHITECTURE.md): module design, the raw-to-normalized event mapping, process lifecycle
- [EXEC_BINARY.md](./EXEC_BINARY.md): the `code-wrapper` binary, its flags, NDJSON wire protocol and exit codes
- [schemas/claude-event.v1.schema.json](./schemas/claude-event.v1.schema.json): the wire format as JSON Schema
- [docs/DISTRIBUTION.md](./docs/DISTRIBUTION.md) and [examples/](./examples/): Docker and Ansible patterns for the binary
- [py-code-wrapper](./py-code-wrapper/README.md): the Python client

No tagged release exists yet, so prebuilt binaries and the PyPI package described there are not available. Build the binary locally with [Bun](https://bun.sh): `npm run build:binary`.

## Contributing

Issues and pull requests are welcome at [tinkermonkey/code-wrapper](https://github.com/tinkermonkey/code-wrapper/issues). Before sending a change:

```sh
npm install
npm run typecheck
npm test            # offline tests against stand-in CLIs; no credentials or network
```

`npm run test:live` and `npm run test:e2e` run real `claude` and `copilot` processes and spend real API credit. Both skip themselves when a CLI or its credentials are missing. CI runs the live suite on pushes to `main`; the end-to-end suite is only run by hand.

## License

[MIT](LICENSE). The Python client carries the same license in [py-code-wrapper/LICENSE](./py-code-wrapper/LICENSE).
