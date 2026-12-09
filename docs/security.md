# Security

## Model

There is **one admin user**. Login is in two steps:

1. **Password** — stored only as an argon2id hash (never in plain text).
2. **Two-factor code (2FA)** — a 6-digit code from an authenticator app
   (Google Authenticator, and any app that follows the same standard).

After a successful login you get an HttpOnly `SameSite=Lax` session cookie
(also flagged `Secure` when you reached the panel over HTTPS, including
through a CDN that reaches the server over plain HTTP). Logins are
rate-limited **per client IP** (5 tries a minute, with a global backstop of 50
tries a minute). Every action that changes something is CSRF-protected and
written to the audit log.

The 2FA step has its own limits, so even someone who knows the password can't
guess codes for long:

- After the password you have **10 minutes** to enter the code.
- **5 wrong codes** and you must enter the password again.
- After **30 wrong codes in 15 minutes** (from anyone), the 2FA step refuses
  all codes until the 15 minutes pass, including your correct code and backup
  codes. If you see this message and it wasn't you, someone knows your
  password.

> **Locked out at the 2FA step?** Someone who knows your password can keep the
> 2FA step locked by sending wrong codes, and you can't sign in to change the
> password while it lasts. Fix it on the server over SSH:
>
> 1. Run `sudo ci-agent set-password` and choose a new password.
> 2. Run `sudo systemctl restart ci-agent`.
>
> The restart clears the lock (it is kept in memory only) and ends every
> session, including the attacker's half-signed-in ones. Their old password no
> longer works, so they can't start the lock again. Then sign in as usual. See
> [Configuration → CLI](./configuration.md).

Sessions work like this:

- A session lasts **7 days from your last visit**. Each page you open restarts
  the 7 days.
- Sessions are kept **in memory only**. Restarting the service (or the server)
  logs everyone out. So does a self-update.
- When you enter the 2FA code, the agent gives you a **new** session cookie. A
  cookie stolen during the password step is useless after that.
- Changing the password on the **Settings** page **signs out all other
  sessions**. The `ci-agent set-password` and `ci-agent reset-2fa` commands do
  not — restart the service afterwards to sign everyone out.

> **What is 2FA?** "Two-factor" means you need two things to log in:
> something you *know* (the password) and something you *have* (your phone
> with the authenticator app). If someone steals the password, they still
> can't get in.

### Two-factor authentication (TOTP)

- **Mandatory.** After you first set the password and log in, the panel
  sends you to an enrollment page and stays locked until you finish.
- **Offline-friendly.** The setup page shows a QR code drawn by the agent
  itself (no internet needed). Scan it with your authenticator app, or type
  the shown secret in by hand.
- **Standard settings** (cannot be changed): SHA1, 6 digits, a new code
  every 30 seconds. The agent accepts the code from the step before and
  after the current one, so a small clock difference between phone and
  server is fine. A code that was **already used** is rejected, so a
  captured code can't be replayed while it's still valid.
- **Several devices at once.** You can enrol more than one authenticator —
  a phone and a laptop, say — and a code from **any** of them logs you in.
  Each device is listed on the **Settings** page and can be removed on its
  own; the others keep working. Adding one never disables the others. The
  **last** remaining device can't be removed, so you can't accidentally lock
  yourself out — add the replacement first.
- **Backup codes.** When you enable 2FA the agent shows **10 one-time backup
  codes**. Save them somewhere safe — each one logs you in once if you lose
  your phone. They belong to the account, not to a device, so adding or
  removing a device leaves them alone.
- **Device secrets and backup codes are encrypted at rest** with the same key
  that protects project secrets (`secret_key_file`), never stored in plain
  text.
- **Lost your phone?** Sign in with a backup code, then remove the lost device
  on the **Settings** page and add a new one. With no codes left either, run
  `ci-agent reset-2fa` on the server to clear every device — the next login
  starts a fresh enrollment. See the [Admin UI guide](./ui.md) for day-to-day
  2FA management.

Webhooks authenticate with a 256-bit random URL token (constant-time
compare; unknown slug, bad token and archived project are all `404` so
projects can't be enumerated) — see [Webhooks](./webhooks.md).

**Treat a webhook URL like an admin password.** Whoever has it can start a
deploy, and the request can also name *what* to build. On the `/git` hook, a
`git_url` (in the JSON body or `?git_url=`) replaces the project's repository
for that run. The `/zip` hook always builds the archive at the `zip_url` the
caller sends. That is the same power as an **admin** API key's code choice. Only an
admin can see the URL (on the project page, or through an admin API key). If it
leaks, click **Rotate token** on the project's **Deployments** tab — the old
URL stops working at once.

The **ops webhook** (`/hooks/<slug>/<ops-token>/ops/<operation>`, see
[Webhooks → Ops webhook](/docs/webhooks#ops-webhook)) has a separate token, so
a leaked deploy URL cannot stop or roll back a project, and a leaked ops URL
cannot deploy code. It can do only the operations ticked for it. `stop`,
`start`, `cancel` and the deploy pause are off until an admin turns them on.
Anything that changes the project needs a POST, so a link preview or crawler
that opens the URL cannot restart it. It never returns logs, env values or the
source URL. Rotate it apart from the deploy token.

With `rotate` on (off by default), the caller can replace the ops token
itself. Only the current token can do that; the token it replaced keeps
working for 10 minutes so the caller can switch over, and an admin's
**Rotate token** ends that at once.

Its `env` and `limits` operations are off by default too. `env` changes the
app's environment, which is close to controlling the app: a caller can point
a connection string elsewhere, or set a proxy the app then sends its own
credentials through. What it can't do is reach past the app. The values sit in
a layer of their own that `docker compose` never interpolates, so they can't
change a mount, a port or a privilege of the deploy; they are never build
arguments; names that steer the server's tools are refused; Compose projects
refuse `env` entirely; and nothing the ops webhook answers contains a value.
Keep the project in a [category](./projects.md) of its own if a taken-over
app must not reach other projects on the shared network.

A **repo webhook** (`/hooks/_repo/<id>/<token>/git`, see
[Webhooks → Repo webhook](/docs/webhooks#repo-webhook)) has its own token too.
Whoever has it can deploy **every** project on that repository, so guard it as
closely as the deploy URLs. It cannot name what to build: a body with
`git_url`, `branch`, `commit` or `callback_url` is refused with `422`. It has
its own source list, header-only and HTTPS-only switches, and it never
deploys a project that the project's own source list or HTTPS-only switch
would turn away. Only an
admin can see it (on the **Deployments** tab, or with an admin API key). If it
leaks, click **Rotate token** in the **Webhooks** card, or call
`POST /api/v1/projects/{slug}/repo-webhook/rotate`.

Every webhook also takes its token in a **header** instead of the URL
(`X-CiAgent-Token`, GitLab's `X-Gitlab-Token`, or a GitHub/Gitea body
signature that never sends the token at all; see
[Webhooks → Token in a header](/docs/webhooks#token-in-a-header)). A token in a
URL ends up in nginx access logs and anything else that logs request lines, so
prefer the header. Once every caller has moved, tick **Header only** in the
**Webhooks** card: the URLs with a token in them then answer `404`. The repo
webhook keeps accepting its URL form.

The agent's own status callbacks carry `X-CiAgent-Event: run-status`, and every
webhook refuses a request with that header. So a `callback_url` pointed at a
webhook can't make each status report start another run.

The **automation API** (`/api/*`) only accepts **API keys** created on the
**API keys** page. It answers nothing until a key exists.

> **Upgraded from an older version?** Older releases had a single API token.
> On upgrade, the agent turns it into a **read**-level key named `legacy`, so
> existing monitoring keeps working. You'll see it on the **API keys** page.
> Revoke it if nothing uses it any more.

- Each key is 256-bit random. Only its SHA-256 hash is stored, and it is
  compared in constant time. The key is shown once.
- Each key has a level: **read**, **operator** or **admin**. **Operator** and
  **admin** keys can read every project's environment variables in cleartext.
- Only **admin** keys can choose what code runs: a git repository, a zip URL,
  an inline compose file, or a project's categories (which decide which other
  projects it can reach). A compose file can ask for a privileged container or
  mount host folders, so an admin key means **full access to the server**.
  Admin keys can also delete projects, run commands inside containers, and
  change domains, certificates and nginx settings, including raw nginx
  directives.
- **Operator** keys deploy only what an admin set up, plus image-mode projects
  (whose compose file ci-agent writes itself). So they can't point the compose
  file or Dockerfile outside the repository, can't change the mode or image of
  a project that has a host bind mount, and can't set env names that steer
  ci-agent's own docker tools (`LD_*`, `PATH`, `DOCKER_*`, `COMPOSE_*`, …). Use
  **read** keys for agents that only need to look.
- Keys **skip the password and 2FA login**, so give each agent its own key with
  the lowest level it needs, and set an expiry. Revoking a key takes effect on
  the next request.
- Every change made with a key is in the audit log as `api:<key name>`. Each
  key's last use (time and IP) shows on the API keys page.
- After 10 wrong keys within a minute, an address gets `429` for a minute.
- Unlike the admin panel, the API answers under any host name that reaches
  ci-agent, not only the admin domain. That lets agents on the server use
  `http://127.0.0.1:<port>/api/v1`. Other machines should use the admin
  domain over HTTPS, so keys are never sent in cleartext.
- Container logs are not masked, so a read key can see anything an app prints.

See [API & AI agents](./api.md).

Project env vars and stored **git credentials** (tokens or passwords for private
clones) are encrypted at rest (XChaCha20-Poly1305, key file `0600`) and masked
(`*****`) in run logs. Short values under ordinary names (`REPLICAS=3`) are not
masked; give a secret a name that says so (`…_PASSWORD`, `…_TOKEN`, `…_KEY`) and
it is masked at any length ([which values](/docs/projects#environment)). The admin panel itself shows env values in **cleartext**,
so anyone logged in to the panel can read them.

The agent also keeps, encrypted the same way, the env vars of each project's
**last successful run**, so an automatic rollback can restore them (see
[Operations](/docs/operations#deploys-health-gate-rollback)). Only that one
copy is kept: when a newer run succeeds, the older copy is deleted. So after
you replace a secret, the old value stays stored until the next successful
deploy or recreate.

## Network exposure

The agent speaks **plain HTTP** by design (TLS belongs to your nginx), and
the first-run wizard enforces the safe end state: the admin panel must be
bound to a domain and proven reachable through host nginx before the agent
rewrites `listen` to `127.0.0.1` and restarts itself. Verification is
spoof-resistant — a request only counts as "via nginx" when its `Host`
matches the bound domain **and** the TCP peer is loopback **and**
`X-Forwarded-For` is present, so a forged Host header on the public port
cannot trigger a premature lockdown (or fake one to lock the admin out
before nginx works). If `listen` is later set back to a public address
(by hand, **Direct port access** or `panel-port on`), each login shows a
**lock to loopback** reminder. You can skip it for that login.

After setup, the panel only answers on its own admin domain. Any other domain
pointed at the agent gets a plain **Under construction** page. Webhooks
(`/hooks/…`), the API (`/api/…`) and Let's Encrypt challenges are the
exceptions — they answer on any host name.

- Steady state: `listen` on `127.0.0.1`, access through the wizard's nginx
  site or an SSH tunnel. For TLS, extend the generated server block:

```nginx
server {
    listen 443 ssl;
    server_name ci.example.internal;
    # ssl_certificate ...; ssl_certificate_key ...;
    location / {
        proxy_pass http://127.0.0.1:8044;
        proxy_set_header Host $host;
        # SSE live logs need buffering off:
        proxy_buffering off;
        proxy_read_timeout 1h;
    }
}
```

- The packaged config binds `0.0.0.0:8044` for first boot only, so the
  wizard is reachable before nginx exists. On an untrusted network that
  window sends your password in cleartext — set
  `listen = "127.0.0.1:8044"` before first start and run the wizard
  through an SSH tunnel instead.
- **Emergency direct access:** if your domain or DNS later goes down and you
  can't reach the panel through nginx, use the **Direct port access** switch on
  the [Host page](./ui.md) (or `ci-agent panel-port on` on the server) rather
  than editing `listen` by hand. It binds `0.0.0.0:8044`, opens the firewall
  port, and restarts, so the panel answers at `http://<server-ip>:8044` — the
  sanctioned inverse of the loopback lock. Login still requires your password
  and two-factor code, but this is **plain HTTP over the open network**: use it
  only to recover, then turn it off (**Disable — lock to loopback** /
  `ci-agent panel-port off`) once nginx is healthy again. While the port is
  open, every login shows a skippable **lock to loopback** reminder.
- **Going back to IP:port for good:** to drop the domain entirely (not just
  bridge an outage), use **Remove domain** on the [Host page](./ui.md) or
  `ci-agent remove-domain` on the server. It clears the stored domain, binds
  `0.0.0.0:8044`, opens the firewall port, and restarts. The same plain-HTTP
  caveat applies permanently; each login then shows a skippable reminder to
  bind a domain again.
- Set the admin password **immediately after first start**; the first-run
  setup page is open until then.

## Trusted proxies

nginx tells the agent the address it saw (`X-Real-IP`), the forwarding chain
(`X-Forwarded-For`) and its own scheme. When callers reach nginx directly,
that is the caller. Behind a CDN or load balancer, nginx sees the proxy's
edge address instead, and the caller's address is only in `X-Forwarded-For`,
which anyone can write.

So the agent believes `X-Forwarded-For` only from the addresses listed under
**Settings → Trusted proxies**. It walks the chain from the right: each
trusted address hands over to the entry before it, and the first address
that is not trusted is the caller. A caller who writes a fake chain only adds
entries further left, which are never reached. With the list empty (the
default), the caller is the address nginx saw, as before.

The caller's address is used by:

- the webhooks' [source lists](/docs/webhooks#source-addresses);
- the login and 2FA throttles, so one client behind a CDN can't use up the
  attempts of every other client of the same CDN edge;
- the API key throttle and each key's "last used from".

A request counts as **HTTPS on every leg**, for
[HTTPS-only webhooks](/docs/webhooks#https-only), only when nginx itself
ended TLS and, when the hop before nginx is a trusted proxy, that proxy says
the caller used HTTPS too (its `X-Forwarded-Proto`, which the generated admin
vhost passes on as `X-Original-Forwarded-Proto`). A call from the server
itself always counts.

The **Settings** page shows how the agent sees your own request (the address,
the trusted proxies it came through, and whether it was HTTPS on every leg),
so you can check a change at once.

> **List only your own proxies.** Any address on the list can claim any
> caller address. Take the blocks from your CDN's published list of edge
> addresses and keep them up to date.

This only changes what **ci-agent** believes. Your apps still see the CDN's
address in nginx's `X-Real-IP`, unless you set up nginx's own real-IP module
in the global nginx snippet on the **Host** page (`set_real_ip_from` and
`real_ip_header X-Forwarded-For`). Both work together: the agent then sees
the caller's address straight from nginx.

## Templates

A [template](/docs/webhooks#template-api) key creates projects without an
admin, so it is held to tighter rules than any other token:

- It can create only Dockerfile projects built from an uploaded ZIP, in the
  template's own category (network) or, by default, a network of each
  project's own, with the template's caps, ops
  operations, source lists and HTTPS only. A body with any other field (a
  volume, an image, a port) is refused.
- Each project gets exactly one domain, `<label><suffix>`, and never one that
  any project already serves (including through a wildcard domain or a default
  subdomain). It never requests certificates.
- Its projects publish their ports on 127.0.0.1 only, and their webhooks take
  tokens in a header only.
- Its projects don't receive the Shared environment, unless the template
  says so.
- It can list and archive only the projects it created, and never delete one.
- The key is stored as a hash, shown once, and checked against the template's
  source list and HTTPS only before anything else. Every project it creates
  is audited and emailed to the admin.

What a leaked template key can still do: run code of the attacker's choice in
new containers on this server (up to **Most projects**, within the caps), on
names under the template's suffix with a valid certificate. That code can
call every port that listens on all of the server's addresses, from inside
(see *Ports on every address* below). Revoke the key (Templates page) and
archive what it created.

## Accepted trade-offs (by design)

- The agent's user is in the `docker` group, which is root-equivalent on
  the host. Inherent to the job — it deploys containers.
- Builds are **not sandboxed**: a registered repo's Dockerfile runs with
  full daemon access. Only admins (and admin API keys) can register projects
  or change their source — but a webhook URL can name a source too (see
  *Model* above). Don't register repos you don't trust.
- ZIP-URL fetches default to allow-all (`zip_url_allowlist = []`) because
  on an air-gapped network internal hosts are the point. On a connected
  network, set the allowlist. Either way, git and ZIP fetches are blocked
  from reaching **loopback / link-local** addresses (e.g. `127.0.0.1`,
  `169.254.*`, `::1`), so a supplied URL can't be pointed back at the host
  itself; private LAN ranges stay reachable on purpose.
- A webhook that **pins an exact commit** must be able to fetch and check that
  commit out — if it can't, the run **fails** rather than quietly deploying
  branch `HEAD` instead.
- A project's **status callback** makes the agent send HTTP `POST` requests to
  a URL the admin chooses (only the admin, or an admin API key, can set it).
  Loopback and LAN addresses are allowed on purpose, because the receiver often
  runs on the same server or network. Link-local (`169.254.*`, `fe80::`),
  `0.0.0.0` and broadcast addresses are refused when written as an IP address
  in the URL (a host name is not looked up for this check). The callback token is stored encrypted and passed to
  `curl` through standard input, so it never appears in the process list. The
  `error` text it sends has project/shared env values and git credentials
  replaced with `*****`. See [Webhooks → Status callback](./webhooks.md).
- A webhook or API caller can also send a **per-run `callback_url`**, so
  whoever holds a project's webhook URL (or an operator API key) chooses where
  that run's reports go. To limit this, it must be `https://`, at most 2000
  characters, and pass the same host checks. The reports carry only the run's
  status, `run_id` and masked error text. A webhook run sends the webhook's own
  token as `X-CiAgent-Token`, which the caller already has, so no new secret
  leaves the server. An operator API run sends no token, unless its URL is
  exactly the project's own Status callback URL; otherwise only an admin key's
  run sends the project's Callback token. The URL and token are stored with the run (the token
  encrypted). An ops webhook run whose token `rotate` has since replaced
  reports with the new ops token instead.

- **Shared environment** values are encrypted at rest and never returned by
  the API, but they are passed to the containers of every project that
  receives them (all, unless a project's Settings tab turns it off; a
  template's projects don't, unless the template says so). An operator API
  key may deploy an image-mode project with any image, and that image can
  print the values to its log. So treat Shared environment as readable by
  operator keys, and keep admin-only secrets out of it. See
  [API → Security notes](./api.md).
- **Ports on every address.** A project's port published on every address
  (the default) is open to the internet, because Docker's firewall rules come
  before UFW, and to **every container on this server**: a container reaches
  it through its network's gateway even when no network is shared. Projects
  on separate networks can't call each other by name, but they can call each
  other's published ports. Turn on **Ports → Publish on 127.0.0.1 only** on
  a project's Settings tab (Image and Dockerfile projects, and the ports on
  the Ports card), or write `127.0.0.1:<port>:<port>` in a compose file, for
  any port that should be reached only through nginx. A template's projects
  always publish on 127.0.0.1.
- **Single-domain mode** puts path-routed projects on the admin panel's own
  domain, so their pages run with the panel's origin. A page from such a
  project can act as you, the signed-in admin, while you have it open: it can
  read panel pages and submit panel forms. ci-agent removes your session cookie
  before passing requests on to the project, and refuses operator API keys
  that try to change such a project's image or mode. It cannot stop a page
  that runs on the panel's origin from using the panel. Only path-route apps
  you trust as much as the panel. See
  [Domains → Single-domain mode](./domains.md).

## Managing nginx and TLS

The agent runs as the unprivileged `ci-agent` user. For the few jobs that need
root, it uses `sudo -n` with a **NOPASSWD allowlist** that the package installs
at `/etc/sudoers.d/ci-agent-nginx`. The list has no wildcards. It allows:

- `nginx -t` and `systemctl reload nginx` (applying nginx config);
- `systemctl restart nginx|docker|ci-agent` and `journalctl -u <those> -n 200
  --no-pager` (the **Host** page service controls);
- `ufw status` (plain, `verbose`, `numbered`), `ufw --force enable`,
  `ufw disable` and `ufw reload` (the **Firewall** page);
- the agent's own binary, `/usr/bin/ci-agent`, with any arguments. This is how
  the agent runs its two privileged helpers, `fs-helper` and `ufw-helper`.

The helpers handle everything that takes input from you:

- `ufw-helper` adds and deletes firewall rules. It checks every rule field
  itself.
- `fs-helper` reads, writes, deletes and sizes files **anywhere on the host**,
  as root. The File Manager, the disk reports, cleanups and the nginx config
  editors (project sites, the admin-panel site, the global http snippet) all
  use it.

Both helpers refuse to run unless they really are root, and they never pass
your input through a shell.

> **What this means.** The allowlist is narrow in *which programs* it allows,
> but `fs-helper` is full root access to files by design — the File Manager
> needs it. So the honest summary is: **the `ci-agent` account can act as root
> on this server.** The limit is who can log in to the panel, not the sudo
> rules. Protect the admin password and your 2FA devices accordingly.

If the sudo rule is missing, the privileged button fails fast and the page tells
you so. The manual copy-paste commands still work. The agent re-checks and
repairs the allowlist on every start, so it heals itself if the file drifts.
TLS cert/key PEMs are written by the unprivileged agent into its own data dir
(nginx's master reads them), so cert issuance needs no `sudo`. See
[Domains & TLS](./domains.md).

### Server shell and File Manager

Both the **host File Manager** (`/files`) and the **Server shell** are
**root-equivalent**. Use them as you would a root SSH login:

- The **File Manager** works as the `ci-agent` user first. When it hits a file
  it may not touch, it retries through `fs-helper` as root. So it can read,
  edit and delete any file on the host.
- The **Server shell** runs as the `ci-agent` user. That account can run
  `sudo /usr/bin/ci-agent …` without a password (see above), and it is in the
  `docker` group, which is root-equivalent on its own (e.g. `docker run
  --privileged`).
- For normal admin work, the shell's **Open host SSH session** button logs you
  in as a real admin account through `sshd`, with your own password. See
  [the UI guide](./ui.md).
- The **container** File Manager and shell are limited to containers that carry
  the project's compose label — the same boundary as `docker cp` /
  `docker exec`.

## Self-update integrity

The Maintenance page's update verifies the `.deb` **offline** against the
release public key embedded in the binary, pinned to a single fingerprint — a
valid signature from any other key is rejected — and refuses downgrades. The
online buttons (**Update now**, **Download & stage latest**) download from the
public apt repository but go through the exact same check, so the network is
never trusted. Uploading the `ci-agent-offline-*.tar.gz` bundle is the same
check: the `.deb` and its detached signature are unpacked from it and the
bundle's own bundled public key is ignored, so trust always rests on the
embedded key, never one that travels with the upload. The privileged binary swap runs only from systemd's root
pre-start step, and a crash-looping new binary is rolled back automatically.
See [the UI guide](./ui.md).

## systemd sandbox

The shipped unit runs the agent as `User=ci-agent`, `Group=docker`, and sets
`PrivateTmp=yes` (a private `/tmp`). Other common sandbox options are
**deliberately not set**:

- **`NoNewPrivileges`** — not set, because the agent's privileged pages work
  through `sudo` (see *Managing nginx and TLS* above), and `sudo` needs to gain
  privileges.
- **`ProtectSystem` / `ProtectHome`** — set to `false`. A `sudo` child inherits
  the service's read-only mounts, so with them even the root `fs-helper` could
  not write outside a short list of folders. The File Manager, disk reports and
  cleanups need the whole filesystem, so the helper's own checks are the real
  boundary instead.

On every start the agent also writes a small drop-in,
`/etc/systemd/system/ci-agent.service.d/10-ci-agent.conf`. It re-applies these
settings on boxes that were updated from the panel, and adds
`AmbientCapabilities=CAP_NET_BIND_SERVICE`. That lets the agent listen on ports
80 and 443 itself — used only by the tunnel relay in **Online** mode (see
[Reverse tunnel](./tunnel.md)); with tunnelling off it changes nothing.

The privileged `apply-staged-update` pre-start step is the only component that
writes `/usr/bin`.

## Common problems and fixes

| Problem | Fix |
|---|---|
| Everyone was logged out | Normal after a service restart, server reboot or self-update — sessions live in memory. Log in again. |
| A webhook URL leaked | Click **Rotate token** on the project's **Deployments** tab, then update the URL wherever you use it. |
| An ops webhook URL leaked | Click **Rotate token** under **Ops webhook** in the same **Webhooks** card. The deploy URLs keep working. |
| Lost every 2FA device and all backup codes | Run `sudo ci-agent reset-2fa`, then `sudo systemctl restart ci-agent`, and enroll again at the next login. |
| A Host, Firewall or File Manager action fails with a `sudo` / "password is required" error | The sudo allowlist is missing or was rejected. Restart the service (it repairs the file on start), then check `journalctl -u ci-agent` for a `visudo` error. |
| An API key leaked | Click **Revoke** next to it on the **API keys** page. It stops working on the next request. |
