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
    asd-ste100-ru/
      SKILL.md
      LICENSE
      agents/
      assets/
      evals/
      gost-r-58049-8.2.md
      scripts/
```

| Skill | What it does | Source |
| --- | --- | --- |
| [asd-ste100](skills/third-party/asd-ste100/SKILL.md) | Rewrites ambiguous tool descriptions, prompts, and error messages in Simplified Technical English. | [danyuchn/asd-ste100-skill at `b390edb`](https://github.com/danyuchn/asd-ste100-skill/tree/b390edb3521d5bc53f9cba0d4f2abfd7311464c7) · [MIT](skills/third-party/asd-ste100/LICENSE) |
| [asd-ste100-ru](skills/third-party/asd-ste100-ru/SKILL.md) | Rewrites Russian text in simplified technical Russian following section 8.2 of GOST R 58049–2017. | [ztemerbekov/asd-ste100-ru-skill at `72d3f89`](https://github.com/ztemerbekov/asd-ste100-ru-skill/tree/72d3f8929ee3a65d0803ccd8cd6fabda1a227f62) · [MIT](skills/third-party/asd-ste100-ru/LICENSE) for the skill code and text |

The upstream MIT license excludes the [GOST reference text](skills/third-party/asd-ste100-ru/gost-r-58049-8.2.md).

## Use with Codex

From your project's root, clone the collection directly into `.agents/skills`:

```sh
git clone git@github.com:nocturnalq/skills.git .agents/skills
```

Open Codex from the project root and select `$asd-ste100` or `$asd-ste100-ru`. Codex discovers the skills inside the clone automatically. [Codex skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

Run `git -C .agents/skills pull --ff-only` from the project root to update the collection.

If the project already has a `.agents/skills` directory with skills in it, clone into `.agents/skills/collection` and use that path when pulling updates. To use the collection across all projects on a laptop, clone into `~/.agents/skills/collection`.

## Use with Claude Code

Copy the individual skill directory, such as `skills/third-party/asd-ste100`, into your project's `.claude/skills/` directory, then type `/asd-ste100`. [Claude Code skill locations](https://code.claude.com/docs/en/skills#choose-where-skills-load)

The checkers included with `asd-ste100` and `asd-ste100-ru` require Python 3.

## Maintain the collection

- **Add a personal skill.** Create `skills/personal/<name>/SKILL.md` with YAML frontmatter containing `name` and `description`. Use the same name for the directory and keep any supporting files beside `SKILL.md`.
- **Add a third-party skill.** Copy the standalone skill and its supporting files into `skills/third-party/<name>/`. Keep its license and add a row to the catalog with the upstream URL and full commit SHA in the link.
- **Update a third-party skill.** Compare the new upstream revision with the recorded one, replace the standalone skill snapshot, and update the catalog link.
