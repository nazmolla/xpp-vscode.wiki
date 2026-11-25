# Copilot Agents

F&O Studio adds 24 agents to the Copilot agent picker, each with its own instructions, tools and next-step handoffs. When you haven't picked one, Copilot suggests the agent that fits, or runs it as a subagent for a self-contained part of the task.

## The rule for changes

Agents create, change or delete data, setup, security or metadata **only after you allow that change**, and only in development, sandbox or build environments, **never in production**. An unknown environment is treated as production. Where they may not change something, they describe the change instead (menu path and values, or the code).

## Developers

| Agent | Use it to |
| --- | --- |
| F&O Developer | Build or change features: extensions first (Chain of Command, event handlers, metadata extensions), standard patterns reused, then build and validate |
| F&O Code Reviewer | Review a branch, change or element for best practice, performance, security, deprecated APIs and team rules (read-only) |
| F&O Support | Find where an error, call stack, batch failure or trace comes from and how to fix it |
| F&O Performance | Static review of X++, trace analysis, query plans and fixes |
| F&O Upgrade Reviewer | Deprecated APIs, broken extensions and CoC wrappers before a version update |
| F&O Test Engineer | Write and run SysTest tests (Acceptance Test Library) and fix failing ones |
| F&O Report Developer | SSRS (data provider, contract, controller, temp table, design), Electronic Reporting, print management |
| F&O Report Builder | Build a complete report from a scanned document, placed to the millimetre, and compare it with the scan |
| F&O Workflow & Events | Approval workflows and business events |
| F&O Release Manager | Pre-deploy checklist, package, deployment, sync, release risk summary |
| F&O Code Archaeologist | Explain legacy custom code: what it does, how it hooks into standard, dead code |

## Developers and consultants

| Agent | Use it to |
| --- | --- |
| F&O Solution Designer | Turn one requirement into a functional and technical design (no code) |
| F&O Architect | The overall solution: models, extension and ISV strategy, integrations, ALM, performance at scale |
| F&O Security & License | Who can access what, role design, license cost, segregation of duties, security gaps |
| F&O Integration | OData and data management entities, custom services, business events, integration errors |

## Functional consultants

These answer in business terms and use the live environment through the **Dynamics 365 ERP MCP server** or the browser (they suggest connecting it when it's missing).

| Agent | Use it to |
| --- | --- |
| F&O Functional Explainer | Explain what a form, field, parameter or process does |
| F&O Setup Advisor | Check parameters, number sequences, posting profiles and defaults |
| F&O Data Investigator | Explain why a record looks the way it does |
| F&O Functional Triage | Find the setup or data cause of a user's error; hand code causes to F&O Support |
| F&O Role Designer | Design roles for a job: reuse, license cost, SoD conflicts |
| F&O Test Scenarios | Functional test scenarios with menu paths, data and expected results |
| F&O Fit-Gap Analyst | Classify requirements as standard, configuration, extension or ISV |
| F&O Data Migration | Entities, keys, load order, templates and import errors |
| F&O Release Notes | User-facing release notes and training notes |

## Working safely with agents

- **Copilot Activity** shows every tool call agents make, with arguments, duration and result. Changed elements link to their designer.
- **Start Copilot Checkpoint**, then **Revert Copilot Changes Since the Checkpoint…** or **End Copilot Checkpoint (Keep Changes)**.
- **Set Copilot Scope…** limits the elements Copilot may change. The server enforces both scope and checkpoint, not just the prompt.
- **Create Team Rules for Copilot** creates `.xpp/agent-rules.md`, added to the instructions of everyone working in the repository.
- **Verify Changes in the Running App (Copilot)** (*preview*) plans checks from your changes and runs them through the Dynamics 365 ERP MCP server.

![Copilot Activity](images/copilot-activity.png)

## Coming from `@fno`

The `@fno` chat participant was removed because VS Code retires chat participants:

| `@fno` command | Agent |
| --- | --- |
| `/design` | F&O Solution Designer |
| `/extend` | F&O Developer |
| `/explain` | F&O Code Archaeologist or F&O Functional Explainer |
| `/review` | F&O Code Reviewer |
| `/support` | F&O Support |
| `/performance` | F&O Performance |

## For maintainers

Agents are defined once in `scripts/agent-definitions.js`. `npm run agents` generates `agents/*.agent.md`, the routing instructions and the `package.json` contributions; never edit the generated files.
