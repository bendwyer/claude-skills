---
name: close
description: >
  Delete the Claude Code background session this runs in. Use when the user says
  they are done with this session and asks to close, delete, remove or clean it up.
---

# Close a background session

Delete the background session this runs in with `claude rm`, so it leaves
`claude agents` and the Claude apps.

## Steps

1. **Find the session.** Its ID is the last part of `$CLAUDE_JOB_DIR`. If the
   variable is unset, this is not a background session: say so and stop.

2. **Check for work that would be stranded.** If the session changed files in a
   repository, check that repository for uncommitted changes and for commits not
   on any remote branch. If either exists, say what and ask before deleting.

3. **Delete it.**

   ```sh
   claude rm "$id"
   ```

   This ends the process running the command, so there may be no output to
   read. Say it is being closed before running it.

## Notes

- The conversation stays on disk and opens again with `claude --resume`.
- Deleting removes the session from the workspace; the Claude apps archive its
  chat rather than delete it.
