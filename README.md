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
| `apps/sample-app/` | Kustomize: Deployment (non-root, read-only root, no capabilities), Service, Ingress with a local-CA certificate. Its CI rewrites the image tag in `kustomization.yaml`. |
| `.github/workflows/validate.yml` | Every app must render with `kubectl kustomize`. |

To add an app: a new directory `apps/<name>/` with a `kustomization.yaml`
(or plain manifests). Argo CD picks it up within three minutes.

Who may write here: people through pull requests, and the CI of each app
through its own deploy key (`./lab deploy-key <app>` in k8s-lab), which can
push to this repository and nothing else.

## License

[Apache-2.0](LICENSE)
