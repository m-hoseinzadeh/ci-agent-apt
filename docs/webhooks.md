# Webhooks

A **webhook** is just a URL you send a small HTTP request to. When the agent
receives that request, it starts a deployment. This is how your git server (or
any script) tells the agent "new code is ready — deploy it".

Every project gets two webhook URLs. You find them on the project's
**Deployments** tab, in the **Webhooks** card:

```
GET|POST /hooks/<slug>/<token>/git
GET|POST /hooks/<slug>/<token>/zip
```

Both methods work. **POST** with a JSON body is the usual way (and what git
servers send). **GET** is there for convenience — you can paste the URL into a
browser or a `curl` with no body to trigger a default deploy, and you can pass
the same overrides as query parameters (see below). A GET carries no body, so
everything comes from the query string or the project's own configuration.

The `<token>` is a long random secret built into the URL. To change it, click
**Rotate token** in the same **Webhooks** card. The old URL stops working
immediately.

> **Important:** that secret token is the **only** thing protecting the
> webhook. Anyone who has the full URL can trigger a deploy. They can also
> send their own `git_url` or `zip_url`, or upload a ZIP, and deploy **any
> code** they like.
> So treat the URL like an admin password: keep it private and rotate it if
> it ever leaks.

A third URL, the [ops webhook](#ops-webhook), restarts, recreates or rolls
back the project instead of deploying new code. It has its own token.

## Token in a header

A token in a URL ends up in places you don't control: nginx access logs, proxy
logs, browser history, anything that logs request lines. So every webhook also
works **without the token in the URL**. Leave the `<token>` part out, and send
the token in a header instead:

```
GET|POST /hooks/<slug>/git             X-CiAgent-Token: <token>
GET|POST /hooks/<slug>/zip             X-CiAgent-Token: <token>
POST     /hooks/<slug>/ops/<operation> X-CiAgent-Token: <ops-token>
POST     /hooks/_repo/<id>/git         X-CiAgent-Token: <repo token>
```

The **Webhooks** card shows both forms and the tokens. Git servers can use their
own way of sending a secret instead, so you never paste the token into a URL:

| Git server | Webhook setting | Put there |
|---|---|---|
| **GitHub** | **Secret** | the token. GitHub signs each request body with it (`X-Hub-Signature-256`), so the token itself is never sent |
| **Gitea** / **Forgejo** / **Gogs** | **Secret** | the token. Signed the same way (`X-Gitea-Signature`, `X-Gogs-Signature`) |
| **GitLab** | **Secret token** | the token. GitLab sends it in `X-Gitlab-Token` |

This works for the `/git` URL and the [repo webhook](#repo-webhook). The `/zip`
URL takes the `X-CiAgent-Token` or `X-Gitlab-Token` header only, because the
agent checks the token before it reads (and stores) an uploaded ZIP.

On the header form, a request must carry at least one of these, and **every**
one it carries must be right: a good token next to a bad signature is refused.
A request to a URL that has the token in it ignores these headers, so a git
server you gave some other "secret" earlier keeps working.

```bash
curl -X POST https://ci.example.internal/hooks/my-app/git \
  -H "X-CiAgent-Token: $TOKEN"
```

### Header only

Once every caller sends the token in a header (or signs its pushes), tick
**Header only** in the **Webhooks** card. The `/git`, `/zip` and ops webhook URLs
**with a token in them** then answer `404`, like a wrong token, so an old URL
found in a log is worth nothing. The repo webhook has a switch of its own
(see [Repo webhook access](#repo-webhook-access)). With an
admin API key: `PATCH /api/v1/projects/{slug}/webhooks` with
`{"header_only": true}` (see [API](/docs/api#admin-endpoints-admin-level)).

### Source addresses

A webhook can also be limited to the addresses its callers use. In the
**Webhooks** card, **Deploy webhook sources** covers the `/git` and `/zip`
webhooks (for example your git server's addresses), and **Ops webhook
sources** covers the ops webhook (for example the fixed outbound addresses of
the system that restarts this project). Write one address or block per line,
such as `203.0.113.7` or `198.51.100.0/24`. A call from anywhere else answers
`404` before its token is even checked, so a leaked token is useless outside
those addresses. Blank means any address. A call from the server itself
counts as `127.0.0.1`.

**Behind a CDN or load balancer**, nginx sees every call coming from the
proxy, so list the proxy under **Settings → Trusted proxies** first.
ci-agent then believes the caller's address the proxy reports (see
[Security → Trusted proxies](/docs/security#trusted-proxies)). Until you
do, a source list that names the real callers turns every call away.

### HTTPS only

Tick **HTTPS only** in the **Webhooks** card and the `/git`, `/zip` and ops
webhooks refuse a correct token that came over plain HTTP, with `403` and a
message that says so. That catches a caller set up with an `http://` URL. The
token already crossed the network in the clear by then, so rotate it.

"HTTPS" means every leg: the caller to nginx, and with a CDN in front, the
caller to the CDN **and** the CDN to this server. A CDN in "flexible" mode,
which reaches the server over plain HTTP, does not count; switch it to HTTPS
towards the server, and list it under **Settings → Trusted proxies** so its
report of the caller's scheme is believed. Calls from the server itself are
always allowed.

With an admin API key, `PATCH /api/v1/projects/{slug}/webhooks` takes
`"sources"`, `"ops_sources"` (lists of strings; `[]` = any) and
`"https_only"`.

## Git endpoint

Body is optional JSON:

| Field | Meaning |
|---|---|
| `git_url` | override the project's configured repo for this run |
| `branch` | override the configured branch |
| `commit` | build an exact commit (fetched on top of the shallow clone); if it can't be fetched or checked out, the run **fails** rather than deploying branch `HEAD` |
| `callback_url` | send this run's status reports to this `https://` URL instead of the project's — see [Per-run callback URL](#per-run-callback-url) |

Plain **GitHub / GitLab / Gitea push payloads are accepted as-is**: the
commit is read from `after`/`checkout_sha`; anything missing falls back to the
project's configuration. Unknown fields are ignored. Point the git server's
webhook at the `/git` URL with content type **`application/json`** (a
form-encoded body is rejected with `422`).

A git server fires its webhook for more than the deploys you want, so the
agent **filters** what it receives — each check runs only when its signal is
present, so a plain `curl` or script call is never filtered:

- **Event:** if the request has an `X-GitHub-Event`, `X-Gitea-Event`,
  `X-Gogs-Event` or `X-Gitlab-Event` header, only a push (`push` /
  `Push Hook`) deploys. Anything else — including the `ping` GitHub sends when
  you create the webhook — is skipped.
- **Branch:** if the body has a `ref`, it must be `refs/heads/<branch>` where
  `<branch>` is the project's configured branch (or the `branch` override).
  Pushes to other branches and tag pushes are skipped.
- **Watch paths:** if the project has **Watch paths** (Settings tab, or
  `watch_paths` in the [API](./api.md)), a push deploys only when it changed a
  file under one of them. This is for several projects built from one
  repository: a push to one service doesn't rebuild the others. The changed
  files come from the payload's `commits[].added`, `modified` and `removed`
  (GitHub, GitLab and Gitea all send them). See
  [Missed pushes](#missed-pushes) for what happens when a push was never
  delivered, or the payload can't tell.

  One pattern per line, relative to the repository root:

  | Pattern | Matches |
  |---|---|
  | `services/wallet/**` | everything under `services/wallet` |
  | `deploy/caddy` | the same: a plain path also covers what's under it |
  | `Dockerfile` | that file at the top level |
  | `*.props` | any `.props` file at the top level |
  | `src/**/*.rs` | any `.rs` file under `src` |

  `**` matches any number of folders; `*` and `?` match within one name.

A skipped hit still answers `202`, with `{"skipped": "<reason>"}`, and shows on
the **Audit** page.

### Missed pushes

The payload lists only the files of **this** push. That is not enough when the
project missed an earlier push: the git server's delivery of it failed, or its
deploy failed. A later push that doesn't touch the project's files would skip
it, and the project would keep running old code.

So the agent remembers, for each project, the commit it is known to be up to
date with: the commit of its last successful deploy, moved forward by every push
that changed none of its watch paths. A redeploy, recreate or rollback counts
as a deploy of the commit it brings back. Then:

- the push changed a watched file → **deploy**;
- the push changed no watched file, and it continues from that commit (its
  `before` is that commit) → **skip**. This is the usual case, and needs no
  extra work;
- otherwise (a push is missing in between, or the payload can't tell: no commit
  list, a commit without file lists, or a list the git server cut short;
  GitLab sends at most 20 commits) → **check**. The agent fetches the two
  commits from git (only the file lists, not the files) and compares them in
  the background. If a watched file changed, it deploys; if not, it skips. If
  the check itself fails (for example the git server can't be reached), it
  deploys.

The webhook answers a check with `202` and `{"checking": "comparing <old>..<new> for watched paths"}`.
The result shows on the **Audit** page, for example
`run 123 (watched path changed since 1a2b3c4d)` or
`skipped (no watched path changed since 1a2b3c4d)`.

> **What this means.** A lost webhook or a failed deploy is caught up by the
> next push to the repository, even when that push only changes another
> service.

The same push is handled once per project. If it arrives again within 10
minutes (the project's own webhook and the [repo webhook](#repo-webhook), or
a git server retry), the answer is `{"skipped": "this push was already handled"}`.
To deploy again right away, use **Run from git** or the [API](./api.md). The payload's `repository.*` URL is used only when the
project has no repo configured — a push to a mirror never redirects which repo
the project builds from. When it is used, the HTTPS form (`clone_url` /
`git_http_url`) is preferred, and an SSH form (`git@host:owner/repo.git` or
`ssh://…`) is rewritten to `https://` — the agent clones over HTTPS only (see
[Git access](./projects.md)).

After first-run setup the agent listens only on `127.0.0.1`, so call webhooks
through your **admin domain** (the same nginx site that serves the panel), not
the raw `:8044` port:

```bash
# simplest: deploy the configured repo/branch
curl -X POST https://ci.example.internal/hooks/my-app/<token>/git

# specific branch (POST body)
curl -X POST https://ci.example.internal/hooks/my-app/<token>/git \
  -H 'content-type: application/json' -d '{"branch":"release"}'

# same thing with a plain GET — overrides go in the query string
curl 'https://ci.example.internal/hooks/my-app/<token>/git?branch=release'
```

For a GET, pass `git_url`, `branch`, `commit` and/or `callback_url` as query parameters; each
falls back to the project's configuration when omitted. A POST body always wins
over a query parameter for the same field.

## Repo webhook

When several projects build from one repository, the git server would need one
webhook per project, and sends every push once per project. A **repo webhook**
is one URL for all of them:

```
GET|POST /hooks/_repo/<id>/<token>/git
```

To create it, open any of the projects, go to the **Deployments** tab, and click
**Create repo webhook** in the **Webhooks** card. The card then shows the URL and
lists the projects it covers: every project whose **Git URL** names the same
repository. Different ways of writing the URL count as the same repository
(`git@github.com:o/app.git` and `https://github.com/o/app` are the same). A project you add
on that repository later is covered without changing anything on the git server.
Archived projects are left out.

With an admin API key, `POST /api/v1/projects/{slug}/repo-webhook` does the
same and answers with the URL (see [API](/docs/api#admin-endpoints-admin-level)).

Then, on the git server:

1. Add a webhook with the repo webhook URL, content type `application/json`,
   for push events.
2. Remove the per-project `/git` webhooks of those projects. A push that
   arrives through both is deployed once, but each extra delivery is one more
   request that can fail.

On each push, every covered project decides for itself, exactly as its own
webhook would: its **branch** (pushes to other branches skip it), **Pause
deploys**, and **watch paths** (with the [missed-push check](#missed-pushes)).
The answer lists what each one did:

```json
{"projects": [
  {"project": "wallet", "run_id": 812},
  {"project": "notifications", "skipped": "no watched path changed"},
  {"project": "proxy", "checking": "comparing 1a2b3c4d..9f8e7d6c for watched paths"}
]}
```

The repo webhook takes **push payloads only**. A body with `git_url`, `branch`,
`commit` or `callback_url` is refused with `422`: those choose what one project
deploys, so send them to that project's own webhook. A call with no body (a
plain `GET` or `curl`) deploys every covered project on its own branch.

**Rotate token** and **Delete** are in the same card. Rotating changes the URL;
deleting stops it. The projects' own webhook URLs keep working either way.

### Repo webhook access

The repo webhook's token works like a project's: in the URL, in the
`X-CiAgent-Token` header (with the URL `/hooks/_repo/<id>/git`), or as the
secret the git server signs each push with. The card shows both URLs and the
token. Below them, the repo webhook has the same three rules as a project's
webhooks:

- **Sources**: the addresses of your git server. A call from anywhere else
  answers `404` before its token is checked. Blank = any address. See
  [Source addresses](#source-addresses), and list a CDN in front of the
  server under **Settings → Trusted proxies**.
- **Header only**: the URL with the token in it answers `404`. See
  [Header only](#header-only).
- **HTTPS only**: a correct token that came over plain HTTP answers `403`.
  See [HTTPS only](#https-only).

Click **Save repo webhook access**. These rules belong to the repo webhook,
so every project on the repository shows the same ones.

Each covered project's own **Deploy webhook sources** and **HTTPS only** still
apply to it: the repo webhook can't deploy a project that its own `/git`
webhook would turn away. Such a project is left out, and the answer says why:

```json
{"projects": [
  {"project": "wallet", "run_id": 812},
  {"project": "billing", "refused": "this project's webhooks accept calls over HTTPS only"}
]}
```

With an admin API key: `PATCH /api/v1/projects/{slug}/repo-webhook` with
`"header_only"`, `"https_only"` and `"sources"` (see
[API](/docs/api#admin-endpoints-admin-level)).

## ZIP endpoint

```bash
# POST body
curl -X POST https://ci.example.internal/hooks/my-app/<token>/zip \
  -H 'content-type: application/json' \
  -d '{"zip_url":"http://artifacts.internal/app-1.2.3.zip"}'

# GET with the URL as a query parameter
curl 'https://ci.example.internal/hooks/my-app/<token>/zip?zip_url=http://artifacts.internal/app-1.2.3.zip'
```

The ZIP endpoint needs a `zip_url` (from the POST body or the `?zip_url=`
query parameter) or the ZIP file itself. Without either one it returns `422`.
It also takes an optional `callback_url`, in the body or as `?callback_url=`
(see [Per-run callback URL](#per-run-callback-url)).

### Upload the ZIP

You can also send the ZIP file itself in the POST body. The agent then has
nothing to download. Set the `Content-Type` to `application/zip` (or
`application/x-zip-compressed`, or `application/octet-stream`):

```bash
curl -X POST https://ci.example.internal/hooks/my-app/<token>/zip \
  -H 'content-type: application/zip' \
  --data-binary @app.zip

# Deploy the last commit of a git checkout, without its uncommitted files
git archive --format=zip HEAD | curl -X POST https://ci.example.internal/hooks/my-app/<token>/zip \
  -H 'content-type: application/zip' --data-binary @-
```

To get status reports for an uploaded ZIP, put the callback URL in the query
string, because the body is the ZIP: `…/zip?callback_url=https%3A%2F%2Fcd.example.internal%2Frun-status%2F42`.

The upload may be at most `zip_max_bytes` (default 500 MB); a bigger one is
refused with `413`. If nginx sits in front of the agent, its
`client_max_body_size` for the agent's domain must allow the upload too.
The run shows up like a manual upload (source `upload:<file>`).

The archive may have the compose file at its root or inside a single
top-level directory.

Limits and safety checks:

- **Size:** the download or upload may be at most `zip_max_bytes` (default 500 MB). The
  unpacked files may be at most twice that, and the archive may hold at most
  50,000 entries.
- **Time:** the download must finish within 10 minutes.
- **Allowed URLs:** if you set `zip_url_allowlist` in the
  [Configuration](./configuration.md), the URL must start with one of its
  entries (URL prefixes, for example `https://artifacts.internal/`). An empty
  list allows any URL.
- **Blocked hosts:** the agent refuses to download from loopback
  (`127.0.0.1`, `localhost`, `::1`) and link-local (`169.254.*`, `fe80::`)
  addresses, also when a host name resolves to one. Serve the ZIP from another
  address, for example the server's LAN IP.
- **Unsafe files:** an archive with symlinks, absolute paths or `..` in a path
  is rejected.

> **What this means.** The ZIP URL comes from whoever calls the webhook. These
> checks stop a caller from using the agent to reach services that listen
> only on the server itself, or to fill the disk.

## Ops webhook

The ops webhook runs basic operations on a project from outside the server:
restart it, recreate it, roll it back. Use it from a monitoring tool, a chat
bot or a script, without giving that tool an API key.

```
POST    /hooks/<slug>/<ops-token>/ops/<operation>
GET     /hooks/<slug>/<ops-token>/ops/status      (status is the only GET)
```

or, better, with the ops token in the `X-CiAgent-Token` header
([why](#token-in-a-header)):

```
POST    /hooks/<slug>/ops/<operation>
GET     /hooks/<slug>/ops/status
```

You find the URL on the project's **Deployments** tab, in the **Webhooks**
card, under **Ops webhook**. It ends in `/restart`; put the operation you want
in its place.

> **What this means.** The ops URL has its **own token**, different from the
> `/git` and `/zip` URLs. Whoever has a deploy URL cannot stop or roll back the
> project, and whoever has the ops URL cannot deploy new code.

### Operations

| Operation | What it does | On by default |
|---|---|---|
| `status` | the containers and their state, the last run, the last successful run, runs still queued or running, whether deploys are paused, whether the containers run the saved env, and the resource limits | yes |
| `restart` | restart every container of the project. With [zero-downtime deploys](/docs/operations#zero-downtime-deploys) on, it is a `recreate` instead (answered like one, `202` with a `run_id`), so a new container takes over before the running one stops | yes |
| `stop` | stop every container. The site goes offline | **no** |
| `start` | start the stopped containers again | no |
| `recreate` | redeploy the last successful run, without a rebuild. Picks up env changes and replaces a broken container | yes |
| `rollback` | redeploy the deploy **before** the current one | yes |
| `cancel` | cancel every queued or running run of the project | no |
| `pause-deploys` | [pause](#paused-and-archived-projects) the `/git` and `/zip` webhooks | no |
| `resume-deploys` | let them deploy again | no |
| `env` | set the app's environment variables, then recreate. Image and Dockerfile projects only. See [below](#set-the-apps-environment-env) | no |
| `limits` | set a service's CPU and memory caps, then recreate. See [below](#resource-limits-limits) | no |
| `rotate` | give the ops webhook a new token and answer it; the old one keeps working 10 more minutes. See [below](#rotate-the-token-rotate) | no |

An operation that is turned off answers `403`. To change the list, tick the
operations under **Ops webhook** and click **Save operations**. `stop` is off by
default because one leaked URL could take the site down.

Changes need a **POST**. A GET of anything but `status` answers `405`. Chat
apps, mail scanners and link previews open every URL they see with a GET, and
that must never restart your app.

### Parameters

Send them as JSON in the body or in the query string. The body wins when both
are sent.

| Parameter | Used by | Meaning |
|---|---|---|
| `service` | `restart`, `stop`, `start` | act on the containers of this compose service only, for example `web` |
| `run` | `rollback`, `cancel` | a run number (the `#N` in the run list): roll back to that run, or cancel only that run |
| `service` | `limits` | the service to cap; may be left out when the project has one (`app` for Image and Dockerfile projects) |
| `force` | `recreate`, `rollback`, `env`, `limits` | `true` runs it even while deploys are paused |
| `callback_url` | `recreate`, `rollback`, `env`, `limits` | send that run's status reports here, as on the deploy webhooks (see [Per-run callback URL](#per-run-callback-url)) |

**Which deploy does `rollback` pick?** The newest successful run that deployed
something other than what runs now. Recreates of the current deploy are the
same deploy, so they are skipped. Roll back twice and you are back where you
started. To pick a run yourself, send `run`. The run must have succeeded, and
its images must still be on the server.

> **Keep the previous version.** Cleanup keeps the images of only the newest
> successful runs: **Redeployable runs / project** on the **Settings** page,
> default **1**. With 1, the deploy before the current one is usually gone, and
> a rollback run fails with "one or more required images no longer exist". The
> running version is not touched. Set it to **2** or more to be able to roll
> back.

The `commit_sha` of a recreate or rollback run is the commit it redeploys, so
`status` always names the code that runs.

### Set the app's environment (`env`)

`env` lets a system outside the server keep the app's environment up to date,
for example after it rotates a key, without an API key and without anyone
copying values by hand.

```bash
curl -X POST https://ci.example.internal/hooks/my-app/ops/env \
  -H "X-CiAgent-Token: $OPS_TOKEN" -H 'Content-Type: application/json' \
  -d '{"set": {"QUEUE_URL": "https://…", "CONCURRENCY": "4"},
       "unset": ["OLD_NAME"],
       "callback_url": "https://autocloud.example/ci-agent"}'
```

- `set` adds or changes variables, `unset` removes them. Or send
  `{"replace": {…}}` alone: the full set, and every name it leaves out is
  removed. A caller that sends everything it manages after each change can
  use `replace` and never track names.
- Values are strings of one line, up to 32 KB each; at most 1000 variables.
  A value with a line break (CR or LF) or a NUL byte answers `422`, and
  nothing in the request is applied. (In the env file a line break would start
  a new variable, so it could set a name that is refused.)
- When something changed, the agent **recreates** the containers with the
  new values and answers `202` with `{"changed": ["QUEUE_URL", …], "run_id": N}`.
  The run reports to `callback_url` with the ops token in `X-CiAgent-Token`.
  Nothing is ever rebuilt for it.
- When nothing changed, it answers `200` with `{"changed": [], "run_id": null}`
  and starts no run, so sending the same set again is safe. To retry a run
  that failed, call `recreate`.
- When nothing is deployed yet, it saves the values and answers `200` with
  `"run_id": null`; the next deploy uses them.
- The answer names the variables that changed, **never a value**. Nothing the
  ops webhook answers, errors included, contains an env value.

**A layer of its own.** These values are kept apart from the project's own
env vars (the **Settings** tab shows them read-only, under **Env from ops
webhook**, with a **Clear** button). The containers get the shared
environment, then the project's env vars, then these, so a name set here wins.
But `docker compose` never sees them under their own names, so they can't
change `${VAR}` anywhere: not a mount path, a port or any other part of the
deploy. They only become the app's environment. They are never build
arguments either.

**Only Image and Dockerfile projects.** In a Compose or Inline compose
project, env reaches the containers only through the compose file, so `env`
answers `409` there.

**Names it refuses** (`422`, nothing changes): the names only an admin may set
in the project's env because they steer the server's own tools (`PATH`,
`LD_*`, `DOCKER_*`, `COMPOSE_*` and the rest; see
[API → Environment variables](/docs/api#environment-variables)), and also
`COMPOSE_PROFILES`, `CI_RUN_ID`, `CI_COMMIT_SHA` and names starting with
`__CI_AGENT_OPS__`.

> **What a leaked ops token can do with `env` on.** Change what the app
> connects to, for example point a connection string at another server.
> It cannot read a value back, deploy code, or reach the server or other
> projects through the deploy. Keep `env` off unless a system needs it, send
> the token in a header, and turn on [Header only](#header-only).

### Resource limits (`limits`)

```bash
curl -X POST https://ci.example.internal/hooks/my-app/ops/limits \
  -H "X-CiAgent-Token: $OPS_TOKEN" -d '{"cpus": 0.5, "memory_mb": 1024}'
```

Sets the CPU (cores) and memory (MB) caps of one service, like the
**Resource limits** card. A field you leave out keeps its value; `null`
removes that cap. Name the `service` when the project has more than one. GPU
access stays an admin setting. When the caps changed, the agent recreates the
containers and answers `202` with `{"limit": {…}, "run_id": N}`; otherwise
`200` with `"run_id": null`. Works in every mode.

### Rotate the token (`rotate`)

A system that calls the ops webhook can replace its token itself, for
example on a schedule, without an admin. Turn `rotate` on, then send:

```sh
curl -X POST -H "X-CiAgent-Token: $OPS_TOKEN" \
  https://ci.example.com/hooks/my-app/ops/rotate
```

```json
{
  "ok": true,
  "op": "rotate",
  "ops_token": "the-new-token",
  "token_header": "X-CiAgent-Token",
  "webhook_ops": "https://ci.example.com/hooks/my-app/ops",
  "webhook_ops_url_form": "https://ci.example.com/hooks/my-app/the-new-token/ops",
  "previous_valid_until": "2026-12-09T10:40:00Z",
  "previous_valid_secs": 600
}
```

- Store `ops_token` and use it from now on. The old token keeps working
  until `previous_valid_until` (10 minutes), so calls already on their way,
  or from a second copy of your system, still get through.
  `webhook_ops_url_form` is `null` when the project is
  [header only](#header-only).
- Only the **current** token can rotate. The old one, during its 10 minutes,
  can run the other operations, but `rotate` with it answers `409`. So a
  token that leaked can't be used to get a new one after you rotated.
- Rotating again starts a new 10 minutes for the token just replaced; the
  one before it stops at once.
- **Rotate token** on the project page, or the
  [API](/docs/api#admin-endpoints-admin-level), ends the 10 minutes too:
  only the new token works. Use it when a token leaked.
- The answer holds the new token, so call `rotate` over HTTPS (see
  [HTTPS only](#https-only)). It is never cached (`Cache-Control: no-store`)
  and never written to the audit log; the log says only that the token was
  rotated.
- The `/git` and `/zip` token does not change.
- A run that was queued or running when you rotated reports with the **new**
  token, so your callback check needs only the token you hold now.

### Examples

```bash
OPS=https://ci.example.internal/hooks/my-app/<ops-token>/ops

curl $OPS/status                                 # what is running?
curl -X POST $OPS/restart                        # restart everything
curl -X POST "$OPS/restart?service=worker"       # restart one service
curl -X POST $OPS/rollback                       # back to the previous deploy
curl -X POST $OPS/rollback -d '{"run": 41}'      # back to run #41
curl -X POST $OPS/recreate -d '{"force": true}'  # even while deploys are paused
```

`status` answers:

```json
{
  "project": "my-app",
  "deploys_paused": false,
  "containers": [{"name": "my-app-web-1", "service": "web", "state": "running"}],
  "last_run": {"run_id": 812, "number": 42, "status": "success", "trigger": "webhook_git",
               "commit_sha": "9f8e7d6c…", "queued_at": "…", "finished_at": "…"},
  "last_success": {"run_id": 812, "number": 42, "…": "…"},
  "active_runs": [],
  "env_revision": 7,
  "running_env_revision": 7,
  "env_pending": false,
  "limits": [{"service": "web", "cpus": 0.5, "memory_mb": 1024, "gpu": false}],
  "zero_downtime": false,
  "standby_serving": false
}
```

- `env_revision` goes up by one each time the env the containers get changes:
  the project's own env vars, or the shared environment in Settings.
- `running_env_revision` is the revision the running containers were started
  with: that of the last successful run. An automatic
  [rollback](/docs/operations#deploys-health-gate-rollback) restores that
  run's env too, so it stays true after one.
- `env_pending` is `true` while a saved change hasn't reached the containers
  yet (for example its recreate is still queued). Both are `null` until a run
  deployed by this version of the agent succeeds.
- `limits` lists each service's CPU (cores) and memory (MB) caps as saved;
  `null` means no cap. They apply on the next deploy or recreate.
- `zero_downtime` says whether the project's deploys start the new container
  before the old one stops (see
  [Operations → Zero-downtime deploys](/docs/operations#zero-downtime-deploys)).
  `standby_serving` is `true` while a stand-in container takes the traffic:
  during such a deploy, or after one whose new container failed.

`status` never shows env names or values.

When docker does not answer, `containers` is `null` and `containers_error`
says so; the details are in the ci-agent log. The run fields are still filled
in.

### Ops responses

| Code | Meaning |
|---|---|
| `200` | done. `restart`/`stop`/`start` answer `{"ok": true, "containers": [{"name", "service", "ok", "output"}]}`; `cancel` answers `{"cancelled": [42]}` (run numbers); `pause-deploys`/`resume-deploys` answer `{"deploys_paused": true}` |
| `202` | `recreate`/`rollback` (and `restart` with zero-downtime deploys on) queued a run: `{"run_id": N, "from_run": M}`, where `M` is the run number it redeploys. `env` and `limits` answer `202` when a change queued a recreate, `200` when there was nothing to apply |
| `400` | unknown operation |
| `403` | the operation is turned off for this project |
| `404` | unknown project, bad token, archived project, or a token in the URL when [header only](#header-only) is on (all look the same on purpose) |
| `405` | a GET of an operation that changes something; send a POST |
| `403` | the project's webhooks are [HTTPS only](#https-only) and this call came over plain HTTP |
| `413` | the body is over 256 KB |
| `409` | nothing to act on: no containers yet, nothing deployed, no earlier deploy, or deploys paused without `force`; `env` on a Compose or Inline compose project; or the request is one of the agent's own [status callbacks](#what-the-agent-sends) |
| `422` | a bad parameter (unknown `service`, a `run` that is not a number, bad JSON, an unknown field, a refused env name, a bad cap) |
| `500` | a container operation failed (the body lists which one), or the agent could not do the work; see the ci-agent log |

Every error after the token check has a JSON body: `{"error": "<reason>"}`.

Every operation except `status` is written to the **audit log** as
`webhook:ops:<slug>`. A refused operation (`403`) is logged too.

**Rotate token** under **Ops webhook** gives it a new URL. The old one stops
working at once, and the `/git` and `/zip` URLs do not change. With an admin
API key, use `/api/v1/projects/{slug}/ops-webhook` (see
[API](/docs/api#admin-endpoints-admin-level)).

## Template API

A **template** lets another system create projects without an admin, for
example a platform that adds a service to a server the way it would add a
cloud function. The admin decides everything that matters once, on the
**Templates** page; the system holding the template's **key** chooses only a
slug and a label for each project.

### What a template decides

| Setting | What it does |
|---|---|
| **Domain suffix** | Each project gets **one** domain: the caller's label followed by the suffix. With `-origin.uat.example.com`, the label `people` gives `people-origin.uat.example.com`. |
| **Category** | The projects' own [network](/docs/projects#categories--networking). They can't reach your other projects. `default` is not allowed. |
| **Network** | **A network per project**, on by default: each project gets a network of its own, named after the category and its slug (category `autocloud`, slug `people`: category `autocloud-people`, Docker network `ci-agent-shared-autocloud-people`), so two projects from the template can't reach each other either. Off: they all share the category's network and reach each other by hostname. |
| **Dockerfile path**, **Container port** | Projects are always built from a Dockerfile inside an uploaded ZIP, never from a compose file, a git repository or an image. |
| **Health path** | [Zero-downtime deploys](/docs/operations#zero-downtime-deploys) are on for every project; the new container must answer here first. |
| **Stop grace period (s)** | How long a project's container gets after `SIGTERM` to finish its work (a request, a queue message) before it is killed, when it is stopped or replaced. 30 seconds by default; 0 or blank = Docker's 10; at most 900. |
| **Shared environment** | Off by default: the values of **Settings → Shared environment** don't reach these projects, which belong to someone else. Tick it to send them. |
| **CPU cap**, **Memory cap** | The caps of a new project. |
| **Most CPUs**, **Most memory** | The ceiling: the ops webhook's [`limits`](#resource-limits-limits) can't go past it, and can't remove the cap. |
| **Ops operations** | The operations ticked on each project's [ops webhook](#ops-webhook). |
| **Template API and ops sources** | The addresses of the system that creates and runs the projects. The template API and every project's ops webhook answer `404` to anyone else. |
| **Deploy webhook sources** | The addresses of the system that deploys code through each project's `/zip` webhook. |
| **HTTPS only** | On by default: the key and the projects' tokens are refused over plain HTTP (see [HTTPS only](#https-only)). |
| **ZIP URLs** | Off by default: the projects' `/zip` webhook takes [uploaded ZIPs](#upload-the-zip) only, so a deploy token can't make this server download from an address of the caller's choosing. |
| **Most projects** | How many unarchived projects the template may have at once. |

Every project a template creates also has:

- with **A network per project**, a network no other project is on; an admin
  can still add another project to it (a database, say) by giving that
  project the same category;
- its ports published on **127.0.0.1 only**, so the app is reachable through
  nginx alone (see [Web exposure](/docs/projects#web-exposure));
- no default subdomain or apex path;
- [header-only](#header-only) webhooks;
- **HTTPS** on its domain at once, when a certificate already covers it.

A template **never requests certificates**. Issue one wildcard certificate for
the zone (for `-origin.uat.example.com`, a wildcard for `uat.example.com`) on
the **Certificates** page, through a DNS provider so it renews itself. Every
project then gets HTTPS without touching Let's Encrypt's rate limits. Point a
wildcard DNS record for the zone at this server too, or let the other system
create each record.

Changes to a template apply to the projects it creates from then on. Its
existing projects keep the settings they were created with, except the
ceiling and **ZIP URLs**, which always apply. On a project page, a
template's project says **Created … by the template** with a link.

### The key

On the template's page, click **Create key**. The key is shown **once**; ci-agent
keeps only a hash of it. **Replace key** makes a new one, and the old one
stops at once; **Revoke key** stops the template API, while its projects keep
running. The page shows when and from where the key was last used.

The key goes in the `X-CiAgent-Token` header, never in a URL. An unknown
template, a caller outside the source list, and a missing or wrong key all
answer `404`. A right key over plain HTTP answers `403` when the template is
HTTPS only:

```json
{"error": "this template's API accepts calls over HTTPS only; call the https:// URL (the key crossed the network unencrypted: consider replacing it)"}
```

Treat the key like an admin password for these projects: whoever has it can
run code in new containers on this server, within the template's limits. That
code can't join your other projects' networks, choose a domain outside the
suffix, or change anything an admin set. It **can** call any port that listens
on every address of the server (another project's, or a service of the
server itself), as any visitor from the internet can. It calls them from
inside the server too, through its network's gateway, so a firewall rule
that blocks the port from outside doesn't stop it. So publish your other
projects' ports on **127.0.0.1 only** (their **Settings** tab → **Ports**),
or put a password on them. See
[Web exposure](/docs/projects#web-exposure).

### Endpoints

All under `https://<admin domain>/hooks/_template/<name>`:

| Request | What it does |
|---|---|
| `GET /hooks/_template/<name>` | the template's rules and its projects |
| `GET /hooks/_template/<name>/projects` | its projects, archived ones included |
| `POST /hooks/_template/<name>/projects` | create a project: `{"slug": "people", "label": "people"}`, optionally `"name"` |
| `GET /hooks/_template/<name>/projects/<slug>` | one of its projects |
| `POST /hooks/_template/<name>/projects/<slug>/archive` | archive one of its projects |

`GET /hooks/_template/<name>` answers the rules the admin set, so the other
system can check them before it creates a project:

```json
{"template": {
  "name": "autocloud-uat",
  "mode": "dockerfile",
  "dockerfile_path": "Dockerfile",
  "container_port": 8080,
  "health_path": "/healthcheck",
  "domain_suffix": "-origin.uat.example.com",
  "category": "autocloud",
  "network": "own",
  "stop_grace_secs": 30,
  "shared_env": false,
  "limits": {"cpus": "0.5", "memory_mb": 512},
  "max_limits": {"cpus": "2", "memory_mb": 2048},
  "ops": ["status", "restart", "env", "limits", "rotate"],
  "https_only": true,
  "allow_zip_url": false,
  "max_projects": 20,
  "active_projects": 3
}, "projects": [ … ]}
```

`network` is `own` with **A network per project**, `shared` without it. A cap
or ceiling that isn't set is `null`.

```sh
curl -X POST -H "X-CiAgent-Token: $TEMPLATE_KEY" \
  -H 'content-type: application/json' -d '{"slug":"people","label":"people"}' \
  https://ci.example.com/hooks/_template/autocloud-uat/projects
```

```json
{"project": {
  "slug": "people",
  "name": "people",
  "archived": false,
  "domain": "people-origin.uat.example.com",
  "https": true,
  "network": "ci-agent-shared-autocloud-people",
  "token_header": "X-CiAgent-Token",
  "webhook_zip": "https://ci.example.com/hooks/people/zip",
  "deploy_token": "…",
  "webhook_ops": "https://ci.example.com/hooks/people/ops",
  "ops_token": "…"
}}
```

Hand `deploy_token` to the system that deploys code (it uploads each ZIP to
`webhook_zip`), and keep `ops_token` for the ops webhook. Both go in the
`X-CiAgent-Token` header. The project has no code yet; its first ZIP deploys it.

A create is refused with:

- `422` for a slug or label that isn't valid (a label is one DNS label:
  lowercase letters, digits and dashes), any field other than `slug`,
  `label` and `name`, or, with **A network per project**, a slug so long that
  `<category>-<slug>` is over 64 characters;
- `409` when the slug is taken, the domain is already served (by any project,
  including through a wildcard domain or a default subdomain), the network
  name is already a category of another project, or the template is at its
  **Most projects**.

Creates that arrive at the same time are handled one after another. So the
**Most projects** limit holds, and each project gets a port of its own.

The admin gets an email for every project a template creates (when email
alerts are set up under **Settings**), and the audit log names the template.

**Archive** stops and removes the project's containers, deletes its domain
(so its site goes offline and the name is free again), removes its own
network when no other project is on it, and turns its webhooks off. Its images and data stay, so an admin can unarchive or delete it. A
running deploy makes it answer `409`. Only an admin can delete a project.

A template's key can't see or change any project it didn't create: those
answer `404`, like a project that doesn't exist.

## Responses

These are the answers of the `/git`, `/zip` and repo webhooks. The ops webhook
has [its own](#ops-responses).

| Code | Meaning |
|---|---|
| `202` | accepted; body `{"run_id": N}` — or `{"skipped": "<reason>"}` when the event/branch filter, watch paths, a repeated delivery or a deploy pause dropped it — or `{"checking": "<what>"}` when a [missed-push check](#missed-pushes) decides in the background. The [repo webhook](#repo-webhook) answers `{"projects": [...]}` with one of these per project |
| `404` | unknown project or repo webhook, bad token or signature, archived project, **or** a token in the URL when [header only](#header-only) is on (all look the same on purpose) |
| `409` | the request is one of the agent's own [status callbacks](#what-the-agent-sends): a `callback_url` points at a webhook |
| `413` | request body too large (the webhook body cap is 1 MiB; an uploaded ZIP may be up to `zip_max_bytes`) |
| `422` | body present but unusable (bad JSON, missing `zip_url`, empty ZIP upload, no git URL anywhere, invalid `callback_url`); the body says why, and no run is started |
| `500` | the agent could not queue the run; see the ci-agent log |

`run_id` is the run's **global id** — unique across all projects. It is not the
per-project `#number` shown in the run list (both appear on the run's page, as
**Run ID** and in the title). Keep `run_id` if you want status updates: the
[status callback](#status-callback) sends it back with every report.

## Status callback

A webhook answers right away with a `run_id`, but the deploy takes longer. If
another system started the deploy (a CD tool, a release script), it usually
wants to know how it ended. Instead of polling, give the project a **status
callback URL**: the agent then sends an HTTP `POST` to that URL every time the
run changes status.

> **What this means.** You call the agent to start a deploy; the agent calls
> *you* back to say how it is going. The `run_id` in each report is the same
> number the webhook returned, so you can match reports to your requests.

### Which runs are reported

Only runs that a caller **requested and got a `run_id` for**:

- runs started by the `/git` or `/zip` webhook URL,
- `recreate` and `rollback` runs started by the [ops webhook](#ops-webhook), and
- runs started through the [API](./api.md) (deploy, redeploy, recreate,
  create with `deploy: true`, an env change, or a resource-limit change with
  `?apply=true`).

These runs are **not** reported — nobody outside is waiting for them:

- runs you start from the admin panel, including the ones an env change in
  the panel starts;
- runs started by **Auto-redeploy every (hours)**.

There are two ways to say where the reports go:

- a **per-run callback URL**, sent with the webhook call that starts the run
  (see [Per-run callback URL](#per-run-callback-url)), or
- the project's **Status callback URL**, set once on the Settings tab (below).

When a run has its own callback URL, it reports **only** there. The project's
URL is used for runs that came without one.

### Set it up

1. Open the project and go to the **Settings** tab.
2. Below **Auto-redeploy every (hours)**, fill in **Status callback URL** — for example
   `https://cd.example.internal/ci-agent/status`. It must start with `http://`
   or `https://`.
3. Optional: fill in **Callback token**. The agent sends it in the
   `X-CiAgent-Token` header, so your receiver can check the request really
   came from this server.
4. Click **Save callback**.

To turn it off, clear the URL and save. The token is stored encrypted and is
shown in clear text on the Settings tab, like env values.

![screenshot: Settings tab with the Status callback URL and Callback token fields](TODO)

### Per-run callback URL

A system that starts many deploys (a CD tool) often needs each report to go to
a URL that names *its* deploy, for example
`https://cd.example.internal/run-status/<deploy id>`. The project's single
callback URL can't do that. So send the URL with the webhook call instead:

```bash
curl -X POST https://ci.example.internal/hooks/my-app/<token>/zip \
  -H 'content-type: application/json' \
  -d '{"zip_url":"https://artifacts.internal/app-1.2.3.zip",
       "callback_url":"https://cd.example.internal/run-status/42"}'
```

- The `/git` and `/zip` webhooks take `callback_url` (in the body, or a
  `?callback_url=` query parameter), and so do the ops webhook's `recreate`
  and `rollback`. The body wins when both are sent.
- It must be an absolute `https://` URL of at most 2000 characters. The same
  hosts are blocked as for the project's URL (link-local, `0.0.0.0`, …).
- An invalid `callback_url` (for example `http://…`, a relative path, an
  empty string, or longer than 2000 characters) is answered with `422` and the
  reason, and **no run is started**. It is never silently ignored.
- The run reports to that URL **instead of** the project's Status callback
  URL. The reports, retries and order are the same as below.
- The `X-CiAgent-Token` header is the **webhook token** — the `<token>` part
  of the `/hooks/<slug>/<token>/…` URL that started the run. For an ops
  webhook run, that is the ops token. Your receiver
  already knows it, so it can check the report against the webhook it called.
  Nothing new is shared. The project's Callback token is not used for these
  runs.
- The URL and token are saved with the run (the token encrypted, like env
  values). A final report cut off by an agent restart is sent again after the
  restart, to the same URL and with the same token.
- The [API](./api.md) deploy calls take `callback_url` too. An API run has no
  webhook token: with an **admin** key it sends the project's Callback token (if
  one is set); with an **operator** key it sends no token, because the
  operator chose the URL (unless that URL is exactly the project's own Status
  callback URL, which gets the Callback token as usual).

The run's page and the API show which URL a run reports to (see below).

### What the agent sends

```bash
curl -X POST "<your callback URL>" \
  -H "Content-Type: application/json" \
  -H "X-CiAgent-Token: <your token>" \
  -H "X-CiAgent-Event: run-status" \
  -d '{"status": "failed", "run_id": 123, "error": "build failed: …"}'
```

`X-CiAgent-Event` marks the request as a status report. Every webhook of every
ci-agent refuses a request with it (`409`), so a callback URL pointed at a
webhook by mistake can't start a new run with each report.

A successful run sends:

```json
{ "status": "success", "run_id": 123 }
```

| Field | Meaning |
|---|---|
| `status` | the run's new status (table below) |
| `run_id` | the `run_id` the webhook or API returned |
| `error` | only for `failed`, `interrupted` and `timeout`: why it stopped. Secrets (project and shared env values, git credentials) are replaced with `*****`; long text is cut at 2000 characters |

The header is left out when no token is set.

**Statuses, in the order they happen:**

| Status | Kind | Meaning |
|---|---|---|
| `queued` | in progress | the run is waiting its turn |
| `fetching` | in progress | downloading the code (git clone or ZIP) |
| `building` | in progress | building images |
| `testing` | in progress | running the `ci-test` service (only if the project has one) |
| `deploying` | in progress | starting the new containers and checking health |
| `success` | final | deployed and healthy |
| `failed` | final | something went wrong; see `error` |
| `timeout` | final | the run hit its time limit |
| `interrupted` | final | the agent restarted while the run was in progress. Sent after the restart; `error` is `ci-agent restarted while the run was in progress` |
| `cancelled` | final | someone cancelled it |
| `superseded` | final | a newer webhook deploy replaced it before it ran (see [Queue behavior](#queue-behavior)) |

A redeploy or recreate skips `fetching` and `building`. Each run reports
`queued` first and one final status last (a final status can arrive twice —
see [Delivery and retries](#delivery-and-retries)).

> **Restart while a run is still queued.** Some runs have not started yet when
> the agent restarts. Webhook runs and API deploys from git or a ZIP URL can't
> be resumed, because the agent did not save their source. They end as
> `failed` with the error `lost at restart`. Call the webhook (or the API)
> again to retry. Queued redeploys, recreates and image/inline deploys are put
> back in the queue and still run.

### Delivery and retries

- Reports for one run arrive **in order**. Different runs are sent
  independently, so a slow receiver never holds up other runs.
- Any `2xx` answer counts as delivered. The agent ignores the response body.
- **In-progress** reports are tried **once** (10-second timeout).
- The **final** report is retried when the receiver can't be reached or
  answers `408`, `429` or `5xx`: up to 5 tries, waiting 5 s, 30 s, 2 min and
  10 min between them. Any other answer (for example `404` for a run your
  receiver doesn't know) is not retried.
- If the agent stops before the final report is confirmed, it sends it again
  after it starts. So your receiver may see the **same final report twice** —
  treat repeats as "already recorded".
- The run's page has a **Status callback** row (only for reported runs). It
  shows how the final report went, then where it went: *to this run's
  callback URL …* (a per-run `callback_url`) or *to the project's callback
  URL …*. A user name and password in the URL are hidden. In the
  [API](./api.md), the run's `callback.target` is `"run"` or `"project"` and
  `callback.url` is the per-run URL. The first part is one of:

  | Value | Meaning |
  |---|---|
  | `sending progress updates` | the run is still going |
  | `pending` | the run ended; the final report is being sent |
  | `delivered (HTTP 200)` | your receiver accepted the final report |
  | `failed (…)` | the final report did not arrive; the brackets show the HTTP code or error, for example `failed (HTTP 404)` or `failed (cannot decrypt callback token)` |
  | `skipped (no status callback URL set)` | the run had no callback URL of its own, and the project had none when the run ended |
  | `not sent` | the run ended but no report was recorded |

> **Note.** A webhook that answers `{"skipped": …}` (filtered push, or deploys
> paused) created **no run**, so no callback follows. Treat a `202` without
> `run_id` as "not deployed". After `{"checking": …}`, a run may still start
> when the check finds a change; it reports like any webhook run (to the
> `callback_url` sent with the call, else the project's Status callback URL).

### Common problems and fixes

| Problem | Fix |
|---|---|
| No reports arrive | Check that the run was started by a webhook or the API (panel deploys, auto-redeploys and env changes are not reported), and that it was sent a `callback_url` or the **Status callback URL** is set on that project |
| The webhook answers `422` with "callback_url must …" | The `callback_url` is not a valid absolute `https://` URL of at most 2000 characters. Fix it and call again; no run was started |
| The run page says `failed (…)` | The detail shows the HTTP code or connection error. Make sure the agent's server can reach the URL. A `4xx` other than 408/429 is not retried — fix the receiver and redeploy |
| Saving the URL says the host "is not allowed" | Link-local addresses (`169.254.*`, `fe80::`), `0.0.0.0`, `::` and `255.255.255.255` are blocked. Loopback (`127.0.0.1`) and LAN addresses are allowed |
| The receiver gets the same final status twice | Expected after a retry or an agent restart. Ignore repeats |
| The webhook answers `404` but the URL is right | The project is archived. Unarchive it on the **Settings** tab |
| A ZIP deploy fails with "disallowed loopback/link-local address" | The `zip_url` points at this server itself (`127.0.0.1`, `localhost`). Use the server's LAN address or another host |

## Queue behavior

Webhook runs **collapse**. When a new webhook run is queued, every older
webhook run of the same project that is still waiting in the queue is marked
`superseded`. Only the newest one runs. A run that has already started is not
touched.

Runs from the admin panel and the API (deploys, redeploys, recreates) never
collapse, and they never replace a webhook run.

> **What this means.** If you push five commits quickly, the agent builds the
> one that is running now and then only the newest commit. It does not build
> the three in between.

## Paused and archived projects

**Paused.** On the **Settings** tab, click **Pause deploys** to freeze a
project. The running stack stays up. Then:

- webhook calls answer `202` with `{"skipped": "deploys paused"}` and start
  no run;
- the [ops webhook](#ops-webhook)'s `recreate` and `rollback` answer `409`,
  unless you send `force=true`. Its `restart`, `stop` and `start` still work,
  because they deploy nothing;
- deploys from the admin panel still work;
- API deploy, redeploy and recreate answer `409` with the code
  `deploys_paused`, unless you send `"force": true`.

Click **Resume deploys** to let webhooks through again.

**Archived.** A webhook call to an archived project answers `404`, the same
as a wrong token. This includes the ops webhook. Click **Unarchive** on the **Settings** tab to turn the
webhook back on.

See [Operations](./operations.md).
