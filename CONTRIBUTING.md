# Contributing to Agentic Behavior Analysis

Thanks for considering contributing! Here's how you can help build the ABA practitioner squad.

## Ways to Contribute

### Add New Agents

Create a `.md` file in `agents/` with YAML frontmatter:

```yaml
---
name: my-agent
description: "What this agent does — one clear sentence"
model: sonnet
tools: [Read, Write, Edit, Bash, Grep, Glob]
---

Your agent prompt here. Be specific about the clinical role,
expertise areas, procedures, and output format.
```

**Fields:**
- `name` (required): kebab-case identifier
- `description` (required): role description
- `model` (optional): `opus` (complex clinical reasoning) or `sonnet` (structured tasks). Default: sonnet
- `tools` (optional): subset of Read, Write, Edit, Bash, Grep, Glob, Task

### Add New Skills

Create a directory in `skills/` with a `SKILL.md`:

```yaml
---
name: my-skill
description: "When to use this skill and what ABA knowledge it provides"
---

Skill content — clinical procedures, assessment techniques,
key references, templates, checklists, common pitfalls.
```

**Fields:**
- `name` (required): kebab-case identifier
- `description` (required): what this skill covers and when to use it

**Quality requirements:**
- All clinical claims must cite primary sources (author, year)
- Use precise behavioral language (no mentalistic explanations)
- Include worked examples showing how procedures apply in practice
- Key references must be real, published works — never hallucinated
- Content must comply with BACB Ethics Code

### Improve Hooks

TypeScript hooks live in `hooks/src/`. Each hook is a separate ESM module.

**Development workflow:**

```bash
cd hooks
npm install          # install dev dependencies
npm run build        # compile TypeScript to dist/*.mjs
npm test             # run unit tests
npm run test:watch   # watch mode
```

### Add New Rules

Create a `.md` file in `rules/` for clinical practice guidelines:

```markdown
# Rule Name

## When to Apply
Describe when this rule is relevant.

## Guidelines
Specific, actionable rules with clinical examples.

## Checklist
- [ ] Concrete items to verify
```

### Testing

```bash
cd hooks
npm test                    # run all tests
npm run test:watch          # watch mode
npm run check               # TypeScript type check
```

### Documentation

- Improve agent/skill content with deeper ABA clinical knowledge
- Add worked examples demonstrating assessment or intervention procedures
- Add key references from the behavior analytic literature (JABA, BAP, JEAB)

### Bug Reports & Feature Requests

Open an issue using the provided templates. Include your OS and Node.js version.

## Development Setup

```bash
git clone https://github.com/ccashwell/agentic-behavior-analysis.git
cd agentic-behavior-analysis
./install.sh
```

### Prerequisites

- **Python 3.10+**: For data processing utilities
- **Node.js** >= 18 (for hook compilation)
- **pandoc** (optional): `brew install pandoc`

## Pull Request Process

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/my-new-agent`)
3. Write tests for hook changes
4. Commit with clear messages (`feat:`, `fix:`, `docs:`, `clinical:`, etc.)
5. Push and open a PR against `main`
6. Describe what you added and why
7. CI will validate frontmatter, lint markdown, and run tests

## Code Style

- **Agents**: Markdown + YAML frontmatter. ABA clinical expertise.
- **Skills**: Markdown (`SKILL.md`) + YAML frontmatter. Clinical knowledge with primary source citations.
- **Hooks**: TypeScript (ES2022, NodeNext modules), built with esbuild.
- **Rules**: Markdown. Clinical practice guidelines.
- **Clinical claims**: Must cite primary sources. Use behavioral language throughout.

## Good First Issues

Look for issues labeled `good first issue`:
- Add a missing agent for a specific ABA clinical area
- Improve a skill with deeper clinical knowledge or more examples
- Add key references from the behavior analytic literature
- Add test coverage for a hook utility
- Improve clinical examples in existing skills

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
