# dwk-project-config

The Kubernetes and GitOps configuration of the Todo project of the University of Helsinki course [DevOps with Kubernetes 2026](https://courses.mooc.fi/org/uh-cs/courses/devops-with-kubernetes-2026).

Exercise 4.10: the project uses two repositories.

| Repository | Contents |
| --- | --- |
| [inga-divra/devops-with-kubernetes](https://github.com/inga-divra/devops-with-kubernetes) | the code (`the_project`, `todo_backend`, `todo_cronjob`, `broadcaster`), the GitHub Actions workflow that builds the images, all other exercises of the course |
| **inga-divra/dwk-project-config** (this one) | what runs in GKE: the Kubernetes manifests, the staging and production configuration that Argo CD deploys, the Argo CD Applications and the cluster setup |

## How a change gets to the cluster

```text
devops-with-kubernetes                           dwk-project-config (this repository)      GKE (Argo CD Core)
push to main  ─> build 4 images main-<SHA> ───> commit: gitops/staging (newTag lines) ──> namespace staging
push tag X    ─> build 4 images X-<SHA> ──────> commit: gitops/production/manifests.yaml ─> namespace project
```

- The workflow [.github/workflows/project.yaml](https://github.com/inga-divra/devops-with-kubernetes/blob/main/.github/workflows/project.yaml) of the code repository pushes here with an SSH **deploy key** that can write only to this repository. Its private key is a secret of the GitHub environment `CONFIG_REPO` there, which only `main` and tags may use. This repository has no workflows, so its commits start nothing.
- Argo CD reads this public repository without credentials and deploys it; nothing here is applied by hand except the files in `project/argocd` and `project/cluster-setup`, once.
- **Production changes only for a Git tag** of the code repository: `gitops/production/manifests.yaml` is fully rendered and refers to nothing else, so a change of the base here reaches staging at once and production only with the next tag.

## Files

| Path | Purpose |
| --- | --- |
| [project/kustomization.yaml](project/kustomization.yaml), [project/manifests](project/manifests) | the base of the project: PostgreSQL, todo-backend, frontend, CronJobs, broadcaster |
| [project/manifests-test](project/manifests-test) | the test receiver of the broadcaster, only in branch environments |
| [gitops/staging](gitops/staging) | staging (namespace `staging`): the base with patches; broadcaster only logs, no backup, `ClusterIP` |
| [gitops/production-template](gitops/production-template) | what a tag renders; Argo CD never reads it |
| [gitops/production/manifests.yaml](gitops/production/manifests.yaml) | production (namespace `project`): the rendered snapshot of the newest tag |
| [project/argocd](project/argocd) | the Applications `todo-production` and `todo-staging` |
| [project/cluster-setup](project/cluster-setup) | Argo CD Core with requests and limits, the AppProjects (each allows only this repository and its own namespace; see below for the temporary second repository), NATS Helm values, the RBAC of the deployment workflow for branch environments |

Branch environments of the code repository (a namespace per branch) are still deployed by its workflow, with the base `project/` of this repository.

## What is not here

**No Secrets.** `todo-postgres-secret` (both namespaces) and `broadcaster-secret` (production only) are made by hand with kubectl, outside Argo CD. Argo CD never manages or deletes them.

## Data safety

- Production keeps its PostgreSQL, PersistentVolumes (`Retain`), backups (`todo-backup`, daily to Cloud Storage) and public IP.
- `todo-production` has `prune: false` and no finalizer; the PVC and the StatefulSet `todo-postgres` have `argocd.argoproj.io/sync-options: Prune=false,Delete=false`.
- Exercise 4.10 moved these files here unchanged: the Applications kept their names and paths, only `repoURL` changed, so Argo CD found the same manifests and recreated nothing.
- **Temporary:** for the migration both AppProjects also allow the code repository `https://github.com/inga-divra/devops-with-kubernetes.git` in `spec.sourceRepos`, so the Applications stay valid while they are switched. After both Applications are switched and verified (new `repoURL`, `Synced / Healthy`, pods not recreated), remove that line from both AppProjects and apply them again with kubectl (Argo CD does not manage the AppProjects).

## History

Exercises 3.5 to 4.9 kept these files in the code repository; see its [project/README.md](https://github.com/inga-divra/devops-with-kubernetes/blob/main/project/README.md) for every step, and the tag [4.9](https://github.com/inga-divra/devops-with-kubernetes/tree/4.9) for their last state there.
