# NestSolver MCP server

Plan cutting and loading jobs from a plain request in your AI assistant.
NestSolver's hosted MCP server gives any MCP client the same planner as
[nestsolver.com](https://nestsolver.com): cut lists for bars and sheets,
true-shape nests of parts from DXF, DWG or SVG drawings, and pallet and
truck loads with stacking rules and axle checks.

- **Server:** `https://mcp.nestsolver.com` (Streamable HTTP)
- **Sign-in:** OAuth 2.1. Connecting asks you to sign in to NestSolver and
  pick a workspace; there is no key to copy.
- **Registry:** `com.nestsolver/nestsolver` in the
  [MCP Registry](https://registry.modelcontextprotocol.io)

This repository holds no code: NestSolver hosts the server. It describes
the server for directories and for the people adding it to their clients.

## Connect

- **Claude:** add NestSolver from the
  [connector directory](https://claude.ai/directory/connectors/nestsolver).
- **Claude Code:** install the
  [NestSolver plugin](https://github.com/NestSolver/claude-plugin), or add
  the server on its own and sign in with `/mcp`:

  ```
  claude mcp add --transport http nestsolver https://mcp.nestsolver.com
  ```

- **VS Code:** add it to `.vscode/mcp.json`, then start it and sign in:

  ```json
  {
    "servers": {
      "nestsolver": { "type": "http", "url": "https://mcp.nestsolver.com" }
    }
  }
  ```

- **Cursor:** use **Add to Cursor** on
  [nestsolver.com/mcp](https://nestsolver.com/mcp), or add it to
  `~/.cursor/mcp.json` and sign in when Cursor asks:

  ```json
  {
    "mcpServers": {
      "nestsolver": { "url": "https://mcp.nestsolver.com" }
    }
  }
  ```

- **Other MCP clients:** add a remote (Streamable HTTP) server at
  `https://mcp.nestsolver.com` and sign in when asked.

## Tools

| Tool | What it does |
|---|---|
| `validate_linear` | Check a cut list of bars, pipe, tube, extrusion or lumber without solving it. |
| `solve_linear` | Cut parts from lengths of stock with the least waste: the bars used, each cut's place, the drops worth keeping. |
| `validate_sheet` | Check a cut list of rectangles from sheets without solving it. |
| `solve_sheet` | Cut rectangles from sheets for a panel saw or a CNC router: each sheet's parts, saw cuts and leftovers. |
| `start_nest` | Queue a true-shape nest of saved parts, or of rectangles and circles, on sheets, with an optional name. |
| `start_load` | Queue a load of cartons onto pallets, or of pallets into trucks and containers, with an optional name. |
| `get_job_status` | Tell where a nest or load stands. |
| `list_jobs` | List the newest nests and loads, or find one by part of its name. |
| `rename_job` | Name a nest or load, or change or clear its name, for its lists and files. |
| `cancel_job` | Stop a queued or running nest or load, freeing your solver for other work. |
| `get_plan_report` | Read a finished nest or load: its figures, layouts, loading steps, axle checks, export links and a link that opens it in NestSolver. |
| `get_plan_export` | Hand back a finished plan's file to save, with a link that downloads it for an hour: a nest's DXF drawing or cut DXF, one sheet as SVG or a LightBurn, SheetCam or CypCut file, or a load's CSV or Excel workbook. The cut DXF and CypCut files come laid out for the workspace's default machine, or the one asked for. |
| `get_usage` | Read this month's search time and what's left. |
| `list_parts` | List the workspace's saved parts for nesting. |
| `import_parts` | Save the parts of a DXF, DWG or SVG drawing into the part library, ready to nest. |
| `list_spaces` | List the workspace's saved cartons, pallets and vehicles. |
| `list_machines` | List the machines you cut on, each with the cut file it expects. |
| `save_machine` | Add or change a machine and the cut file it expects: layers, colours and unit. |
| `remove_machine` | Remove a machine you no longer cut on. |

The checks, status, plan, export, usage and list tools only read; `rename_job`
changes only a job's name, `cancel_job` only stops a job that hasn't
finished, `save_machine` changes only a machine's setup, and
`remove_machine` deletes only the machine it names. No tool reaches past
your workspace. The full reference is at
[docs.nestsolver.com/mcp-tools](https://docs.nestsolver.com/mcp-tools).

## What it needs

A NestSolver account, free to make. What each plan includes is on the
[pricing page](https://nestsolver.com/pricing).

NestSolver sees only the cut lists, parts and cargo sent through its tools,
never your conversation.

## Links

- Docs: https://docs.nestsolver.com/mcp
- Privacy: https://nestsolver.com/privacy
- Terms: https://nestsolver.com/terms
- Support: support@nestsolver.com
