**This guide should be read after [architecture.md](/docs/public/architecture.md) and
[installation.md](/docs/public/installation.md)**

## Repository structure

* `.github` - workflows for the image builds, the chart release, the Python lint and the commit checks, plus
  the build and release configuration they read.
* `agent-packages` - agent packages published with the repository. `qa-hue` holds the deployment-based test
  guidance for this chart.
* `chart` - Helm charts for Qubership Hue. The chart also deploys an optional embedded Trino.
* `docker-transfer` - files for the `qubership-hue-transfer` image, which validates the values, stamps the
  image tags into the chart and packages the chart with the documentation.
* `docs` - Qubership Hue documentation. This file is the upgrade runbook.
* `hue_docker` - files for the Qubership Hue image, including `createdb.py` that runs in the pre-install
  database job.
* `/` - other files in the root folder that are required.

## How to start

Qubership Hue uses the [hue community image](https://hub.docker.com/r/gethue/hue/tags) as a base image. The
community image publishes one tag per weekday, at about 14:01 UTC, in the `YYYYMMDD-HHMMSS` form, for example
`20261105-140101`. The tag date is the publication date, not the build date. The image is built from a
`cloudera/hue` `master` snapshot that can be days older: for `20261105-140101`, the source snapshot is
2026-10-30T14:02Z and the image was finished at 14:26Z, six days before the tag was pushed.

The Qubership image adds four things to it:

* the Python pins in [requrements.txt](/hue_docker/requrements.txt), which patch vulnerable libraries and add
  the OIDC client that the base image does not ship;
* a layer with `openssl`, `libssl3` and `krb5-user`, plus a re-install of the `nodejs` the base already ships;
* a rewrite of the supervisor line in the base `startup.sh`, so that supervisor writes `hue_recovery.json`
  into `/tmp` while the root filesystem is read-only;
* [createdb.py](/hue_docker/createdb.py) and [get_hive_conf.sh](/hue_docker/get_hive_conf.sh), which the
  pre-install job and the Ambari bootstrap path run.

Qubership Hue helm chart is based on the
[community chart](https://github.com/cloudera/hue/tree/master/tools/kubernetes/helm/hue) with substantial
changes: the templates are regrouped under `templates/hue`, `templates/pg_preinstall_hooks` and
`templates/trino`, most community objects are dropped, and the labels, security contexts, probes and secrets
follow the Qubership release requirements.

Qubership Hue also has a pre-install job that creates the PostgreSQL database, see
[createdb.py](/hue_docker/createdb.py) and
[pg_preinstall_hooks](/chart/helm/hue/templates/pg_preinstall_hooks).

**Note** Qubership Hue also includes the
[qubership trino image](https://github.com/Netcracker/qubership-trino). Qubership Hue can deploy Trino with
itself (`trino.enabled`, off by default) or work with a separate Trino installation.

### Deploy to k8s

See [installation.md](/docs/public/installation.md)

### How to debug and troubleshoot

For troubleshooting it might be useful to carefully check installation parameters first. If that does not
help, read the Hue source at https://github.com/cloudera/hue/tree/master, and keep four traps in mind, because
each one looks like a different failure:

* The root filesystem is read-only, so the container writes only to `/tmp`. The `tmp`, `hadoop-conf` and
  `gunicorn-log-volume` mounts must stay, and `HUE_RUN_DIR` must stay `/tmp`.
* The ini files come from the Secrets `hue-config` and `hue-config-extra`, and the hive configuration from the
  Secret `hue-hive-config`. Editing a ConfigMap has no effect.
* The probe scheme follows the ini content, not the TLS setting: the readiness and liveness probes switch to
  HTTPS only when `hue.ini` contains the literal string `ssl_private_key`.
* Database migrations run at startup. The base `startup.sh` runs `hue migrate` before supervisor, and
  [get_hive_conf.sh](/hue_docker/get_hive_conf.sh) repeats that line when it replaces the startup script. A
  failed migration leaves the pod in `CrashLoopBackOff` with the Django error in the log.

The `qa-hue` skill carries the full deployment test plan:
[SKILL.md](/agent-packages/qa-hue/.apm/skills/qa-hue/SKILL.md).

## Evergreen strategy

This is the runbook for bringing the distribution up to a new community Hue build. Both people and automated
runs follow it step by step, so keep it accurate: every step names the files to change and the check that
proves the change works.

One update is one pull request. Split it into a commit per concern: the image, the chart review, the embedded
Trino, the release plumbing, the documentation. Cite a step as `<section>.<step>`, for example `3.4`, when
reporting progress or resuming after an interruption. Every commit message must be a conventional commit,
because [pr-conventional-commits.yaml](/.github/workflows/pr-conventional-commits.yaml) validates the commits
of the pull request. Use `fix: Update hue to <tag>` as the title pattern; the older updates in the history
predate it, so read them for content, not for format.

A bump touches four groups of files: the image itself ([Dockerfile](/hue_docker/Dockerfile) and
[requrements.txt](/hue_docker/requrements.txt)), the chart templates that mirror the upstream chart, the
embedded Trino entry in [release-images.yaml](/chart/helm/hue/release-images.yaml), and the documentation plus
the `qa-hue` skill. The 20261105 update (`bb500fe`) has that shape: the `FROM` line, the Python pins, the
Trino entry, and the chart and documentation follow-ups.

Four rules hold for the whole procedure:

* The community image tag is the only version input for Hue. The upstream chart snapshot follows from the
  image build date, and the Python pins follow from the new base image and the review in `2.4`.
* The embedded Trino always follows the newest
  [qubership-trino release](https://github.com/Netcracker/qubership-trino/releases). A lagging pin is a
  defect, not a note: close it in the same update, see `5.1`.
* A Qubership change inside a file that comes from upstream is marked, so the next review can tell it apart
  from upstream content. Most markers already exist; keep them on every edit you carry over.
* The diff against the upstream chart is the inventory of local changes. Markers protect the edits made from
  now on; they do not list the ones already in the tree.

### Local edit markers

Three marker forms are in the tree, and all three must survive a review:

* `# Qubership custom change: <description>` in `deployment-hue.yaml`, `service-hue.yaml`, `secrets-hue.yaml`
  and `secret-hive.yaml`, next to the lines it explains. Use this form for new edits.
* `# Qubership custom template. <description>` at the top of a template that does not exist upstream and
  carries no doubled prefix: `ingress-hue.yaml`, the two TLS templates, the two pre-install hooks, and the
  Trino deployment, JVM ConfigMap and Service. Keep the variants as they are: a colon instead of the period in
  `trino-databases-secret.yaml`, a doubled `## ##` prefix in `extra-secrets.yaml` and
  `gunicorn-log-configmap.yaml`, `##` in `httproute.yaml`, and two misspellings: `custom tmeplate` in
  `trino-databases-additional-configs.yaml` and `# Qubrship custom template.` in `kerberos-hue.yaml`. The
  second one is invisible to `git grep 'Qubership'`, so search for both spellings.
* `#-- Qubership custom Helm template functions ... --` on line 1 of
  [_helpers.tpl](/chart/helm/hue/templates/_helpers.tpl). It is a single historical marker.

The `{{/* ... */}}` comments inside `_helpers.tpl` document individual helper functions; they are not edit
markers.

Mark every new local edit with the first form, and do not normalize the older variants during an upgrade: the
marker records what the edit is and why, and rewriting markers buries the real diff.

### Baseline version pins

The table records the state of the files when this runbook was last edited on 2026-12-16. The image facts were
read from the image metadata and the upstream sources listed there, not from a deployment. Read the current
values from the files before changing anything; the numbers move, the locations do not.

| What | Pinned value | Defined in |
| --- | --- | --- |
| Hue base image | `gethue/hue:20261105-140101`, built 2026-10-30 from the `master` snapshot `7ad92b1` | `FROM` line in [Dockerfile](/hue_docker/Dockerfile) |
| Upstream Hue release | `4.12.0`, which the snapshot already contains | `VERSION` at `7ad92b1` |
| Python pins | `mozilla_django_oidc 5.0.2`, `pyasn1 0.6.5`, `sqlparse 0.6.1`, `Django 5.2.20`, `docutils 0.23.1` | [requrements.txt](/hue_docker/requrements.txt) |
| Base Python stack | `Django 5.2.18`, `cryptography 50.0.2`, `Markdown 3.8.1`, `sqlparse 0.6.0`, `pyasn1 0.6.1`, `tornado 6.6` | `desktop/core/base_requirements.txt` and `tools/docker/hue/Dockerfile` at `7ad92b1`; `tornado` from `pip freeze` in the base image |
| Chart version | `0.1.0`, equal to `chart-version` in the release workflow | `version` in [Chart.yaml](/chart/helm/hue/Chart.yaml), [helm-charts-release.yaml](/.github/workflows/helm-charts-release.yaml) |
| Chart `appVersion` | `1.16.0`, inherited from the upstream chart at import and not the Hue version | `appVersion` in [Chart.yaml](/chart/helm/hue/Chart.yaml), see `3.8` |
| Embedded Trino | `ghcr.io/netcracker/qubership-trino:1.4.2` | [release-images.yaml](/chart/helm/hue/release-images.yaml); `trino.image` in `values.yaml` stays `:main` |
| Runtime images | `ghcr.io/netcracker/qubership-hue:main`, `ghcr.io/netcracker/qubership-hue-transfer:main` | [release-images.yaml](/chart/helm/hue/release-images.yaml) |
| QA skill pins | base image tag, `appVersion 1.16.0`, embedded Trino release | [qa-hue SKILL.md](/agent-packages/qa-hue/.apm/skills/qa-hue/SKILL.md) |

A line in `requrements.txt` has to beat the base version. A pin below it downgrades the image, which is how
Django 4.2 and `cryptography` 46 were shipped over a base that already had 5.2 and 50, and how `tornado` 6.5.9
was removed in `d395fe4` over a base that ships 6.6; see `2.4`. `tornado` is the one dependency whose base
version upstream does not declare, so its comparison needs `pip freeze` from the image.

### 1. Prepare the update

1. Pick the community image candidate: the newest tag on the
   [gethue/hue tags](https://hub.docker.com/r/gethue/hue/tags) page. Tags are publication dates, so the newest
   one is yesterday's publication or today's once it has published, and `latest` is an alias for it. Confirm
   that the tag is newer than the pin in the baseline table:

   ```sh
   curl -s "https://hub.docker.com/v2/repositories/gethue/hue/tags?page_size=5&ordering=last_updated" \
     | grep -o '"name":"[^"]*"'
   ```

2. Check the platform of the candidate before committing to it:

   ```sh
   curl -s https://hub.docker.com/v2/repositories/gethue/hue/tags/<tag> | grep -o '"architecture":"[^"]*"'
   ```

   Only `amd64` comes back. None of the 25 most recently updated tags, `latest` and `4.12.0` included, lists
   another architecture (checked 2026-12-04).

   This repository still builds both platforms (`.github/docker-build-config.json`,
   `.github/workflows/push.yml`), so the arm64 variant exists. Its base comes from the amd64 image: in the
   published index, the base layers of the arm64 manifest carry the same digests as the amd64 ones, which
   means the arm64 variant holds amd64 content. Reproduce it on any published image:

   ```sh
   docker buildx imagetools inspect ghcr.io/netcracker/qubership-hue:main --raw
   docker buildx imagetools inspect ghcr.io/netcracker/qubership-hue@<amd64 index digest>
   docker buildx imagetools inspect ghcr.io/netcracker/qubership-hue@<arm64 index digest>
   ```

   The last two list the layers of each variant; the base layers match.

   That is the current state, not a defect introduced by an upgrade: do not drop a platform from the matrix
   and do not add `--platform` pins to the Dockerfile without a decision.

3. Read the snapshot date from the image, not from the tag. The image is built from the `master` state
   captured by the `ADD ... /hue` step, and that step can run days before the tag is pushed:

   ```sh
   docker pull gethue/hue:<tag>
   docker image inspect gethue/hue:<tag> --format '{{.Created}}'
   TZ=UTC docker history --no-trunc --format '{{.CreatedAt}} {{.CreatedBy}}' gethue/hue:<tag> | grep 'ADD .* /hue'
   ```

   `docker image inspect` prints `.Created` in UTC. `docker history` prints `.CreatedAt` in the local time
   zone of the Docker client, with its offset, for example `2026-10-30 19:02:34 +0500 +05`. Convert it to UTC
   (the `TZ=UTC` in the command above does that), and keep only the date and minute. Without Docker, the same
   two values are the `.created` and `.history[].created` fields of the image config blob, both in UTC,
   reachable from the manifest in the registry. Then pin the upstream commit for both the old and the new
   image:

   ```sh
   git clone --filter=blob:none https://github.com/cloudera/hue /tmp/hue-upstream
   git -C /tmp/hue-upstream log --until="<snapshot> +0000" -1 --format='%H %ad %s' origin/master
   ```

   For the pinned `20261105-140101` image, `<snapshot>` is `2026-10-30 14:02`, the UTC time of its `ADD` line,
   and the last commit before it is `7ad92b1` (13:50Z), not a commit from November 5. Record both SHAs; they
   are needed in `3.1`.

4. Read what changed between the two SHAs for the parts this distribution depends on:

   ```sh
   git -C /tmp/hue-upstream diff <old sha> <new sha> -- desktop/conf.dist tools/kubernetes/helm/hue
   git -C /tmp/hue-upstream log --oneline <old sha>..<new sha> -- desktop/core/src/desktop/migrations
   ```

   Record every change that touches the server configuration this distribution sets, the chart surface it
   forked, or the database schema. A new migration is expected and is handled by `hue migrate` at startup. A
   removed or renamed ini option that the chart sets is a defect for this distribution to fix, not for the
   user.

5. Pick the embedded Trino release: the newest release on the
   [qubership-trino releases](https://github.com/Netcracker/qubership-trino/releases) page. The pin never lags
   that page; when it does, closing the gap belongs to this update rather than to the next one. Release tags
   use the `x.y.z` form, and the `1.4.0` and `1.4.2` image indexes both list `linux/amd64` and `linux/arm64`
   (checked 2026-12-04).

6. Record the baseline before touching anything: the `FROM` tag with both image timestamps, the
   `requrements.txt` pins, `version` and `appVersion` in `Chart.yaml`, and the three entries of
   `release-images.yaml`. Earlier values are in
   `git log -p -- hue_docker/Dockerfile chart/helm/hue/release-images.yaml`.

7. Create one branch and one pull request, and write a description. It has to state the image tag and its
   snapshot date, the embedded Trino version, and the checks that were run. The release needs the same
   `trino_release` value, see `5.2`, and a reviewer cannot recover the snapshot from the tag alone.

**Blocker rule for unattended runs.** Stop, leave the work on the branch without a pull request, and report
the check that failed together with the versions considered, when any of these is true:

* the candidate tag does not exist, or is older than the pin;
* the image metadata does not yield a snapshot date, so the upstream commit cannot be pinned;
* the new base image no longer ships the `./build/env` virtualenv, `startup.sh`, `supervisor`, or `curl`,
  which the init container of the deployment uses to wait for PostgreSQL;
* the new `startup.sh` no longer runs `hue migrate`, or its supervisor line changed shape so the rewrite in
  the Dockerfile cannot apply;
* a pin in `requrements.txt` has no wheel for the Python version of the new base;
* the upstream chart adds an object or a value that the local chart does not cover, and covering it needs a
  design decision rather than a port;
* the new qubership-trino release drops a connector, the `health-check` binary or the catalog directory the
  embedded Trino deployment mounts.

Do not work around a blocker: do not drop the arm64 platform, do not relax
[validation.py](/docker-transfer/validation.py), do not freeze a library to make `pip check` pass, and do not
delete the startup rewrite. In an interactive run, ask instead of stopping.

### 2. Hue image and Python pins

1. Change the `FROM gethue/hue:<tag>` line in [hue_docker/Dockerfile](/hue_docker/Dockerfile). Keep it exactly
   in that shape: [docker-transfer/Dockerfile](/docker-transfer/Dockerfile) extracts the tag with
   `grep -oP 'FROM gethue/hue:\K[^\s]+'` and publishes it as `/community-tag.yaml` inside the transfer image.
   An `ARG`, a digest reference or a trailing comment yields an empty or wrong published version.

2. Re-sync the startup rewrite with the new base script:

   ```sh
   docker run --rm --entrypoint cat gethue/hue:<tag> /usr/share/hue/startup.sh
   ```

   The script has to keep the shape `./build/env/bin/hue migrate` followed by a supervisor start, because the
   `sed` in the Dockerfile matches the literal `./build/env/bin/supervisor`. The pinned image config declares
   `USER hue` and `CMD ["./startup.sh"]`, so that script is the only startup path unless the deployment
   overrides the command.

   If upstream adds `exec` to the supervisor line, the rewrite produces `exec exec ...`. If it renames the
   binary or the venv path, the `sed` silently does nothing and supervisor writes into the read-only
   filesystem. Adjust the `sed` here, and prove the result after the build in `2.6`.

3. Re-sync [get_hive_conf.sh](/hue_docker/get_hive_conf.sh). It is the only startup path that lives in this
   repository, and its last lines mirror the base `startup.sh`: `./build/env/bin/hue migrate` and
   `exec ./build/env/bin/supervisor --log-dir /tmp`. The Ambari configuration fetch above them is local. If
   `2.2` changed the startup sequence, change this file the same way.

4. Re-derive [requrements.txt](/hue_docker/requrements.txt). The misspelled file name is deliberate; the
   Dockerfile points at it, so do not rename it. List what the new base ships:

   ```sh
   docker run --rm --entrypoint /bin/sh gethue/hue:<tag> -c './build/env/bin/pip freeze' > /tmp/base-freeze.txt
   grep -iE '^(django|mozilla-django-oidc|cryptography|pyasn1|tornado|markdown|sqlparse|docutils)==' /tmp/base-freeze.txt
   ```

   Compare every line and apply three rules:

   * drop the pin when the base ships the same version, which makes it redundant, or a newer one, which would
     downgrade the base and bring back the vulnerabilities the base fixed;
   * keep the pin, and revisit it, when it is still newer than the base; that is the normal case for a CVE
     patch that upstream has not picked up yet;
   * keep `mozilla_django_oidc` in every case: the chart's OIDC login needs it and the base does not ship it.

   The current base already has Django 5.2.18, `cryptography` 50.0.2, `Markdown` 3.8.1, `sqlparse` 0.6.0,
   `pyasn1` 0.6.1, `docutils` 0.23 (a transitive dependency of `python-daemon` 2.2.4) and `tornado` 6.6. The
   file therefore keeps five lines. `mozilla_django_oidc` stays because the base lacks it, `pyasn1` and
   `sqlparse` stay because they are newer than the base, and `Django` and `docutils` are CVE patch pins above
   the base (5.2.18 -> 5.2.20 and 0.23 -> 0.23.1). `tornado` is not pinned: the 6.5.9 pin added in `bb500fe`
   was below the base 6.6 and downgraded the image, so `d395fe4` removed it. The Django and `cryptography` pins
   that were here until December 2026 pinned 4.2 and 46 over a 5.2 and 50 base, so the image ran the older
   libraries.

   `mozilla_django_oidc` 5.0.2 is the newest release, uploaded 2025-12-19, and it declares `Django>=4.2` with
   Django 5.2 among its classifiers. A Django move in the base is the change most likely to break OIDC login,
   so check that release before accepting it.

5. Re-check the package layer in the same Dockerfile. The base is Ubuntu 22.04 today, and `nodejs` comes from
   the NodeSource repository that the base image already configured. Read `/etc/os-release` and confirm that
   `openssl`, `nodejs`, `libssl3` and `krb5-user` still resolve. A base that moves to 24.04 renames the TLS
   package to `libssl3t64`, and the layer fails to build; name the package the new base ships instead of
   dropping the TLS libraries.

6. Build and smoke-test the image. The build context is the repository root, because the Dockerfile copies
   repository paths:

   ```sh
   docker build -f hue_docker/Dockerfile -t qubership-hue:test .
   docker run --rm --entrypoint /bin/sh qubership-hue:test -c 'cat /usr/share/hue/startup.sh'
   docker run --rm --entrypoint /bin/sh qubership-hue:test -c './build/env/bin/pip check; ./build/env/bin/hue help | head -5'
   ```

   The first run proves the rewrite from `2.2` landed: the supervisor line must carry `--log-dir /tmp` and a
   single `exec`. `pip check` must report no broken requirements, which is the fastest signal that the pins
   from `2.4` are consistent with the base. `hue help` must list the management commands, which proves the
   venv still imports.

7. Run a vulnerability pass on the built image. Close patch-level findings by pinning a newer version in
   `requrements.txt`, one library per line, and record the findings that stay open together with the reason.
   `cryptography`, `pyasn1`, `tornado`, `sqlparse`, `Django` and `docutils` all arrived this way; the `tornado`
   pin was later removed in `d395fe4` because it was below the base 6.6.

8. Do not chase the arm64 platform. A buildx run prints an `InvalidBaseImagePlatform` warning for the base
   image, which is expected, see `1.2`.

### 3. Helm chart review

The chart is a fork of `tools/kubernetes/helm/hue`, restructured and cut down. A sync is a review of the
upstream diff with the local deltas re-applied, not a copy.

1. Produce the two diffs that drive the review. The first lists what moved upstream between the old and the
   new snapshot, the second lists what this fork changed relative to the old snapshot:

   ```sh
   git -C /tmp/hue-upstream diff <old sha> <new sha> -- tools/kubernetes/helm/hue
   rm -rf /tmp/hue-old && mkdir -p /tmp/hue-old
   git -C /tmp/hue-upstream archive <old sha> tools/kubernetes/helm/hue | tar -x -C /tmp/hue-old
   git diff --no-index /tmp/hue-old/tools/kubernetes/helm/hue chart/helm/hue
   ```

   The last command exits non-zero whenever the directories differ, which they always do; read the output, not
   the exit code. Keep the upstream checkout outside the repository so that no upstream copy ends up in the
   working tree.

2. Map the upstream files onto the local ones before porting anything. Only these upstream files have a local
   counterpart:

   | Upstream | Local | What to carry over |
   | --- | --- | --- |
   | `templates/deployment-hue.yaml` | [deployment-hue.yaml](/chart/helm/hue/templates/hue/deployment-hue.yaml) | the init container that waits for PostgreSQL, the readiness path, the pod template structure |
   | `templates/service-hue.yaml` | [service-hue.yaml](/chart/helm/hue/templates/hue/service-hue.yaml) | the port layout; the local Service is `ClusterIP` on purpose |
   | `templates/configmap-hue.yaml`, `templates/configmap-hue-extra.yaml` | [secrets-hue.yaml](/chart/helm/hue/templates/hue/secrets-hue.yaml) | the ini body; the local object is a Secret, see `3.5` |
   | `templates/configmap-hive.yaml` | [secret-hive.yaml](/chart/helm/hue/templates/hue/secret-hive.yaml) | the `hive-site.xml` wrapper |
   | `templates/ingress-https-v1.yaml` and the other http/https variants | [ingress-hue.yaml](/chart/helm/hue/templates/hue/ingress-hue.yaml) | the host and TLS structure; the local template replaces the four non-traefik variants and switches on `GATEWAY_SYSTEM_TYPE` |
   | `values.yaml` | [values.yaml](/chart/helm/hue/values.yaml) | merged, see `3.6` |
   | `Chart.yaml` | [Chart.yaml](/chart/helm/hue/Chart.yaml) | nothing; `version` is local and `appVersion` is frozen from the import, see `3.8` |

   Nothing else is ported. The balancer, nginx, celery, scheduler, redis, internal PostgreSQL, traefik, cron,
   Prometheus and Let's Encrypt templates are deliberately absent, as are the two traefik ingress variants.
   The upstream `README.md` is not used either, because the customization list lives in the root
   [README.md](/README.md), and the fork carries no `.helmignore`. Do not resurrect any of them during a
   review.

3. Port the upstream hunks into the mapped local files, and check every local file that reads the same values.
   A change to the pod template reaches the local deployment only through the template and through the values
   the local template renders, so grep for the value name before assuming a port is complete:

   ```sh
   git -C /tmp/hue-upstream diff <old sha> <new sha> -- tools/kubernetes/helm/hue/values.yaml | grep '^[+-] ' | head -40
   git grep -n '<value name>' -- chart/helm/hue docs
   ```

4. Re-check the local templates that upstream does not have, because they call the shared helpers in
   [_helpers.tpl](/chart/helm/hue/templates/_helpers.tpl): `httproute.yaml`, `extra-secrets.yaml`,
   `gunicorn-log-configmap.yaml`, `kerberos-hue.yaml`, `tls-certificate-hue.yaml`, `tls-issuer-hue.yaml`, the
   two pre-install hooks and the five Trino templates. A changed helper signature breaks them, and a changed
   label only shows up in the rendered object, so render each guarded branch as in `4.4`.

5. Keep the Secret conversion intact. The three upstream ConfigMaps became three Secrets: `hue-config` and
   `hue-config-extra` in [secrets-hue.yaml](/chart/helm/hue/templates/hue/secrets-hue.yaml), and
   `hue-hive-config` in [secret-hive.yaml](/chart/helm/hue/templates/hue/secret-hive.yaml). The deployment
   mounts them by name and carries `checksum/*` annotations that hash those templates. If an upstream hunk
   adds a config key, add it to the Secret, not to a new ConfigMap, and keep the checksum annotations pointing
   at the Secret templates so that a configuration change still rolls the pods.

6. Merge [values.yaml](/chart/helm/hue/values.yaml) instead of overwriting it. These blocks are local and have
   no upstream counterpart: `GATEWAY_SYSTEM_TYPE`, `GATEWAY_SYSTEM_NAME`, `GATEWAY_SYSTEM_NAMESPACE`,
   `ingress.labels`, the `ssl`, `kerberos` and `ldap` blocks, `databasescommon`, the whole `trino` block,
   `jvmconfig`, `jvm`, `certManagerInegration`, `extraSecrets`, `extraVolumes`, `extraVolumeMounts`,
   `createDBJob` and `gateway`. The upstream blocks `balancer`, `workers`, `scheduler`, `monitoring`,
   `alerting`, `tracing`, `cron` and `aws` stay out. A value that the review adds has to appear in
   `values.yaml`, in `values.schema.json` and in the parameter table of `installation.md`, or it is invisible
   to users.

7. Re-sync the Gunicorn logging configuration.
   [gunicorn-log-configmap.yaml](/chart/helm/hue/templates/hue/gunicorn-log-configmap.yaml) is a copy of
   `desktop/conf.dist/gunicorn_log.conf` with the file handlers replaced by `stdout` and `stderr`, because the
   root filesystem is read-only. Compare the logger list and port new entries, keeping the console handlers:

   ```bash
   diff <(git -C /tmp/hue-upstream show <new sha>:desktop/conf.dist/gunicorn_log.conf | sed -n '/^\[loggers\]/,/^$/p') \
        <(sed -n '/\[loggers\]/,/^$/p' chart/helm/hue/templates/hue/gunicorn-log-configmap.yaml | sed 's/^ *//')
   ```

8. Leave `Chart.yaml` alone unless a task asks for a version change. `version` stays `0.1.0` and must stay
   equal to `chart-version` in the release workflow, see `5.5`. `appVersion` is `1.16.0`, inherited from the
   upstream chart at import; it is not the Hue version, it feeds `app.kubernetes.io/version` in `hue.labels`,
   and changing it renames nothing and fixes nothing. If a task asks to make it track the base image, change
   it here and in the QA skill together.

9. Do not spend time on [NOTES.txt](/chart/helm/hue/NOTES.txt). It sits at the chart root, and Helm only
   renders a notes file from `templates/NOTES.txt`; a root copy belongs to `.Files` and is never executed, so
   it prints nothing and cannot break a render. Do not move it into `templates/` to "fix" that: it reads
   `.Values.ingress.enabled` and `.Values.ingress.hosts`, and `.Values.service.type` on a chart that has
   `ingress.create` and no `service` block, so a render from `templates/` fails with
   `nil pointer evaluating interface {}.type`. It is not a sync target.

### 4. Values schema and validation

`values.schema.json` does not exist upstream. It is a hand-written mirror that Helm uses to validate
installation parameters and that [validation.py](/docker-transfer/validation.py) uses to catch default drift.

1. For every value the review adds, changes or removes, make the same change under `properties` in
   [values.schema.json](/chart/helm/hue/values.schema.json), with the type and the `default` taken from
   `values.yaml`. Reuse the `definitions` `$ref`s for Kubernetes objects rather than inlining them.
2. For a default that is impractical to repeat, set `"default": "see the values.yaml file"`; the validator
   skips that key on purpose. Use it sparingly, because the key then stops being checked.
3. Run the validator. It fails on the first scalar default that differs from `values.yaml`
   (`<path> is different!`):

   ```sh
   python docker-transfer/validation.py chart/helm/hue/values.yaml chart/helm/hue/values.schema.json
   ```

   It compares only keys the schema already declares and only scalar values, so a value that is missing from
   the schema passes silently. Cover that by walking the `3.6` list of values changes.
4. Render the chart, which is also what enforces the schema in Helm. The defaults already render the three
   config Secrets, the pre-install hook Secret and Job, the Gunicorn ConfigMap, the Service, the Deployment
   and the Ingress. Every optional branch stays out, so enable each one:

   ```sh
   helm lint chart/helm/hue
   helm template hue chart/helm/hue
   helm template hue chart/helm/hue --set trino.enabled=true --set databasescommon.enabled=true
   helm template hue chart/helm/hue --set GATEWAY_SYSTEM_TYPE=gateway-api-default
   helm template hue chart/helm/hue --set gateway.enabled=true
   helm template hue chart/helm/hue --set certManagerInegration.enabled=true
   helm template hue chart/helm/hue --set kerberos.enabled=true --set ssl.enabled=true --set ldap.enabled=true
   helm template hue chart/helm/hue --set PAAS_PLATFORM=OPENSHIFT --set trino.enabled=true
   ```

   `GATEWAY_SYSTEM_TYPE=gateway-api-default` is the switch users change: it disables the Ingress and renders
   the HTTPRoute. `gateway.enabled=true` alone leaves `ingress.create` on its `legacy-ingress` default, so the
   Ingress still renders next to the route; render it as well, because a partial override produces that
   combination.

   The OpenShift render must drop `runAsUser`, `runAsGroup` and `fsGroup` from the Hue pod, the Trino pod and
   the database job. No template is guarded by `.Capabilities`, so `--api-versions` changes nothing: the
   Gateway API and cert-manager objects render even on a cluster without those CRDs, and only the API server
   rejects them.
5. Keep the known drift instead of fixing it in an upgrade. `certManagerInegration` is misspelled in the value
   name and in the schema. `hue.args` is read by the deployment while it is absent from `values.yaml` and the
   schema. `databasescommon.additionalConfigs` is read by the Trino deployment while `values.yaml` only
   carries it commented out. Renaming a value breaks every user values file, so a rename is a breaking change
   with its own pull request and release note.

### 5. Embedded Trino and release plumbing

1. Bump the embedded Trino in [release-images.yaml](/chart/helm/hue/release-images.yaml) to the release chosen
   in `1.5`. The embedded Trino always follows the newest qubership-trino release, so a pin that lags is
   closed here rather than deferred. This entry stamps `trino.image` in the chart built from this branch:
   [sync.py](/docker-transfer/sync.py) copies the tag into it inside the transfer image, which is why
   `values.yaml` keeps `:main`. A release republishes the entry from the `trino_release` input, so the pin and
   the input have to name the same release, see `5.2`.
2. Keep `qubershipHueImage` and `qubershipHueTransferImage` on `:main`. The release workflow rewrites all
   three entries: the two Hue images from its `release` input, and the Trino entry from the separate
   `trino_release` input, as configured in
   [helm-charts-release-config.yaml](/.github/helm-charts-release-config.yaml). A release dispatched with a
   stale `trino_release` ships a Trino that nobody tested in this branch. State the version in the pull
   request description, see `1.7`, and pass the same value at release time.
3. Check the contract the embedded Trino deployment depends on before trusting a new release.
   [trino-deployment.yaml](/chart/helm/hue/templates/trino/trino-deployment.yaml) runs the image as non-root
   with a read-only root filesystem, sets `TRINO_HISTORY_FILE=/tmp/.trino_history` and
   `TRINO_LAUNCHER_LOG_FILE=/dev/stdout`, mounts `/etc/trino/catalog`, `/etc/trino/jvm.config` and
   `/java-security`, probes readiness with `/usr/lib/trino/bin/health-check` and liveness with `GET /v1/info`,
   and uses `containerPort: 8080`. A release that moves the launcher, the health check, the catalog directory
   or the history file breaks the deployment, and the pull request has to say how each change is handled.

   The `1.4.2` release keeps all of it (checked 2026-12-04 against the tag, not by deploying): it builds on
   `trinodb/trino:484`, and its entrypoint still ends in
   `exec /usr/lib/trino/bin/launcher run --etc-dir /etc/trino`. It creates the writable
   `/java-security/cacerts` and reads certificates from `/home/trino/trustcerts`. The base image copies the
   distribution to `/usr/lib/trino`, which is where `bin/health-check` comes from. Re-run the same reading for
   the next release:

   ```sh
   curl -s https://raw.githubusercontent.com/Netcracker/qubership-trino/<version>/docker/Dockerfile | grep -E '^FROM|rm -rf|ENTRYPOINT'
   curl -s https://raw.githubusercontent.com/Netcracker/qubership-trino/<version>/docker/entrypoint.sh | tail -12
   curl -s https://raw.githubusercontent.com/trinodb/trino/<base version>/core/docker/Dockerfile | grep -E 'trino-server|health-check'
   ```

4. Check the connectors the chart ships. `databasescommon.configs` creates catalog files for `mongodb`,
   `cassandra`, `redis` and `tpch`, and the Trino image has to carry those plugins. The `1.4.2` Dockerfile
   removes only the `pinot` and `ranger` plugins, so the four remain (checked 2026-12-04). A release that
   removes a plugin makes the catalog fail to load, which surfaces as a Trino startup error rather than a
   missing catalog.
5. Keep `version` in [Chart.yaml](/chart/helm/hue/Chart.yaml) and `chart-version` in
   [helm-charts-release.yaml](/.github/workflows/helm-charts-release.yaml) equal; both are `0.1.0`. The action
   overwrites `Chart.yaml#version` at release time, so a mismatch publishes a chart whose version contradicts
   its source. Bump the pair only when the chart is deliberately re-versioned, not on every image update, and
   compare the two lines before releasing:

   ```sh
   grep -h '^version:' chart/helm/hue/Chart.yaml
   grep -h 'chart-version:' .github/workflows/helm-charts-release.yaml
   ```

6. Know where each image is registered before adding, renaming or removing one. A built image appears in
   [.github/docker-build-config.json](/.github/docker-build-config.json) (the release build matrix),
   [.github/workflows/push.yml](/.github/workflows/push.yml) (the build matrix),
   [.github/workflows/clean.yml](/.github/workflows/clean.yml) (the GHCR cleanup matrix) and
   [.github/helm-charts-release-config.yaml](/.github/helm-charts-release-config.yaml) (the tags the release
   action rewrites). A missing entry breaks nothing, which is why it drifts: the image still builds, but its
   tag is never rewritten or its package versions are never cleaned up.

### 6. Documentation and agent packages

1. Search for the previous values and repeat until only intentional occurrences remain:

   ```sh
   git grep -n "<old image tag>"
   git grep -n "<old trino release>"
   ```

   Historical notes in this file are the only acceptable leftovers.
2. Update the parameter table of [installation.md](/docs/public/installation.md) for the values the review
   added or removed. Several rows are already stale and are worth fixing while there. `image.registry` says
   `"ghcr.io"` while `values.yaml` ships the full repository. `databasescommon.enabled` and `trino.enabled`
   say `true` while the chart defaults to `false`, and `certManagerInegration.secretName` says `hue-tls` while
   the chart ships `hue-tls-cm`. `trino.securityContext.runAsUser` describes a key that lives under
   `podSecurityContext`.
3. Update the `Helm Chart Customizations` section of [README.md](/README.md) when a local edit is added or
   dropped. It is a curated snapshot of the local `values.yaml` and template deltas, not a copy of the files.
4. Leave [architecture.md](/docs/public/architecture.md), [security.md](/docs/public/security.md),
   [configuration-guide.md](/docs/public/configuration-guide.md) and [dev.md](/docs/internal/dev.md) alone
   unless a breaking change moves them; none of them carries a version.
5. Update the pinned versions in the QA skill
   [qa-hue SKILL.md](/agent-packages/qa-hue/.apm/skills/qa-hue/SKILL.md): the "The component" paragraph
   repeats the base image tag and `appVersion`, and the "Data-source variants" section names the embedded
   Trino release. Grep the skill for both the old tag and the old Trino version to be sure nothing else
   drifted.

### 7. Verification (definition of done)

1. All pipeline checks pass: the two image builds in [push.yml](/.github/workflows/push.yml) for `linux/amd64`
   and `linux/arm64`, the Python lint when `createdb.py` changed, and the conventional-commit check on the
   pull request.
2. The local chart renders, including the branches the defaults leave out; the list is in `4.4`.
3. Build the transfer image and render the chart out of it, because that is the artifact users install. The
   build runs the validator and the tag stamping, so it also proves the pins of `5.1`:

   ```sh
   docker build -f docker-transfer/Dockerfile -t qubership-hue-transfer:test .
   docker create --name transfer qubership-hue-transfer:test /none
   rm -rf ./target/chart && mkdir -p ./target/chart
   docker cp transfer:/chart/. ./target/chart
   docker cp transfer:/community-tag.yaml ./target/community-tag.yaml
   docker rm transfer
   helm template hue ./target/chart/helm/hue
   cat ./target/community-tag.yaml
   ```

   The image is `FROM scratch`, so `docker create` needs the `/none` argument even though the container never
   starts, and the chart lands under `target/chart/helm/hue` because the image copies the repository's
   `chart/` directory to `/chart`. The trailing `/.` in the `docker cp` source copies the contents rather than
   the directory itself, which would nest the tree one level deeper. `community-tag.yaml` must carry the new
   base tag; an empty value means the `FROM` line no longer matches the extraction in `2.1`.
4. There is no automated test suite in this repository. Verify by deployment in a disposable namespace, and
   report coverage as "verified by deployment":

   * fresh install: the job `hue-create-postgres-db` completes, and PostgreSQL holds the database, the role
     and the grants that [createdb.py](/hue_docker/createdb.py) creates;
   * the same fresh install after the Hue pod starts: the `desktop_*` tables exist, which proves that
     `hue migrate` ran, because the job does not create them;
   * upgrade over an existing database from the previous release: the pod starts,
     `kubectl exec deploy/hue-hue -- ./build/env/bin/hue migrate --plan` reports no planned operations, and
     the existing queries and history are still visible in the UI. Use `hue showmigrations --list` for the
     applied-versions listing; `migrate --list` is not a Django option and fails on argument parsing;
   * login works for the deployment's backend; for OIDC also check the logout redirect and that an admin user
     sees the admin UI. The image now runs Django 5.2 (5.2.20 patch pin) for the first time, so exercise the
     login path first;
   * a query runs end to end in the Hive editor, and in Trino when `trino.enabled` is on and the catalog for
     the data source is present;
   * readiness and liveness stay green for the configured scheme, HTTPS included;
   * the pod starts with `readOnlyRootFilesystem: true` and logs no write error;
   * on OpenShift, the Hue pod starts under the restricted SCC.
5. Sweep the old values one last time with the two commands of `6.1`, plus the Python pins from `2.4`. Decide
   on every hit and record the decision in the pull request.
6. Refresh the baseline table near the top of this runbook. It records what was verified, and a stale row
   turns the next run into guesswork.

## Useful links:

* https://github.com/cloudera/hue - hue github page
* https://github.com/cloudera/hue/releases - hue releases with the notes of the 4.x line
* https://github.com/cloudera/hue/tree/master/tools/kubernetes/helm/hue - hue community helm chart, the source
  of the local chart
* https://github.com/cloudera/hue/tree/master/tools/docker/hue - community image sources, including
  `startup.sh` and the base `Dockerfile`
* https://github.com/cloudera/hue/tree/master/desktop/conf.dist - default `hue.ini`, `gunicorn_log.conf` and
  `log.conf`
* https://hub.docker.com/r/gethue/hue/tags - community hue docker image
* https://docs.gethue.com/ - hue documentation
* https://docs.gethue.com/administrator/configuration/connectors/ - hue connectors configuration
* https://github.com/Netcracker/qubership-trino/releases - embedded Trino releases, source of the pinned image
