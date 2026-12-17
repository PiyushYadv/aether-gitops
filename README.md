# GitOps repository for Aether

Argo CD makes the Kubernetes cluster match this repository.

- `charts/app/`: the Helm chart every app uses (one Deployment and one Service).
- `apps/<namespace>/values.yaml`: one folder per Aether project. **Aether writes these**: every
  deploy or rollback is a commit that changes `image.tag`. The Git history is the deployment
  history.

Nothing secret belongs here: the values are image names, ports and resource sizes.
