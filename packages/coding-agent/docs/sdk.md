# SDK

`@earendil-works/pi-coding-agent` embeds Pi in a Node.js or Bun process. It provides direct TypeScript access to the agent, sessions, tools, models, and resources used by the command-line application.

Use the SDK for in-process TypeScript integration. For a language-independent or isolated subprocess, see [CLI Integration](cli-integration.md).

```typescript
import { createAgentSession } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession();

try {
  await session.prompt("What files are in the current directory?");
  console.log(session.getLastAssistantText());
} finally {
  session.dispose();
}
```

This uses the working directory, discovered resources, stored settings, and configured credentials. `prompt()` resolves when the run finishes.

The [complete minimal example](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/01-minimal.ts:1:1) also streams text events. All [SDK examples](../examples/sdk/) are typechecked with the repository.

<a id="session-management"></a>

## Session lifecycle

`createAgentSession()` creates an `AgentSession`. The session owns one conversation, its model and tools, queued messages, compaction state, and extension runtime.

Read current state through `session.messages`, `session.model`, `session.thinkingLevel`, `session.systemPrompt`, and `session.getActiveToolNames()`.

`session.systemPrompt` is read-only and returns the current effective system prompt, including changes that have not yet been sent to the model. Tool changes are declared to the model before the next request.

<a id="sessionmanager-api"></a>

### Session storage

Sessions are persistent by default. `SessionManager` owns the persisted or in-memory entry tree and tracks its active leaf. Branching changes that leaf without deleting abandoned branches. When Pi reconstructs model context, the manager selects the active branch and applies compaction.

`SessionManager` is authoritative for finalized model context. Restore external history by constructing the session with a manager containing those entries. Assigning `session.agent.state.messages` does not replace persisted context.

Use an in-memory manager when the host does not want session files:

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
});
```

See the checked [sessions example](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/11-sessions.ts:1:1) for creating, opening, continuing, listing, and forking sessions. [Session File Format](session-format.md) defines the persisted JSONL contract, and [Message Types](message-types.md) defines transcript values. For exact methods and signatures, use the exported TypeScript declarations or [`session-manager.ts`](vscode://file//Users/xuzh/git/pi/packages/coding-agent/src/core/session-manager.ts:1:1).

`cwd` selects the workspace used for project resource discovery, context files, session grouping, and built-in tool paths. Pass it explicitly when the target differs from `process.cwd()`.

`session.dispose()` aborts active work, invalidates extension contexts, disconnects from the agent, and removes event listeners. Call it when the session is no longer needed.

`AgentSessionRuntime` adds `newSession()`, `switchSession()`, `fork()`, and `importFromJsonl()`. Each operation replaces the active `AgentSession` and recreates services for the target working directory.

After a runtime replacement, subscriptions belong to the old `AgentSession` and must be rebound. See the [session runtime example](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/13-session-runtime.ts:1:1).

## Prompting

`prompt()` handles extension commands and expands file-based prompt templates before ordinary user messages enter the agent. For an accepted agent run, it resolves after the run finishes, including automatic retries.

A prompt sent while the session is already streaming must specify whether it should steer the current run or follow it. Calling `prompt()` without that choice rejects rather than guessing. This also applies to prompts sent while the session is idle: if another prompt starts a run while this one runs its `input` handlers or auth checks, for example two `prompt()` calls in the same tick, it is queued into that run or rejected the same way.

A steering message enters after the current assistant turn and its tool calls. A follow-up enters after the current run finishes its pending work. `steer()` and `followUp()` expose those behaviors directly and return `"queued"` if the input was queued (including after an extension transformed it), or `"handled"` if an extension consumed it.

`abort()` stops the active operation and waits for the session to become idle. `waitForIdle()` waits without aborting it.

## Subscribing to events

Subscribe before prompting when the host needs streamed output:

```typescript
const unsubscribe = session.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

try {
  await session.prompt("Explain this repository");
} finally {
  unsubscribe();
}
```

Session events report message updates, tool execution, queues, compaction, retries, and run lifecycle changes.

`message_end` contains the authoritative completed message. `agent_end` marks the end of one low-level agent run, but automatic recovery or queued work can still follow.

Use `agent_settled` when the host needs to know that Pi will not continue automatically.

## Configuring a session

Without overrides, the factory creates a `ModelRuntime`, file-backed `SettingsManager`, persistent `SessionManager`, `DefaultResourceLoader`, and the configured default tools.

Each boundary can be supplied explicitly:

- `modelRuntime`, `model`, `thinkingLevel`, and `scopedModels` control model access and selection.
- `settingsManager` supplies merged settings or an in-memory configuration.
- `sessionManager` supplies persistent or in-memory conversation history.
- `resourceLoader` supplies extensions, skills, prompt templates, themes, and context files.
- `tools`, `noTools`, `excludeTools`, and `customTools` control the active tool set.

Use `DefaultResourceLoader` when you want standard discovery with selected overrides. Supply a custom `ResourceLoader` when the host owns resource storage and discovery completely.

<a id="inlineextension"></a>

Inline extension factories can be supplied through `DefaultResourceLoader`. Give one an `InlineExtension` name only when it needs a stable name in diagnostics and startup output. A named inline extension with `replaceable: true` is left out when another extension registers a tool, command, or flag with a name it registers during loading, instead of both loading with a conflict. The CLI's built-in codemode, tool search, and MCP extensions are replaceable. A named entry with `builtin: true` is not an inline extension: it supplies the code of the `builtin:<name>` extension, which loads like a configured extension file. It loads by default, is listed in `pi config`, and is disabled by `-builtin:<name>` in the `extensions` setting or by `noExtensions`; `additionalExtensionPaths: ["builtin:<name>"]` loads it explicitly. It loads after project trust is resolved, so it cannot handle `project_trust`. The CLI's built-in extensions use it.

<a id="codemode-mcp"></a>

The CLI loads `codemode`, `tool_search`, and MCP as built-in extensions. SDK sessions do not; add `createCodemodeExtension()`, `createToolSearchExtension()`, and `createMcpExtension()` to the `extensionFactories` of `DefaultResourceLoader`. `codemode` and `tool_search` are registered inactive: enable them through the `defaultTools` setting (`["+codemode", "+tool_search"]` keeps the other default tools), or let the MCP extension activate them: `codemode` for servers with `codemode` exposure, `tool_search` for servers with `deferred` exposure. The MCP extension connects its servers on `session_start`, so call `session.bindExtensions()`. See [Codemode and MCP](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/14-codemode-mcp.ts:1:1).

See the focused examples for [models](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/02-custom-model.ts:1:1), [tools](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/05-tools.ts:1:1), [extensions](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/06-extensions.ts:1:1), and [full control](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/12-full-control.ts:1:1).

## Examples

| Example | Purpose |
|---|---|
| [Minimal](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/01-minimal.ts:1:1) | Create, prompt, observe, and dispose a session |
| [Custom model](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/02-custom-model.ts:1:1) | Select a model and thinking level |
| [System prompt](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/03-custom-prompt.ts:1:1) | Replace or append to the system prompt |
| [Skills](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/04-skills.ts:1:1) | Discover, filter, and add skills |
| [Tools](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/05-tools.ts:1:1) | Select built-in tools and their working directory |
| [Extensions](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/06-extensions.ts:1:1) | Load file-based and inline extensions |
| [Context files](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/07-context-files.ts:1:1) | Add or replace project instructions |
| [Prompt templates](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/08-prompt-templates.ts:1:1) | Add file-style prompt templates |
| [Credentials](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/09-api-keys-and-oauth.ts:1:1) | Configure credential and model storage |
| [Settings](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/10-settings.ts:1:1) | Supply file-backed or in-memory settings |
| [Sessions](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/11-sessions.ts:1:1) | Control session persistence and restoration |
| [Full control](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/12-full-control.ts:1:1) | Replace default discovery and state services |
| [Session runtime](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/13-session-runtime.ts:1:1) | Replace the active session safely |
| [Codemode and MCP](vscode://file//Users/xuzh/git/pi/packages/coding-agent/examples/sdk/14-codemode-mcp.ts:1:1) | Add the `codemode`, `tool_search`, and MCP extensions |

<a id="exports"></a>

## Resources

- [Choose a Model](models.md) covers model selection and compatible endpoints; [Providers](providers.md) covers credentials and provider-specific setup.
- [Configuration](configuration.md) explains normal discovery and settings; [Settings](settings.md) lists every setting.
- [Sessions and Context](sessions.md) explains session behavior; [Session Format](session-format.md) defines persisted entries; [Message Types](message-types.md) defines shared transcript values.
- [Extensions](extensions.md), [Skills](skills.md), and [Prompt Templates](prompt-templates.md) document resources supplied through a `ResourceLoader`.
- [CLI Integration](cli-integration.md) covers print, JSON, and RPC alternatives to an in-process SDK integration.
