---
name: close
description: >
  Delete a Claude Code background session: this one by default, or another by name.
  Use when the user says they are done with a session and asks to close, delete,
  remove or clean it up, or to close another background session by name.
---

# Close a background session

Delete a background session with `claude rm`, so it leaves `claude agents` and the
Claude apps. With no argument, close the session this runs in. With a name, close
that session instead.

## Steps

1. **Find the session.**
   - No argument: this session's ID is the last part of `$CLAUDE_JOB_DIR`. If the
     variable is unset, this is not a background session: say so and stop.
   - A name: look it up with `claude agents --json --all` and match `name`
     exactly. If nothing matches, or more than one does, list the names and ask.

2. **Check for work that would be stranded.** If the session changed files in a
   repository, check that repository for uncommitted changes and for commits not
   on any remote branch. If either exists, say what and ask before deleting. For
   this session, you know what it changed; for another, check the repositories its
   task names.

3. **Delete it.**

   ```sh
   claude rm "$id"
   ```

   Closing this session ends the process running the command, so there may be no
   output to read. Say it is being closed before running it.

## Notes

- The conversation stays on disk and opens again with `claude --resume`.
- Deleting removes the session from the workspace; the Claude apps archive its
  chat rather than delete it.
