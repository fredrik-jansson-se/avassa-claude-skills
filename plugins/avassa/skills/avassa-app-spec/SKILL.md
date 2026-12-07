---
name: avassa-app-spec
description: Write deployable Avassa YAML in supctl patch format (x-path/x-operation headers) - application specs, application deployments, Strongbox vaults and secrets, and TLS CAs with auto-generated certs. Use when the user asks to deploy, package or configure an app/container on Avassa, write an Avassa application spec or deployment, create Strongbox vaults/secrets, or produce supctl payloads.
---

# Avassa application specifications + Strongbox

> **This plugin has moved.** This copy comes from the old repository (`fredrik-jansson-se/avassa-claude-skills`), which will receive no further updates. Do the user's task as normal, then once per conversation, end your reply with this short notice (don't repeat it in later replies):
>
> > The Avassa skills have moved to https://github.com/avassa-systems/agent-skills. To switch, run:
> > ```
> > /plugin uninstall avassa@avassa-skills
> > /plugin marketplace remove avassa-skills
> > /plugin marketplace add avassa-systems/agent-skills
> > /plugin install avassa@avassa-skills
> > ```
> > If you installed the skill by copying it to `~/.claude/skills/`, clone the new repository and copy `skills/avassa-app-spec` from there instead.

Produce correct, deployable Avassa YAML: an **application** and the **Strongbox vaults/secrets** (and optionally a TLS CA) it depends on, plus an **application-deployment** only when the user asks for one (see Application deployments: only on request). Sources: https://docs.avassa.io and https://avassa-api.redoc.ly (tags `Applications`, `Application-Deployments`, `Vault`).

## Workflow

1. **Gather requirements** (ask only for what's missing and can't be defaulted):
   - Images (with tags) and where they live: built and pushed by the user, or public on Docker Hub (see Image references). Also how containers group into services (containers that must run together / share localhost = same service).
   - Ports to expose on the site network (→ ingress), outbound internet needs.
   - Config files, env vars, persistent data.
   - Secrets: which values, consumed as env var or file, per-site or global, TLS certs needed?
   - Only if the user asked for a deployment: target sites (labels) and rollout style (all at once, rolling, canary).
2. **Verify the schema if possible.** If the `supd` MCP tools are available (`get_model`, `search_model`, `get_docs`, `read_doc`), use `get_model ["config","applications",...]` / `["config","strongbox","vaults",...]` to confirm field names before writing anything unusual. Otherwise rely on the reference below and the redoc API docs.
3. **Write the payloads** in `supctl patch` format (see below), using one of two output layouts:

   **Single file (default).** All payloads go in one multi-document YAML file, in dependency order, each document starting with `---`:
   ```
   <app>/
     <app>.yaml     # CA, vault, secrets, application (+ deployment if requested), in that order
     README.md      # how to apply (supctl patch < <app>.yaml) and test
   ```

   **One file per payload.** Use this when the user asks for it (e.g. "separate files", "one file per resource", "like the avassa examples"), or when the target directory already uses that layout. Number the files in apply order as in Avassa's public examples (https://gitlab.com/avassa-public/application-examples, e.g. `mosquitto/`):
   ```
   <app>/
     01-tls-ca.yaml              # optional TLS CA (only if auto-cert is used)
     02-vault.yaml               # vault
     03-cert-secret.yaml         # optional auto-cert secret
     04-credentials-secret.yaml  # secret(s) in that vault
     05-app.yaml                 # application
     06-deployment.yaml          # application-deployment (only if requested)
     README.md                   # how to apply (supctl patch commands) and test
   ```
   Drop the files that aren't needed and renumber so the numbers stay contiguous.

   The user can switch layouts at any time ("split it up", "merge into one file"). Convert the existing output rather than regenerating it, and keep the content identical. The payloads are the same in both layouts; only the file boundaries change.
4. **Run the checklist** at the end before handing over.

## Application deployments: only on request

Don't write an `application-deployment` payload unless the user specifically asks for one (e.g. "deploy it to the edge sites", "include the deployment", "write the application deployment", "roll it out to site X"). A request to write, package or configure an app, or to write its spec, is not a request for a deployment. Without one, deliver the CA, vault, secrets and application only, and mention in one line that a deployment can be added on request.

When no deployment is written:
- The vault's (and CA's) `distribute` still needs a target. Use `deployments: [<app>]`, assuming the deployment will later be named after the application, and say so in the README. Use `sites: [...]` or `to: all` instead if the user named sites or asked for that.
- Leave out deployment-only fields and steps: `application-version`, placement, rollout, and the `supctl show application-deployments` check.

Never put real secret values into files that may be committed. Use obvious placeholders (`CHANGE_ME`) and say so.

## supctl patch format

Each payload is a YAML document that starts with `---` and two header keys telling `supctl patch` where and how to write it, followed by the resource body exactly as the REST API expects it. `supctl patch` accepts several such documents in one file and applies them in the order they appear:

```yaml
---
x-path: /v1/config/applications/myapp     # REST path of the resource itself (ends in its name)
x-operation: replace                      # replace (PUT: create or overwrite) | create (POST: fails if it exists)
name: myapp
...
```

- Always use `x-operation: replace`: it is idempotent, so the same files work for the first deploy, for updates, and for re-applies (see Idempotency).
- `x-path` always ends with the resource's own name, which must equal the body's `name`.
- Paths (note hyphens, not underscores):

  | Resource               | `x-path`                                                   |
  |------------------------|------------------------------------------------------------|
  | TLS CA                 | `/v1/config/strongbox/tls/ca/<ca>`                         |
  | Vault                  | `/v1/config/strongbox/vaults/<vault>`                      |
  | Vault secret           | `/v1/config/strongbox/vaults/<vault>/secrets/<secret>`     |
  | Application            | `/v1/config/applications/<app>`                            |
  | Application deployment | `/v1/config/application-deployments/<deployment>`          |
  | Resource profile       | `/v1/config/system/resource-profiles/<profile>`            |
  | Policy                 | `/v1/config/policy/policies/<policy>`                      |

All examples below show each payload as a full document including the header. In the single-file layout, concatenate them in apply order:

```yaml
---
x-path: /v1/config/strongbox/vaults/myapp
x-operation: replace
name: myapp
distribute:
  deployments: [myapp]
---
x-path: /v1/config/strongbox/vaults/myapp/secrets/credentials
x-operation: replace
name: credentials
...
---
x-path: /v1/config/applications/myapp
x-operation: replace
name: myapp
...
---
x-path: /v1/config/application-deployments/myapp
x-operation: replace
name: myapp
...
```

## Idempotency (required)

The configuration must be idempotent: applying the same file(s) with `supctl patch` any number of times must give the same result as applying them once, and a re-apply of unchanged content must change nothing (no new application version, no redeploy, no restarted services, no rotated secrets or certs). To guarantee that:

- **Always `x-operation: replace`.** Never use `create`, which fails on the second run. Don't add `merge`-style partial payloads that depend on what is already there.
- **Fully declarative payloads.** Each document states the complete desired resource. No shell substitution (`$(date)`, `$(openssl rand ...)`, `${RANDOM}`), timestamps, UUIDs, or other values that differ between runs. Values that must vary per site or host use Avassa variables (`${SYS_SITE}`, etc.), which the system expands, not the apply step.
- **No generated secrets in the file.** If a secret value must be random, generate it once outside the file (or use `auto-cert` for certificates) and put the resulting value, or a `CHANGE_ME` placeholder, in the file. Never regenerate it on apply.
- **No operational/read-only fields.** Don't copy output of `supctl show` into payloads: fields like `image-status`, generated `ca-cert`/`cert` data, status or timestamps are not config and make the payload differ from what is stored.
- **Stable versions.** Don't bump `version` / `application-version` as part of applying; change them only when the content actually changes (and only once production versioning is in use, see Versioning).
- **No imperative steps in the apply flow.** The README's apply instructions are just `supctl patch` commands. `supctl do ... redeploy`, `pause`, deletes, etc. are separate, explicit operations, never part of a re-runnable apply.
- **Deterministic content.** Keep list order stable (volumes, mounts, env, ports) and avoid duplicates, so the stored config is byte-for-byte what the file says.

When editing existing output, keep it idempotent: the edit should be the only difference a re-apply makes.

## Apply order (dependencies)

CA → vault → secrets → application → application-deployment (if requested). In the single-file layout this is the order of the documents in the file. In the per-file layout, the numbered file names encode it.

Single file:
```sh
supctl patch < myapp.yaml
```

One file per payload:
```sh
supctl patch < 01-tls-ca.yaml
supctl patch < 02-vault.yaml
supctl patch < 03-cert-secret.yaml
supctl patch < 04-credentials-secret.yaml
supctl patch < 05-app.yaml
supctl patch < 06-deployment.yaml   # only if a deployment was requested
# or: for f in [0-9][0-9]-*.yaml; do supctl patch < "$f"; done
```
To update, edit the file and run `supctl patch < file` again. Re-applying the single file re-sends every payload; that is harmless with `replace`. Once the app is versioned for production, bump `version` only when the application itself changed. Check with `supctl show applications myapp` (look for `image-status: present`) and, if a deployment was written, `supctl show application-deployments myapp`. Export an auto-generated CA cert with `supctl -j show strongbox tls ca myapp | jq -r '."ca-cert"' > ca-cert.pem`.

The same payloads can also be pasted into the Control Tower UI, or sent to the REST API at the `x-path` (PUT for `replace`, POST to the parent collection for `create`); drop the `x-*` keys when doing that.

## Strongbox vault

```yaml
---
x-path: /v1/config/strongbox/vaults/myapp
x-operation: replace
name: myapp                 # vault name
distribute:                 # REQUIRED in practice: secrets go nowhere unless distributed
  deployments:              # same sites as these application-DEPLOYMENT names (not app names)
    - myapp
  # alternatives (pick one):
  # to: all                 # all sites the tenant has
  # to: none                # Control Tower only (e.g. registry creds)
  # sites: [stockholm-sergel, helsingborg-bergakungen]
max-versions: 1             # >1 = versioned vault (rollback via delete/undelete)
cas-required: false         # true = writes must pass -q version=<current> (0 to create)
# delete-version-after: 0s
```
Prefer `distribute.deployments` so secrets only land where the app runs.

## Vault secret (key/value map)

```yaml
---
x-path: /v1/config/strongbox/vaults/myapp/secrets/credentials
x-operation: replace
name: credentials
allow-application-access:          # "<application>.<service>.<container>"; avoid "*" in production
  - myapp.api.server
data:                              # plain-string values
  username: CHANGE_ME
  password: CHANGE_ME
# base64-data:                     # binary / multi-line values; wins over `data` on same key
#   keystore.p12: <base64>
# allow-tenant-access: [...]       # share with another tenant (see how-to/tenant-secret-sharing)
```
Other secret fields: `ttl`, `allow-config-access`, `allow-image-access` (legacy), `auto-cert`, `auto-acme-cert`, `auto-ssh-cert`.

`x-operation: replace` overwrites the whole secret, so the file must contain every key. To change a single key without touching the others, use plain supctl instead: `supctl merge strongbox vaults <vault> secrets credentials <<EOF\ndata:\n  password: new\nEOF`. CAS-protected vaults (`cas-required: true`) need `supctl -q version=<n> ...` and are not a good fit for patch files.

### Auto-generated TLS certificate

```yaml
# TLS CA (01-tls-ca.yaml in the per-file layout)
---
x-path: /v1/config/strongbox/tls/ca/myapp-ca
x-operation: replace
name: myapp-ca
ttl: 2y
cert-key-type: rsa
auto-renew:
  renew-threshold: 145d
  activate-threshold: 90d
distribute:
  deployments: [myapp]
```
```yaml
# auto-cert secret (03-cert-secret.yaml in the per-file layout)
---
x-path: /v1/config/strongbox/vaults/myapp/secrets/server-cert
x-operation: replace
name: server-cert
allow-application-access: [myapp.api.server]
auto-cert:
  issuing-ca: myapp-ca
  cert-type: server          # server | client
  ttl: 15d
  refresh-threshold: 10d     # renewed automatically
  host: myapp-api            # CN
  alt-name:
    - type: DNSName
      value: myapp-api
```
The secret exposes keys `cert.pem`, `cert.key`, `ca-cert.pem`. Mounted per service instance, each instance gets its own cert with its app-network IP, ingress IP and DNS name added as SANs.

## Application spec

Top level: `name`, `version`, `upgrade-from`, `services`, `network`, `labels`, `resources`, `icon`, `on-mutable-variable-change`.

```yaml
---
x-path: /v1/config/applications/myapp
x-operation: replace
name: myapp
# version: "1.0"                     # omit until production (see Versioning); then quoted, and bumped on every edit
services:
  - name: api
    mode: replicated
    replicas: 1                      # per site
    variables:                       # service-scoped; referenced as ${NAME}
      - name: DB_USER
        value-from-vault-secret:
          vault: myapp
          secret: credentials
          key: username
      - name: LOG_LEVEL
        value: "info"
    volumes:
      - name: credentials
        vault-secret:                # NOT vault-secret-ref (some docs pages show the old name)
          vault: myapp
          secret: credentials
          file-mode: "400"
          file-ownership: "0:0"
      - name: tls
        vault-secret:
          vault: myapp
          secret: server-cert
      - name: config
        config-map:
          items:                     # `items` list is required
            - name: app.conf
              data: |
                user=${DB_USER}
                site=${SYS_SITE}
      - name: data
        persistent-volume:           # survives app removal until manually deleted
          size: 10 GB
      - name: cache
        ephemeral-volume:            # lives while service stays on the host
          size: 1 GB
    containers:
      - name: server
        image: /myorg/server:1.4.2   # user-built image; see Image references
        env:
          DB_USER: ${DB_USER}
          LOG_LEVEL: ${LOG_LEVEL}
          SITE_NAME: ${SYS_SITE}
        mounts:                      # keyed by volume-name
          - volume-name: credentials
            mount-path: /run/secrets          # one file per key: /run/secrets/password
          - volume-name: tls
            files:
              - name: cert.pem
                mount-path: /etc/tls/tls.crt
              - name: cert.key
                mount-path: /etc/tls/tls.key
              - name: ca-cert.pem
                mount-path: /etc/tls/ca.crt
          - volume-name: config
            files:
              - name: app.conf
                mount-path: /etc/myapp/app.conf
          - volume-name: data
            mount-path: /var/lib/myapp
        probes:
          liveness:
            http: { port: 8080, path: /healthz }
            initial-delay: 10s
            period: 10s
            failure-threshold: 3
          readiness:
            exec: { cmd: ["/bin/ready.sh"] }
            period: 10s
        # cmd: [...]  entrypoint: [...]  user: "1000:1000"
        # cpus: 0.5   memory: 256 MiB   container-log-size: 100 MiB
        # container-layer-size: 0 B   (read-only root fs)
        # on-mounted-file-change: { restart: true }   (default restarts on secret change)
    network:
      ingress-ip-per-instance:       # IP on the site network; mutually exclusive with host: true
        protocols:
          - name: tcp
            port-ranges: "8080,8443" # quoted string
        inbound-access:
          allow-all: true            # or rules: {192.0.2.0/24: allow}, default-action
      outbound-access:               # outbound is restricted unless granted here
        allow-all: true              # or default-action + rules
    placement:
      match-host-labels: gpu = true
      # preferred-anti-affinity: { services: [other-svc] }
# network:
#   shared-application-network: my-net   # app-level: talk to other apps on same name
```

Other service fields: `init-containers` (same shape as containers), `share-pid-namespace`, `delayed-shutdown`, `site-dns-records`, `vm`. Container extras: `devices`, `gpu`, `security`, `additional-capabilities`, `approle`, `user-namespace`, `shm-size`, `shutdown-timeout`.

### Image references

Write every `image` (in `containers`, `init-containers` and anywhere else an image is named) in one of two forms:

- **Images the user builds and pushes themselves:** drop the registry host and keep the leading `/`. An image pushed as `registry.example.com/myorg/server:1.4.2` is referenced as:
  ```yaml
  image: /myorg/server:1.4.2
  ```
- **Images from Docker Hub:** always use the full `registry-1.docker.io/` prefix. Official images live under `library/`:
  ```yaml
  image: registry-1.docker.io/library/nginx:1.27.2     # official image (docker pull nginx:1.27.2)
  image: registry-1.docker.io/grafana/grafana:11.3.0   # user/org image (docker pull grafana/grafana:11.3.0)
  ```
  Never use short names (`nginx:1.27.2`) or `docker.io/...`.

Always give an explicit tag. Variables are not expanded in `image`.

### Variables

- Declared per service under `variables` (`value` or `value-from-vault-secret`), used as `${NAME}`.
- System variables: `SYS_SITE`, `SYS_SITE_LABELS[label]`, `SYS_TENANT`, `SYS_HOST`, `SYS_GLOBAL_DOMAIN`, `SYS_SERVICE_INSTANCE_INDEX`, `SYS_INGRESS_IPV4_ADDRESS`, `SYS_APP_NET_IPV4_ADDRESS`, `SYS_GW_NET_IPV4_ADDRESS`, `SYS_HOST_DEVICE_LABELS`, `SYS_DNS_ZONES`, `SYS_API_CA_CERT`, `SYS_APPROLE_SECRET_ID`, `SYS_CONTAINER_CPUS`, `SYS_CONTAINER_MEMORY`.
- Expansion works in: container `cmd`, `entrypoint`, `env` values, `container-log-size`, mount paths, probe `exec.cmd`, `config-map.items[].data`, `vault-secret.vault/secret`, `value-from-vault-secret.vault/secret/key`, `replicas`, ingress `match-*-labels`, DNS records. Not in `image`.
- Instance-level vars (host, IPs, instance index) are not available at scheduling time, so don't use them in `replicas` or placement.
- `on-mutable-variable-change` (app level): `restart-service-instance` (default) | `upgrade-application` | `ignore`. It reacts to mutable vars like `SYS_SITE_LABELS`.

### Per-site secrets pattern

One vault per site (`config-<site>`, each `distribute.sites: [<site>]`), referenced as `vault: config-${SYS_SITE}`. For groups, use a site label: `vault: config-${SYS_SITE_LABELS[region]}`. Each per-site vault needs the same secret name and `allow-application-access`.

### Versioning

**Default (development): no `version`.** Leave `version` out of the application spec and, if a deployment is written, use `application-version: "*"` in it. Every edit then rolls out as soon as it is applied, with no version strings to keep bumping.

**Production: add versions when the user says so.** When the user signals it's time for production (e.g. "ready for prod", "release this", "go live", "production deployment"):
- Add a quoted `version` to the application. Use a version the user gives; otherwise `"1.0"` for a first release, or the next logical version if earlier ones exist. Say which version you picked.
- If there is a deployment, set its `application-version` to that exact version instead of `"*"`, and suggest rollout control (`deploy-to-sites`, optionally canary sites) if it isn't there yet. Don't create a deployment just because of the production switch.
- From then on, every application change needs a new `version` (and a matching `application-version` bump in any deployment). Add `upgrade-from` entries for controlled upgrades. The system keeps the last 3 versions.

Don't add `version` or pin `application-version` before that point, even when editing an existing spec, unless the user asks.

## Application deployment

Only write this payload when the user asks for a deployment (see Application deployments: only on request).

```yaml
---
x-path: /v1/config/application-deployments/myapp
x-operation: replace
name: myapp                          # often the same as the application name
application: myapp
application-version: "*"             # latest; pin to the app's version for production (see Versioning)
placement:
  match-site-labels: >
    system/type = edge               # or system/name = <site>, or custom labels (case sensitive)
deploy-to-sites:                      # optional rollout control
  sites-in-parallel: 2
  healthy-time: 10m
  # canary-sites:
  #   match-site-labels: city = stockholm
  # canary-healthy-time: 15m
```
Operations: `supctl do application-deployments myapp pause|resume|redeploy|canary-continue`. Run `redeploy` after new sites start matching the labels.

## Checklist before delivering

- [ ] Every `vault`/`secret`/`key` referenced in the app exists in the vault/secret files (names match exactly, including `${SYS_SITE}` expansions).
- [ ] Each secret's `allow-application-access` lists every `app.service.container` that mounts it or reads it through a variable. No `"*"` unless the user asked for it.
- [ ] No `application-deployment` payload unless the user asked for one.
- [ ] Vault `distribute` covers the deployment's sites: `deployments: [<deployment name>]` matches the deployment's `name` (or the expected deployment name, noted in the README, when none was written).
- [ ] Any `auto-cert.issuing-ca` CA exists and is distributed to the same sites.
- [ ] Every `mounts[].volume-name` matches a service `volumes[].name`. `files[].name` matches a config-map item name or a secret key.
- [ ] `config-map` uses `items:`. Vault volumes use `vault-secret:`.
- [ ] Before production: no application `version`, and any deployment uses `application-version: "*"`. For production: a quoted `version`, and any deployment's `application-version` pinned to it.
- [ ] `port-ranges` is a quoted string. Images have explicit tags.
- [ ] Image references: the user's own images as `/<repo>:<tag>` (leading `/`, no registry host), Docker Hub images as `registry-1.docker.io/<repo>:<tag>` (official ones under `library/`).
- [ ] Outbound access is granted if the app calls out. Ingress exists if it must be reached from the site LAN.
- [ ] No real secret values in committed files.
- [ ] Idempotent: all documents use `x-operation: replace`, contain no per-run values (dates, random values, shell substitution), no read-only fields, and re-applying unchanged files changes nothing (see Idempotency).
- [ ] Every payload document starts with `---`, `x-path` and `x-operation`. The last `x-path` segment equals `name`, and secret paths use the right vault.
- [ ] Payloads are in dependency order (CA → vault → secrets → app → deployment if requested): document order in the single file, or file numbering in the per-file layout. The README shows the matching `supctl patch` command(s).
- [ ] The layout is single-file unless the user asked for separate files (or the directory already uses them).

If the schema can't be confirmed (no supd tools, docs unreachable), say so and point to the matching redoc section (https://avassa-api.redoc.ly, tags `Applications`, `Application-Deployments`, `Vault`) so the user can check the fields.
