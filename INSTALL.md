# Install the Vibecoding Skill Pack

The complete pack installs four skills and three project rules in Claude Code. The [demo](examples/03-mechanical-verification/README.md) runs separately with Node.js if you want to see the method before adding it to a project.

## Install into a project

In a POSIX shell, start in the directory that contains your project folder. Replace `your-project` with its name.

```bash
git clone https://github.com/danilolapegna/vibecoding-skill-pack.git
cd your-project
mkdir -p .claude
cp -R ../vibecoding-skill-pack/.claude/. ./.claude/
```

The copy includes the delivery audit's reference and leaves unrelated files alone. It overwrites matching paths, so inspect any same-named skills and rules before copying or upgrading. Keep the trailing `/.` on the source. It copies the contents into your project's existing `.claude/` directory.

Open Claude Code from the project root and type `/vibecoding-engineer` to find the skill. Its dependencies are `engineering-brief` and `delivery-readiness-audit`. Run `codebase-onboarding` first when you're extending a project the agent hasn't mapped. If the command is missing, check the four `.claude/skills/*/SKILL.md` files and reopen from the project root. See [how Claude Code loads skills](https://code.claude.com/docs/en/skills#choose-where-skills-load).

For your first run, bring one observable requirement or use the [worked change](examples/04-first-change/README.md). Point the agent to your product spec if you already have one. The workflow expects a clear spec before it generates build prompts.

## Install only the skills with the skills CLI

Run from your project's root with Node.js 22.20 or later. Review any skills of the same name first. This command can overwrite them.

```bash
DISABLE_TELEMETRY=1 npx --yes skills@1.7.4 add danilolapegna/vibecoding-skill-pack --skill '*' --agent claude-code --yes --copy
```

Use `--agent codex` to copy them into `.agents/skills/`. The four folders and audit reference were verified with version 1.7.4 of the [skills CLI](https://github.com/vercel-labs/skills). This installs files only. The complete workflow described here uses Claude Code conventions, and this route leaves the three `.claude/rules/` files in the source repository. GitHub and npm are contacted to download the files.

To undo a trial, remove only the files this install added. Use your backup or version history for any earlier files you overwrote. The [optional mechanical tools](.claude/skills/delivery-readiness-audit/references/mechanical-verification.md) are installed separately when you need them.
