# deployment

What runs in your [k8s-lab](https://github.com/denyall-dev/k8s-lab): the GitOps
repository for your applications. Argo CD in the lab watches it; every
directory under `apps/` becomes an Application `app-<dir>` in namespace `<dir>`.

Use it as a template: **Use this template → Create a new repository** in your
own organization, next to your copy of
[sample-app](https://github.com/denyall-dev/sample-app). The whole setup is in
k8s-lab's [docs/cicd.md](https://github.com/denyall-dev/k8s-lab/blob/main/docs/cicd.md).

| Path | What |
| --- | --- |
| `apps/sample-app/` | Kustomize: Deployment (non-root, read-only root, no capabilities), Service, Ingress with a local-CA certificate. Its CI proposes new image tags; `promote` applies them. |
| `.github/workflows/` | `validate` and `promote`, below |

To add an app: a new directory `apps/<name>/` with a `kustomization.yaml`
(or plain manifests). Argo CD picks it up within three minutes.

## Who may change what runs

Nobody pushes to `main`; everything is a pull request.

- **People:** a pull request, like any repository.
- **An app's CI:** never `main`. With its deploy key (`./lab deploy-key <app>`
  in k8s-lab) it force-pushes `deploy/<app>`, a *request* for a new image.
  The `promote` workflow takes only `newName` and `newTag` from it, checks
  that the image is in this organization's registry (`ghcr.io/<org>/…`) and
  that the tag is plain, applies them to the current `main`, renders the app,
  and opens one pull request per app, `deploy: <app> <tag>`, newest wins.
- **Merging:** `promote` merges that pull request right away. Set the
  repository variable `AUTO_MERGE` to `false` and it waits for a person: a
  manual approval, as for production.

| Workflow | When | What |
| --- | --- | --- |
| `validate` | every push and pull request | every app renders with `kubectl kustomize` |
| `promote` | push to `deploy/**` | the request becomes a pull request (and is merged) |

The organization must allow GitHub Actions to create pull requests
(Organization settings → Actions → General), and `main` should be protected by
a ruleset (pull request required, no force push); see k8s-lab's docs/cicd.md.

## License

[Apache-2.0](LICENSE)
