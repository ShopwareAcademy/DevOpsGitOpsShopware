# DevOpsGitOpsShopware

This project is part of the **DevOps** learning path of the Shopware Academy.

It shows the reference repository state for the practical lab **Deploying Shopware With GitOps and ArgoCD**.

It demonstrates how to:

- Store a Shopware Helm chart in a Git repository.
- Add GitOps-specific values in `values-gitops.yaml`.
- Let ArgoCD read the repository, render the chart, and reconcile the Kubernetes resources.
- Change the desired deployment state through Git commits.
- Observe the same deployment state in Git, the ArgoCD UI, and Kubernetes through `kubectl`.

Tested for **Shopware 6.7**.

## Reference Project

This repository is an educational reference state for the Academy practical lab. It is meant for comparing your local result with a known working GitOps repository state.

The most important files to compare are:

- `Chart.yaml`
- `values.yaml`
- `values-gitops.yaml`
- `templates/`

`values-gitops.yaml` is the main lab-specific values file. It changes the local hostname to `shopware-gitops.localhost` and keeps the GitOps deployment separate from the raw Kubernetes and Helm labs.

This lab intentionally uses only `values.yaml` and `values-gitops.yaml`. If you copied a `values-production.yaml` file from another chart state, remove it from this reference repository because ArgoCD does not use it in the lab.

This repository does not contain the ArgoCD `Application` manifest. In the lab, that manifest is created separately in the local `argocd-control` folder and applied with `kubectl`. This keeps the watched deployment repository focused on the desired Shopware state.

## About `.helmignore`

This lab repository does not need a `.helmignore` file.

A `.helmignore` file is useful when a chart directory contains files that Helm should ignore, for example, local notes, screenshots, temporary output, editor files, or test fixtures. This repository only contains chart files and values files, so there is nothing relevant to exclude for the lab.

If you later add local-only files to this repository, you can add a `.helmignore` file then. For the Academy lab, leaving it out keeps the repository easier to read.

## Use With ArgoCD

ArgoCD must be able to read this repository through a remote Git URL. For the local lab, push this repository to GitHub, GitLab, or another Git server that your local Kubernetes cluster can reach.

For a public training repository, the ArgoCD `Application` can use the HTTPS clone URL:

```txt
https://github.com/<your-github-user>/DevOpsGitOpsShopware.git
```

Private repositories also work, but then ArgoCD needs repository credentials, deploy keys, or another supported authentication method.

## Optional: Render the Chart Locally

You can check the chart before ArgoCD reads it:

```bash
helm lint .
helm template shopware-gitops . -f values-gitops.yaml
```

These commands only validate and render the chart locally. They do not create resources in Kubernetes, and they do not create a Helm release.

## License

MIT License.

You may use this project in commercial and professional projects.
It is provided as an educational example and comes without a warranty and without support.

## Contributing

This project is part of the Shopware Academy curriculum.
