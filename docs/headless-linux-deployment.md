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

If a remote MCP client needs HTTP transport, use a maintained bridge such as Supergateway. Install and pin the bridge version according to its own documentation, then configure it to launch the AwardWallet MCP stdio command and provide Streamable HTTP transport.

The exact bridge flags depend on the pinned bridge version. At minimum, verify all of the following before deployment:

1. The bridge launches the expected Node.js executable and built MCP entry point.
2. The HTTP listener binds to 127.0.0.1 when it is intended to be reached only through a local reverse proxy or private tunnel.
3. HTTP clients must authenticate. Use the bridge's supported API-key or authentication-file option; do not put the key in a public URL.
4. The transport mode selected by the bridge matches the remote MCP client's supported transport.
5. A remote client can complete an authenticated MCP initialization and tool-list request.

Do not assume that a running systemd process means MCP is ready. Verify readiness with an authenticated MCP request through the actual HTTP endpoint. A generic TCP check or HTTP 200 response alone may not prove the MCP protocol is usable.

## systemd operational checklist

A systemd unit for the bridge should generally:

- use a dedicated User and Group;
- set an explicit WorkingDirectory;
- use absolute paths for Node.js, the bridge executable, and the built server;
- load secrets from a root-owned file with restrictive permissions or a systemd credential;
- set AW_READ_ONLY=true unless writes are explicitly needed;
- use Restart=on-failure with a modest RestartSec;
- send diagnostics to stderr/journald and preserve stdout for the MCP protocol;
- avoid logging environment variables, credentials, request bodies, or authorization headers.

Example hardening settings to evaluate (test them with the chosen bridge and credential-storage approach before enabling them):

```ini
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
LockPersonality=true
```

Do not copy a unit file blindly: the correct writable paths, home-directory access, credential mechanism, and network restrictions depend on where the application stores its settings and how the bridge is configured.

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
- No accounts are returned: run the CLI status command as the same service user and confirm the AwardWallet Business account has approved access to the intended loyalty accounts.
- Credentials work interactively but not in systemd: systemd does not inherit your interactive shell environment or desktop keyring. Configure AW_API_KEY_FILE or a supported service credential explicitly, with restrictive file permissions.
- The secure-input link cannot be opened remotely: keep its listener local and use the documented authenticated tunnel approach; do not solve this by binding the secret-entry page to all interfaces.

For help, open an issue with the operating system, Node.js version, bridge version, redacted unit settings, and relevant redacted logs. Never include API keys, bridge keys, passwords, account numbers, balances, or other personal loyalty data.
