# saashup/grafana

Saashup's custom Grafana image, used on **paashups**. It boots directly with a Prometheus datasource and dashboards ready to use, and Keycloak login already wired up — no manual setup afterwards.

## Ready out of the box

- **Prometheus datasource** (`paashup.yaml`) pointed at `$PROM_URL`.
- **5 dashboards** (`dashboards/*.json`): Traefik, Docker, Agents, Node Exporter, Grafana itself. All of them point at a `datasource` template variable (not a fixed uid), so adding/switching the Prometheus datasource applies to every dashboard immediately.
- **OIDC login via Keycloak** — same settings as the rest of the Paashup stack.

## Required variables

| Variable | |
|---|---|
| `BASE_DOMAIN` | the paashup's domain |
| `GF_SECURITY_ADMIN_PASSWORD` | admin password |
| `GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET` | secret of the `grafana` client in Keycloak |
| `PROM_BASIC_AUTH_PASSWORD` | basic-auth password towards Prometheus |

Everything else (`GF_SERVER_ROOT_URL`, the Keycloak URLs, `PROM_URL`, ...) is recomputed automatically from `BASE_DOMAIN` by [entrypoint.sh](entrypoint.sh) on every start. `BASE_SCHEME` (default `https`) lets you test locally without TLS if you change on `http`.

## Discord alerting (optional)

Set `DISCORD_ALERT_WEBHOOK_URL` to a Discord webhook URL to get a "Container crashed" alert posted to that channel whenever a container on this paashup exits with a non-zero code (via the Netbox Docker Agent's `*_container_exited`/`_stopped`/`_running` metrics, same metric family as the Agents dashboard) for more than 5 minutes (long enough for a VM reboot). Deliberate stops (`Exited (0) ...`) don't alert.

The same webhook also gets a blue, info-only "Machine restarted" message when a node-exporter reports an uptime under 10 minutes (hostname and kernel included). Info alerts carry `severity=info` and go through their own contact point (`Discord - Paashup Info`): no "resolved" follow-up.

Left unset (default), no alerting is provisioned.

Rules are evaluated every `ALERTING_INTERVAL` (default `1m`, any Grafana duration such as `30s`).

Both the alert rule and the "Agents" dashboard match these metrics by `__name__` suffix (e.g. `{__name__=~".*_container_running"}`) rather than a fixed prefix, so renaming the agent (e.g. `netbox_docker_agent_container_running` → `agent_container_running`) needs no config change — just make sure the old and new metric names aren't exposed at the same time, or containers would be counted twice. The volume panels (usage per volume, and quota percentage for volumes with a limit) follow the same convention, matching `.*_volume_usage_bytes` and `.*_volume_limit_bytes`.

## SaaShup branding (optional)

Drop SaaShup-branded icons/logos in [branding/](branding/) (exact filenames matter) and the Dockerfile overwrites Grafana's stock favicon, nav icon, wordmark and login background with them at build time. Nothing to add there is required; anything not provided stays stock Grafana.

## Traefik label to add manually

The image does **not** bake a router rule label — container labels are frozen at creation, nothing inside the container can update them at runtime the way `entrypoint.sh` does for `ENV` vars, so there's no safe default to bake. This one must be added by hand (or in the VM's init script) at `docker run`, with the paashup's real domain:

```bash
--label "traefik.http.routers.grafana.rule=Host(\`${BASE_DOMAIN}\`) && PathPrefix(\`/dashboard\`)"
```

## Smoke tests

`tests/smoke.sh` (needs docker, curl and jq) builds the image, boots it with the default and with custom variables, and checks through the Grafana API: required variables, `entrypoint.sh` overrides (root url, Keycloak URLs, realm, admin group, `PROM_URL`...), datasource, every dashboard of `dashboards/`, alerting (provisioned only with `DISCORD_ALERT_WEBHOOK_URL`, rules evaluating without error against an empty Prometheus, with `ALERTING_INTERVAL=10s` to keep the run around 30s), no bundled plugin updated from grafana.com at startup (`GF_PLUGINS_PREINSTALL_AUTO_UPDATE=false`) and branding (each file in `branding/` actually replaces a stock file).

## Build & publish

Push a `vX.Y.Z` tag — `.github/workflows/docker-publish.yml` handles the build + push.
