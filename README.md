# kamoca

## Contents

- [Installation](#installation)
- [Context](#context)
- [Catalog](#catalog)
- [How the rules are enforced](#how-the-rules-are-enforced)
- [Plugin structure](#plugin-structure)
- [Documentation](#documentation)
- [Release notes](CHANGELOG.md)

## Installation

```bash
claude plugin marketplace add kamoca-labs/marketplace
claude plugin install git@kamoca
claude plugin install craft@kamoca
claude plugin install code@kamoca
claude plugin install design@kamoca
claude plugin install docker@kamoca
```

Node 22.18 or later is required. The hooks are `.ts` files that Node runs directly. The commands appear in the next session.
## Context

This is a personal marketplace of [Claude Code](https://code.claude.com) plugins, grouped by domain. Each plugin combines skills (the `/domain:action` commands) and hooks. The hooks **enforce** the rules of that domain, so the model does not need to remember them.

The commit skills started as loose files in `~/.claude`, with no versions. This repo lists the plugins in the `kamoca` marketplace, with one repo for each plugin in the [kamoca-labs](https://github.com/kamoca-labs) organization. This gives you the following:

- Everything is versioned and reviewed in a PR/MR, like any other code.
- Each domain (craft, code, design, docker, git) evolves and installs on its own.
- The history rules (semantic commit, body that explains why, nothing directly on main) and the good practices (ATDD, refactor) apply in **all** projects, at work and personal.

Only general content belongs here. Content that belongs to one place only (for example, a work GitLab integration) stays in its own marketplace. You combine it with these plugins through the command arguments.

## Catalog

| Plugin | Command | What it does |
|---|---|---|
| [`git`](https://github.com/kamoca-labs/git#readme) | `/git:commit` | Atomic semantic commits with a body, on a dedicated branch, then push |
| | `/git:mr` | Opens the PR/MR through the MCP or the CLI, with reviewers, draft and target. No squash and no AI mention |
| | `/git:review` | Reviews the PR/MR of another person from the link, and asks for confirmation before it publishes |
| | `/git:ci` | Diagnoses a failed CI and runs the intermittent failures again |
| | `/git:daily` | Writes the daily update from the local commits and the PR/MR on GitHub and GitLab |
| | `/git:release` | Version, changelog, tag and release on the forge |
| | `/git:main` | Allows commit and push on main, with a justification and an audit |
| | `/git:sync` | After the merge, goes back to the updated main and deletes the merged branch |
| | `/git:split` | Splits a large branch into chained branches, one for each subject |
| | `/git:undo` | Undoes a commit, amend, rebase or reset through the reflog, with a backup |
| [`craft`](https://github.com/kamoca-labs/craft#readme) | `/craft:multiagents` | Orders a task in items that can run in parallel, and starts many agents at the same time in this session |
| | `/craft:master` | Makes this session the master of one activity, with one session per front |
| | `/craft:plan` | Turns a scope into an activity without gaps, with one review at the end |
| | `/craft:front` | Runs one front, from the brief to the delivery, with an independent verifier |
| | `/craft:retro` | Learns from the past sessions of the project and proposes improvements |
| | `/craft:memory`, `/craft:hook` | Project memory in `.claude/memory/`. A correction that becomes a project hook |
| | `/craft:doc` | Writes `ARCHITECTURE.md` in the arc42 structure |
| | (automatic) | Hooks hold the roles of the sessions and the end of the turn while an item has no evidence, and deny memory outside the project |
| [`code`](https://github.com/kamoca-labs/code#readme) | `/code:setup` | Prepares the project: lint with limits, types, tests, coverage and the checks. Mandatory, unless the user refuses it |
| | `/code:code` | Writes, fixes or refactors code, with ATDD, filtered runs and the screening of SOLID, KISS, YAGNI, DRY and Clean Code |
| | `/code:audit` | Audits the repository and reports concrete findings |
| | (agents) | Testers, coders and auditors for the back end and the front end, E2E, and a runner that never repeats an expensive run |
| [`design`](https://github.com/kamoca-labs/design#readme) | `/design:setup` | Records DESIGN.md, semantic color pairs, typography, shared breakpoints and existing patterns |
| | `/design:design` | Creates a responsive mockup with applicable screen states; product implementation starts after explicit approval |
| | `/design:style` | Visual-only iteration; behavior still follows `/code:code` |
| | `/design:mockup`, `/design:states` | Reviewable artifacts or Figma/FigCraft drafts, alternate screen/control states and responsive variants |
| | `/design:system`, `/design:review` | Consolidates patterns and checks the rendered interface; functional tests do not assert decorative UI |
| | `/design:connect` | Optional Figma/FigCraft MCP integration |
| [`docker`](https://github.com/kamoca-labs/docker#readme) | `/docker:docker` | Routes to create, tune or CI/CD, which share focused reference files |
| | `/docker:create` | Root-level base/dev/prod compose files and service Dockerfiles in `docker/<domain>/`. Dev has hot reload and the host UID/GID. Prod uses lean images, with environment files, defaults, local volumes and standard names |
| | `/docker:tune` | Puts an existing Docker setup under the rules and optimizes it with measurements, one change at a time |
| | `/docker:ci` | Builds the CI/CD strategy from the available registry, runner and server |

The commands combine in the arguments, also with the commands of other marketplaces:

```
/git:commit /<plugin>:<command> @reviewer
```

## How the rules are enforced

| Layer | Role |
|---|---|
| **Skill** (`skills/*/SKILL.md`) | Tells Claude **how** to work: steps, format, templates |
| **Hook** (`hooks/rules/<domain>/<rule>.ts`) | **Denies** the call that violates the rule, before it runs |

Each rule is one file, with its own hook in `hooks.json` and its own test in `hooks/tests/<domain>/<rule>.test.ts`. The domain only organizes the files: the name of the rule is unique in the plugin. When a call violates several rules, all of them appear at once. Each one has its own prefix (`[git:semantic-title]`, `[git:commit-body]`).

The hook uses the `if:` field of Claude Code (`Bash(git commit *)`, `Bash(git push *)`) to run only when needed. This filter is best-effort, so each rule checks again that the command is really a commit or a push.

Authorizations such as `/git:main` are read from the **last prompt that you typed** in the session transcript. Claude cannot authorize itself.

Every hook has tests on three levels:

| Level | File | What it guarantees |
|---|---|---|
| Rule | `tests/<domain>/<rule>.test.ts` | The isolated rule denies and allows what it must |
| Use case | `tests/cases.json` | The real scenario (command, branch, prompt) goes through **all** hooks, and only the expected rules deny |
| Structure | `tests/structure.test.ts` | No rule is left without a dedicated hook or a test |

Each denial in real use is saved to `~/.claude/hook-cases.jsonl`, already in the `cases.json` format. A hook can deny what it should allow, or allow what it should deny. In both cases, the case goes into `cases.json` and becomes a test. See [turn a real case into a test](USAGE.md#turn-a-real-case-into-a-test).

## Plugin structure

This repo has only the `.claude-plugin/marketplace.json` file. It points to one repo for each plugin in `kamoca-labs/<plugin>`. Each plugin has the same structure, at the root of its repo:

```
.claude-plugin/plugin.json
skills/<command>/SKILL.md        one for each command, plus the private sub-skills
hooks/
├── hooks.json                   one hook for each rule
├── lib.ts                       payload reading, message, prompt
├── rules/<domain>/<rule>.ts     one rule for each file
└── tests/
    ├── <domain>/<rule>.test.ts  one test for each rule
    ├── cases.json               end-to-end use cases
    ├── cases.test.ts            runs cases.json against hooks.json
    ├── capture.test.ts          a real denial becomes a case
    └── structure.test.ts
```

## Documentation

| Document | Content |
|---|---|
| [USAGE.md](USAGE.md) | Update, test, create a new rule, turn a real case into a test, combine commands, troubleshooting |
| [git/README.md](https://github.com/kamoca-labs/git#readme) | Catalog and rules of the `git` plugin |
| [git/USAGE.md](https://github.com/kamoca-labs/git/blob/main/USAGE.md) | Use cases of `git`, with examples of accepted and denied messages |
| [craft/README.md](https://github.com/kamoca-labs/craft#readme) | The three levels of the workflow, commands, agents and hooks |
| [craft/USAGE.md](https://github.com/kamoca-labs/craft/blob/main/USAGE.md) | Use cases of the workflow |
| [code/README.md](https://github.com/kamoca-labs/code#readme) | Setup, skills, agents, hooks and the check runner |
| [code/USAGE.md](https://github.com/kamoca-labs/code/blob/main/USAGE.md) | A project without a setup, coverage that does not repeat, specialized agents |
| [docker/README.md](https://github.com/kamoca-labs/docker#readme) | Commands and rules of the `docker` plugin |
| [design/README.md](https://github.com/kamoca-labs/design#readme) | Design setup, mockup approval, complete states, responsive verification and upstream updates |
| [docker/USAGE.md](https://github.com/kamoca-labs/docker/blob/main/USAGE.md) | Create, start dev and prod, tune with measurements, hook denials |
