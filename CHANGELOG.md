# 8.4.0
- kpi nginx sidecar: `kpi.nginx.publicMediaPath` renders a `/media/__public/` location serving public KPI media (custom logo and branding) from filesystem storage, mounted through `nginx.extraVolumeMounts`.

# 8.3.0
- `helm test`: the test Pod fetches `/service_health/minimal/` on the kpi Service; it targeted `<fullname>:<port>`, which no Service answers. `testConnection.image` (default `busybox`) sets its image.

# 8.2.0
- `commonLabels`: labels added to the metadata of every resource and to every pod template, not to selectors. Empty by default.

# 8.1.2
- Updates the enketo content security policy to support offline mode

# 8.1.1
- Adds `enketo.env.normal.ENKETO_CSP_VALUE` with a value that allows for google tag manager and openstreet map tiles.  Override this value if you want to modify the enketo content security policy.

# 8.1.0
- Enables the Enketo default content security policy.  It can be disabled by setting `enketo.env.normal.ENKETO_CSP_ENABLED: "false"`

# 8.0.0
- kpi nginx sidecar: OpenRosa endpoints (`formList`, `submission`, `bulk-submission`, `xformsManifest`, `xformsMedia`, at the root or under `/<username>/`) return 404 on the KPI host. They stay available on the KoboCAT host. KPI's own `/api/` endpoints, such as `/api/v2/asset_snapshots/<uid>/formList` used by Enketo previews, are not affected. Applies when the KoboCAT root redirect from 7.5.0 is active; set `kpi.nginx.openRosaOnKobocatOnly: false` to keep the redirect without the 404.

  ACTION NEEDED IF KOBOCOLLECT, ODK COLLECT OR OTHER OPENROSA CLIENTS USE THE KPI DOMAIN:

  Clients configured with the KPI URL (e.g. `https://kf.example.com/<username>`) stop working. Enketo web forms and the KPI web app are not affected. Point them at `KOBOCAT_URL` (e.g. `https://kc.example.com/<username>`), or set `kpi.nginx.openRosaOnKobocatOnly: false` before upgrading.

# 7.5.0
- kpi nginx sidecar: when `kpi.env.normal.KOBOCAT_URL` and the KPI URL (`kpi.env.normal.KOBOFORM_URL`, or the first `kpi.ingress` host) are on different hosts, the KoboCAT root (`/` only) redirects to KPI, using the scheme from `X-Forwarded-Proto` rather than nginx's `$scheme`, which is always `http` behind a TLS-terminating ingress. Set `kpi.nginx.domainRouting: false` to disable. Requests on any other host, such as the internal service name, are unchanged.

# 7.4.0
- adds `kpi.nginx.trustedProxyCIDRs` - set this to a list of IPv4 CIDR addresses that you want to use as trusted proxies to increase the accuracy of client IP address reporting to the backend; This will typically be the IP range for any load balancer that is in front of the kpi instance.

# 7.3.0
- `kpi.existingSecret` and `enketo.existingSecret`: use a Secret managed outside the chart instead of the generated one, in every pod and Job of the component. When set, the chart Secret and the `checksum/secret` annotation are not rendered, and `kobotoolbox.djangoSecret`, `kobotoolbox.enketoApiKey` and `kpi.env.secret.DATABASE_URL` are no longer required (#23).

# 7.2.1
- helm-unittest suites for kpi, enketo, jobs, nginx config, secrets and service account, run by the PR checks; no change to the rendered chart (#118).

# 7.2.0
- kpi nginx sidecar: `nginx.extraVolumeMounts` and `kpi.nginx.protectedMediaPath`, to serve attachments from filesystem storage through the internal `/protected/` location (#115).

# 7.1.0
- kpi nginx sidecar: `nginx.port` (default `80`) and `nginx.securityContext` (default `{}`), for unprivileged images and restricted Pod Security (#114).

# 7.0.2
- `imagePullSecrets` is now rendered in every pod spec (kpi, workers, beat, metrics, enketo, flower, jobs, test pod) (#117).

# 7.0.1
- Post-install job loads the kpi Secret and ConfigMap (`envFrom`), like the migration job, so `postInstall.command` sees the full kpi environment (#113).

# 7.0.0
- Move from Redis to Valkey.

  The dependency is aliased as "redis", so resources stay under the `<release>-redis-` prefix
  rather than moving to `<release>-valkey-`, and the `kobo.redis.*` template helpers work
  unchanged. Individual names do still change - the service drops its `-master` suffix, the
  workload and its claims are renamed - see the migration notes below.

  ACTION NEEDED IF USING THE REDIS/VALKEY DEPENDENCY:

  The `redis:` values follow the upstream chart now, so a few keys moved:

  | was                            | is now                                |
  | ------------------------------ | ------------------------------------- |
  | `auth.password`                | `auth.aclUsers.default.password`      |
  | `commonConfiguration`          | `valkeyConfig`                        |
  | `master.persistence.size`      | `dataStorage.requestedSize`           |
  | `master.resources`             | `resources` (top level now)           |
  | `architecture: standalone`     | `replica.enabled: false`              |
  | `auth.existingSecret`          | `auth.usersExistingSecret`            |
  | `sentinel.*`                   | gone                                  |

  Valkey authenticates with ACL users rather than a single password. A `default` user is
  required; clients connecting as `redis://:password@host` authenticate as that user, so
  existing connection strings keep working.

  Two names change on the cluster: the password now lives in `<release>-redis-auth` under the
  key `default-password`, and the service loses its suffix - connect to `<release>-redis`
  rather than `<release>-redis-master`. If you pinned `redis.image.*`, drop it.

  When supplying secret, note that both the value key and the key inside the
  secret changed. Move `auth.existingSecret` to `auth.usersExistingSecret`, and the secret must
  hold the password under `default-password` rather than `redis-password`.

  The default topology changes: a single instance now, where the old chart defaulted to one
  primary and three replicas. Single instance is the only mode that can adopt your existing
  volume, so it is the sane default for an upgrade. Set `replica.enabled: true` to get
  replicas back, but read the migration notes first - that path cannot keep your data.

  `architecture: "standalone"` no longer exists and is silently ignored. You can drop it; the
  equivalent is `replica.enabled: false`, which is now the default anyway.

  ## Migrating without losing your data

  Read this before upgrading. The claim names change, so an upgrade that does not name your
  existing claim provisions an empty volume and leaves your data stranded on the old one.

  Old claims were `redis-data-<release>-redis-master-0` for the primary and
  `redis-data-<release>-redis-replicas-N` for replicas. The new chart names them
  `valkey-data-<release>-redis-N` in replicated mode, and in single instance mode it can be
  pointed at an existing claim by name instead.

  Single instance is therefore the only topology that can adopt your old volume directly, and
  it is the path we have tested. Point it at the existing claim:

      redis:
        replica:
          enabled: false
        dataStorage:
          persistentVolumeClaimName: "redis-data-{{ .Release.Name }}-redis-master-0"

  Scale the old StatefulSet to 0 first so it lets go of the volume - it is ReadWriteOnce, and
  the new pod cannot attach until the old one is gone:

      kubectl scale statefulset <release>-redis-master --replicas=0

  Then upgrade as usual. The new pod mounts the same volume and loads the existing dump, so
  sessions, queued tasks and cache all survive. Expect well under a minute of downtime.

  There is no equivalent for replicated mode - upstream scopes claim adoption to standalone
  deployments, see https://github.com/valkey-io/valkey-helm/blob/main/valkey/values.yaml#L152 -
  so a replicated deployment always starts from empty volumes and the replicas sync from an
  empty primary. If you want both replication and your existing data, come up as a single
  instance first, then restore the dump into the new primary claim by hand when you enable
  replicas. If the data is cache and queues you can rebuild, take the reset instead.

  **Ensure to backup your data before you start, whichever option you choose.** Trigger a save
  on the running pod, wait for it to finish, then copy the dump somewhere outside the cluster:

      kubectl exec -n <namespace> <old-pod> -- redis-cli -a <password> BGSAVE
      kubectl exec -n <namespace> <old-pod> -- redis-cli -a <password> INFO persistence \
        | grep rdb_bgsave_in_progress
      kubectl cp <namespace>/<old-pod>:/data/dump.rdb ./dump-$(date +%F).rdb

  `rdb_bgsave_in_progress:0` means the save finished and the file is safe to copy. Keep that
  dump until you have confirmed the new pod came up with your keys.

  One last thing: once an instance uses `persistentVolumeClaimName` it should keep using it.
  Removing the setting later makes the chart provision a fresh empty volume instead of the one
  holding your data.

  A note on `--reuse-values`: it keeps the previous release's values but drops this chart's
  own `redis:` defaults, so anything the chart would normally supply (the ACL user, the
  memory config, resources) silently falls back to whatever the old release had. If you
  deploy that way, set those explicitly in your own values file.

# 6.0.0
- MongoDB 8 upgrade
  ACTION NEEDED IF USING THE MONGO DEPENDENCY:
  This upgrade involves downtime. You will likely have to scale the mongo deployment to 0 replicas and then back up in order to avoid Multi-Attach error for volume errors.
  Once the mongo 8 pod is healthy you will need to manually run this command in the instance afterwards: `db.adminCommand( { setFeatureCompatibilityVersion: "8.0", confirm: true } )`

# 4.0.5

- kpi "2.024.33"

# 4.0.1

- kpi "2.024.25a"

# 4.0.0

First stable release. We will begin posting changelogs for future work on the helm chart. A best effort will be given to use semantic versioning. However, breaking changes could still appear and we cannot test every combination of helm chart with each version of kobotoolbox. This project is still recommended only for advanced users.

- Remove all kobocat services (web and worker)
- Add kpi celery worker for kobocat queue
- Rename preInstall job and values to migrationJob
- Rebase (manually not actually with git) some features from django-helm-chart
- Major version upgrades on chart dependencies. 

## Upgrade Instructions

- Add KOBOCAT_URL environment variable to kpi set to full domain with protocol (https://kc.example.com)
- value "preInstall" renamed to "migrationJob". If you don't override this, you don't need to do anything.
- Remove kobocat service values
- Ensure that all Postgres connection strings use postgis protocol (postgis://example.com/db). Do not use postgres://example.com/db.
- Move kobocat ingress to kpi ingress. Example: (yours may look different)
```
  ingress:
    enabled: true
    hosts:
      - host: kf.example.com
        paths:
          - path: /*
            pathType: ImplementationSpecific
      - host: kc.example.com
        paths:
          - path: /*
            pathType: ImplementationSpecific
```
