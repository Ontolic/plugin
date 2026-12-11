---
description: Connect this repository to its graph on Ontolic, and offer to bootstrap the graph if it is empty.
argument-hint: <graph url>
---

Set up this repository to keep its ontology on Ontolic, using the graph at: $ARGUMENTS

1. **Find the graph.** If no URL was given, ask the user for it; it is the graph's address in the Ontolic app. Resolve it with the `ontolic` server's `resolve_url`. If the server needs authorizing, ask the user to sign in through `/mcp`, then continue. If the URL doesn't name a graph the user can reach, say so and stop.
2. **Name it in the agent instructions.** Use `AGENTS.md` at the repository root, creating it if it doesn't exist. Add, or replace if one is already there, this section, with the graph's URL as `resolve_url` returned it:

   ```md
   ## Ontology

   This project's ontology is the graph at <graph url> on Ontolic. Use the `ontology-diffing` skill at the start of each task or commit, before each commit, and when opening a pull request.
   ```

3. **Make the skills reachable for other agents.** Copy this plugin's `skills/ontology-diffing/` and `skills/ontology-bootstrap/` folders to `.agents/skills/` in the repository, so coding agents other than Claude Code find them too. Overwrite an earlier copy only after showing the user what would change.
4. **Bootstrap if empty.** Read the graph with `describe_graph` on main. If it has no nodes, offer to bootstrap it now with the `ontology-bootstrap` skill. If it has nodes, say how many and where its roots are.
5. **Report.** List the files you changed, and leave them uncommitted for the user to review.
