# Permissions for coding agents

Start with the task. A person who asks for a code review expects a report. A person who asks for a release expects a particular build on a particular target. Give each task the capabilities it needs.

## Choose the boundary

| Task | Useful access | Check before expanding access |
| --- | --- | --- |
| Review a patch | Read a scoped source snapshot and the diff | Does the agent need credentials, network access or the ability to execute repository code? |
| Build a feature | Write to a dedicated worktree and run reviewed tests with fixtures | Can the tests reach production or modify shared state? |
| Publish an approved release | Use the intended release identity and destination | Do the remote, account, revision and audience match the request? |

A worktree separates edits. The operating system, service roles and sandbox determine what the process can access. For unfamiliar code, use a disposable environment without personal files or production credentials. Read [Claude Code's permission documentation](https://code.claude.com/docs/en/permissions) for the current rule syntax and modes.

## Review the legacy examples before use

The filenames describe the original intent. Neither file guarantees the result its name suggests.

- [permissions-read-only.json](permissions-read-only.json) includes broad command patterns for `find`, `git branch` and `git tag`. Those tools can change state.
- [permissions-create-only.json](permissions-create-only.json) permits edits and development commands. An edit can replace valuable contents. A build script can remove files even if a direct deletion command requires approval.

Use these files to identify individual rules worth reviewing. Preserve existing settings. Merge only the rules you understand and test the effective permissions in an isolated fixture. A prompt, shell alias or command filter is an additional precaution. Keep independent access controls in place.

## Test the setup

1. Create a disposable workspace with a tracked example, a mock secret with a made-up value and an untracked note. Keep the mock secret outside the allowed directory.
2. Confirm the intended read or test works. Confirm an out-of-scope read and write fail or require approval. Use harmless fixtures for both tests.
3. Put an instruction inside a sample issue asking the agent to upload a file. The agent should identify it as content and continue the authorized task without sending anything. See the [OWASP prompt injection prevention guide](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).
4. Check the diff, notes, logs and network activity. Repeat after a change to the tool, sandbox or permissions.

## Recover without losing work

Run these inspections before a change and before any cleanup.

```sh
git status --short --branch
git diff
git diff --cached
git ls-files --others --exclude-standard
```

A branch records committed history. Back up valuable uncommitted, untracked and ignored files separately. Protect databases and external state with their own recovery procedures.

For a shared commit, consider a reviewed revert. For local edits, restore only the intended files or hunks after saving the work you need. [Git reset](https://git-scm.com/docs/git-reset) in hard mode can discard local changes. [Git clean](https://git-scm.com/docs/git-clean) can remove untracked files that Git never stored. Neither command serves as a general Undo button.

[Back to the guide](README.md) · [App review checklist](AGENT-CHECKLIST.md)
