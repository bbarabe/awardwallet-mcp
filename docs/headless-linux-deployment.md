# Headless Linux deployment

This guide is for running AwardWallet MCP on a Linux host for a remote MCP client. It covers the MCP server and the HTTP bridge as separate processes: AwardWallet MCP is a stdio server, while a bridge such as Supergateway exposes that stdio process over HTTP.

For a desktop client on the same machine, prefer the normal stdio setup in the README. Do not add an HTTP bridge unless a remote client needs one.

## Security model

- Keep the bridge bound to 127.0.0.1 unless you have a specific, reviewed network design.
- Put the bridge behind an authenticated private network or reverse proxy. Do not expose an unauthenticated MCP endpoint to the public internet.
- Use a dedicated, unprivileged Linux account.
- Use a dedicated AwardWallet API key with only the access the integration needs.
- Set AW_READ_ONLY=true unless write operations are deliberately required. Read-only mode prevents registration of the write tools; it is not a substitute for network access controls.
- Keep API keys and bridge API keys out of command-line arguments, unit files, source control, and logs. Use protected files or the secret mechanism supported by your service manager and bridge.
- Do not expose the secure-input page publicly. If remote setup is required, follow the secure-input guidance in the README and use an authenticated tunnel.

## Install the application

Follow the developer build instructions in the README using a supported Node.js version (20.10 or later). For a production deployment, pin the application to a reviewed release or commit rather than tracking a moving branch.

For example, install the project under a dedicated directory such as /opt/awardwallet-mcp, owned by root and readable by the service account. Install dependencies and build during deployment, not every time the service starts:

```sh
npm ci
npm run build
npm test
npm run typecheck
```

Run the test and typecheck commands from the project directory before promoting an update.

## Run the stdio server directly

An MCP client normally starts the server as a child process. The basic command is:

```sh
node /opt/awardwallet-mcp/dist/awardwallet-mcp.mjs
```

Do not run this command as a standalone long-lived system service unless another process is connected to its standard input and output using the MCP stdio protocol. An idle stdio process is not an HTTP service and does not provide an HTTP readiness endpoint.

## Expose stdio over HTTP when needed

If a remote MCP client needs HTTP transport, use a maintained bridge such as [Supergateway](https://github.com/supercorp-ai/supergateway/tree/v4.2.0). For the following example, use **Supergateway 4.2.0 or later** (4.1.0 does not have the two safety flags used here). Pin and review the bridge version. By default, Supergateway listens on all interfaces without client authentication; explicitly set `--host 127.0.0.1` and `--apiKeyFile <file>`. `--baseUrl` is not a bind address.

### Test an authenticated Streamable HTTP connection with demo data

The example was tested on Linux with AwardWallet MCP 0.2.0 (commit `2b32aac`), Node.js 24.24.0, npm 11.21.3 and Supergateway 4.2.0. It uses a stateful session so the client retains the MCP session ID between requests. `AW_MOCK_MODE=true` serves synthetic data and makes no requests to AwardWallet. No AwardWallet API credential is needed.

First build the application as above. Install the pinned bridge separately, as your unprivileged service user. Adjust the paths to your installation:

```sh
export AW_DIR=/opt/awardwallet-mcp
export GATEWAY_DIR="$HOME/.local/share/awardwallet-gateway"
npm install --prefix "$GATEWAY_DIR" --save-exact supergateway@4.2.0
```

Run the following in Bash (requires curl, openssl, jq and ss from iproute2). Use a free loopback port; this test uses 18000. It generates a temporary bridge-only key, gives curl a private header configuration file rather than passing the key on the command line, and removes the test files on exit.

```bash
set -euo pipefail
umask 077
test_dir=$(mktemp -d)
gateway_pid=
cleanup() {
  if [ -n "$gateway_pid" ]; then
    kill "$gateway_pid" 2>/dev/null || true
    wait "$gateway_pid" 2>/dev/null || true
  fi
  rm -rf "$test_dir"
}
trap cleanup EXIT
openssl rand -hex 32 > "$test_dir/bridge.key"
printf 'header = "Authorization: Bearer %s"\n' "$(cat "$test_dir/bridge.key")" > "$test_dir/curl.conf"

# Isolate the demo from your real credential environment and home directory.
env -i PATH="$PATH" HOME="$test_dir" AW_MOCK_MODE=true AW_READ_ONLY=true \
  "$GATEWAY_DIR/node_modules/.bin/supergateway" \
  --stdio "node \"$AW_DIR/dist/awardwallet-mcp.mjs\"" \
  --outputTransport streamableHttp --stateful \
  --host 127.0.0.1 --port 18000 --apiKeyFile "$test_dir/bridge.key" \
  > "$test_dir/gateway.log" 2>&1 &
gateway_pid=$!
endpoint=http://127.0.0.1:18000/mcp
common=(-sS --noproxy 127.0.0.1 --max-time 10
        -H 'Content-Type: application/json'
        -H 'Accept: application/json, text/event-stream')
init='{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"headless-doc-test","version":"1.0.0"}}}'

# Wait for the listener. Confirm it rejects an unauthenticated MCP request.
status=000
for _ in {1..40}; do
  kill -0 "$gateway_pid"
  status=$(curl "${common[@]}" -o /dev/null -w '%{http_code}' \
    -d "$init" "$endpoint" 2>/dev/null) || status=000
  [ "$status" = 401 ] && break
  sleep 0.25
done
test "$status" = 401
echo "Unauthenticated initialize: HTTP $status"
ss -ltn 'sport = :18000'   # Only 127.0.0.1:18000 should be listening.

# Initialize with the bridge key and capture the returned MCP session ID.
status=$(curl "${common[@]}" --config "$test_dir/curl.conf" \
  -D "$test_dir/init.headers" -o "$test_dir/init.body" -w '%{http_code}' \
  -d "$init" "$endpoint")
test "$status" = 200
echo "Authenticated initialize: HTTP $status"
session_id=$(awk 'tolower($1)=="mcp-session-id:" {sub(/\r$/, "", $2); print $2}' "$test_dir/init.headers")
test -n "$session_id"
sed -n 's/^data: //p' "$test_dir/init.body" | jq -c '.result.serverInfo'

# Acknowledge initialization, then request the MCP tool list in that session.
session=(-H "Mcp-Session-Id: $session_id" -H 'MCP-Protocol-Version: 2025-03-26')
status=$(curl "${common[@]}" --config "$test_dir/curl.conf" "${session[@]}" \
  -o /dev/null -w '%{http_code}' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' "$endpoint")
test "$status" = 202
status=$(curl "${common[@]}" --config "$test_dir/curl.conf" "${session[@]}" \
  -o "$test_dir/tools.body" -w '%{http_code}' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' "$endpoint")
test "$status" = 200
echo "Authenticated tools/list: HTTP $status"
sed -n 's/^data: //p' "$test_dir/tools.body" | jq -r '.result.tools | "Tool count: \(length)", .[].name'
sed -n 's/^data: //p' "$test_dir/tools.body" | jq -e '.result.tools | any(.name=="list_loyalty_accounts")' >/dev/null

# End the session. The EXIT trap stops the temporary gateway.
curl "${common[@]}" --config "$test_dir/curl.conf" "${session[@]}" \
  -X DELETE -o /dev/null "$endpoint"
```

In the test, the listener was `127.0.0.1:18000`, initialization without authentication returned HTTP 401, authenticated initialization returned HTTP 200 and an `Mcp-Session-Id`, the initialized notification returned HTTP 202, and authenticated `tools/list` returned HTTP 200 with nine read-only tools, including `get_status`, `list_loyalty_accounts` and `get_travel_timeline`. The returned responses used server-sent events (the `data:` lines in the example), not a plain JSON body. The exact number of tools may change with future releases or configuration.

Do not use this synthetic test key or temporary directory for production. Keep the real bridge key in a restricted file readable by the service user and supply it with `--apiKeyFile`. Keep the listener on loopback, reach it through a reviewed authenticated tunnel or reverse proxy, and configure the client to send the required bearer token (or `X-API-Key`). Disable demo mode only for the live-service deployment, use `AW_READ_ONLY=true`, configure the separate AwardWallet credential as described in the README, and avoid logging request/response bodies (for Supergateway, consider `--logLevel none`). Verify an authenticated MCP initialization and tool-list request through the actual client endpoint; a generic HTTP 200 or active systemd unit is not proof of MCP readiness.

### AwardWallet outbound-IP restrictions (if configured)

Check the [AwardWallet Business API settings](https://business.awardwallet.com/profile/api). If your account restricts API access to allowed IP addresses, authorize the deployment host's stable public outbound/egress IP (including any NAT or proxy), rather than its loopback/private address or your workstation's IP. This is distinct from inbound authentication at the bridge. Confirm account-specific restrictions with AwardWallet if needed; an IP allowlist is not established here as a universal requirement. Never widen inbound exposure to fix outbound API authentication.

## systemd operational checklist

Run the bridge as a dedicated unprivileged User and Group, with an explicit WorkingDirectory, absolute executable paths and Restart=on-failure. Load the AwardWallet and bridge secrets from restricted files or systemd credentials. Set AW_READ_ONLY=true, keep diagnostic output separate from the stdio protocol and avoid logging secrets or request bodies.

Evaluate hardening (for example, NoNewPrivileges, PrivateTmp and ProtectSystem) with the chosen credential-storage mechanism and writable settings paths. Test restrictions before enabling them. Do not copy a generic unit file blindly.

## Upgrade and recovery

1. Back up the service configuration and credential files without copying secrets into a ticket or chat.
2. Review the release notes and pin the new application and bridge versions.
3. Build and run tests before switching the service to the new release.
4. Restart the bridge and verify an authenticated MCP initialization and tool-list request.
5. Check journald for startup errors, taking care not to publish secret values.
6. Keep the previous known-good release available for rollback.

## Troubleshooting

- Service is active but the client cannot connect: verify the bridge listener, bind address, firewall or tunnel, and authentication separately.
- HTTP responds but MCP initialization fails: verify the selected transport and the bridge's stdio child process. HTTP status alone is not an MCP health check.
- No accounts are returned: run the CLI status command as the same service user; confirm approved access, and check any configured outbound-IP restrictions in the Business API settings.
- Credentials work interactively but not in systemd: systemd does not inherit your interactive shell environment or desktop keyring. Configure AW_API_KEY_FILE or a supported service credential explicitly, with restrictive file permissions.
- The secure-input link cannot be opened remotely: keep its listener local and use the documented authenticated tunnel approach; do not solve this by binding the secret-entry page to all interfaces.

For help, open an issue with the operating system, Node.js version, bridge version, redacted unit settings, and relevant redacted logs. Never include API keys, bridge keys, passwords, account numbers, balances, or other personal loyalty data.
