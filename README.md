# Agent Breach plugin for Cursor and Grok Build

Test your running web apps and APIs from your editor. Agent Breach runs
dynamic security tests against a URL you are authorized to test, keeps a
replayable proof for each confirmed finding, and hosts scans and evidence in
the EU.

With this plugin your coding agent can:

- **Plan a test** of a preview, staging, or tunnel URL and give you a link to
  review and start it.
- **Read findings** and explain them with the recorded proof.
- **Fix a finding**: get a fix kit, apply the fix, add a regression test that
  fails while the issue is present, and give you a retest link.

Nothing in the plugin starts a scan or a retest on its own. Those tools return
a link that you open and confirm, so text the agent reads somewhere (a target
response, a README) cannot trigger an action.

## Requirements

- An Agent Breach account on the Growth plan or higher (API keys).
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

1. In Agent Breach, open **Settings > Security > API keys**
   (https://agentbreach.com/dashboard/settings?tab=security) and create a key.
   It starts with `ab_` and is shown once.
2. Set the plugin variable `AGENT_BREACH_API_KEY` to that key in the plugin's
   configuration (for team-managed plugins, an admin sets it in the dashboard
   under Plugins). Do not commit the key.
3. Reload the window and run the `setup` skill, or ask the agent to "check my
   Agent Breach connection". It calls `get_usage_limits` to verify.

The MCP server is a remote Streamable HTTP server:

```json
{
  "mcpServers": {
    "agent-breach": {
      "url": "https://api.agentbreach.com/api/v1/mcp",
      "headers": { "Authorization": "Bearer ${AGENT_BREACH_API_KEY}" }
    }
  }
}
```

## Skills

| Skill | What it does | Tools |
|-------|--------------|-------|
| `setup` | Connects your API key and verifies the server | `get_usage_limits` |
| `test-app` | Plans a test of a running app and returns a confirm link | `plan_scan`, `find_target`, `find_scan`, `get_scan`, `get_scan_summary` |
| `findings` | Lists and explains findings with recorded proof | `list_findings`, `find_finding`, `get_finding`, `get_scan_findings` |
| `fix` | Fix kit, code fix, regression test, retest link | `get_fix_kit`, `get_regression_test`, `request_retest` |

The rule `rules/after-route-change.mdc` suggests a test or retest link after
you change routes, API handlers, or auth code. It never starts anything and is
not applied to every file.

## Tools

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
