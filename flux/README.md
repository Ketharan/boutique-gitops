# `flux/` — the reconcile chain, and the `cs-03-gitops` demo branch

Five objects: one `GitRepository` and four `Kustomization`s, applied in a `dependsOn` chain
(`boutique-namespaces` → `boutique-platform-config` → `boutique-projects` +
`quality-engineering-projects`). Ordering matters: a binding that names an Environment that does
not exist yet does not resolve. The top-level README ("Applying it") explains the split with the
installer.

## What this branch is

`cs-03-gitops` exists so Flux can run on the read-only showroom VM for CS Enablement Session #03
(2026-12-10) without changing what `main` says. Differences from `main`:

| Change | Why |
|---|---|
| `gitrepository.yaml` points at `openchoreo-playground/boutique-gitops`, branch `cs-03-gitops`, with `secretRef: boutique-gitops-ro` | the repo is private; the demo PRs land on this branch, not `main` |
| `storefront/components/frontend/release-lines/` moved under `pending/` | the VM runs OpenChoreo **1.3.3**; `ReleaseLine` exists only from 1.4.0-m.3, and one unknown kind leaves the whole `boutique-projects` Kustomization not Ready |

Everything else is `main` as of `915037d`.

## Bringing Flux up on the VM (one-time, ~15 min)

Flux is not part of the installer. The cluster has the estate applied by hand, so Flux's first
reconcile adopts those objects (server-side apply, force) and from then on reverts anything that
differs from this branch.

**0. Pin the running images first.** Committed `workload.yaml` files carry upstream `v0.10.5`
bootstrap tags; builds on the VM will have written other tags into the Workloads. Flux would
revert them with a Ready result. Before step 2:

```bash
kubectl diff -R -f namespaces/boutique/ ; kubectl diff -R -f namespaces/quality-engineering/   # expect image diffs only
kubectl get workloads -A -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.container.image'
```

Copy each running image into its `workload.yaml`, commit on this branch ("Pin workloads to the
images running on the VM"). Then suspend the build driver for the session window (on the showroom
it is `boutique-build-driver` in `boutique-ops`; check its kind on the VM) so it does not reopen
the diff.

**1. Install Flux** (v2.10.1, 2026-11-20) and the read token:

```bash
kubectl apply -f https://github.com/fluxcd/flux2/releases/download/v2.10.1/install.yaml
kubectl -n flux-system create secret generic boutique-gitops-ro \
  --from-literal=username=git --from-literal=password='<fine-grained PAT, Contents: read-only, this repo>'
```

**2. Apply this directory and watch it go Ready:**

```bash
kubectl apply -f flux/
kubectl -n flux-system get gitrepository,kustomization        # four Kustomizations Ready, revision cs-03-gitops@sha1:…
```

`prune: true` removes only objects Flux itself applied (they carry its labels), so hand-applied
objects that are not in Git, such as the captured ReleaseBindings' pins, are left alone.

**Force a pull instead of waiting for the interval:**

```bash
kubectl -n flux-system annotate --overwrite gitrepository/boutique-gitops reconcile.fluxcd.io/requestedAt="$(date +%s)"
kubectl -n flux-system annotate --overwrite kustomization/boutique-projects reconcile.fluxcd.io/requestedAt="$(date +%s)"
```

## After the session

Either leave Flux owning the estate from this branch (then the build driver must stay off, or
images flap), or suspend the two project Kustomizations:

```bash
kubectl -n flux-system patch kustomization boutique-projects -p '{"spec":{"suspend":true}}' --type=merge
kubectl -n flux-system patch kustomization quality-engineering-projects -p '{"spec":{"suspend":true}}' --type=merge
```

Merging this branch into `main` is a separate decision: it carries the image pins and the
release-line move, both of which are right for the 1.3.3 VM and wrong for a 1.4 cluster.
