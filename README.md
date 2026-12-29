<div align="center">
  <img src="assets/banner.svg" width="800" alt="skill-hive — agent skills for Claude Code, OpenCode and Mandrill"/>
  <p>Skills for git workflow, code quality and code understanding, for <b>Claude Code</b>, <b>OpenCode</b> and <b>Mandrill</b></p>
  <p>
    <a href="https://github.com/hashgesh/skill-hive/actions/workflows/validate.yml"><img src="https://github.com/hashgesh/skill-hive/actions/workflows/validate.yml/badge.svg?branch=main" alt="validate"/></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"/></a>
    <img src="https://img.shields.io/badge/skills-13-orange.svg" alt="13 skills"/>
    <img src="https://img.shields.io/badge/Claude%20Code-plugin%20marketplace-8A2BE2.svg" alt="Claude Code plugin marketplace"/>
    <img src="https://img.shields.io/badge/OpenCode-compatible-2ea44f.svg" alt="OpenCode compatible"/>
    <a href="https://github.com/hashgesh/mandrill"><img src="https://img.shields.io/badge/Mandrill-compatible-2ea44f.svg" alt="Mandrill compatible"/></a>
  </p>
</div>

## Why skill-hive?

- **One source, three agents.** Each skill is a single `SKILL.md` that Claude Code (as a plugin marketplace), OpenCode and [Mandrill](https://github.com/hashgesh/mandrill) load as-is — no per-tool copies to drift apart.
- **Wraps real tools instead of guessing.** Skills drive `git-cliff`, `gh`/`glab`, `ast-grep`, `clang-tidy`, `ruff`, `eslint`, `lizard`, `scc` and friends; each one checks that its tool is installed and shows the install command if not.
- **Validated in CI.** Every push checks frontmatter, marketplace membership and the README table, runs `claude plugin validate --strict`, and tests the changelog skill's `cliff.toml` with git-cliff.

## Install with an AI agent

Paste this into Claude Code, OpenCode or Mandrill and it will install skill-hive for you (it asks before changing anything):

```text
Install skill-hive for me by following the instructions at
https://raw.githubusercontent.com/hashgesh/skill-hive/main/INSTALL.md
```

[INSTALL.md](INSTALL.md) covers all three tools: the Claude Code marketplace, the OpenCode config, the Mandrill commands, verification, optional CLI tools, updating and uninstalling. The manual steps are below.

## Try it

Once installed, just ask — the agent picks the skill from its description:

| Ask | Skill |
|-----|-------|
| "Give me a tour of this repo, I'm new here" | `codebase-tour` |
| "Why is this function written like this?" | `code-history` |
| "Where is our worst technical debt?" | `tech-debt` |
| "Commit these changes" | `conventional-commit` |
| "Open a PR for this branch" | `pull-request` |
| "Review PR #42" | `review` |
| "Cut a minor release with a changelog" | `release` |

## Skills

The skills are grouped into three plugins, one folder each: `plugins/<plugin>/skills/<name>/SKILL.md`. The same files are used by all three tools.

| Skill | Plugin | Description | Requires |
|-------|--------|-------------|----------|
| [branch](plugins/git-workflow/skills/branch/) | `git-workflow` | Create a well-named branch from the right base | `git`, `gh` (optional) |
| [changelog](plugins/git-workflow/skills/changelog/) | `git-workflow` | Generate changelog with git-cliff | `git-cliff` |
| [conventional-commit](plugins/git-workflow/skills/conventional-commit/) | `git-workflow` | Conventional commits with gitmoji | `git` |
| [pull-request](plugins/git-workflow/skills/pull-request/) | `git-workflow` | Auto-generate PR summary | `gh` or `glab` (optional) |
| [release](plugins/git-workflow/skills/release/) | `git-workflow` | Create release with changelog and tag | `git-cliff`, `gh` (optional) |
| [review](plugins/git-workflow/skills/review/) | `git-workflow` | Auto-review PRs with analysis | `gh` |
| [cpp-linter](plugins/code-quality/skills/cpp-linter/) | `code-quality` | C++ code style checker | `clang-format`, `clang-tidy`, `cppcheck` |
| [js-linter](plugins/code-quality/skills/js-linter/) | `code-quality` | JS/TS lint, format and type check | `eslint`, `prettier`, `tsc` |
| [python-linter](plugins/code-quality/skills/python-linter/) | `code-quality` | Python lint, format and type check | `ruff`, `mypy` (optional) |
| [refactor](plugins/code-quality/skills/refactor/) | `code-quality` | Code analysis and refactoring patterns | `ast-grep` (optional) |
| [tech-debt](plugins/code-quality/skills/tech-debt/) | `code-quality` | Technical debt register: markers, hotspots, duplication, outdated deps | `git`, `rg`, `lizard`/`jscpd` (optional) |
| [code-history](plugins/code-insight/skills/code-history/) | `code-insight` | Explain why code looks the way it does, from git history, PRs and issues | `git`, `gh` (optional) |
| [codebase-tour](plugins/code-insight/skills/codebase-tour/) | `code-insight` | Guided tour of a repo: stack, commands, map, entry points, reading list | `git`, `rg`, `scc`/`tokei` (optional) |

The CLIs are not bundled; install the ones you need (each skill lists install commands).

## Claude Code (manual)

Add the marketplace and install one or both plugins:

```
/plugin marketplace add hashgesh/skill-hive
/plugin install git-workflow@skill-hive
/plugin install code-quality@skill-hive
/plugin install code-insight@skill-hive
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install git-workflow --marketplace hashgesh/skill-hive
```

Skills are namespaced by plugin, e.g. `/git-workflow:changelog`, `/code-quality:cpp-linter` or `/code-insight:codebase-tour`, and Claude also picks them automatically from their descriptions. Update with `/plugin marketplace update skill-hive`.

## OpenCode (manual)

Clone the repo and add the `skills/` directory of each plugin you want to the `skills` array in `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "skills": [
    "/path/to/skill-hive/plugins/git-workflow/skills",
    "/path/to/skill-hive/plugins/code-quality/skills",
    "/path/to/skill-hive/plugins/code-insight/skills"
  ]
}
```

OpenCode loads `<dir>/<skill-name>/SKILL.md` directly, so the active skills follow the checked-out branch; update with `git pull`. Restart OpenCode (and `opencode serve --service`, if you run it), then check with `opencode api GET /api/skill`: every skill-hive skill's `path` should be under `plugins/` in your clone. A path that doesn't exist is ignored silently, and the first answer after a restart can be empty, so ask again after a few seconds.

## Mandrill (manual)

[Mandrill](https://github.com/hashgesh/mandrill) adds the skills straight from the repository:

```bash
mandrill skill add hashgesh/skill-hive
```

Or pick plugins from the marketplace instead (use one way or the other, not both):

```bash
mandrill skill marketplace add hashgesh/skill-hive
mandrill skill install git-workflow@skill-hive
mandrill skill install code-quality@skill-hive
mandrill skill install code-insight@skill-hive
```

In the TUI and the desktop app the same commands start with `/skills`, e.g. `/skills add hashgesh/skill-hive`. Add `--project` to keep the skills in the project's `.mandrill/skills/`. Check with `mandrill skill list` and update with `mandrill skill update`.
