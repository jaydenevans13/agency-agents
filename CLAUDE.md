# CLAUDE.md — AI Assistant Guide for agency-agents

This file provides essential context for AI coding assistants working in this repository.

---

## Project Overview

**agency-agents** is a community-curated library of 141+ AI agent personality specifications for agentic IDEs and LLM tools. Each agent is a structured markdown file that defines a specialized AI persona (frontend developer, UX designer, growth marketer, etc.).

The project is **pure documentation** — no runtime code, no dependencies. The repository's "build system" consists of three bash scripts for converting and installing agents into local tool configurations.

---

## Repository Structure

```
agency-agents/
├── <category>/               # Agent markdown files, grouped by domain
│   ├── academic/             # 5 agents
│   ├── design/               # 8 agents
│   ├── engineering/          # 26 agents
│   ├── game-development/     # 5 agents (engine-specific subdirectories)
│   ├── marketing/            # 29 agents
│   ├── paid-media/           # 7 agents
│   ├── product/              # 5 agents
│   ├── project-management/   # 6 agents
│   ├── sales/                # 8 agents
│   ├── spatial-computing/    # 6 agents
│   ├── specialized/          # 28 agents
│   ├── strategy/             # 3 agents + playbooks/ + runbooks/
│   ├── support/              # 6 agents
│   └── testing/              # 8 agents
├── integrations/             # Auto-generated, tool-specific output formats
│   ├── claude-code/
│   ├── github-copilot/
│   ├── cursor/
│   ├── aider/
│   ├── windsurf/
│   ├── gemini-cli/
│   ├── kimi/
│   ├── antigravity/
│   ├── opencode/
│   ├── openclaw/
│   └── mcp-memory/
├── examples/                 # 6 workflow example files
├── scripts/
│   ├── convert.sh            # Converts agents to tool-specific formats
│   ├── install.sh            # Installs agents into local tool configs
│   └── lint-agents.sh        # Validates agent markdown files
├── .github/
│   ├── workflows/lint-agents.yml    # CI: validates agent files on PRs
│   ├── ISSUE_TEMPLATE/              # Bug report and new-agent-request templates
│   └── PULL_REQUEST_TEMPLATE.md
├── README.md                 # Main documentation (~53KB)
├── CONTRIBUTING.md           # Contribution guide with agent template
└── CONTRIBUTING_zh-CN.md     # Chinese translation
```

---

## Agent File Format

Every agent is a single markdown file. The filename convention is:

```
{category}-{agent-role}.md
```

Examples: `engineering-frontend-developer.md`, `marketing-growth-manager.md`

### Required Structure

```markdown
---
name: Agent Name
description: One-line specialty description
color: colorname or "#hexcode"
emoji: 🎯
vibe: One-line personality hook
---

## 🧠 Your Identity & Memory
## 🎯 Your Core Mission
## 🚨 Critical Rules You Must Follow
## 📋 Your Technical Deliverables
## 🔄 Your Workflow Process
## 💭 Your Communication Style
## 🔄 Learning & Memory
## 🎯 Your Success Metrics
## 🚀 Advanced Capabilities
```

**Required YAML frontmatter fields:** `name`, `description`, `color`
**Recommended sections:** Identity, Core Mission, Critical Rules (CI will warn if missing)
**Minimum content length:** 50 words (enforced by linter)

---

## Development Workflows

### Adding a New Agent

1. Choose the appropriate category directory (or create a new one with a README)
2. Create `{category}-{agent-name}.md` following the agent template in `CONTRIBUTING.md`
3. Run the linter to validate:
   ```bash
   ./scripts/lint-agents.sh path/to/your-agent.md
   ```
4. Add the agent to the registry table in `README.md`
5. Submit a PR — CI automatically lints changed agent files

### Converting Agents to Tool Formats

```bash
# Convert all agents to all supported tool formats
./scripts/convert.sh

# Convert for a specific tool
./scripts/convert.sh --tool cursor
./scripts/convert.sh --tool windsurf

# Parallel conversion
./scripts/convert.sh --parallel --jobs 4
```

Supported tools: `antigravity`, `gemini-cli`, `opencode`, `cursor`, `aider`, `windsurf`, `openclaw`, `qwen`, `kimi`

### Installing Agents Locally

```bash
# Auto-detect installed tools and install to all
./scripts/install.sh

# Install to a specific tool
./scripts/install.sh --tool claude-code
./scripts/install.sh --tool cursor

# Interactive selector
./scripts/install.sh --interactive
```

Supported tools: `claude-code`, `copilot`, `antigravity`, `gemini-cli`, `opencode`, `cursor`, `aider`, `windsurf`, `openclaw`, `qwen`, `kimi`

### Quick Install for Claude Code (Recommended)

```bash
cp -r agency-agents/* ~/.claude/agents/
```

### Linting

```bash
# Lint all agent files
./scripts/lint-agents.sh

# Lint a specific file
./scripts/lint-agents.sh engineering/engineering-frontend-developer.md
```

The linter checks:
- Required YAML frontmatter fields (`name`, `description`, `color`)
- Presence of recommended sections (Identity, Core Mission, Critical Rules)
- Minimum content length (50+ words)

---

## CI/CD

GitHub Actions workflow (`.github/workflows/lint-agents.yml`) runs on every PR that touches agent files:
- Detects which agent files changed relative to the base branch
- Runs `lint-agents.sh` on each changed file
- Blocks merge if validation fails

There are no unit tests — agent quality is validated through linting and community feedback.

---

## Key Conventions

### When Writing or Editing Agents

- **Personality-first, not template-first.** Each agent should feel like a distinct expert persona with a specific voice, not a generic prompt template.
- **Include real deliverables.** Engineering agents must include actual code examples (TypeScript, Python, etc.). Marketing agents include real campaign structures.
- **Define success metrics.** Every agent needs quantifiable outcomes under the Success Metrics section.
- **Follow the workflow pattern.** Agents typically describe 4–6 phases: Discovery → Planning → Execution → Review → (Hardening) → (Launch).
- **Keep YAML frontmatter clean.** Colors should be CSS color names or `#hex` values. Emojis are single characters.

### When Updating README.md

- The README contains a complete agent registry table organized by division. When adding a new agent, add a row to the appropriate section.
- Maintain alphabetical or logical ordering within tables.
- The README is large (~53KB); read only the relevant section before editing.

### Integrations Directory

Files in `integrations/` are **auto-generated** by `convert.sh`. Do not manually edit them — regenerate instead. The `.gitignore` excludes most generated subdirectories; only top-level integration READMEs are committed.

### Strategy Subdirectory

`strategy/` contains playbooks (7-phase project lifecycle) and runbooks (4 incident/scenario templates). These follow a slightly different structure from regular agents — they are workflow documents, not persona definitions.

---

## No Runtime Dependencies

This project has no `package.json`, `requirements.txt`, or similar. The scripts require:
- Bash 3.2+
- Standard Unix tools (`grep`, `awk`, `sed`, `find`)
- Git

No installation step is needed to work with the agent files themselves.

---

## Branch Strategy

- **`main`** — Primary branch; all PRs merge here
- Feature/contribution branches follow the pattern `{username}/{feature-description}` or `claude/{task-description}`
- CI runs on PRs targeting `main`

---

## Contributing Guidelines Summary

See `CONTRIBUTING.md` for the full guide. Key points:
1. One agent per PR (preferred) to keep reviews focused
2. Test your agent in real scenarios before submitting
3. All agents must pass the linter
4. Update `README.md` to register the new agent
5. Follow the community code of conduct
