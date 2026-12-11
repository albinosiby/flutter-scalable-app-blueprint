# Reusable AI Agent Skills

Portable, reference-backed skills for AI coding agents. Each skill is written as Markdown with YAML frontmatter and a `SKILL.md` entry point. This format can be adapted for any agent that supports loading instruction skills; installation paths and discovery rules vary by agent.

## Skills

### Flutter Scalable App Blueprint
A Cubit-first Flutter architecture with GoRouter, repository isolation, responsive UI, caching, security, and a plan-before-code workflow.

- [Flutter skill](SKILL.md)
- [Flutter project structure reference](references/project-structure.md)
- [Flutter install guide](flutter-scalable-app-blueprint/README.md)

### Next.js Dashboard Craft
A design-led workflow for building responsive Next.js dashboards with shadcn/ui, feature-based architecture, purposeful motion, and performance checks.

- [Next.js skill](skills/nextjs-dashboard-craft/SKILL.md)
- [Next.js install guide](skills/nextjs-dashboard-craft/README.md)

## Using a skill with an AI agent

Copy the complete skill directory, including `SKILL.md` and its referenced files, into the agent's skill location. For example, OpenCode supports project skills under `.opencode/skills/<skill-id>/`; other agents may use different locations or require configuration. Check the target agent's documentation.

The instructions are portable, but no single format is automatically discoverable by every AI agent. An agent that does not load skill folders can still use the skill by including its Markdown instructions in its project or agent context.

## License

No license has been added yet. Ask the repository owner before reusing or redistributing these materials.
