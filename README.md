# Ontolic for coding projects

Keep an [Ontolic](https://ontolic.com) graph sync'd with its code. Coding agents read the graph before work starts, propose changes to it on a branch, check for drift before each commit, and link the branch to the pull request, so intent and code are reviewed together.

## Setup

1. **Create a graph** in Ontolic for the project. An empty graph shows a quick start with these steps and this graph's URL filled in.
2. **Install the plugin** in Claude Code:

   ```
   /plugin marketplace add Ontolic/plugin
   /plugin install ontolic@ontolic
   ```

   The plugin adds the `ontolic` MCP server. Sign in when Claude Code asks, or through `/mcp`.
3. **Connect the repository:** in the repository, run `/ontolic:init <graph url>`. It names the graph in `AGENTS.md`, copies the skills to `.agents/skills/` for other coding agents, and offers to bootstrap an empty graph with the `ontology-bootstrap` skill.
4. **Review the bootstrap.** The agent proposes the project's first concepts on a branch named `bootstrap`. Review it in Ontolic, edit what's off, and merge it.

Other MCP clients can connect to `https://ontolic.com/mcp` directly and use the skills from `.agents/skills/`.

## What the graph is for

The graph may hold the project's concepts, rules, and open questions. It is product intent, not a map of the code. Code that disagrees with the graph should require a change for either corpus.

## The loop

Each task or commit runs once through it:

1. **Align.** The agent restates the task, reads the concepts it touches, and writes the intended change to them on a graph branch. You review the diff and an implementation plan before any code is written.
2. **Check for drift.** Before each commit, the agent compares the change against the nodes it touches and updates the branch where they've parted.
3. **Link.** When the pull request opens, the graph branch and the PR reference each other. The graph branch merges when the PR lands, unless you turn its auto-merge off.

Agents write to branches of the `main` Ontolic graph and (auto)merge after the related code lands.

## Writing nodes

Ontolic serves its writing guide to agents through the `writing_guide` tool, so every repository reads the current rules rather than a copy. It covers what belongs in a graph, how to link concepts, and keeping each specific in one node. 

## Adapting it to a project

Add to the skill in the project's own `AGENTS.md`, beside the `## Ontology` section, rather than editing the skill: a fallback when Ontolic isn't available, graphs not to touch, naming for graph branches. The skill follows the project's instructions where they add to it.
