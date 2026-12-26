<p align="center">
  <img src="docs/logo.svg" alt="aiproxy" width="420">
</p>

# aiproxy

[![CI](https://github.com/al-maisan/aiproxy/actions/workflows/ci.yml/badge.svg)](https://github.com/al-maisan/aiproxy/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/al-maisan/aiproxy.svg)](https://pkg.go.dev/github.com/al-maisan/aiproxy)
[![Release](https://img.shields.io/github/v/release/al-maisan/aiproxy)](https://github.com/al-maisan/aiproxy/releases/latest)
[![Go version](https://img.shields.io/github/go-mod/go-version/al-maisan/aiproxy)](go.mod)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**Use your LLM subscription first; spill over to a pay-as-you-go provider when
its quota runs out.** `aiproxy` is a small OpenAI-compatible reverse proxy for
people who run coding agents or other LLM clients against two providers.

Subscriptions such as [OpenCode Go](https://opencode.ai/docs/go/) include a
generous monthly allowance per model, but they reset and can be exhausted.
Pay-as-you-go providers such as OpenRouter are always available. `aiproxy` lets
a client point at one endpoint and get *"use the subscription first, spill to
OpenRouter on quota"* — without changing the client.

- One binary (the release binaries are static), one TOML file, one dependency
  (a TOML parser).
- Streams responses, so SSE and long completions pass through unchanged.
- Loopback-only by default; upstream API keys never appear in logs.
- Built-in `/stats` (JSON) and `/metrics` (Prometheus) show who served what.

## Contents

- [Demo](#demo)
- [How it works](#how-it-works)
- [Install](#install)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Statistics](#statistics)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Demo

A real session. Both upstreams are local test servers (no real provider, no
real key); the primary is set up to answer once and then report `429`.

`demo.toml`:

```toml
listen = "127.0.0.1:8787"

[upstreams.primary]
name     = "subscription"
chat_url = "http://127.0.0.1:9001/v1/chat/completions"
api_key  = "env:PRIMARY_API_KEY"

[upstreams.fallback]
name       = "pay-as-you-go"
chat_url   = "http://127.0.0.1:9002/v1/chat/completions"
models_url = "http://127.0.0.1:9002/v1/models"
api_key    = "env:FALLBACK_API_KEY"

[[routes]]
requested = "vendor/big-model"
primary   = "big-model"
```

The same request twice, then a model that has no route:

```console
$ PRIMARY_API_KEY=demo-key FALLBACK_API_KEY=demo-key aiproxy -config demo.toml &
$ BODY='{"model":"vendor/big-model","provider":{"sort":"price"},"messages":[{"role":"user","content":"hi"}]}'
$ curl -s http://127.0.0.1:8787/v1/chat/completions -d "$BODY"
{"choices":[{"message":{"content":"hello from subscription","role":"assistant"}}],"model":"big-model"}
$ curl -s http://127.0.0.1:8787/v1/chat/completions -d "$BODY"
{"choices":[{"message":{"content":"hello from pay-as-you-go","role":"assistant"}}],"model":"vendor/big-model"}
$ curl -s http://127.0.0.1:8787/v1/chat/completions -d '{"model":"other/model","messages":[{"role":"user","content":"hi"}]}'
{"choices":[{"message":{"content":"hello from pay-as-you-go","role":"assistant"}}],"model":"other/model"}
```

The client did nothing special. The proxy log says what happened to the second
request (the `matched=` field is on `main` only, after v0.3.0; v0.3.0 logs the
same two lines without it):

```text
time=2026-12-26T14:36:11.055Z level=WARN msg="primary quota reached; falling back" request_id=21d1e3b8f87a6dd6fc1b14402e7ae790 model=vendor/big-model upstream=subscription status=429 fallback=pay-as-you-go matched="status=429"
time=2026-12-26T14:36:11.056Z level=INFO msg="served by fallback" request_id=21d1e3b8f87a6dd6fc1b14402e7ae790 model=vendor/big-model upstream=pay-as-you-go status=200 reason=quota
```

And the counters:

```console
$ curl -s http://127.0.0.1:8787/metrics | grep '^aiproxy_requests_total'
aiproxy_requests_total{upstream="fallback",outcome="success",reason="quota",status="200"} 1
aiproxy_requests_total{upstream="fallback",outcome="success",reason="unrouted",status="200"} 1
aiproxy_requests_total{upstream="primary",outcome="success",reason="",status="200"} 1
```

The test servers logged what they received: the primary got model `big-model`
without the `provider` field and with its own key; the fallback got the
original body (`vendor/big-model`, `provider` included) with the fallback key.

## How it works

```mermaid
flowchart TD
    C([client]) -->|POST /v1/chat/completions| R{route for<br>this model?}
    R -- no --> F[fallback]
    R -- yes --> P[primary]
    P -- 2xx --> S([stream the answer to the client])
    P -- quota status or pattern --> F
    P -- "cannot be reached<br>(if fallback_on_connection_error)" --> F
    P -- any other error --> E([pass the error to the client])
    F --> S
```

- For a **routed** model the request is sent to the primary. The model id is
  replaced by the route's `primary` id. Fields understood only by the fallback
  (for example OpenRouter's `provider` routing options) are stripped first.
- If the primary reports **quota exhaustion** (configurable status codes and body
  patterns) or is unreachable, the **original** request is forwarded verbatim to
  the fallback, preserving client routing options. If the route sets `fallback`,
  only the model id is replaced.
- "Unreachable" means the connection failed or no answer started within
  `upstream_header_timeout`. It leads to the fallback only while
  `fallback_on_connection_error` is `true` (the default); otherwise the client
  gets a `502`.
- If the primary's API key cannot be found, the client gets a `502`. There is
  **no** fallback, so a broken primary key cannot silently bill every request
  to the fallback.
- Any other primary error (for example a `400` or `500` that matches no quota
  rule) is returned to the client. It does not trigger a fallback.
- **Unrouted** models go straight to the fallback.
- Whatever the fallback answers, including errors, is returned to the client.
- Responses are streamed, so SSE and long completions pass through unchanged.
- Nothing is remembered between requests: every routed request tries the
  primary first. So the primary is used again as soon as its quota resets.
- Each upstream gets its own API key from the config. The client's
  `Authorization` header is never sent upstream.

## Install

With Go 1.23 or newer:

```sh
go install github.com/al-maisan/aiproxy/cmd/aiproxy@latest
```

Prebuilt binaries for Linux, macOS and Windows (`amd64` and `arm64`) are
published on the [releases page](https://github.com/al-maisan/aiproxy/releases),
together with a `checksums.txt`.

From source:

```sh
git clone https://github.com/al-maisan/aiproxy
cd aiproxy
make build    # writes bin/aiproxy
```

A [`Dockerfile`](Dockerfile) is in the repo (`docker build -t aiproxy .`). No
image is published. The image runs as a non-root user and contains no config
file: provide one at `/etc/aiproxy/config.toml` or pass `-config`.
The default `listen` address is loopback, which cannot be reached from outside a
container; set `listen` and `client_token` in that config.

`aiproxy -version` prints the version. Release binaries and `make build` carry
the real version. A `go install` build prints
`aiproxy dev (commit none, built unknown)` and is dynamically linked on Linux;
use `CGO_ENABLED=0 go install …` for a static one.

## Quick start

```sh
aiproxy -init                 # write the default config to ~/.config/aiproxy/config.toml
$EDITOR ~/.config/aiproxy/config.toml
aiproxy                       # listen on 127.0.0.1:8787
```

The default config uses OpenCode Go as primary and OpenRouter as fallback, and
reads both API keys from the OpenCode auth file
(`~/.local/share/opencode/auth.json`). In the editor, set the `[[routes]]` to
the models you use.

Not using OpenCode? In the config, **replace** the two `[upstreams.*]` tables
and the example `[[routes]]` with the following (do not append it: TOML rejects
a table that is defined twice). The keys are then read from environment
variables:

```toml
[upstreams.primary]
name     = "subscription"
chat_url = "https://primary.example.org/v1/chat/completions"
api_key  = "env:PRIMARY_API_KEY"

[upstreams.fallback]
name       = "pay-as-you-go"
chat_url   = "https://fallback.example.org/v1/chat/completions"
models_url = "https://fallback.example.org/v1/models"
api_key    = "env:FALLBACK_API_KEY"

[[routes]]
requested = "vendor/big-model"   # what the client asks for
primary   = "big-model"          # what the primary calls it
```

Export both variables before starting `aiproxy`:

```sh
export PRIMARY_API_KEY=...    # your primary provider's key
export FALLBACK_API_KEY=...   # your fallback provider's key
aiproxy
```

Check that it is up and that both keys can be found:

```console
$ curl -s http://127.0.0.1:8787/healthz
ok
$ curl -s http://127.0.0.1:8787/readyz
{"checks":[{"upstream":"subscription","ok":true},{"upstream":"pay-as-you-go","ok":true}],"ready":true}
```

Then point your client at `http://127.0.0.1:8787/v1`. For OpenCode you only need to
change the OpenRouter provider's base URL — every model option keeps working:

```jsonc
{
  "provider": {
    "openrouter": {
      "options": { "baseURL": "http://127.0.0.1:8787/v1" }
    }
  }
}
```

## Usage

### Flags

| Flag            | Purpose                                                        |
| --------------- | -------------------------------------------------------------- |
| `-init`         | Write the default config (to `-config`, else the user location) and exit |
| `-print-config` | Print the default config to stdout and exit                    |
| `-force`        | Overwrite an existing file when using `-init`                  |
| `-config PATH`  | Explicit config file                                           |
| `-listen ADDR`  | Override the listen address (`host:port`)                      |
| `-version`      | Print version and exit                                         |

`-init` refuses to overwrite an existing file unless `-force` is given. A new
file is created with mode `0600`. `-force` keeps the mode of the file it
overwrites (a `0644` file stays `0644`, see
[#18](https://github.com/al-maisan/aiproxy/issues/18)), so run
`chmod 600 <config>` after `-init -force` if the file may hold a key or token.

On `SIGINT` or `SIGTERM` running requests get `shutdown_timeout` to finish.
The process exits with `0` if they finish in time, else with `1`
(`shutdown: context deadline exceeded`). It also exits with `1` on any error,
such as a bad flag or an invalid config, and for `-h`. Logs go to stderr.

### Where the config is read from

The first one that applies wins:

1. `-config PATH`
2. the `AIPROXY_CONFIG` environment variable
3. `$XDG_CONFIG_HOME/aiproxy/config.toml` (if `XDG_CONFIG_HOME` is set)
4. `~/.config/aiproxy/config.toml`
5. `/etc/aiproxy/config.toml`

The working directory is never searched. A path given by 1 or 2 must exist;
there is no silent fallback to the other locations.

### Endpoints

| Endpoint                                              | What it does                                           | Needs `client_token` (if set) |
| ----------------------------------------------------- | ------------------------------------------------------ | ----------------------------- |
| `POST /v1/chat/completions`, `POST /chat/completions` | Proxied chat request (primary first, then fallback)    | yes |
| `GET /v1/models`, `GET /models`                       | Model list of the **fallback** (`models_url`)          | yes |
| `GET /healthz`                                        | Liveness: always `200 ok`                              | no  |
| `GET /readyz`                                         | Readiness: `200` if both API keys can be resolved, else `503`. Makes no upstream call | yes |
| `GET /stats`                                          | Statistics as JSON                                     | yes |
| `GET /metrics`                                        | Statistics in Prometheus text format                   | yes |

Every response from the endpoints above, except `/healthz`, carries an
`X-Request-ID` header. The same id is in the log lines of that request. (The
router's own `404` and `405` answers have none, see the next section.) A client may send its own `X-Request-ID`
(up to 128 characters from `A-Z a-z 0-9 - _ . :`); anything else is replaced by
a generated id.

### Errors made by the proxy

Errors from an upstream are passed through. Errors made by `aiproxy` itself, on
the endpoints above, look like this:

```json
{"error":{"message":"missing model","type":"aiproxy_error"}}
```

| Status | Message                                                             | Meaning |
| ------ | ------------------------------------------------------------------- | ------- |
| `400`  | `invalid JSON request body`, `unexpected data after JSON request body`, `missing model` | The request body is not one JSON object with a `model` string |
| `400`  | `failed to read request body`                                       | Reading the body from the client failed (for example the upload broke off) |
| `401`  | `unauthorized`                                                      | `client_token` is set and the bearer token is missing or wrong |
| `404`  | `models endpoint not configured`                                    | The fallback has an empty `models_url` |
| `408`  | `request body read timed out`                                       | The body did not arrive within `body_read_timeout` |
| `413`  | `request body too large`                                            | The body is larger than `max_body_bytes` |
| `500`  | `failed to encode request`, `failed to build models request`        | Internal error while building the upstream request |
| `502`  | `primary upstream api key unavailable`, `fallback upstream api key unavailable` | A key source could not be resolved. The log says why |
| `502`  | `no API key for models upstream`                                    | The fallback's key source could not be resolved. Nothing is logged for this one; `/readyz` and its log line show the state |
| `502`  | `primary upstream request failed`                                   | The primary is unreachable and `fallback_on_connection_error` is `false` |
| `502`  | `fallback upstream request failed`, `models upstream request failed` | The fallback is unreachable. The log has the reason for the chat request; nothing is logged for the models request |

Two answers do not have this shape. They come from Go's HTTP router, as plain
text and without `X-Request-ID`: `404 page not found` for an unknown path (and
for `/stats` and `/metrics` when `[stats].disabled = true`), and
`405 Method Not Allowed` for a wrong method.

## Configuration

The config is one TOML file. Every key is optional: a missing key keeps its
default, and an empty file is valid. Unknown keys are rejected at start. The
full annotated default is always available via `aiproxy -print-config`.

### Top-level keys

These must come before the first `[table]` in the file.

| Key            | Default          | Description                                                        |
| -------------- | ---------------- | ------------------------------------------------------------------ |
| `listen`       | `127.0.0.1:8787` | `host:port` to bind                                                |
| `client_token` | not set          | When set, require `Authorization: Bearer <token>` on all endpoints except `/healthz`. A blank value is rejected |
| `strip_fields` | `["provider", "route", "transforms", "models", "plugins", "session_id", "usage"]` | Top-level body fields removed before calling the primary |

### `[log]`

| Key      | Default | Description                         |
| -------- | ------- | ----------------------------------- |
| `level`  | `info`  | `debug`, `info`, `warn` or `error`  |
| `format` | `text`  | `text` or `json`                    |

### `[server]`

Durations are strings such as `"15s"` or `"2m"`.

| Key                            | Default    | Description |
| ------------------------------ | ---------- | ----------- |
| `read_header_timeout`          | `15s`      | Time a client has to send the request headers |
| `body_read_timeout`            | `60s`      | Time a client has to send the request body |
| `upstream_header_timeout`      | `180s`     | Time an upstream has to start answering |
| `dial_timeout`                 | `10s`      | Time to open a connection to an upstream |
| `idle_conn_timeout`            | `90s`      | How long an idle upstream connection is kept |
| `shutdown_timeout`             | `15s`      | Time running requests get to finish on shutdown |
| `max_body_bytes`               | `67108864` | Largest accepted request body (64 MiB) |
| `fallback_on_connection_error` | `true`     | Use the fallback when the primary cannot be reached or does not answer in time |

All of these except `idle_conn_timeout` and `fallback_on_connection_error` must
be greater than zero.

### `[upstreams.primary]` and `[upstreams.fallback]`

| Key          | Default (primary)                                  | Default (fallback)                               | Description |
| ------------ | -------------------------------------------------- | ------------------------------------------------ | ----------- |
| `name`       | `opencode-go`                                      | `openrouter`                                     | Name used in logs and `/readyz` |
| `chat_url`   | `https://opencode.ai/zen/go/v1/chat/completions`   | `https://openrouter.ai/api/v1/chat/completions`  | Full URL of the chat completions endpoint (`http` or `https`) |
| `models_url` | `https://opencode.ai/zen/go/v1/models`             | `https://openrouter.ai/api/v1/models`            | Full URL of the model list. Only the fallback's is used |
| `api_key`    | `opencode-auth:opencode-go`                        | `opencode-auth:openrouter`                       | Key source, see below |

### API key sources

| Form                       | Where the key comes from |
| -------------------------- | ------------------------ |
| `env:<VAR>`                | Environment variable `VAR` |
| `file:<path>`              | Content of the file, surrounding whitespace trimmed. A leading `~/` is the home directory |
| `opencode-auth:<provider>` | The `key` of `<provider>` in the OpenCode auth file: `$OPENCODE_AUTH_FILE`, else `$XDG_DATA_HOME/opencode/auth.json`, else `~/.local/share/opencode/auth.json` |
| `literal:<value>`          | The value itself. A value with no known prefix is also taken literally |

Keys are resolved on every request, so a rotated key is picked up without a
restart (a key from the OpenCode auth file is cached for 30 seconds). Prefer
`env:`, `file:` or `opencode-auth:` over a key written into the config.

### `[quota]`

Decides when a primary error means "quota exhausted" and so triggers the
fallback.

| Key        | Default      | Description |
| ---------- | ------------ | ----------- |
| `statuses` | `[402, 429]` | A primary response with one of these status codes always triggers the fallback. Each must be between 100 and 599, else the start fails (`invalid quota status code N`) |
| `patterns` | see below    | [Go regular expressions](https://pkg.go.dev/regexp/syntax). For any other non-2xx primary response, the fallback is triggered if one of them matches the response body (the first 1 MiB is checked) |

Default patterns (deliberately specific to avoid false positives: broad terms
like "limit exceeded" also match context-length errors):

```toml
patterns = [
  '(?i)\bquota\b',
  '(?i)usage limit',
  '(?i)usage-limit',
  '(?i)insufficient[_ ]?quota',
  '(?i)insufficient (funds|credits|balance)',
  '(?i)credit balance',
  '(?i)out of credits',
  '(?i)no (more )?credits',
  '(?i)monthly limit',
]
```

### `[[routes]]`

One block per model that should prefer the primary. There are no built-in
routes: `aiproxy -init` writes two examples, and with no routes at all every
request goes to the fallback.

| Key         | Required | Description |
| ----------- | -------- | ----------- |
| `requested` | yes      | Model id the client sends. Must be unique. Matched exactly |
| `primary`   | yes      | Model id at the primary |
| `fallback`  | no       | Model id at the fallback; defaults to `requested` |

### `[stats]`

| Key        | Default | Description |
| ---------- | ------- | ----------- |
| `disabled` | `false` | `true` turns off `/stats` and `/metrics` (they answer `404`) |
| `buckets`  | `[0.1, 0.25, 0.5, 1, 2, 5, 10, 20, 30, 60, 120, 300]` | Latency histogram bounds in seconds. Each must be greater than zero; no duplicates |

### Environment variables

| Variable                               | Effect |
| -------------------------------------- | ------ |
| `AIPROXY_CONFIG`                       | Config file path, used when `-config` is not given |
| `XDG_CONFIG_HOME`                      | Base directory for the config file search and for `-init` |
| `OPENCODE_AUTH_FILE`, `XDG_DATA_HOME`  | Location of the OpenCode auth file (for `opencode-auth:` keys) |
| `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` | Outgoing proxy for upstream calls (Go's standard behaviour) |
| any name used in `env:<VAR>`           | An upstream API key |

## Statistics

`aiproxy` keeps lightweight in-process counters: which upstream served each
proxied chat request, why a fallback happened, and how long upstream attempts
took. Two endpoints expose them (both require `client_token` when configured,
and are omitted entirely when `[stats].disabled = true`):

- `GET /stats` — JSON: per-upstream attempts/served counts and served share,
  per-outcome/status breakdown, plus latency sum/avg/min/max and p50/p90/p99
  estimates (histogram-interpolated, so approximate).
- `GET /metrics` — Prometheus text exposition (`aiproxy_requests_total`,
  `aiproxy_upstream_attempts_total`, the
  `aiproxy_upstream_request_duration_seconds` histogram, and
  `aiproxy_uptime_seconds`).

A request is attributed to the upstream that served it; a fallback is counted
under the fallback with a `reason` label (`quota`, `connection_error`,
`unrouted`). Latency is measured to the end of the response body, so a streamed
response is timed to completion; a request abandoned by the client is recorded
as `client_abort` rather than an upstream failure. Its status is `499` when the
client left before an upstream answered; when it left while the answer was
being streamed, the status is the upstream's (for example `200`). Counters are
in-process and reset on restart.

Labels of `aiproxy_requests_total`:

| Label      | Values |
| ---------- | ------ |
| `upstream` | `primary`, `fallback`, or `none` (no upstream answer reached the client) |
| `outcome`  | `success`, `upstream_error`, `client_error`, `client_abort`, `unavailable` |
| `reason`   | `quota`, `connection_error`, `unrouted`, or empty when there was no fallback |
| `status`   | HTTP status sent to the client (`499` for a client that left before any upstream answered) |

## Security

- Binds to loopback by default. Set `client_token` before exposing it; readiness
  and proxied routes then require the token (liveness stays open). Binding a
  non-loopback address without `client_token` logs a warning.
- API keys are resolved from environment, files, or the OpenCode auth store and
  are never logged. The client's `Authorization` header is never forwarded
  upstream; a request whose upstream key cannot be resolved fails instead.
- Client token comparison is constant-time.
- Header handling for chat requests:
  - **Both directions:** hop-by-hop headers (`Connection`, `Keep-Alive`,
    `Proxy-Authenticate`, `Proxy-Authorization`, `TE`, `Trailer`,
    `Transfer-Encoding`, `Upgrade`) and headers named in `Connection`.
  - **Client to upstream only:** `Authorization` (replaced by the upstream's
    key), `Cookie`, `Cookie2`, `Set-Cookie`, `Forwarded`, `X-Forwarded-For`,
    `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Real-IP`, and
    `X-Amz-Security-Token` (**on `main` only, after v0.3.0**: v0.3.0, which is
    what `go install …@latest` and the release binaries give you today,
    forwards it).
  - **Upstream to client only:** `Set-Cookie`.
  - Set by the proxy itself instead of copied: on the request `Host`,
    `Content-Length`, `Accept-Encoding`, `Content-Type` (`application/json`)
    and `Accept` (`text/event-stream, application/json`); on the response
    `Content-Length`, and `Content-Type` (`application/json`) when a primary
    error is passed through.
  - Everything else passes. That includes other `X-Forwarded-*` request headers
    such as `X-Forwarded-Port` and `X-Forwarded-Prefix`, and all other upstream
    response headers.
- `GET /v1/models` sends no client headers upstream at all, only the fallback's
  `Authorization`. Its response headers are filtered like chat responses.
- Request bodies are size-limited (and read within `body_read_timeout`) and
  upstream calls are bounded by timeouts.
- TLS certificates are always verified. `-init` creates a new config with mode
  `0600`, but `-init -force` keeps the mode of an existing file
  ([#18](https://github.com/al-maisan/aiproxy/issues/18)): `chmod 600` it
  yourself. The config is only loaded from explicit, XDG, home or `/etc`
  locations — never the working directory.
- `aiproxy` itself serves plain HTTP. To expose it beyond loopback, put it
  behind something that terminates TLS, so the `client_token` is not sent in
  clear text.
- `/readyz` only says `api key unavailable`; the reason (which may name a path
  or variable) is written to the log only.

This README describes `main`. The latest release is v0.3.0; the two things
`main` has on top of it (the `X-Amz-Security-Token` strip and the `matched=`
log field) are marked "after v0.3.0" where they are mentioned. See also the
[changelog](CHANGELOG.md). To report a vulnerability, follow
[SECURITY.md](SECURITY.md).

## Troubleshooting

- **`no config file found (looked in …); pass -config`** — run `aiproxy -init`
  or pass `-config`. A config in the working directory is not picked up on
  purpose.
- **`unknown fields: …` at start** — a key is misspelled or sits in the wrong
  table. Top-level keys (`listen`, `client_token`, `strip_fields`) must come
  before the first `[table]`.
- **`/readyz` answers `503`** — an API key cannot be resolved. The log line
  `upstream key unavailable` names the reason. It is logged once, when the key
  first fails, not on every `503`; search the log back to that point.
- **A request went to the fallback and you want to know why** — look for
  `served by fallback` in the log: `reason` is `quota`, `connection_error` or
  `unrouted`. For `quota`, the line `primary quota reached; falling back` has
  the primary's `status`, and (on `main` only, after v0.3.0) `matched=`, the
  status or pattern that fired. `log.level = "debug"` adds the start of the
  primary's error body.
- **A model never uses the primary** — `requested` in its route must equal the
  model id the client sends, character for character.

## Development

```sh
make test    # go test -race ./...
make cover   # coverage summary
make lint    # golangci-lint
make build   # bin/aiproxy
```

## Contributing

Bug reports and pull requests are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and the
[code of conduct](CODE_OF_CONDUCT.md). Changes are listed in the
[changelog](CHANGELOG.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
