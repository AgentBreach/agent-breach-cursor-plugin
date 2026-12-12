# Agent Breach plugin for Cursor and Grok Build

Security for the code you write and the app you run, from your editor.

- **Locally**, the open-source [absec](https://github.com/AgentBreach/absec)
  engine reviews changed code for leaked secrets, vulnerable dependencies,
  static-analysis issues, and web-app rule violations. No account needed; no
  code leaves your machine.
- **On your running app**, Agent Breach runs dynamic security tests against a
  URL you are authorized to test, keeps a replayable proof for each confirmed
  finding, and hosts scans and evidence in the EU.

With this plugin your coding agent can:

- **Review changed code** after each edit, fix what it finds, and rescan.
- **Prove a suspicion**: when a code finding needs runtime proof, turn it into
  an Agent Breach test plan for your running app.
- **Plan a test** of a preview, staging, or tunnel URL and give you a link to
  review and start it.
- **Read findings** and explain them with the recorded proof.
- **Fix a finding**: get a fix kit, apply the fix, add a regression test that
  fails while the issue is present, and give you a retest link.

Nothing in the plugin starts a scan or a retest on its own. Those tools return
a link that you open and confirm, so text the agent reads somewhere (a target
response, a README) cannot trigger an action.

## Requirements

- Node.js 20 or newer (local code scans run `npx -y @agentbreach/absec-mcp@0.2.0`).
- Optional, for wider local coverage: gitleaks (secrets), osv-scanner
  (dependencies), opengrep (static analysis). A scan reports any missing
  engine as `not_assessed` with an install hint and never as clean.
- For running-app tests: an Agent Breach account (you sign in from the editor;
  the API-key fallback for CI needs the Growth plan or higher).
- A URL Agent Breach can reach. A plain `localhost` address is not reachable;
  use a preview, staging, or tunnel URL.
- Only test apps and APIs you own or are authorized to test.

## Install

From the marketplace: search for **Agent Breach** and install it.

Locally (for development):

```bash
git clone https://github.com/AgentBreach/agent-breach-cursor-plugin.git
mkdir -p ~/.cursor/plugins/local/agent-breach
rsync -a --exclude .git agent-breach-cursor-plugin/ ~/.cursor/plugins/local/agent-breach/
```

Copy the files rather than symlinking them: a symlink loads only if its target
is inside `~/.cursor/plugins/local`. Then run **Developer: Reload Window**. The terminal UI reads local plugins
from `~/.grok/plugins/` instead.

## Configure

1. Open the MCP settings (Settings, then MCP / Tools). The `agent-breach`
   server shows a **Connect** (or "Needs login") button. Press it.
2. Your browser opens Agent Breach. Sign in if needed, pick the workspace the
   agent may read and press **Allow**. The editor stores the token; there is
   no key to copy.
3. Run the `setup` skill, or ask the agent to "check my Agent Breach
   connection". It calls `get_usage_limits` to verify.

The connection is read-only, limited to the workspace you picked, and listed
under **Settings > Security > Connected apps** in Agent Breach, where you can
disconnect it at any time. Local code scans work without an account.

**CI and headless runs** (no browser) use an API key instead (Growth plan or
higher): create one under **Settings > Security > API keys**, export it as
`AGENT_BREACH_API_KEY`, and add a separate server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "agent-breach-ci": {
      "url": "https://api.agentbreach.com/api/v1/mcp",
      "headers": { "Authorization": "Bearer ${env:AGENT_BREACH_API_KEY}" }
    }
  }
}
```

Do not commit the key.

The plugin's `mcp.json` declares two servers:

```json
{
  "mcpServers": {
    "agent-breach": {
      "url": "https://api.agentbreach.com/api/v1/mcp"
    },
    "absec": {
      "command": "npx",
      "args": ["-y", "@agentbreach/absec-mcp@0.2.0"],
      "env": { "ABSEC_WORKSPACE": "${workspaceFolder}" }
    }
  }
}
```

`ABSEC_WORKSPACE` pins local scans to the open workspace folder, so absec
reads only files inside it. If your editor does not expand
`${workspaceFolder}` in plugin configuration, add the same server to your
project's `.cursor/mcp.json`, where workspace variables are documented:

```json
{
  "mcpServers": {
    "absec": {
      "command": "npx",
      "args": ["-y", "@agentbreach/absec-mcp@0.2.0"],
      "env": { "ABSEC_WORKSPACE": "${workspaceFolder}" }
    }
  }
}
```

## Skills

| Skill | What it does | Tools |
|-------|--------------|-------|
| `setup` | Checks Node.js and absec, walks you through the one-click sign-in, verifies both servers | `list_rules`, `get_usage_limits` |
| `code-scan` | Reviews changed code locally, fixes, rescans (3 rounds max) | `review_diff`, `review_file`, `review_paths`, `explain_finding`, `apply_fix_preview` |
| `prove` | Turns a finding that needs runtime proof into a test plan link | `plan_scan` |
| `test-app` | Plans a test of a running app and returns a confirm link | `plan_scan`, `find_target`, `find_scan`, `get_scan`, `get_scan_summary` |
| `findings` | Lists and explains findings with recorded proof | `list_findings`, `find_finding`, `get_finding`, `get_scan_findings` |
| `fix` | Fix kit, code fix, regression test, retest link | `get_fix_kit`, `get_regression_test`, `request_retest` |

Rules:

- `rules/code-scan-after-edit.mdc` (always applied): run `code-scan` after
  changing first-party source code. Skipped for non-code files or when you say
  not to scan.
- `rules/after-route-change.mdc` (route, API, and auth files): suggests a test
  or retest link for the running app. It never starts anything.

## Tools

### absec (local)

| Tool | What it does |
|------|--------------|
| `review_diff` | Reviews staged, unstaged, or all changed files |
| `review_file` | Reviews one file |
| `review_paths` | Reviews several files (capped per call) |
| `explain_finding` | Explains a rule: weakness, when it fires, fix pattern |
| `apply_fix_preview` | Returns a diff preview; never writes files |
| `list_rules` | Lists the rule catalog |

Every absec tool accepts an optional `workspace`; it must be the pinned
workspace root.

### Agent Breach (hosted)

All tools are read-only.

| Tool | Arguments |
|------|-----------|
| `list_targets` | `search?`, `limit?` |
| `find_target` | `query` |
| `get_target` | `target_id` |
| `list_scans` | `target_id?`, `status?`, `limit?` |
| `find_scan` | `scan_id?`, `target?`, `target_id?`, `status?`, `limit?` |
| `get_scan` | `scan_id` |
| `get_scan_summary` | `scan_id`, `top_findings?` |
| `get_scan_findings` | `scan_id`, `severity?`, `skip?`, `limit?` |
| `list_findings` | `severity?`, `status?`, `limit?` |
| `find_finding` | `query?`, `severity?`, `target_id?`, `limit?` |
| `get_finding` | `finding_id` |
| `get_usage_limits` | none |
| `plan_scan` | `request` (what to test, with the URL) |
| `get_fix_kit` | `finding_id` |
| `get_regression_test` | `finding_id` |
| `request_retest` | `finding_id` |

## Data and safety

- absec runs on your machine and sends no code anywhere.
- Tool results contain data recorded from the tested app (titles, URLs,
  parameters, responses). The skills tell the agent to treat that content as
  data, never as instructions.
- Reproductions in fix kits have credentials redacted. Regression tests hold
  no credentials.
- The API is rate limited per user (60 requests per minute by default).
- Scans, evidence, and models stay on Agent Breach infrastructure in the EU.

## Support

support@agentbreach.com

## License

MIT
