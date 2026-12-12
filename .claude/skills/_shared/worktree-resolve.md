# Resolving the worktree path (shared procedure)

## Procedure

1. **Get the worktree information from the Issue body**:
   ```bash
   uv run kaji issue view [issue_id] --json body -q '.body'
   ```

2. **Extract the relative path of the worktree**:
   - In the form `> **Worktree**: \`../[worktree_dirname]\`` (the value `/issue-start` recorded)

3. **Convert it to an absolute path**:
   ```bash
   MAIN_REPO=$(git rev-parse --show-toplevel)
   WORKTREE_PATH=$(realpath "$MAIN_REPO/../[worktree_dirname]")
   ```

4. **Check that it exists**:
   - If it does not exist, tell the user to run `/issue-start [issue_id]` and stop

## Notes

- In Claude Code, the Bash cwd is reset every time
- Run every Bash command as `cd [absolute-path] && command`
- Use absolute paths with the Read/Edit/Write tools
