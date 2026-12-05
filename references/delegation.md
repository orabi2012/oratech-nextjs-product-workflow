# Delegated implementation

Use this when the developer chose a delegated implementation mode at project start. The workflow uses the `*-delegate` skills from [amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills) (last checked at commit `8ef0210`, 2026-10-07). The current agent stays the orchestrator: it plans, briefs, reviews, tests and commits; the implementer CLI only edits the working tree.

## 1. Pick the delegate skill

| Implementer | Skill | CLI check | Install the CLI | Sign in |
| --- | --- | --- | --- | --- |
| Codex | `codex-delegate` | `codex --version` | `npm i -g @openai/codex` | `codex login` |
| Claude Code | `claude-delegate` | `claude --version`, `claude auth status` | see the Claude Code docs | run `claude` once and sign in |
| Copilot | `copilot-delegate` | `copilot version` | `npm install -g @github/copilot` (needs Node 22+) | `copilot login` |

All three also need Node 18+ and Git. The installed skill's own `SKILL.md` is the current source for these commands; prefer it when it differs from this table.

## 2. Set it up with the developer (once per machine)

Guide the developer through these checks when they choose delegation, before the first delegated step. Run the read-only checks yourself; show each install or sign-in command and run it only with the developer's permission.

1. **Skill installed?** Check that the chosen skill appears in the host's skill list or folder (`~/.claude/skills/<skill>/` for Claude Code, `~/.agents/skills/<skill>/` for Codex). If missing, give the developer:
   ```bash
   npx skills add amElnagdy/delegate-skills --skill codex-delegate -g
   ```
   Replace the skill name as needed. Use the same host and scope (`-g` or project-only) as this workflow skill, then restart the host so the skill loads. Remind them to read the skill before installing, since a delegate CLI writes to the working tree; to pin a version, clone the repository, check out the commit, and install from the checkout.
2. **CLI installed and on PATH?** Run the check command from the table. If it fails, give the install command. If several copies exist, confirm the active one is current.
3. **Signed in?** Sign-in is interactive: the developer runs it in their own terminal. Never ask for tokens or passwords in chat.
4. **Platform:** on native Windows, `claude-delegate` needs WSL2 (its shell sandbox is not verified on Windows); suggest WSL2 or another implementer.
5. Record the chosen skill in the plan's **Decisions and risks** next to the implementation mode.

If any check cannot be completed, say which one and offer to implement directly; do not switch implementers silently.

## 3. Use it in each step

1. Finish stage 1 of the [step workflow](step-loop.md) yourself: the approved spec and acceptance evidence.
2. Record the working-tree state, install any new packages first (the implementer's sandbox may not reach the registry), and choose ports other than the developer's dev ports.
3. Write the brief from [the implementer brief template](../assets/implementer-brief-template.md) and invoke the delegate skill with it.
4. When the implementer finishes, follow the step workflow from stage 3: review the diff, run the checks yourself, simplify, re-test, then commit. Never accept the implementer's report as verification.
5. After each run, check for servers it left running on its ports.

The implementer never commits, pushes, or deploys; the orchestrator commits in stage 6. If the implementer stops early (usage limit, network), tell the developer and ask before finishing the step inline.
