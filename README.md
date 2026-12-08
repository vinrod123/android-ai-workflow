# Android Workflow: agent kit for Claude Code

A workflow with 12 roles, two scenarios and human gates, governed by a single constitution.

> **Start with [`CONSTITUTION.md`](CONSTITUTION.md).** Everything else derives from it.

## The two scenarios

| | Command | When |
|---|---|---|
| **A: Foundation** | `/bootstrap` | Once per project. The PO aligns the backlog, the tech-lead defines the skeleton, the developer builds it, devops deploys it. On an existing project it runs in mapping mode (documents the skeleton that already exists). |
| **B: Feature** | `/feature <issue>` | Per story. The PO refines, the planner does the final check and the plan, the test-engineer writes the RED tests, the developer implements, then come reviews, the verifier and the human merge. |

## The app repository is app-only (Art. 11.8)

No file from this kit is ever committed to the Android project. They live **only on your machine**, ignored through `.git/info/exclude`, which is local and is not pushed either. What the team needs to see (ticket, plan, validation) is published as text on the GitHub issue and PR.

Never committed (list in [`workflow/git-exclude.txt`](workflow/git-exclude.txt)):
```
CONSTITUTION.md   CLAUDE.md   CLAUDE.local.md   .claude/   workflow/
```
`git_guard.py` blocks `git add` and `git commit` on these paths. It only acts on Android projects (with `settings.gradle*` at the root), so it does not interfere with this kit repository.

## No AI trace on the app's GitHub (Art. 11.9)

The app's commits, PRs, reviews, issues and branches read as if written by a team member:
- **No AI attribution.** `.claude/settings.json` turns off `Co-Authored-By` and "Generated with Claude Code", and `CLAUDE.md` reinforces the rule.
- **No reference to the workflow.** No `.md` files, `workflow/`, `.claude/`, articles, gates, `/feature` or agent names.
- **Publishing through the clean templates** in `workflow/github/`, rendered into `workflow/out/` (local), never from the raw artifact.
- **The guard blocks the command** if any trace shows up in the text: inline, in a heredoc or in the `--body-file` file.

## Install in an Android project
1. **Create the project manually** in Android Studio and the repository on GitHub (the workflow does not do this).
2. **Before copying the files**, enable the exclusion at the project root, so that a `git add .` of yours never picks them up:
   ```powershell
   Get-Content <kit-path>\workflow\git-exclude.txt | Add-Content .git\info\exclude
   ```
3. Copy to the project root:
   ```
   CONSTITUTION.md
   CLAUDE.md                 ← filled in by the tech-lead during /bootstrap
   .claude/                  ← agents, skills, hooks and settings.json (if one already exists, merge "permissions" and "hooks")
   workflow/                 ← git-exclude.txt, rules/, templates/ and github/
   ```
4. Check that nothing from the workflow shows up as pending commit:
   ```powershell
   git status --porcelain
   ```
5. Prerequisites: `gh` authenticated (`gh auth status`), `python` on the PATH (for the guard), a working Gradle wrapper.
6. Run `/bootstrap`. After the skeleton is merged (F4), use `/feature <issue>` in backlog order.

## Human gates
| Scenario A | Scenario B |
|-----------|-----------|
| F1 Backlog aligned | P0 Story approved (only outside the backlog) |
| F2 Skeleton approved | P1 Plan approved |
| F3 Deployment approved | P2 RED contract (mandatory) |
| F4 Skeleton merge | P3 Merge |

## Kit structure
| Path | What it is |
|---------|---------|
| `CONSTITUTION.md` | Core of the law (~6 KB): hierarchy, principles, scenarios, roles, gates, inviolable rules and who reads what. Loaded in every session |
| `workflow/rules/` | Details per topic, read only by those who need them: `fluxos` (flows), `arquitetura` (architecture), `testes` (tests), `seguranca` (security), `git`, `done`, `historico` (history) |
| `CLAUDE.md` | Project commands and data; imports the constitution core |
| `.claude/skills/bootstrap/` | `/bootstrap`: the main session runs Scenario A |
| `.claude/skills/feature/` | `/feature`: the main session runs Scenario B |
| `.claude/agents/` | 11 subagents: product-owner, tech-lead, developer, planner, test-engineer, devops, designer, security-reviewer, verifier, refactorer, docs-writer |
| `.claude/hooks/git_guard.py` | Blocks merge, force push, approve, commits on protected branches and any workflow file in Git |
| `workflow/git-exclude.txt` | Official list of what is never committed to the app |
| `workflow/templates/` | STATUS (foundation and feature), BACKLOG, ARCHITECTURE, DEPLOY-PLAN, ticket, plan, ui-spec, security-report, validation |
| `workflow/github/` | Issue and PR body templates, used with `--body-file` |
| `workflow/foundation/`, `workflow/specs/` | Created in the project during use: the artifacts of each scenario (local) |

> The constitution, agents and skills are written in Brazilian Portuguese.
