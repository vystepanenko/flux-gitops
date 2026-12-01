# flux-gitops

GitOps repository for [Flux](https://fluxcd.io/). The repository, the GKE cluster and the Flux
bootstrap are created with Terraform in [tf-gke-infra](https://github.com/vystepanenko/tf-gke-infra);
from then on Flux keeps the cluster in sync with this repository.

## Layout

```
clusters/
├── flux-system/                 # written by the Flux bootstrap, Flux manages itself from here
│   ├── gotk-components.yaml     # Flux controllers and CRDs (v2.10.1)
│   ├── gotk-sync.yaml           # GitRepository flux-system (checked every minute) + Kustomization applying ./clusters
│   └── kustomization.yaml
└── gbot/                        # the application
    ├── namespace.yaml           # Namespace gbot
    ├── gitrepository.yaml       # GitRepository gbot: github.com/vystepanenko/gBot, branch develop, every minute
    └── helmrelease.yaml         # HelmRelease gbot: chart ./helm from GitRepository/gbot, reconcileStrategy Revision
```

Flux reads this repository over SSH with a deploy key created by Terraform.

## How gBot is delivered

1. A push to `develop` of [gBot](https://github.com/vystepanenko/gBot) runs its GitHub Actions workflow:
   tests, image `ghcr.io/vystepanenko/gbot:v1.0.0-<commit>-linux-amd64`, then a commit that writes the
   new tag into `helm/values.yaml`.
2. `GitRepository gbot` sees the new `develop` revision within a minute.
3. `HelmRelease gbot` builds the chart from that revision and upgrades the release. With
   `reconcileStrategy: Revision` every commit gives a new chart artifact `1.1.0+<commit>`; the default
   `ChartVersion` would ignore the tag update, because CI does not change `version` in `Chart.yaml`.

The manifests were generated with the Flux CLI:

```sh
flux create source git gbot --url=https://github.com/vystepanenko/gBot --branch=develop \
  --interval=1m --namespace=gbot --export > clusters/gbot/gitrepository.yaml
flux create helmrelease gbot --source=GitRepository/gbot --chart=./helm \
  --reconcile-strategy=Revision --interval=1m --namespace=gbot --export > clusters/gbot/helmrelease.yaml
```

## The token Secret

The bot reads `TELE_TOKEN` from the Secret `gbot` (key `token`). It is not stored in git; it is created
by hand after Flux has created the namespace and **before** the `HelmRelease` is committed — a first
install that fails because the Secret is missing is not retried until the next chart revision (the next
commit on gBot `develop`), which would then hide the failure:

1. commit `clusters/gbot/namespace.yaml`, wait for `kubectl get ns gbot`;
2. create the Secret:

   ```sh
   read -rsp 'TELE_TOKEN: ' TELE_TOKEN; echo
   kubectl -n gbot create secret generic gbot --from-literal=token="$TELE_TOKEN"
   unset TELE_TOKEN
   ```

3. commit `gitrepository.yaml` and `helmrelease.yaml`.

If the release is stuck in a failed install anyway: `flux reconcile helmrelease gbot -n gbot --reset`.

## Check

```sh
flux get all -A
helm -n gbot history gbot
kubectl -n gbot get deploy gbot -o jsonpath='{..image}'
```

## Test run on GKE (2026-12-01)

A push to gBot `develop` — commit `c8c60b8` — ran
[CI run 46739576413](https://github.com/vystepanenko/gBot/actions/runs/46739576413), which pushed the image
and the tag update `63644b9` (20:37:20 UTC). Flux upgraded the release 5 seconds later:

```
$ flux get all -A
NAMESPACE    NAME                       REVISION              READY  MESSAGE
flux-system  gitrepository/flux-system  main@sha1:6dfd055f    True   stored artifact for revision 'main@sha1:6dfd055f'
gbot         gitrepository/gbot         develop@sha1:63644b92 True   stored artifact for revision 'develop@sha1:63644b92'
gbot         helmchart/gbot-gbot        1.1.0+63644b92abe9    True   packaged 'gbot' chart with version '1.1.0+63644b92abe9'
gbot         helmrelease/gbot           1.1.0+63644b92abe9    True   Helm upgrade succeeded for release gbot/gbot.v3 with chart gbot@1.1.0+63644b92abe9
flux-system  kustomization/flux-system  main@sha1:6dfd055f    True   Applied revision: main@sha1:6dfd055f

$ helm -n gbot history gbot
REVISION  UPDATED                   STATUS      CHART                    DESCRIPTION
1         Tue Dec  1 20:33:32 2026  superseded  gbot-1.1.0+788142f0f574  Install complete
2         Tue Dec  1 20:36:26 2026  superseded  gbot-1.1.0+c8c60b8dc44d  Upgrade complete
3         Tue Dec  1 20:37:25 2026  deployed    gbot-1.1.0+63644b92abe9  Upgrade complete

$ kubectl -n gbot get deploy gbot -o jsonpath='{..image}'
ghcr.io/vystepanenko/gbot:v1.0.0-c8c60b8-linux-amd64
```

Revision 2 is the code commit itself (same image, new chart revision), revision 3 is the tag update
from CI with the new image. The cluster was destroyed after the test; the manifests stay here.
