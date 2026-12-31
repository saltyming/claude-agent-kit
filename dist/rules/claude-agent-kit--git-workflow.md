<!-- slate-agent-kit:common -->
# Git and preservation

Keep session work unless the user requests removal or the approved result replaces it. For undo (including 되돌려), identify this session's edits from tool calls and reverse only those with Edit / Write directly, never git. Clarify ambiguous scope. If the original is unclear, ask before inspecting the diff for undo. For a named ref ask which operation.

Before commits or PRs follow git prefs. Ask for needed unset values and save them. If prefs are missing, report and ask for this action. Resolve conflicts with contributing docs, templates or history with the user and record repository overrides. Check `git branch -vv` for PR base.

Destructive git requires the user to name the command and approve its exact line, flags, effects and losses. Inspect `git status`, `git stash list` and relevant log or reflog first. Disclose wider losses and wait. Run only that line. This covers `checkout --`, `restore`, `reset --hard`, `revert`, `clean -f*`, `stash drop`, `branch -D`, `push --force*`, `rebase` and `cherry-pick`.

Git prefs are explicit user choices. For no-gpg-sign pass --no-gpg-sign. Attribution off excludes Claude trailers, PR footers and other Anthropic credit.
