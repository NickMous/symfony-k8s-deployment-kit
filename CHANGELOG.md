# Changelog

## Unreleased

- The docs and examples pin the nginx image to an `nginx-sha-*` tag. Nodes
  cache `nginx-latest` (pull policy `IfNotPresent`) and kept starting the
  pre-0.4.0 image, which can't run as uid 101.

## 0.4.0 (2026-12-21)

Read [docs/upgrading-to-0.4.md](docs/upgrading-to-0.4.md) before bumping.

- Every pod runs as non-root and meets the `restricted` Pod Security
  Standard: the app, messenger and scheduler as 1000, nginx as 101, Postgres
  as 70 and Redis as 999.
- nginx listens on 8080 (was 80). Custom nginx server blocks must change too.
- The nginx image is built on nginx unprivileged.
- The base adds a NetworkPolicy, `default-ingress`: only pods in the same
  namespace and Traefik (in `kube-system`) may connect in.
- Pods no longer mount a service account token.

## 0.3.4 (2026-12-21)

- The nginx image is built on nginx 1.31 (was 1.27).
- The workflows check out code with `actions/checkout` v7 (was v6).

## 0.3.3 (2026-12-21)

- `certificate.yaml` is now optional in the staging overlay. When it's
  missing, the staging workflow skips it and removes a branch's old one, so
  branches can share one certificate, such as a `*.staging.DOMAIN` wildcard
  kept in the fleet repo. Per-branch certificates fail with cert-manager 1.22
  and later when the `_acme-challenge` names are delegated with a wildcard
  CNAME. See "Per-branch staging" in the README.

## 0.3.2 (2026-12-05)

- Both deploy workflows failed at "Create Sentry release" with
  `sentry-cli: command not found`: the Sentry installer now installs Sentry
  CLI v4, which is called `sentry`. The workflows now pin `sentry-cli`
  2.58.6. The image is built and pushed before that step, but the deploy
  after it didn't run.

## 0.3.1 (2026-12-03)

- The production workflow no longer fails at "Create Sentry release" with
  "Could not find the SHA of the previous release in the git history". Sentry
  releases belong to the organization, so the previous release is often a
  staging release of a branch that has since been squash-merged. Commits are
  now attached with `--ignore-missing`, as staging already did; when that
  commit is missing, Sentry attaches the last 20 commits. On 0.3.0 and older
  the release is created but not finalized, and re-running the job fails the
  same way. See "Sentry releases" in the README for how to finish such a
  release by hand.

## 0.3.0 (2026-11-23)

- New opt-in component `components/scheduler`: a Deployment that runs
  `messenger:consume scheduler_default` for Symfony Scheduler. It always has
  one replica and stops the old pod before starting the new one, so scheduled
  tasks never run twice; keep `scheduler_default` out of the messenger worker.
  It's otherwise the same as the messenger worker (init containers, env,
  resources). Mount the storage volume when tasks work with files; see the
  README and `examples/overlay-production/patches/scheduler-storage.yaml`.

## 0.2.2 (2026-11-20)

- New opt-in component `components/staging-volume-cleanup` for the per-branch
  staging generator: when a branch is cleaned up, its StatefulSet volumes
  (the Postgres data) are deleted with it instead of being left behind.
  Scaling to 0 still keeps them. Don't use it in production.

## 0.2.1 (2026-11-20)

Use this instead of 0.2.0.

- Redis updates stop the old pod before starting the new one through a
  rolling update with `maxSurge: 0`. The `Recreate` strategy from 0.2.0 can't
  be applied to existing Deployments (their defaulted `rollingUpdate` fields
  aren't allowed with it), which made the whole apply fail.
- Redis 8 can write to a new volume: the pod sets `fsGroup` to the redis
  group. Without it, Redis failed with "Can't open or create append-only dir:
  Permission denied", because the image skips fixing ownership when the volume
  contains `lost+found`. Existing volumes weren't affected.

## 0.2.0 (2026-11-20)

**Breaking:** Postgres runs on `postgres:18-alpine` (was `postgres:16-alpine`).
Postgres 18 can't open a Postgres 16 data directory, so existing databases
need a one-time dump and restore before or while moving to this version. A
database that hasn't been migrated stops with "database files are
incompatible with server" instead of starting empty. Follow
[docs/upgrading-to-postgres-18.md](docs/upgrading-to-postgres-18.md).

- The `wait-for-postgres` init container uses `postgres:18-alpine` too.
- Redis restarts with the `Recreate` strategy. Its volume is ReadWriteOnce, so
  with a rolling update a new pod on another node waited forever to attach it.

## 0.1.9 (2026-11-19)

- Redis runs on `redis:8-alpine` (was `redis:7-alpine`). Existing data carries
  over: Redis 8 loads the append-only files Redis 7 wrote. Idle memory rises
  from about 10 MB to about 24 MB because the image loads its bundled modules;
  the 64Mi limit still fits.

## 0.1.8 (2026-11-16)

- A published release, or a change to the README, `docs/`, `examples/` or
  `imlostincode.json` on main, asks imlostincode.com to rebuild, so the docs
  there stay current. No changes to the kit itself.

Earlier releases are listed on
[GitHub](https://github.com/NickMous/symfony-k8s-deployment-kit/releases).
