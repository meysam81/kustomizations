<h1 align="center">kustomizations</h1>

<p align="center">
  <strong>Plain Kubernetes manifests for applications whose Helm charts do not expose what you need, as Kustomize bases you patch instead of templating around the chart. Renovate opens the pull requests that update the pinned images.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/kustomizations/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/kustomizations/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/kustomizations/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/kustomizations?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/kustomizations?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/kustomizations"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="#use-it-as-an-oci-artifact"><img alt="OCI artifact on ghcr.io" src="https://img.shields.io/badge/OCI%20artifact-ghcr.io-2496ED?logo=kubernetes&logoColor=white&style=flat-square"></a>
  <a href="#verify-the-artifact"><img alt="Artifacts signed with cosign" src="https://img.shields.io/badge/signed-cosign-5b3cc4?logo=sigstore&logoColor=white&style=flat-square"></a>
</p>

A Helm chart only lets you change what its author thought to expose. When you need a volume, an
environment variable from a secret store, or some other field the chart has no value for, you end
up templating around the chart. Here each application is a set of plain manifests wrapped in a
Kustomize base, so the same change is one patch in your own `kustomization.yml`.

Build one straight from this repository. It needs [kustomize](https://kustomize.io) and `git`:

```sh
kustomize build 'https://github.com/meysam81/kustomizations//echo-server/overlays/default?ref=v<version>'
```

Shortened to the kind and name of each object it renders:

```text
kind: ServiceAccount
  name: echo-server
kind: ConfigMap
  name: echo-server-6thkffdbt8
kind: Service
  name: echo-server
kind: Deployment
  name: echo-server
```

## Use a base

Put the base in `resources` of your own `kustomization.yml`, then change what you need. This one
moves the echo server to its own namespace and adds an environment variable from a secret:

```yaml
resources:
  - https://github.com/meysam81/kustomizations//echo-server/overlays/default?ref=v<version>&timeout=5m

namespace: demo

patches:
  - target:
      kind: Deployment
      name: echo-server
    patch: |
      - op: add
        path: /spec/template/spec/containers/0/env
        value:
          - name: API_TOKEN
            valueFrom:
              secretKeyRef:
                name: my-secret
                key: token
```

Replace `v<version>` with a [release tag](https://github.com/meysam81/kustomizations/releases) so
your build does not change under you. `kustomize build .` renders the result.

- Point at an `overlays/<name>` directory where the application has one. The overlay pins the image
  (`newTag: <tag>@sha256:<digest>`) and sets a namespace; the `base` directory underneath has no
  image tag. Override either in your own `kustomization.yml` with `images:` and `namespace:`.
- The `vm` overlays add a `VMServiceScrape` for the VictoriaMetrics operator, so they need its
  CRDs.
- An application's own config file is a ConfigMap in the base. Replace or merge it with
  `configMapGenerator` and `behavior: replace` or `behavior: merge`.
- There is no values file. Anything a base does not expose is a patch you write.
- Most application directories have their own README with an example. The `ref=` values in those
  examples are older tags: use a current one.

## What is in here

Each name links to the directory. "Overlays" lists the subdirectories of `overlays/` you can point
at; a directory with none is the base itself.

### Ory identity stack

| Directory                                                   | What it deploys                                                                                                                | Overlays        |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| [`hydra`](hydra/)                                           | Ory Hydra, the OAuth 2.0 and OpenID Connect server, with public and admin Services.                                            | `default`, `vm` |
| [`hydra-maester`](hydra-maester/)                           | The Hydra Maester controller, with its OAuth2Client CRD and RBAC.                                                              | `default`       |
| [`kratos`](kratos/)                                         | Ory Kratos (distroless image), with public, admin and courier Services.                                                        | `default`, `vm` |
| [`kratos-admin-ui`](kratos-admin-ui/)                       | [ory-admin-ui](https://github.com/licenseware/ory-admin-ui), an admin panel for Kratos.                                        | `default`       |
| [`kratos-selfservice-ui-node`](kratos-selfservice-ui-node/) | Ory's Node.js self-service UI for Kratos.                                                                                      | `default`       |
| [`kratos-allowlist`](kratos-allowlist/)                     | [kratos-allowlist](https://github.com/meysam81/kratos-allowlist), a Kratos webhook that limits registration to listed domains. | `vm`            |
| [`oathkeeper`](oathkeeper/)                                 | Ory Oathkeeper, the identity and access proxy, with API, proxy and metrics Services.                                           | `default`, `vm` |
| [`oathkeeper-maester`](oathkeeper-maester/)                 | The Oathkeeper Maester controller and its Rule CRD. Creates an empty `oathkeeper-rules` ConfigMap if there is none.            | `default`, `vm` |

### Cluster add-ons

| Directory                                                             | What it deploys                                                                                                                                                   | Overlays  |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| [`amazon-eks-pod-identity-webhook`](amazon-eks-pod-identity-webhook/) | The Amazon EKS Pod Identity Webhook, in `kube-system`. Needs cert-manager: it creates a self-signed ClusterIssuer and the webhook's Certificate.                  | `default` |
| [`flux2-monitoring`](flux2-monitoring/)                               | A PodMonitor for the Flux controllers and three Grafana dashboards (cluster, control plane, logs), in `monitoring`. Needs the PodMonitor CRD.                     | none      |
| [`prowler`](prowler/)                                                 | The Prowler dashboard and a daily CronJob that scans the cluster, then restarts the dashboard. It mounts a PersistentVolumeClaim named `prowler` that you create. | `default` |

### Applications and tools

| Directory                                   | What it deploys                                                                                                                                           | Overlays  |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| [`odoo`](odoo/)                             | Odoo, with web and live-chat Services. The overlay sets no image tag: set one with `images:`.                                                             | `default` |
| [`redis-commander`](redis-commander/)       | [Redis Commander](https://github.com/joeferner/redis-commander), a web UI for Redis.                                                                      | `default` |
| [`listings-directory`](listings-directory/) | [listings-directory](https://github.com/meysam81/listings-directory), one static page of links to your internal tools, per environment, from a JSON file. | `default` |
| [`default-backend`](default-backend/)       | [default-backend](https://github.com/meysam81/default-backend), a one-page HTML default backend for a load balancer or ingress.                           | `default` |
| [`echo-server`](echo-server/)               | [echo-server](https://github.com/developer-friendly/echo-server), which answers with the payload of the request.                                          | `default` |
| [`ealenn-echo-server`](ealenn-echo-server/) | The `ealen/echo-server` image, a second echo server, configured through environment variables.                                                            | `default` |

## Use it as an OCI artifact

Releases from v1.4.6 on are also published as one OCI artifact,
`ghcr.io/meysam81/kustomizations:v<version>`, holding the whole repository tree. Pull it to look
inside:

```sh
flux pull artifact oci://ghcr.io/meysam81/kustomizations:v<version> --output ./kustomizations
```

To have Flux reconcile a base from it, point an `OCIRepository` at the artifact and a Flux
`Kustomization` at a path inside it. This checks the cosign signature before using the artifact
(see [Verify the artifact](#verify-the-artifact)):

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: kustomizations
  namespace: flux-system
spec:
  interval: 12h
  ref:
    tag: v<version>
  url: oci://ghcr.io/meysam81/kustomizations
  verify:
    provider: cosign
    matchOIDCIdentity:
      - issuer: ^https://token.actions.githubusercontent.com$
        subject: ^https://github.com/meysam81/kustomizations/.github/workflows/ci.yml@refs/heads/main$
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: echo-server
  namespace: flux-system
spec:
  interval: 1h
  path: ./echo-server/overlays/default
  prune: true
  sourceRef:
    kind: OCIRepository
    name: kustomizations
  targetNamespace: default
  wait: true
```

The artifact is a Flux artifact, not a Helm chart: tools that read an OCI registry as a Helm
repository cannot use it.

### Verify the artifact

Release artifacts are signed with
[cosign](https://docs.sigstore.dev/cosign/system_config/installation/), without a long-lived key,
by this repository's `ci` workflow:

```sh
cosign verify ghcr.io/meysam81/kustomizations:v<version> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/meysam81/kustomizations/.github/workflows/ci.yml@refs/heads/main
```

## Versions and tags

The whole repository has one version. release-please reads the conventional commits on `main` and
opens a release pull request; merging it tags `v<version>` and creates the GitHub release. A tag
does not mean one application changed: the [changelog](CHANGELOG.md) says what did. Each release
publishes the single artifact above, with every application under its own directory.

The registry has other tags too. A push to `main` publishes the tree under the numeric CI run ID and
moves `latest` to it, so `latest` is the newest build of `main`, not the newest release. Pin a
`v<version>` tag, as in the examples.

## Why Kustomize and not Helm

I have found the official Helm charts of these applications inflexible and short on expressiveness.
One example is production use with an external secrets operator: not being able to change volumes
and environment variables is a deal breaker, and with a base it is one patch. I
prefer Kustomize because it is part of Kubernetes itself and because of how far its patches go. I
respect the people maintaining the upstream charts and still use most of those charts day to day;
these bases are for the applications where the chart gets in the way.

## Staying up to date

Renovate watches the image tags in the overlays and opens pull requests that update the tag and its
digest. New versions reach you in a release, so the newest upstream version can be ahead of the
newest tag here.

## Contributing and security

Bug reports and fixes are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) covers the layout, the checks
and how releases happen. Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md)
describes.

## License

[Apache-2.0](LICENSE).

---

If a base saved you from fighting a Helm chart, a [star](https://github.com/meysam81/kustomizations)
helps other people find it.
