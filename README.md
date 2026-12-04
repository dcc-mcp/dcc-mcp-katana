# dcc-mcp-katana

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-mcp-katana-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/dcc-mcp-katana.svg">
    <img src="docs/assets/dcc-mcp-katana.svg" alt="DCC-MCP · KATANA" width="600">
  </picture>
</p>

Typed DCC-MCP control for Foundry Katana's node graph. Host work is marshalled
through Katana's native event queue and runs on the event-processing thread.
The adapter deliberately does not expose arbitrary Python, parameter
expressions, render scripts, or shell commands.

![Katana typed node-graph workflow](docs/images/katana-showcase.webp)

_Illustrative workflow generated with OpenAI ImageGen from the retained source in `docs/images/sources`; it is not a Katana screenshot or host-validation artifact._

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC-MCP host matrix

**dcc-mcp-katana** — Foundry Katana adapter for DCC-MCP.

It is one of **49 host adapters** in the DCC-MCP catalog. Every adapter speaks the same
MCP protocol and builds on the same core runtime contract; each one exposes the tools
its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Install and enable

The DCC-MCP CLI is the standard installation and activation path. Install a
current [DCC-MCP CLI](https://github.com/dcc-mcp/dcc-mcp-cli), which provides
`dccmcp` (older installations may provide the `dcc-mcp-cli` compatibility
command), then install the adapter and its bundled skill from the catalog:

```bash
dccmcp marketplace search --query dcc-mcp-katana
dccmcp marketplace install dcc-mcp-katana --reload
dccmcp load-skill katana-nodegraph --dcc-type katana
```

The command names above use the primary `dccmcp` executable; substitute
`dcc-mcp-cli` with the same arguments when that is the only available name.
Reload the running adapter or restart Katana after installation, then check
that discovery exposes the typed Katana tools.

See the canonical [Install and upgrade](install.md) runbook for supported versions, explicit
host/Python overrides, status, verification, rollback, upgrade, and receipt-driven uninstall.

For environments that do not use the shared CLI, the wheel remains a
host-side supplement for the Python environment that loads the adapter:

```bash
python -m pip install dcc-mcp-katana
dcc-mcp-katana install --dry-run --json
dcc-mcp-katana install --yes --json
```

The installer writes an adapter-owned launcher that preserves the existing
`KATANA_RESOURCES` entries; it does not modify shell profiles or registry keys. Run the
machine-executable launcher returned in `next_steps`, then check the installation:

```bash
dcc-mcp-katana doctor --json
dcc-mcp-katana verify --json
```

Each instance uses an OS-assigned port and registers with DCC-MCP discovery.
Agents should use the stable local gateway at `http://127.0.0.1:9765/mcp`;
`DCC_MCP_KATANA_PORT` is only for a deliberately fixed direct endpoint.

## Typed tools

Diagnostics and inspection:

- `get_status`
- `inspect_nodegraph`
- `list_nodes`
- `get_node`
- `get_parameter`

Node authoring:

- `create_node`
- `rename_node`
- `delete_nodes`
- `set_node_position`
- `select_nodes`
- `set_parameter_value`

Graph and project control:

- `add_port`
- `remove_port`
- `connect_ports`
- `disconnect_ports`
- `set_timeline`
- `save_project`

`list_nodes` is paginated and capped at 1,000 results. Selection and deletion
are capped at 100 nodes. Parameter writes accept only JSON strings, booleans,
or finite numbers. Deletion and port removal require `confirm=true`.

## Safe project output

`save_project` accepts only absolute `.katana` paths inside
`DCC_MCP_KATANA_ALLOWED_ROOTS`. The variable uses the platform path separator
and defaults to the current user's home directory when unset. Existing files
require `overwrite=true`; missing parent directories require
`create_parents=true`. A successful result includes the file size and SHA-256.

## Main-thread and timeout contract

At most 32 host calls may be pending. A timeout before Katana starts an
operation cancels that operation. A timeout after execution starts reports an
unknown final host outcome, so callers must inspect the graph before retrying a
non-idempotent operation. Tool schemas carry main-thread affinity and bounded
timeouts through the shared `HostExecutionBridge`.

## Real-host smoke test

Open a disposable Katana project, configure an existing writable directory in
both `DCC_MCP_KATANA_ALLOWED_ROOTS` and `DCC_MCP_KATANA_SMOKE_ROOT`, then run:

```bash
python tools/live_katana_smoke.py
```

The smoke test uses `dcc-mcp-cli` for discovery, readiness, skill loading, and
typed calls. It creates a `PrimitiveCreate`/`Merge` graph, adds and connects
ports, changes a typed parameter and timeline, saves a `.katana` file, and
prints its byte count and SHA-256. Set `DCC_MCP_KATANA_SMOKE_CLEANUP=1` only if
the two generated nodes should be deleted after evidence is collected.

The repository's automated tests use a contract-compatible fake Katana API;
they are not represented as real-host evidence. A production release should
retain the real Katana version, typed CLI transcript, project hash, and visual
node-graph evidence.

## Development

```bash
python -m pip install -e ".[dev]"
python -m pytest -q
python -m ruff check src tests tools
python -m ruff format --check src tests tools
python tools/lint_skills.py
python -m build
python -m twine check dist/*
```

Agent workflows should use `dccmcp search`, `describe`, and `call` rather
than bypassing typed tools. If a tool is not visible, load the progressive
`katana-nodegraph` skill first.
