# Using Work Receipts alongside ABSuite

**Status: companion workflow, not a merged integration.**

Work Receipts and ABSuite protect different parts of an agent session:

- **Work Receipts** observes supported Claude Code tool calls, enforces the human-authored session contract, checks the Git working tree, runs acceptance checks, and produces a signed receipt for the exact code tree.
- **ABSuite's MCP server** exposes ABSuite tools. It checks the capability token for each tool call and, when its local trace store is configured, records a signed execution trace for that MCP call.

Running both gives you two independent controls in one Claude Code session. It does not merge their ledgers or make ABSuite observe every Claude Code action.

## Important boundary

Work Receipts observes supported Claude Code events, including MCP tool calls. ABSuite records only calls made through its own `absuite_*` MCP tools. Ordinary Claude Code file reads, edits, shell commands, and calls to other MCP servers do not become ABSuite traces merely because the ABSuite server is installed.

The two evidence records remain separate:

- Work Receipts produces `.receipts/sessions/<session>/receipt.json`, `receipt.html`, and an in-toto DSSE attestation.
- ABSuite's MCP server returns an `_absuiteTrace` identifier for an attested ABSuite MCP call when local trace storage is enabled.

There is no automatic cryptographic link between the Work Receipt and the ABSuite trace in this companion setup. Do not describe them as one combined attestation. A future bridge would need to verify the Work Receipts DSSE signature and bind its statement digest into an ABSuite record.

## Requirements

- Claude Code with the Work Receipts plugin installed.
- Node.js 22.5 or newer. Work Receipts itself supports Node.js 20+, but the current ABSuite MCP package requires Node.js 22.5+.
- Git.
- A running ABSuite deployment with CapKit and the services used by the MCP tools.
- A short-lived, least-privilege ABSuite capability token.
- A durable local ABSuite trace database and signing key for the MCP process.

Read the [Work Receipts threat model](THREAT-MODEL.md) before relying on the plugin for security assurance.

## 1. Install Work Receipts

In Claude Code:

```text
/plugin marketplace add iamGodofall/work-receipts
/plugin install work-receipts@enock-labs
```

Confirm the plugin is enabled before starting the work session.

## 2. Issue a narrow ABSuite token

The example below enables only the read-only connector listing tool and the local execution-chain verification tool. It does not grant queueing, scheduling, or benchmark execution.

Use your own CapKit URL and bootstrap key. The bootstrap key is used only to issue the short-lived token. Do not put the admin key in `.mcp.json` or pass it to the agent.

Bash or Git Bash:

```bash
curl -sS -X POST http://127.0.0.1:8081/auth/token \
  -H 'Content-Type: application/json' \
  -H "x-absuite-admin-key: $CAPKIT_ADMIN_KEY" \
  -d '{"sub":"agent:work-receipts","scope":["connector:read","execution:read"],"expiresIn":"1h"}'
```

PowerShell:

```powershell
$body = ${
  sub = "agent:work-receipts"
  scope = @("connector:read", "execution:read")
  expiresIn = "1h"
} | ConvertTo-Json

$issued = Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8081/auth/token" -Headers ${ "x-absuite-admin-key" = $env:CAPKIT_ADMIN_KEY } -ContentType "application/json" -Body $body
$env:ABSUITE_TOKEN = $issued.token
```

Keep the returned token in your shell environment or secret manager. Do not commit the token.

## 3. Configure the ABSuite MCP server

Set these variables in the environment used to launch Claude Code:

- `ABSUITE_TOKEN`: the limited token issued above.
- `CAPKIT_HMAC_SECRET`: the same HMAC secret configured on the CapKit deployment, so the MCP process can validate the token locally and filter its tool list.
- `CAPKIT_TRACE_PRIVATE_KEY`: a durable Ed25519 private key for the MCP process's local trace ledger. Keep the key outside the repository and back it up securely.
- `ABSUITE_DB_PATH`: an absolute path to a local SQLite file for the MCP process's trace ledger. Put this outside the working repository.
- Service URLs: set the URLs below to the reachable ABSuite services. The defaults shown are for a local deployment.

Add this to the project's `.mcp.json`:

```json
{
  "mcpServers": {
    "absuite": {
      "command": "npx",
      "args": ["--yes", "@absuitecore/mcp@1.1.0"],
      "env": {
        "ABSUITE_TOKEN": "${ABSUITE_TOKEN}",
        "CAPKIT_HMAC_SECRET": "${CAPKIT_HMAC_SECRET}",
        "CAPKIT_TRACE_PRIVATE_KEY": "${CAPKIT_TRACE_PRIVATE_KEY}",
        "ABSUITE_DB_PATH": "${ABSUITE_DB_PATH}",
        "CAPKIT_URL": "http://127.0.0.1:8081",
        "EDGE_RUN_URL": "http://127.0.0.1:8082",
        "QUICKBENCH_URL": "http://127.0.0.1:8083",
        "CONNECTOR_STARTER_URL": "http://127.0.0.1:8084"
      }
    }
  }
}
```

Claude Code project MCP servers are loaded from `.mcp.json`. Review and approve the server when Claude Code prompts. Do not add secret values directly to the checked-in JSON file.

**Trace storage is required for attestation.** Without `ABSUITE_DB_PATH`, the MCP server's tools still run, but they do not return a locally stored `_absuiteTrace`. The database path and signing key above belong to the MCP process. They do not automatically share the CapKit service's database or signing key.

## 4. Keep MCP approval visible in the Work Receipts contract

For a scoped session, keep the contract's MCP policy at `ask`:

```json
{
  "schemaVersion": "1.0",
  "goal": "Complete the agreed repository task, use only the approved ABSuite read-only MCP tools, and leave unrelated files unchanged.",
  "write": ["src/**", "test/**", "docs/**"],
  "shell": {
    "allow": ["npm test", "npm run typecheck", "npm run build", "git status", "git diff", "git diff --stat"],
    "otherwise": "ask"
  },
  "mcp": "ask",
  "checks": [
    {
      "id": "tests",
      "description": "Project tests pass",
      "command": "npm test"
    }
  ]
}
```

Adjust the write paths and checks to the actual repository before starting. With `mcp: "ask"`, Work Receipts asks before MCP calls. ABSuite separately enforces the token's capabilities. Do not switch the contract to `mcp: "allow"` merely to avoid prompts.

## 5. Run and verify the companion workflow

1. Start the Claude Code session after both Work Receipts and the ABSuite MCP server are enabled.
2. Ask Claude to use the read-only `absuite_list_connectors` tool. The call requires `connector:read`. With local trace storage configured, the result includes an `_absuiteTrace.id`.
3. Ask Claude to pass that ID to `absuite_verify_execution`. The call requires `execution:read` and returns the local ABSuite trace-chain verification result.
4. Finish the coding task and run `/receipt`. Work Receipts runs the declared checks and creates the session receipt.
5. Commit the exact code tree covered by the receipt, including the receipt JSON for a pull-request gate:

   ```bash
   git add -A
   git add -f .receipts/sessions/<session>/receipt.json
   git commit -m "Complete verified agent task"
   ```

6. From outside the project, clone Work Receipts once to obtain its standalone verifier. Then run the verifier from the project directory:

   ```bash
   git clone https://github.com/iamGodofall/work-receipts.git ../work-receipts-tools
   node ../work-receipts-tools/plugin/bin/cli.js verify .receipts/sessions/<session>/receipt.json --expect-key <trusted-fingerprint> --tree HEAD
   ```

   Replace the example relative path if you cloned the verifier elsewhere. The expected fingerprint must be distributed independently of the receipt.
7. Keep the Work Receipt and the ABSuite trace ID together in the review record. They are separate evidence objects and must be verified separately.

## What this demonstrates

- Work Receipts enforced the coding-session contract and checked the resulting Git tree.
- ABSuite authorised the selected MCP calls and recorded signed traces for those calls.
- A reviewer can verify the Work Receipt and ABSuite trace chain independently.

It does **not** demonstrate that ABSuite witnessed every action in the Claude Code session, that the two ledgers are cryptographically joined, or that the code is free of defects. The acceptance checks and the actual review remain necessary.

## References

- [ABSuite MCP package](https://www.npmjs.com/package/@absuitecore/mcp)
- [ABSuite CapKit package](https://www.npmjs.com/package/@absuitecore/capkit)
- [Work Receipts threat model](THREAT-MODEL.md)
- [Work Receipts benchmark](BENCHMARK.md)
