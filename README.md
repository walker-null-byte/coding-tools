# coding-tools

MCP server for **direct disk access** — gives Claude Desktop (or any MCP client) real file, search, exec, and git tools instead of a sandbox.

Built on [`turbomcp>=0.3.0`](https://pypi.org/project/turbomcp/) with spec-compliant transports:

* **stdio** — `JSON-RPC 2.0` over stdin/stdout (Claude Desktop local)
* **Streamable HTTP** — `POST /mcp` + `GET /mcp` SSE `2025-06-18` (remote)

## Tools (37)

**File:** `read_file`, `read_multiple_files`, `write_file`, `edit_file`, `apply_patch`, `delete_file`, `delete_directory`, `move_file`, `copy_file`, `list_directory`, `create_directory`

**Search:** `search_files` (glob), `grep_search` (regex), `search_and_replace`

**Exec:** `run_command`, `run_python`, `run_python_file`, `run_test`, `process_manage` (dev servers)

**Code:** `analyze_code`, `get_ast`, `format_code`, `lint_code`

**Git:** `git_status`, `git_log`, `git_diff`, `git_commit`, `git_add`

**System:** `get_working_dir`, `read_image_file`, `get_file_info`, `get_workspace_info`, `get_current_time`, `install_package`, `restart_server`

Plus `turbomcp[web]` optional: `internet_search`, `webpage_scrape`.

## Install

```bash
pip install turbomcp[http]          # 0.3.0+ required for HTTP
# or
pip install turbomcp[all]
```

## Run

```bash
# stdio (recommended for Claude Desktop)
turbomcp serve coding_mcp_server.py
turbomcp serve coding_mcp_server.py --lazy   # progressive disclosure

# Streamable HTTP (remote)
turbomcp serve coding_mcp_server.py --http --port 8000
turbomcp serve coding_mcp_server.py --http --host 0.0.0.0 --port 8000  # needs token

# direct
python coding_mcp_server.py
python coding_mcp_server.py --http --port 8000 --no-auth  # localhost
```

## Claude Desktop

**Local** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "coding-tools": {
      "command": "turbomcp",
      "args": ["serve", "/ABSOLUTE/PATH/TO/coding_mcp_server.py"]
    }
  }
}
```

**Remote** (via `mcp-remote`):

```json
{
  "mcpServers": {
    "coding-tools": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://127.0.0.1:8000/mcp"]
    }
  }
}
```

## Guardrails

Direct disk access is powerful. Configure via env:

| Env | Default | Effect |
|---|---|---|
| `CODING_MCP_ROOT` | `""` (cwd) | Jail all paths under this root (relative paths resolved against it) |
| `CODING_MCP_READ_ONLY` | `0` | `1` blocks writes/deletes/patches/install |
| `CODING_MCP_BLOCKED` | `.ssh,.aws,.env,.git/hooks` | Extra blocked path parts |
| `CODING_MCP_ALLOWED_COMMANDS` | permissive | Comma allowlist e.g. `git,python,npm,pytest` |
| `CODING_MCP_MAX_BYTES` | `1048576` | Max bytes per file read |
| `CODING_MCP_HOST/PORT/NO_AUTH` | `127.0.0.1:8000:0` | HTTP bind |
| `CODING_MCP_NO_AUTH` | `0` | `1` disables Bearer/X-API-Key (localhost only) |

Other limits: `_MAX_LINES=2000`, recursive `list_directory` caps 5000 entries, `read_multiple_files` max 20, `run_command` output 100KB, `process_manage` max 5 concurrent, dangerous patterns (`curl|sh`, `rm -rf /`, `| sh`) blocked.

Example:

```bash
CODING_MCP_ROOT=/home/user/project CODING_MCP_READ_ONLY=0 turbomcp serve coding_mcp_server.py
CODING_MCP_ROOT=/tmp/test CODING_MCP_ALLOWED_COMMANDS=git,ls,python turbomcp serve coding_mcp_server.py --http --no-auth
```

## Security notes

* Tools run as your user — `run_command` is RCE. Use `CODING_MCP_ROOT` + allowlist for untrusted clients.
* HTTP `require_auth` defaults on (token via `registry.security()` printed to stderr). Use reverse proxy + TLS for internet.
* Symlinks outside jail and sensitive files (`.env`, `id_rsa`) are blocked.

## Development

```bash
python -m py_compile coding_mcp_server.py
python -c "import importlib.util; s=importlib.util.spec_from_file_location('m', 'coding_mcp_server.py'); m=importlib.util.module_from_spec(s); s.loader.exec_module(m); print(len(m.mcp.tools))"
```

## License

MIT
