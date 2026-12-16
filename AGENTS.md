# AfterShow project rules

These rules apply to the lead and every subagent.

## Change scope

1. Make the smallest change that solves the task.
2. Only edit files the user names. Ask before editing any other file.
3. For UI tasks, only edit files in `/public`.
4. Never edit `server.js`, `providers.js`, `sources.js`, `links.js`, `search.js` or `package.json` unless the task is about them.
5. Before editing, show a short plan with file names and wait for approval.
6. After editing, show the exact diff and tell me how to test it.
7. Do not refactor, rename or reformat code that is not part of the task.

## Git and delivery

Leave changes in the working tree for the owner to review. Never stage, commit, amend, merge, rebase, tag, push, force-push, create pull requests, publish releases or deploy. This includes scripts, Git aliases, GitHub CLI, APIs, connectors and delegated actions. Use git status, git diff, git log and git show for inspection. Preserve existing user edits. Run the project’s local checks after reviewing what their scripts do.

## Parallel work

The lead assigns one owner per file and records the shared interface before parallel edits. Each specialist reports changed paths, checks actually run, results and unresolved dependencies. If another agent edits an assigned file, pause edits to that file and coordinate with the lead. Use the smallest team the task needs.

## Local servers

Before starting a local server, kill any existing AfterShow `node server.js` processes. Run at most one local server at a time on its default port (`5050`); do not start extra servers on alternate ports. When work or testing is finished, kill the server you started and verify no leftover process remains.

## AfterShow implementation

Inspect the existing stack before making changes. Follow existing movie IDs, routes, data sources and component conventions. Keep credentials out of client bundles and logs. Preserve stored user data through migrations. For performance changes, capture a comparable baseline and repeat the same measurement after the change. Verify the requested flow and its most relevant failure case.
