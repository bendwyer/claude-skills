# claude-skills

Agent skills, installed with `gh skill`:

```sh
gh skill install bendwyer/claude-skills <name> --dir "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills" --pin <tag>
```

Skills live in `skills/<name>/SKILL.md`. Tag a release to make a version
pinnable; `gh skill update` skips pinned skills, so the pin is what moves a
version.
