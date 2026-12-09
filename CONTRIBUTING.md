# Contributing

Thanks for looking. This is a small project with one maintainer, so a little coordination saves
both of us time.

- **Bugs:** open an issue with the application, the overlay you built and what you expected.
  A fix is welcome as a pull request.
- **New application or feature:** open an issue first. Not every idea fits, and it is better to
  find out before you write the manifests.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).

## How a directory is laid out

Each application has its own top-level directory:

- `base/`: the plain manifests and a `kustomization.yml` that wires them together. Config files
  become ConfigMaps through `configMapGenerator`, and the `images:` entry names the image without
  a tag.
- `overlays/default/`: points at `../../base`, pins the image as `newTag: <tag>@sha256:<digest>`
  and sets a namespace. Some applications also have `overlays/vm/`, which adds the
  VictoriaMetrics `VMServiceScrape` objects.
- `README.md`: an example of consuming the overlay, where the application has one.

`flux2-monitoring/` has no `base` or `overlays`: its `kustomization.yml` is at the top. Renovate
updates the image tags and digests in the overlays.

Check that what you changed still renders. Build the overlay, or the directory for
`flux2-monitoring`:

```sh
kustomize build <app>/overlays/default
```

## Checks

CI runs these on every pull request:

- actionlint and zizmor on the workflows.
- Trivy, in `fs` and `config` mode (`trivy.yaml`). `just trivy` runs the config scan locally.
- ansible-lint on the YAML. `.ansible-lint-ignore` lists the files that skip a rule, such as
  `yaml[octal-values]` for file modes in deployments.

`just lint` runs `pre-commit run -a` with the hooks in `.pre-commit-config.yaml`, which include
the YAML and JSON checks, actionlint and commitlint.

`k3d-config.yml` describes a single-node [k3d](https://k3d.io) cluster for trying a base by hand.
`just k3d-cluster-create` creates it and, because of the config, also makes it the current context
in your default kubeconfig.

## Pull requests

- Keep a pull request to one change.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`). release-please builds the changelog and the next version from them.
- A release is a pull request that release-please opens. Merging it tags `v<version>`, creates the
  GitHub release and publishes and signs the OCI artifact.

## License

By contributing you agree that your contribution is licensed under the
[Apache License 2.0](LICENSE), the license of this project.
