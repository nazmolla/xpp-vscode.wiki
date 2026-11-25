# Copilot Agents

F&O Studio adds 24 GitHub Copilot agents for Dynamics 365 Finance & Operations work. Each agent is a persona with its
own instructions, its own way of working and the next agent to hand off to: an X++ developer, a code reviewer, a
troubleshooter, a security analyst, a functional explainer, a data investigator and so on. The agents work on the real
metadata through the F&O Studio agent tools (`xpp_*`), and the functional agents also look at the live environment
through the Dynamics 365 ERP MCP server. Visual Studio has no equivalent.

This page explains what the agents are, how you pick one, how Copilot routes requests to them, and the rules every
agent follows. The agents themselves are described on [Agents for Developers](Agents-for-Developers) and
[Agents for Functional Consultants](Agents-for-Functional-Consultants).

## When to use them

- You want Copilot to do D365FO work the way an experienced developer or consultant would: read standard code first,
  extend instead of copy, build and check, answer with evidence.
- You want a specific kind of answer: a review ordered by severity, a design document, a fit-gap table, test
  scenarios with menu paths, a role design with license cost.
- You are a functional consultant and want answers in business terms (menu paths, field labels, setup), not X++.

For a quick question you can also stay in the default Copilot agent mode: the routing instructions (see below) make
Copilot suggest the right F&O agent when one fits.

## Before you start

| Need | Why |
|---|---|
| GitHub Copilot in VS Code, chat in agent mode | The agents are VS Code custom agents (`contributes.chatAgents`). |
| F&O Studio connected to an environment | The F&O Studio MCP server (the `xpp_*` tools) starts only when the active D365FO configuration can be read. See [Connect to Environment](Connect-to-Environment). |
| A D365FO project (optional) | Tools that add elements to a project or build `scope=project` need an active project. See [D365FO Projects](D365FO-Projects). |
| Dynamics 365 ERP MCP server (optional) | Lets agents see forms, setup and data in the running environment. Needed for the functional agents' live checks and for [Verify Changes in the Running App](Verify-Changes-in-Running-App). |
| Database access (optional) | `xppQueryData` reads the business database on a development environment. See [Database Access](Database-Access). |

## The agents

| Agent | For | Changes things? | Hands off to |
|---|---|---|---|
| F&O Developer | Developer | Yes, with permission | Code Reviewer, Test Engineer |
| F&O Code Reviewer | Developer | No (read-only) | Developer, Release Manager |
| F&O Support | Developer | No | Developer |
| F&O Solution Designer | Both | No | Developer, Test Scenarios |
| F&O Architect | Both | No | Solution Designer |
| F&O Security & License | Both | No | Developer |
| F&O Performance | Developer | No | Developer |
| F&O Upgrade Reviewer | Developer | No | Developer |
| F&O Integration | Both | Yes, with permission | Data Migration |
| F&O Test Engineer | Developer | Yes, with permission | Code Reviewer |
| F&O Report Developer | Developer | Yes, with permission | Code Reviewer, Report Builder |
| F&O Report Builder | Developer | Yes, with permission | Code Reviewer, Release Manager |
| F&O Workflow & Events | Developer | Yes, with permission | Code Reviewer |
| F&O Release Manager | Developer | Yes, with permission | Release Notes |
| F&O Code Archaeologist | Developer | No | Developer |
| F&O Functional Explainer | Functional | No | Setup Advisor |
| F&O Setup Advisor | Functional | Yes, with permission | Data Investigator |
| F&O Data Investigator | Functional | No | Setup Advisor |
| F&O Functional Triage | Functional | No | Support |
| F&O Role Designer | Functional | No | Developer, Security & License |
| F&O Test Scenarios | Functional | No | (none) |
| F&O Fit-Gap Analyst | Functional | No | Solution Designer |
| F&O Data Migration | Functional | Yes, with permission | Integration |
| F&O Release Notes | Functional | No | (none) |

"For" is the audience the agent writes for. "Both" agents serve developers and consultants alike.

## How to use them

1. Open the Chat view and switch it to agent mode.
2. Open the agent picker and choose an F&O agent, for example **F&O Developer** or **F&O Functional Explainer**.
   Each agent shows a hint of what to type (for example "The error message, call stack, batch job or trace").
3. Describe the task. Name objects exactly when you know them (`CustGroup`, `SalesFormLetter.run`), paste error
   messages as shown, and say which environment you are working on.
4. Read the answer. Agents name their evidence: elements, methods, fields, labels, records and menu paths, and say
   what they could not check.
5. When the agent finishes, the chat shows handoff buttons such as **Review the changes** or **Write tests**. A handoff
   switches to the next agent and fills in its prompt ("Review the changes made above."); you send it yourself.

Example flow for a small feature:

```text
F&O Solution Designer  "Add a 'Credit hold reason' to customer groups and show it on the customer group form."
   -> Build it
F&O Developer          "Implement the design above."
   -> Review the changes
F&O Code Reviewer      "Review the changes made above."
   -> Prepare the release
F&O Release Manager    "The review is done. Prepare this change for deployment."
   -> Write release notes
F&O Release Notes      "Write release notes for the release above."
```

### Coming from `@fno`

The `@fno` chat participant was removed because VS Code retires chat participants. Its commands map to agents:

| `@fno` command | Agent |
|---|---|
| `/design` | F&O Solution Designer |
| `/extend` | F&O Developer |
| `/explain` | F&O Code Archaeologist (code) or F&O Functional Explainer (business) |
| `/review` | F&O Code Reviewer |
| `/support` | F&O Support |
| `/performance` | F&O Performance |

## Routing: when you haven't picked an agent

F&O Studio also contributes routing instructions (`agents/fno-agents.instructions.md`, contributed as
`chatInstructions`). They describe every agent in one table and tell Copilot what to do with a D365FO request when
you have not selected an F&O agent:

- If one agent clearly fits, Copilot says which one in one line and offers to switch to it.
- If a self-contained part of the task clearly fits an agent (for example a review after a change, or triage of a
  pasted error), Copilot may run that agent as a subagent and use its result. It does not do this for small questions
  it can answer directly.
- Agents started this way follow the same change rules as when you pick them yourself.

Each agent also carries the **Right agent** rule: if your request fits another F&O agent better, it says which one in
one line and offers to switch, and for a self-contained part of the task it may run that agent as a subagent.

## Rules every agent follows

All agents share a small set of rules, written once in
[scripts/agent-definitions.js](https://github.com/nazmolla/xpp-vscode/blob/main/scripts/agent-definitions.js) and
added to each agent's instructions. Which rules an agent gets depends on its role.

### Changes need permission and a non-production environment

Agents that may change things (Developer, Integration, Test Engineer, Report Developer, Report Builder, Workflow &
Events, Release Manager, Setup Advisor, Data Migration) carry this rule:

- They create, change or delete data, setup, security or metadata only after you explicitly allow that change.
- They do so only in a development, sandbox or build environment, never in production.
- If they don't know which kind of environment it is, they ask. An unknown environment is treated as production.
- Where they may not change something, they describe the change instead: the menu path and values, or the code.

The same rule is in the routing instructions, so it also applies when Copilot runs an agent as a subagent.

### Read-only role

The other agents are read-only: they don't create, change or delete elements, files, data or setup, and they don't
build, package or deploy. They recommend the change and offer the next agent through their handoffs.

### Evidence

Every agent bases its answer on what the tools return and names it. It says what it could not check. For one exact
metadata object name it uses `xpp_find_object` with the object type and `exactMatch=true`; `xpp_list_objects` is for
substring searches. A "no match" only means no match in the loaded metadata, not that the object does not exist
anywhere. It calls `xpp_get_environment` only when the request needs environment, project or model context.

### Live environment (Dynamics 365 ERP MCP server)

Agents that need to see setup, forms or data as users see them use the Dynamics 365 ERP MCP server's tools when they
are available:

| Tool group | What it does |
|---|---|
| `data_*` | Find, read, create, update and delete records through data entities |
| `form_*` | Open menu items and forms, read and set controls, filter and sort grids, open lookups, save |
| `api_*` | Find and invoke actions |

The ERP MCP server is Microsoft's, not part of F&O Studio; you connect it to VS Code yourself. Microsoft's setup page:
[Use the Dynamics 365 ERP MCP server in VS Code](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/mcp/mcp-vscode).
When it is missing, the agent suggests connecting it, or opens the environment with the browser tools. On a
development environment, `xppQueryData` reads the database (SELECT only).

Note that the ERP MCP server can change data and save forms. The change rule above is what keeps agents from doing
that without your permission or in production.

### Without a development environment

The functional agents (except Role Designer and Release Notes) also carry this rule: without a development environment
the F&O Studio tools (`xpp_*`) are not available, so the agent works from the live environment and documentation
(`xpp_search_docs` when available, otherwise Microsoft Learn on the web) and says that metadata-based checks were
skipped.

### Business language

The functional agents answer for a functional consultant: menu paths, fields as labelled in the client, setup and
data. They show X++ only when you ask.

## Tools the agents use

| Source | Tools |
|---|---|
| F&O Studio MCP server | `xpp_find_object`, `xpp_read_object`, `xpp_create_object`, `xpp_update_object`, `xpp_build`, `xpp_check_best_practice`, `xpp_find_message_source`, `xpp_analyze_security`, `xpp_analyze_performance`, `xpp_analyze_trace`, `xpp_diff_changes`, `xpp_package`, report tools and more. See [MCP Agent Tools](MCP-Agent-Tools). |
| F&O Studio language model tools | `xppOpenElement` (show an element in the editor or designer), `xppRunTests` (run SysTest classes on the environment), `xppQueryData` (one read-only SELECT on the business database) |
| Dynamics 365 ERP MCP server | `data_*`, `form_*`, `api_*` |
| VS Code | Browser, files, terminal, as your Copilot setup allows |

The agent files do not restrict the tool list. Read-only agents stay read-only because of their instructions; the F&O
Studio server itself enforces that writes go only to your own models, and the
[Copilot scope](Copilot-Checkpoints-and-Scope) if you set one.

## Keeping control

- [Copilot Activity](Copilot-Activity) lists every F&O Studio tool call and lets you see each element change as a
  diff.
- [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope) lets you revert everything Copilot changed since a
  checkpoint, and limit which elements it may change.
- [Team Rules](Team-Rules) adds your team's naming and coding rules to the agent instructions.
- [Verify Changes in the Running App](Verify-Changes-in-Running-App) has Copilot check your deployed changes through
  the ERP MCP server.

## How it works

- [scripts/agent-definitions.js](https://github.com/nazmolla/xpp-vscode/blob/main/scripts/agent-definitions.js) defines
  every agent once: id, name, audience, description, argument hint, rules, instructions body and handoffs.
- [scripts/build-agents.js](https://github.com/nazmolla/xpp-vscode/blob/main/scripts/build-agents.js) (`npm run agents`)
  writes `agents/<id>.agent.md` for each agent, the routing file `agents/fno-agents.instructions.md`, and the
  `chatAgents` / `chatInstructions` contributions in `package.json`. `node scripts/build-agents.js --check` fails when
  a generated file is out of date, and checks that read-only agents never carry the change rule and that every
  handoff points to a known agent.
- Each `.agent.md` file has front matter (`name`, `description`, `argument-hint`, `handoffs` with `send: false`), then
  the instructions, a **Rules** section and a **Next steps** section that lists the handoffs.
- The F&O Studio MCP server returns its own system prompt as MCP instructions on `initialize`, plus your
  [Team Rules](Team-Rules) when the repository has them. The agent instructions come on top of that.

## Limitations

- The agents need GitHub Copilot's agent mode and custom agent support in VS Code.
- Read-only is an instruction, not a tool restriction. Use [Copilot scope](Copilot-Checkpoints-and-Scope) when you want
  the server to refuse changes outside a set of elements.
- The non-production rule depends on the agent knowing the environment type. Tell it, or it treats the environment as
  production and describes changes instead of making them.
- Live checks need the Dynamics 365 ERP MCP server, which you set up separately.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The F&O agents are not in the agent picker | Copilot chat is not in agent mode, or custom agents are not available in your VS Code / Copilot version | Switch the chat to agent mode; update VS Code and the Copilot extension. |
| The agent says the `xpp_*` tools are not available | The F&O Studio MCP server did not start (no active D365FO configuration) | Select an environment ([Select Environment](Select-Environment)); check the **X++** output channel for "MCP server not started". |
| A functional agent says it can't see the environment | The Dynamics 365 ERP MCP server is not connected | Connect it as described on Microsoft Learn (link above). |
| The agent describes a change instead of making it | It does not know the environment is non-production, or you have not allowed the change | Say which environment it is (development, sandbox, build) and allow the change explicitly. |
| A write is refused with "outside the elements the user allows Copilot to change" | A Copilot scope is set | Add the element to the scope or remove the limit: **Set Copilot Scope…** |

## Related

- [Agents for Developers](Agents-for-Developers)
- [Agents for Functional Consultants](Agents-for-Functional-Consultants)
- [MCP Agent Tools](MCP-Agent-Tools)
- [Copilot Activity](Copilot-Activity)
- [Copilot Checkpoints and Scope](Copilot-Checkpoints-and-Scope)
- [Team Rules](Team-Rules)
- [Verify Changes in the Running App](Verify-Changes-in-Running-App)
- [Scenario: Work Safely with Copilot](Scenario-Work-Safely-with-Copilot)
