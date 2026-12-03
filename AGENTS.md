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

Use the project-local skill for agent development. Follow the
[SDK compatibility guide](https://github.com/CompleteTech-Skills/github-repo-sync/blob/e84a07c6672570dac2adde7745bd81c50866e52a/tools/github-code-mode/README.md#cloudflare-sdk-examples)
before adapting the pinned Worker's examples. It covers routing, chat agents,
checkpoints, callable methods, observability, tool inputs, and webhook bodies.
Use the shared read-only GitHub Code Mode runner for repository inspection.
Keep this repository's Python entry point standalone and offline.
