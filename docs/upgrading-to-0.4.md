# Upgrading to 0.4

Kit v0.4.0 runs every pod as non-root and meets the `restricted` Pod Security
Standard. Check these before bumping:

- **nginx listens on 8080** (was 80). A project that replaces
  `app-nginx-config` with its own server block must change `listen 80;` to
  `listen 8080;` in the same commit. The Service still listens on 80, so
  ingresses don't change.
- **nginx image**: the kit's image is now built on nginx unprivileged. Pin an
  `nginx-sha-*` tag built from 0.4.0 or later (the first is
  `nginx-sha-c14dce3a67b128144ddeb80b10fa86355ffa6200`); an older image can't
  write its pid file as uid 101. Don't rely on `nginx-latest`: the pull policy
  for it is `IfNotPresent`, so a node that has it cached keeps starting the
  old image.
- **App image runs as uid 1000.** The app, messenger and scheduler pods run as
  1000:1000 with `fsGroup: 1000`. A project image with a different user must
  patch `securityContext.runAsUser` / `runAsGroup`.
- **Postgres runs as uid 70** (the alpine image's postgres user) with
  `fsGroup: 70`. On the first start the kubelet gives group 70 to the existing
  volume once; the entrypoint then resets PGDATA to 0700. Take a volume
  snapshot first. A project that swaps in the Debian image must patch the uid
  to 999.
- **Redis runs as 999:1000** (the alpine image's redis user).
- **NetworkPolicy**: the base adds `default-ingress`, so only pods in the same
  namespace and Traefik can connect in. A namespace reached from elsewhere
  needs an extra policy.
- Pods no longer mount a service account token.

Once a namespace runs 0.4.0 or later, it can enforce the standard:

```yaml
metadata:
  labels:
    pod-security.kubernetes.io/enforce: restricted
```
