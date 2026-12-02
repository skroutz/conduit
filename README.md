# Conduit - The MCP Server for Phabricator and Phorge
Conduit is a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) server that provides seamless integration with Phabricator and Phorge APIs, enabling advanced automation and interaction capabilities for developers and tools.

## Conduit
**Modern HTTP Client**: Built with `httpx` for HTTP/2 support and better performance

**MCP Integration**: Ready-to-use MCP tools for task management

**Type Safety**: Full type hints and runtime validation for better development experience

**Secure**: Token-based authentication with environment variable configuration

**Enhanced Features**:
- Advanced error handling with detailed error codes and suggestions
- Token optimization for efficient API responses
- Smart pagination and intelligent data limiting
- Runtime validation client for type safety
- Configurable client with caching and retry mechanisms

## Usage
### Via `uvx`
You need to install `uv` first. If it is not installed, run the following command:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
After installation, restart your shell or terminal to apply the environment variable changes.

Then run:
```bash
uvx --from git+https://github.com/mcpnow-io/conduit conduit-mcp
```

### From Source
To install from source for development or contribution:

```bash
# Clone the repository
git clone https://github.com/mcpnow-io/conduit.git
cd conduit

# Install in development mode with all dependencies
pip install -e .[dev]
```

This will install the package in editable mode with all development dependencies.

### Docker

A hardened, multi-arch image is published to GitHub Container Registry on every
release: `ghcr.io/skroutz/conduit`. It is built on Google's
[distroless](https://github.com/GoogleContainerTools/distroless) base (no shell,
no package manager), runs as a non-root user (UID 65532), and is cryptographically
**signed (cosign keyless)** with attached **SBOM** and **SLSA build provenance**
attestations.

By default the container runs the streamable **HTTP** transport on port `8000`,
where each request carries its own `X-PHABRICATOR-TOKEN` header.

```bash
docker run --rm -p 8000:8000 \
  -e PHABRICATOR_URL="https://your-phabricator-instance.com/api/" \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  ghcr.io/skroutz/conduit:latest
```

The server then listens at `http://127.0.0.1:8000/mcp`. The hardening flags
(`--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`) are
recommended for all deployments — in header-token mode the server writes nothing
to disk. (OAuth2 proxy mode is the exception; see the note in the next section.)

#### OAuth2 proxy mode

To have Conduit act as the OAuth2 authorization server (instead of header
tokens), supply the OAuth credentials via the environment. Just setting
`PHABRICATOR_OAUTH_CLIENT_ID` switches the server into OAuth mode — the default
command needs no change. Keep the secret out of your shell history and the
process table by using an `--env-file` rather than `-e` flags:

```bash
# oauth.env (never commit this file)
PHABRICATOR_URL=https://your-phabricator-instance.com/api/
PHABRICATOR_OAUTH_CLIENT_ID=<client-id>
PHABRICATOR_OAUTH_CLIENT_SECRET=<client-secret>
# Public base URL of THIS server. REQUIRED in OAuth mode — advertises the
# issuer and the <server-url>/auth/callback redirect URI you register in
# Phabricator. Not a secret, but the server exits without it.
PHABRICATOR_MCP_SERVER_URL=https://conduit.example.com
# Optional: space-separated scopes to request (default: "maniphest file").
PHABRICATOR_OAUTH_SCOPE=maniphest file differential
# Redirect FastMCP's OAuth-proxy state off the read-only root filesystem (see
# the writable-storage note below).
FASTMCP_HOME=/tmp/fastmcp
```

```bash
docker run --rm -p 8000:8000 --env-file oauth.env \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  --tmpfs /tmp \
  ghcr.io/skroutz/conduit:latest
```

> **Writable storage (OAuth mode only):** unlike header-token mode, the OAuth2
> proxy persists dynamic client registrations to disk under `FASTMCP_HOME`
> (default `~/.local/share/fastmcp`, which is read-only here). Mount a writable
> `--tmpfs /tmp` and set `FASTMCP_HOME=/tmp/fastmcp` so this state lives in
> tmpfs — it is ephemeral and need not survive a restart. Without this the
> server crashes on startup with a read-only-filesystem error.

> **Note:** with `--env-file` the secret is not exposed on the process table,
> but it *is* readable via `docker inspect` (the container's `Env`). Restrict
> access to the Docker socket accordingly. For env-free secret delivery, mount
> the secret through your orchestrator (Kubernetes/Swarm `secrets`, Vault).

> **Corporate TLS / custom CA:** the server makes outbound HTTPS calls to your
> Phabricator instance (OAuth token exchange and token verification). If those
> are behind a TLS-intercepting proxy with a private CA, mount your CA bundle
> and point `SSL_CERT_FILE` at it (httpx honours that standard variable) — for
> example, add to the `docker run` above:
>
> ```bash
>   -v /path/to/corporate-ca.pem:/etc/ssl/certs/corporate-ca.pem:ro \
>   -e SSL_CERT_FILE=/etc/ssl/certs/corporate-ca.pem \
> ```
>
> Prefer this over disabling verification. (`PHABRICATOR_DISABLE_CERT_VERIFY=1`
> exists as a last resort but is insecure and not recommended.)

#### Verifying the image (optional, recommended)

```bash
# Verify the cosign signature (keyless / GitHub OIDC)
cosign verify ghcr.io/skroutz/conduit:latest \
  --certificate-identity-regexp "https://github.com/skroutz/conduit/.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"

# Inspect the SBOM and provenance attestations
docker buildx imagetools inspect ghcr.io/skroutz/conduit:latest
```

#### Docker Compose

A hardened [`docker-compose.yml`](docker-compose.yml) is included (it wires
`env_file: .env`, so both modes above work unchanged). Create a `.env` file with
at least `PHABRICATOR_URL=...` (plus the OAuth variables above if using OAuth
mode), then:

```bash
docker compose up
```

#### stdio transport (single-user / embedding in an MCP client)

Override the default command to use the stdio transport:

```bash
docker run --rm -i \
  -e PHABRICATOR_URL="https://your-phabricator-instance.com/api/" \
  -e PHABRICATOR_TOKEN="your-32-character-token-here" \
  ghcr.io/skroutz/conduit:latest --transport stdio
```

#### Building locally

```bash
docker build -t conduit-mcp:local .
```

### As an HTTP Server

Conduit can run as an HTTP server for multi-user scenarios, allowing multiple
clients to connect simultaneously, each using their own identity. Select the
transport with `--transport`:

| Transport | Flag | Notes |
|---|---|---|
| stdio | `--transport stdio` (default) | Local, single user. |
| **Streamable HTTP** | `--transport http` | Modern MCP HTTP transport. Recommended. |
| SSE | `--transport sse` | **Deprecated.** Kept for backward compatibility. |

For backward compatibility, passing `--host`/`--port` without `--transport`
still selects the deprecated SSE transport.

#### Streamable HTTP with header authentication

```bash
conduit-mcp --transport http --host 127.0.0.1 --port 8000
```

The server listens at `http://<host>:<port>/mcp` and runs in **stateless** mode
by default (toggle with `--no-stateless`). Each request supplies its own token
via an HTTP header:

```
X-PHABRICATOR-TOKEN: your-32-character-token-here
```

#### Streamable HTTP with OAuth2 (MCP-spec)

In this mode Conduit acts as an OAuth2 Authorization Server to the MCP client
(the way public MCP servers like GitHub's work): the client points at the server
URL, the user is redirected in a browser to authenticate against Phabricator, a
token is issued, and it authenticates every subsequent request. Conduit proxies
the flow upstream to Phabricator's OAuth server.

Register an OAuth2 application in Phabricator with the **Redirect URI** set to
`<server-url>/auth/callback` (e.g. `http://localhost:8000/auth/callback`), then:

```bash
conduit-mcp --transport http --host 127.0.0.1 --port 8000 \
  --url https://your-phabricator-instance.com/api/ \
  --server-url http://localhost:8000 \
  --client-id <client-id> \
  --client-secret <client-secret> \
  --scope "maniphest file"
```

`--server-url` (or `PHABRICATOR_MCP_SERVER_URL`) is the public base URL of *this*
MCP server, used to advertise the issuer and redirect URI. The client ID/secret
may also be supplied via `PHABRICATOR_OAUTH_CLIENT_ID` / `PHABRICATOR_OAUTH_CLIENT_SECRET`.

#### Deploying behind a reverse proxy on a subpath

If you front Conduit with a reverse proxy and serve it from a **subpath** rather
than a dedicated host — e.g. `https://phabricator.example.com/ai/` — set
`--server-url`/`PHABRICATOR_MCP_SERVER_URL` to that full subpath URL
(`https://phabricator.example.com/ai`). The MCP endpoint is then at
`https://phabricator.example.com/ai/mcp`.

There is one routing subtlety that is easy to miss. The OAuth2 discovery
documents that MCP clients fetch (per RFC 9728 / RFC 8414) live at the **domain
root**, *not* under your subpath — the client derives them by inserting the
`.well-known/...` segment after the host and appending the resource/issuer path.
So in addition to forwarding `^/ai/` to the container, your proxy **must also
route these root-level paths** to it:

| Client requests (domain root) | Proxy to container path |
|---|---|
| `/.well-known/oauth-protected-resource/ai/mcp` | `/ai/.well-known/oauth-protected-resource/ai/mcp` |
| `/.well-known/oauth-authorization-server/ai` | `/ai/.well-known/oauth-authorization-server` |

Example nginx rules (alongside your existing `location /ai/` block):

```nginx
location = /.well-known/oauth-protected-resource/ai/mcp {
    proxy_pass http://conduit-upstream/ai/.well-known/oauth-protected-resource/ai/mcp;
}
location = /.well-known/oauth-authorization-server/ai {
    proxy_pass http://conduit-upstream/ai/.well-known/oauth-authorization-server;
}
```

If these root paths are *not* routed to Conduit, the client's discovery requests
fall through to the host application instead, typically returning an HTML login
or redirect page. The symptom is an MCP client that fails to connect with a JSON
parse error such as `Invalid registration response: ... Invalid JSON: expected
value at line 1 column 1` (the client received HTML where it expected the OAuth
metadata or registration JSON).

## Passphrase support

The MCP exposes three deliberately narrow Passphrase tools:

- `pha_passphrase_get` returns entry metadata only. It always calls
  `passphrase.query` with `needSecrets=false` and strips every response field
  except an explicit metadata allowlist.
- `pha_passphrase_edit_policies` can submit only `view` and `edit` policy
  transactions. It has no credential-material input.
- `pha_passphrase_get_access_log` returns only explicitly typed
  `passphrase:lookedAtSecret` transactions and marks the result incomplete if
  the upstream server hides transaction types.

OAuth deployments must request the Passphrase scope explicitly and reauthorize
existing sessions after adding it:

```bash
PHABRICATOR_OAUTH_SCOPE="maniphest file passphrase"
```

Stock Phorge only provides `passphrase.query`. Policy edits require a compatible
metadata-only `passphrase.edit` Conduit method, and complete audit results require
`transaction.search` to expose the `passphrase:lookedAtSecret` type. The MCP
fails closed when those server-side capabilities are absent; it never requests
plaintext or guesses that an opaque transaction was a secret access.

## User directory support

`pha_user_search` calls `user.search`, which lives in the People application.

OAuth deployments must request the People scope explicitly and reauthorize
existing sessions after adding it:

```bash
PHABRICATOR_OAUTH_SCOPE="maniphest file people"
```

Re-authenticating on its own is not enough. Consent covers only the scopes the
client requests, so a deployment whose `PHABRICATOR_OAUTH_SCOPE` omits `people`
keeps returning `You do not have authorization to call this method` however many
times the session is cleared.

The scope must also exist server-side: stock Phabricator maps no scope to
`PhabricatorPeopleApplication`, so `user.*` is unreachable from an OAuth token
until the instance defines one. API-token deployments are unaffected.

## Task relationships

`pha_task_update_relationships` requires an explicit `operation` for both
`relationship_type="subtask"` and `relationship_type="parent"`:

| Operation | Effect |
|---|---|
| `add` | Links the supplied tasks and preserves existing relationships. |
| `remove` | Unlinks only the supplied tasks and preserves other relationships. |
| `set` | **Replaces the entire list. Any existing relationship omitted from `target_ids` is removed.** |

To add one subtask without losing existing subtasks:

```json
{
  "task_id": "PHID-TASK-<parent-task>",
  "relationship_type": "subtask",
  "target_ids": "PHID-TASK-<new-subtask>",
  "operation": "add"
}
```

Use task PHIDs, not numeric IDs. `target_ids` is a non-empty, comma-separated
string; empty lists are rejected for every operation, including `set`.
Add/remove use native `maniphest.edit` transactions, without reading and
rewriting the full relationship list.

**Migration:** previous versions implicitly replaced relationships. Calls must
now include `operation`; an old call without it is rejected without a write.
After deploying the updated Conduit server, refresh Portal's upstream tool
catalog and reconnect clients as needed so they discover the required argument
and replacement warning. Update saved prompts and scripts to use `add` for
additions and reserve `set` for intentional full-list replacement.

Phabricator/Phorge already supports `subtasks.add/remove/set` and
`parents.add/remove/set` through `maniphest.edit`. This change requires no
Phabricator patch, database migration, or additional OAuth scope: it uses the
same Maniphest endpoint, scope, and task permissions as before.

## File uploads

`pha_file_download` returns a file as base64. Uploading cannot mirror that: an
HTTP deployment has no access to the caller's disk, and a model cannot emit a
real file as a tool argument (a 350 KB image is about 470,000 base64
characters). Uploads therefore take two steps:

1. `pha_file_prepare_upload(name, view_policy=None)` returns an upload URL, a
   single-use token and a ready-made `curl` command.
2. The caller sends the raw file bytes (`POST` or `PUT`) with that command:

   ```bash
   curl -sS -H 'X-Conduit-Upload-Token: <token>' \
     --data-binary @screenshot.png https://conduit.example.com/files/upload
   ```

The response carries the file id and the remarkup that embeds the file in a
task description or comment:

```json
{
  "success": true,
  "file": {
    "id": "F123",
    "phid": "PHID-FILE-abcdefghijklmnopqrst",
    "name": "screenshot.png",
    "size": 348211,
    "uri": "https://phabricator.example.com/F123",
    "view_policy": "no-one"
  },
  "remarkup": "{F123}"
}
```

The file is stored with `file.upload` using the credential of the user who
called `pha_file_prepare_upload`, so it is owned by that user. OAuth
deployments need the `file` scope.

### Who can see an uploaded file

Files are created with view policy `no-one`: only the author can open the
file, instead of every logged-in user as the server-wide `files.default.view`
usually allows. Anyone who can see an object a file is *attached* to can also
see the file, and what embedding `{F123}` does depends on the server:

| Server | Embedding `{F123}` through Conduit | Who sees the file |
|---|---|---|
| phabricator.skroutz.gr (tested on 02/12/2026) | Attaches the file to the task, when the embed is in a comment or in a description edit (`maniphest.edit`). It does not attach, when the embed is in the description of a new task (`pha_task_create`, which calls `maniphest.createtask`). | The task's readers |
| Phabricator before May 2022 | Attaches the file to the task | The task's readers |
| Phabricator since May 2022, Phorge (not tested) | Records a reference only | The author, until the author chooses **Attach** under **Referenced Files** on the task page |

So an agent uploads the file, then embeds `{F123}` with `pha_task_add_comment`
or with the `description` of `pha_task_update`. To embed a file in a new task,
create the task first and add the file after. The task's readers then see the
file and nobody else does.

The optional `view_policy` argument of `pha_file_prepare_upload` sets the view
policy of one file: `users` (all logged-in users) or `no-one` (only the author).
Without it the server default applies. Every other value, `public` and project
or custom-policy PHIDs included, is refused. The response shows the policy that
the file will get.

Where the embed only records a reference, there is no Conduit call that
attaches a file. The choice is then between the manual step and a wider policy
for every upload, set with `PHABRICATOR_MCP_UPLOAD_VIEW_POLICY`: `users` for
all logged-in users, or a project PHID for its members. A wider policy shows
the file to people who cannot see the task it is embedded in.

The tool is only registered on the HTTP transports (`http`, `sse`) and only
when the server knows its public URL:

| Variable | Description |
|---|---|
| `PHABRICATOR_MCP_SERVER_URL` (or `--server-url`) | Public base URL of this server. Uploads go to `<server-url>/files/upload`. Without it the tool is not offered. |
| `PHABRICATOR_MCP_MAX_UPLOAD_MB` | Largest accepted file in MiB (default: `16`). |
| `PHABRICATOR_MCP_UPLOAD_VIEW_POLICY` | View policy every uploaded file is created with (default: `no-one`). See [Who can see an uploaded file](#who-can-see-an-uploaded-file). |

How the endpoint is protected:

- `/files/upload` sits outside the MCP authentication, so the upload token is
  its only credential. The token is 256 bits of randomness, expires after 10
  minutes and is consumed by the first upload it starts, successful or not.
- The token travels in a header, never in the URL, to keep it out of access
  logs.
- Unknown, expired and used tokens get the same `404`, before any of the body
  is read.
- A body over the limit is rejected with `413` while it streams in. Nothing is
  written to disk.
- A user can hold at most 10 prepared uploads at a time.
- Redeeming a token starts an active upload. A user can have 2 at once and the
  server 8; the next one gets `429` and keeps its token for a retry. The
  slot is held until Phabricator has answered. A body that takes longer than 5
  minutes gets `408`.

Deployment notes:

- Pending uploads live in the memory of the server process. Run a single
  worker and a single replica, or a token may reach a process that never
  issued it. A restart drops the pending uploads.
- A reverse proxy in front of Conduit must allow the body size. nginx defaults
  to `client_max_body_size 1m`; raise it for the upload path. Under a subpath
  the endpoint is covered by the same forward as `/mcp`.
- The file reaches Phabricator in one `file.upload` request, which base64 and
  form encoding inflate to about 1.42 times the file size. That request has to
  fit the `post_max_size` of PHP on the Phabricator host, so raise
  `PHABRICATOR_MCP_MAX_UPLOAD_MB` only when the host has the headroom.
- While an upload is forwarded the server holds roughly six times the file
  size in memory (the body, its base64 form and the encoded request), and at
  most 8 uploads run at once, so size the container for 8 times six times the
  limit you configure.

## Configuration

### Authentication — OAuth2 (Recommended for shared deployments)

OAuth2 lets users authenticate through their browser without manually managing API tokens. This is the recommended approach when deploying Conduit for a team, as it removes the need for users to provision or rotate Conduit API keys.

#### Prerequisites

An administrator must register an OAuth2 application in Phabricator once:

1. Go to **Settings → OAuth Server Applications → Create Application**
2. Set the **Redirect URI** to `http://localhost:<port>` where `<port>` is a fixed port your users will have free on their machine (e.g. `http://localhost:8889`)
3. Note the **Client ID** and **Client Secret** from the application settings

#### Usage

```bash
uvx --from git+https://github.com/your-org/conduit conduit-mcp \
  --url https://your-phabricator-instance.com/api/ \
  --client-id <client-id> \
  --client-secret <client-secret> \
  --oauth-redirect-port 8889 \
  --scope "maniphest file"
```

`--scope` is optional and defaults to `maniphest file` (the `file` scope is required to download task attachments). Add further space-separated scopes if your usage requires access to other Phabricator APIs (e.g. `differential`, `diffusion`).

On first run, a browser window opens for the user to log in. The resulting token is cached in `~/.conduit/oauth_tokens.json` (readable only by the current user) and reused on subsequent runs — no further browser prompts until the token expires.

To log out and force re-authentication:

```bash
conduit-mcp --url https://your-phabricator-instance.com/api/ \
  --client-id <client-id> \
  --logout
```

#### OAuth2 environment variables

| Variable | Description |
|---|---|
| `PHABRICATOR_URL` | Phabricator instance URL |
| `PHABRICATOR_OAUTH_CLIENT_ID` | OAuth2 Application Client ID |
| `PHABRICATOR_OAUTH_CLIENT_SECRET` | OAuth2 Application Client Secret |
| `PHABRICATOR_OAUTH_SCOPE` | Space-separated scopes to request (default: `maniphest file`) |

Prefer environment variables over CLI arguments for the client secret to avoid it appearing in process listings:

```bash
export PHABRICATOR_URL="https://your-phabricator-instance.com/api/"
export PHABRICATOR_OAUTH_CLIENT_ID="your-client-id"
export PHABRICATOR_OAUTH_CLIENT_SECRET="your-client-secret"
conduit-mcp --oauth-redirect-port 8889
```

---

### Authentication — Conduit API Token

Before running the server, you need to set up the following environment variables:

### Environment Variables
```bash
export PHABRICATOR_TOKEN=your-api-token-here
export PHABRICATOR_URL="https://your-phabricator-instance.com/api/"

export PHABRICATOR_PROXY="socks5://127.0.0.1:1080"  # Optional, if your network is behind a firewall
export PHABRICATOR_DISABLE_CERT_VERIFY=1  # Optional, if your network is under HTTPS filter (WARNING: Disabling certificate verification can expose you to security risks. Only set this if you trust your network environment.)
```
Do note that in HTTPS/SSE mode, `PHABRICATOR_TOKEN` is NOT needed.

### Getting Your API Token
1. Log into your Phabricator instance
2. Go to Settings > API Tokens
3. Generate a new token
4. Copy the 32-character token and use it as `PHABRICATOR_TOKEN`

## Contributing
There are many ways in which you can participate in this project, for example:
* Submit [bugs and feature requests](https://github.com/mcpnow-io/conduit/issues), and help us verify as they are checked in
* Review [source code changes](https://github.com/mcpnow-io/conduit/pulls)
* Review the [wiki](https://github.com/mcpnow-io/conduit/wiki) and make pull requests for anything from typos to additional and new content

If you are interested in fixing issues and contributing directly to the code base, please see the document [How to Contribute](https://github.com/mcpnow-io/conduit/wiki/How-to-Contribute)：
* [First-Time Setup](https://github.com/mcpnow-io/conduit/wiki/How-to-Contribute#first-time-setup)
* [Submitting a Pull Request](https://github.com/mcpnow-io/conduit/wiki/How-to-Contribute#submitting-a-pull-request)
* [Running Unittests](https://github.com/mcpnow-io/conduit/wiki/How-to-Contribute#running-unittests)

## License
Copyright (c) 2025 mpcnow.io. all rights reserved.

Licensed under the [MIT](LICENSE) license.
