# Repository instructions

Read README.md, CONTRIBUTING.md, SECURITY.md and LICENSING.md before changes.
This is optional supporting infrastructure for node2shell-check issue #12.
Keep the Python entry point independently usable with the standard library.
Never execute native/package code, run Docker, extract archive members to disk,
follow links, infer runtime versions from tags/filenames, or expose config Env,
Cmd, hostnames, credentials or registry data. Preserve no-network defaults,
whiteout ordering, data/structure/expansion limits, exact digest evidence,
uncertainty, consumer provenance and protected/atomic publication.

Use synthetic local fixtures only. Run python -m unittest -v, actual CLI help
and git diff --check. GitHub Copilot must review published changes; address and
resolve findings and read exact-head hosted CI before merging. Report local
checks, hosted checks and artifact/runtime observations separately. Preserve
unrelated work and uncertain inputs. Never shut down or terminate WSL.

## Cloudflare Agents SDK

Use the project-local skill for agent development and the shared read-only
GitHub Code Mode runner for repository inspection. Keep this repository's
Python entry point standalone and offline.

When adapting the pinned SDK examples, apply these compatibility rules for
the installed packages.

- Await `routeAgentRequest()` before using a fallback response. Await
  `getAgentByName()` before invoking a method or forwarding a request.
- Use a route prefix such as `api/agents`. If you set the client's
  `basePath`, include the Agent binding and instance in the complete path.
- Extend `AIChatAgent` from `@cloudflare/ai-chat` for examples that use
  `onChatMessage()` or stored chat messages.
- Persist checkpoints with `ctx.stash(data)`. Read `ctx.snapshot` in
  `onFiberRecovered()` and check whether a snapshot exists.
- Read the map returned by `getCallableMethods()` inside the Agent. Expose
  any operation needed by the client through an authorized `@callable` method.
- Pass keys such as `state` to the observability subscription helper. The
  helper supplies the diagnostics channel prefix.
- Use `inputSchema` for tool definitions with AI SDK 5 and later.
- Read the raw webhook body once and use the same data for signature
  verification and parsing.
- Pass the parsed header array from PostalMime to `isAutoReplyEmail()`.
  `AgentEmail.headers` is a Fetch `Headers` object.
  [Cloudflare email example](https://developers.cloudflare.com/agents/examples/email-agent/#detecting-auto-reply-emails)
- Manage the chat input locally and submit the user message with
  `useAgentChat().sendMessage()` from `@cloudflare/ai-chat/react`.
  [Cloudflare chat client example](https://github.com/cloudflare/agents/blob/93a9d6f5b982faf48ba378f4019ed18a43735134/packages/ai-chat/README.md#client)
