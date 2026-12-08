# `memothelemo/skills`

A collection of skills I made, designed for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
You may try my skills with other coding agents, but whether they work depends on the agent, so use
them at your own risk.

**My skill collection is not published in the Claude plugin marketplace.**

## Inside the Collection

| Skill | Description |
|-------|-------------|
| [`documentator`](skills/documentator/SKILL.md) | This skill allows coding agents to write or revise project documentation, preferably in a third-person view, while maintaining the author's voice and word choices. It also reduces the chance of common AI writing habits, which make my head hurt while reading their documentation. |
| [`human-code`](skills/human-code/SKILL.md) | This skill allows coding agents to write, refactor, or review code so it reads like a careful human engineer wrote it, with small focused files, clear names, and comments that explain why instead of repeating the code. Documentation comments are left to `documentator`. |

When using the `documentator` skill, it is *assumed* that you are responsible for making sure the
documentation feels right for you, because this skill imitates my documentation style. You are allowed
to adjust it to your own documentation style for this skill is adaptable to any voice.

## Requirements

- [Git](https://git-scm.com/downloads)
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) or other coding agents

## Installation for Claude Code

1. Clone the repository and change the current directory to `skills`:

   ```sh
   git clone https://github.com/memothelemo/skills.git
   cd skills
   ```

2. Create a personal skills folder if it does not exist yet.

   On Linux and macOS:

   ```sh
   mkdir -p ~/.claude/skills
   ```

   On Windows, in PowerShell:

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.claude\skills"
   ```

3. Link the skill into the personal skills folder. If `~/.claude/skills/documentator` already
   exists, rename or remove it first. Otherwise the link is created inside the old folder.

   On Linux and macOS:

   ```sh
   ln -s "$PWD/skills/documentator" ~/.claude/skills/documentator
   ```

   On Windows, in PowerShell:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\documentator" -Target "$PWD\skills\documentator"
   ```

   Repeat this step for each skill you want, replacing `documentator` with the skill's folder name.

4. Start a new Claude Code session. Claude uses the skill when a request matches its description,
   such as "write a setup section for this README" or "add docstrings to `src/textutil.py`". You
   can also call it by name with `/documentator`.

To use a skill in one project only, link it into that project's `.claude/skills/` folder instead
of `~/.claude/skills/`.

## Installation for Other Coding Agents

You may refer to your coding agent's tutorial or documentation on how to install skills locally.

## Updating for Claude Code

Pull the latest version in the folder you cloned:

```sh
git pull
```

Linked skills pick up the change in the next Claude Code session. A skill that is new to the
collection needs its own link from step 3.

## Removing a Skill

Delete the link from the personal skills folder. The clone stays as it is.

On Linux and macOS:

```sh
rm ~/.claude/skills/documentator
```

On Windows, in PowerShell:

```powershell
Remove-Item "$HOME\.claude\skills\documentator"
```

## Testing a Skill

Each folder in `skills/<name>/evals/` is one test case. Claude Code version 2.1.269 or later can
run them with and without the skill and compare the results. Run this from the skill's folder:

```sh
claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

These are real model runs, and they are billed to your account or consume your usage tokens.

## License and Credits

These skills are released under the [MIT license](LICENSE), as stated in each `SKILL.md`. The
writing patterns in `documentator` are adapted from [humanizer](https://github.com/blader/humanizer)
and Wikipedia's ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
