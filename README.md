# Agent skills

A collection of personal and third-party skills for Codex and Claude Code.

```text
skills/
  personal/                Skills I write and maintain
  third-party/             Skills imported from upstream projects
    asd-ste100/
      SKILL.md
      LICENSE
      examples/
      references/
      scripts/
```

| Skill | What it does | Source |
| --- | --- | --- |
| [asd-ste100](skills/third-party/asd-ste100/SKILL.md) | Rewrites ambiguous tool descriptions, prompts, and error messages in Simplified Technical English. | [danyuchn/asd-ste100-skill at `b390edb`](https://github.com/danyuchn/asd-ste100-skill/tree/b390edb3521d5bc53f9cba0d4f2abfd7311464c7) · [MIT](skills/third-party/asd-ste100/LICENSE) |

## Import into a project

Clone the collection once per laptop. These commands use Bash or Zsh and assume your GitHub SSH access is set up.

```sh
mkdir -p "$HOME/src"
git clone git@github.com:nocturnalq/skills.git "$HOME/src/skills"
```

From the project root, choose the skill directory for your agent.

| Agent | One project | All projects on this laptop |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) | `.agents/skills` | `$HOME/.agents/skills` |
| [Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load) | `.claude/skills` | `$HOME/.claude/skills` |

```sh
skill_source="$HOME/src/skills/skills/third-party/asd-ste100"
skill_dir=".agents/skills"   # Use .claude/skills for Claude Code
skill_target="$skill_dir/asd-ste100"

if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
  printf 'Skill already exists at %s\n' "$skill_target" >&2
else
  mkdir -p "$skill_dir" && cp -R "$skill_source" "$skill_target"
fi
```

Copy the whole skill directory so its relative paths resolve. Commit a project copy to give everyone who clones the project the same version. To install for all your projects on one laptop, set `skill_dir` to the corresponding home directory path in the table.

For a personal install that follows updates to the collection, use the home directory path and substitute `ln -s "$skill_source" "$skill_target"` for `cp -R "$skill_source" "$skill_target"`. Update the collection with `git -C "$HOME/src/skills" pull --ff-only`.

In Codex, select `$asd-ste100`. In Claude Code, type `/asd-ste100`. Try asking the skill to rewrite an error message so another agent can act on it. The optional bundled linter requires Python 3.

## Maintain the collection

- **Add a personal skill.** Create `skills/personal/<name>/SKILL.md` with YAML frontmatter containing `name` and `description`. Use the same name for the directory and keep any supporting files beside `SKILL.md`.
- **Add a third-party skill.** Copy the standalone skill and its supporting files into `skills/third-party/<name>/`. Keep its license and add a row to the catalog with the upstream URL and full commit SHA in the link.
- **Update a third-party skill.** Compare the new upstream revision with the recorded one, replace the standalone skill snapshot, and update the catalog link.
- **Update an imported copy.** Run `git -C "$HOME/src/skills" pull --ff-only`, compare the updated source with your installed copy, then move the old copy out of the agent's skills directory and rerun the import. A committed project copy updates on other laptops when you pull the project.
