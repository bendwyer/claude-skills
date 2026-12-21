---
name: dispatch
description: >
  Start a task as a new Claude Code background session with Remote Control on, so it
  runs on its own and shows up in the Claude apps. Use when asked to dispatch, hand
  off, spin off or start a task in the background, or to start a new session from
  the phone, web or desktop app.
---

# Dispatch a background session

Start the task as its own background session (`claude --bg`) with Remote Control on,
then report its name. The session runs under Claude Code's supervisor, so it keeps
going when this session ends. Any Claude app can open it through Remote Control,
and any terminal on this machine can open it with `claude attach <name>`, which
gives the full terminal, `/mcp` included.

## Steps

1. **Name it.** Use the name the user gave, or pick a short kebab-case slug for the
   task, such as `fix-renovate-config`. Prefix it with the machine's name so sessions
   from different machines stay distinct in the apps' session list:
   `name="${CODER_WORKSPACE_NAME:-$(hostname)}-<slug>"`.

2. **Write the task as a standalone prompt.** The new session sees none of this
   conversation. Put everything it needs into the prompt: the goal, the repository
   or path, constraints the user stated, and what counts as done (for example "open
   a PR and report its link"). Do not shorten it to a reference like "the thing we
   discussed".

3. **Start it** from the folder the work belongs in. Default to the parent folder
   of the user's repositories (`~/workspaces` when it exists) so the session can
   reach every repo. Pass the prompt through a quoted heredoc so nothing in it is
   expanded by the shell:

   ```sh
   cd "$HOME/workspaces" 2>/dev/null || true
   claude --bg --name "$name" --remote-control "$name" "$(cat <<'TASK'
   <the standalone prompt>
   TASK
   )"
   ```

4. **Report** the session's name in one or two lines: it appears in the Claude apps
   under that name, and `claude attach <name>` opens it in a terminal. Then stop.
   Do not follow the session or wait for it; the user picks it up from the app.

## Notes

- Remote Control needs a claude.ai sign-in. If the command reports that Remote
  Control is unavailable, relay the message instead of retrying without it.
- An idle session nothing is attached to may have its process stopped after about
  an hour. Its conversation stays on disk, and a reply from an app or
  `claude attach` brings it back, so there is nothing to keep alive.
- Skip this skill for work that needs this conversation's context to make sense, or
  that the user wants done here and now.
