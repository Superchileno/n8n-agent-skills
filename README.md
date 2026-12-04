# n8n Agent Skills

Public, sanitized collection of 7 [Agent Skills](https://opencode.ai/docs/skills/) for building production-grade **n8n** workflows with an AI coding agent.

The skills teach an agent to design workflow architecture, configure nodes correctly, write expressions and Code-node JavaScript, validate before activation, and deploy/operate n8n itself. They are designed to work alongside the [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) MCP server, whose tools (`get_node`, `validate_node`, `validate_workflow`, `n8n_create_workflow`, `n8n_update_partial_workflow`, `n8n_test_workflow`, …) the instructions reference by name.

> Unofficial community project. Not affiliated with or endorsed by n8n GmbH. "n8n" is a trademark of n8n GmbH.

---

## Skills

| Skill | What it covers | Use it when |
|---|---|---|
| **n8n-workflow-patterns** | The 6 core patterns (webhook, HTTP API, database, AI agent, scheduled, batch), data-flow shapes, pagination, nested loops, performance on the hot path | Designing a new workflow or choosing an architecture |
| **n8n-node-configuration** | Operation-aware config, property dependencies, `get_node` detail levels, `patchNodeField`, silent-failure gotchas by node family | Setting node parameters or debugging "it validates but does nothing" |
| **n8n-expression-syntax** | `{{ }}` expressions, `$json` / `$node` / `$input`, webhook `.body` nesting, JMESPath, common mistakes | Mapping data between nodes |
| **n8n-code-javascript** | Code node modes, `$input` access, return shapes, `this.helpers`, DateTime/Luxon, SplitInBatches accumulation, `pairedItem` | Writing custom JavaScript in a Code node |
| **n8n-validation-expert** | Validation profiles, error catalog, false positives/advisories, auto-sanitization, auto-fix, workflow review checklist | Interpreting `validate_node` / `validate_workflow` output |
| **n8n-ai-integration** | AI Agents, tools, memory, RAG, vector stores, AI Transform, evaluation | Building agents or AI-powered workflows |
| **n8n-deployment** | Docker Compose, environment variables, queue mode, task runners, SSO, SSRF, monitoring, licensing | Self-hosting or hardening n8n |

Each skill is a directory containing `SKILL.md` plus its reference documents (for example `DATA_ACCESS.md`, `ERROR_CATALOG.md`, `NODE_FAMILY_GOTCHAS.md`). The `SKILL.md` files link to those references, so keep each directory intact.

---

## Installation

Clone the repository and copy the skill directories you want into the skills folder your agent reads.

```bash
git clone https://github.com/Superchileno/n8n-agent-skills.git
```

### opencode

Global (all projects):

```bash
cp -R n8n-agent-skills/skills/* ~/.config/opencode/skills/
```

Per project:

```bash
mkdir -p .opencode/skills
cp -R n8n-agent-skills/skills/* .opencode/skills/
```

Alternatively, point opencode at the cloned folder without copying, in `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/repos/n8n-agent-skills/skills"]
}
```

### Claude Code

```bash
cp -R n8n-agent-skills/skills/* ~/.claude/skills/
```

### Other agents

Any agent that discovers `<source>/<skill-id>/SKILL.md` works. The compatibility locations `~/.agents/skills/` (global) and `.agents/skills/` (project) are also supported by opencode.

### PowerShell (Windows)

```powershell
git clone https://github.com/Superchileno/n8n-agent-skills.git
$target = "$env:USERPROFILE\.config\opencode\skills"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse .\n8n-agent-skills\skills\* $target
```

Copy only the directories you need if you prefer a smaller skill list — the agent sees each skill's description on every step.

---

## Usage

Once installed, the agent auto-loads a skill when the task matches its description, or you can request one explicitly:

```text
Use n8n-workflow-patterns to design a scheduled report workflow.
Use n8n-code-javascript to fix this Code node.
Use n8n-validation-expert to explain these validation warnings.
```

In opencode you can also mention a skill directly with `@n8n-expression-syntax`.

### Recommended build order

1. **n8n-workflow-patterns** — pick the pattern.
2. **n8n-node-configuration** — configure each node for the right operation.
3. **n8n-expression-syntax** — map data between nodes.
4. **n8n-code-javascript** — only when expressions are not enough.
5. **n8n-validation-expert** — validate, then test, then activate.

---

## Scope and safety

This repository contains **documentation only**: no credentials, tokens, customer data, workflow exports, or internal hostnames. All examples use reserved or generic values (`example.com`, `localhost`, `10.0.0.0/8`, `192.168.0.0/16`). Workflow JSONs are deliberately excluded by `.gitignore` because exports frequently embed credential references and internal URLs.

The skills assume you already run n8n (Cloud or self-hosted) and, for the best experience, the n8n-mcp MCP server. They do not install anything by themselves and they never ask you to hardcode secrets — configuration belongs in n8n credentials.

---

## Repository structure

```text
.
├── README.md
├── LICENSE                          # MIT (upstream n8n-mcp-skills)
├── NOTICES                          # attribution: upstream pack + n8n docs
├── NOTICES-APACHE-2.0.txt           # Apache 2.0 text
├── .gitignore
└── skills/
    ├── n8n-ai-integration/
    │   └── SKILL.md
    ├── n8n-code-javascript/
    │   ├── SKILL.md
    │   ├── BUILTIN_FUNCTIONS.md
    │   ├── COMMON_PATTERNS.md
    │   ├── DATA_ACCESS.md
    │   ├── ERROR_PATTERNS.md
    │   └── README.md
    ├── n8n-deployment/
    │   └── SKILL.md
    ├── n8n-expression-syntax/
    │   ├── SKILL.md
    │   ├── COMMON_MISTAKES.md
    │   ├── EXAMPLES.md
    │   └── README.md
    ├── n8n-node-configuration/
    │   ├── SKILL.md
    │   ├── DEPENDENCIES.md
    │   ├── NODE_FAMILY_GOTCHAS.md
    │   ├── OPERATION_PATTERNS.md
    │   └── README.md
    ├── n8n-validation-expert/
    │   ├── SKILL.md
    │   ├── ERROR_CATALOG.md
    │   ├── FALSE_POSITIVES.md
    │   ├── REVIEW_CHECKLIST.md
    │   └── README.md
    └── n8n-workflow-patterns/
        ├── SKILL.md
        ├── ai_agent_workflow.md
        ├── database_operations.md
        ├── http_api_integration.md
        ├── scheduled_tasks.md
        ├── webhook_processing.md
        └── README.md
```

---

## A subset of a larger pack

These are 7 of the 14 skills from [`czlonkowski/n8n-skills`](https://github.com/czlonkowski/n8n-skills). Some documents reference skills that are **not** included here, such as `n8n-code-tool`, `n8n-code-python`, `n8n-error-handling`, `n8n-mcp-tools-expert`, `n8n-multi-instance`, `n8n-self-hosting`, `n8n-subworkflows`, `n8n-agents` and `n8n-binary-and-data`. Install the upstream pack if you want those too; the cross-references then resolve.

---

## Sources and attribution

This collection is derived from:

- **[czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills)** — Copyright © Romuald Członkowski (AiAdvisors), MIT License.
- **[n8n-io/skills](https://github.com/n8n-io/skills)** — Copyright n8n GmbH and contributors, Apache License 2.0 (adapted by the pack above).
- **[n8n documentation](https://docs.n8n.io/)** ([source](https://github.com/n8n-io/n8n-docs)) — Copyright n8n GmbH and contributors, Apache License 2.0 with the Commons Clause License Condition v1.0. The skills summarize and paraphrase this material and link back to the canonical pages.

See [`NOTICES`](NOTICES) and [`NOTICES-APACHE-2.0.txt`](NOTICES-APACHE-2.0.txt) for the full attribution chain.

## License

The skill content in this repository is distributed under the **MIT License** — see [`LICENSE`](LICENSE). The Apache-2.0-derived portions remain subject to their original terms as described in [`NOTICES`](NOTICES).
