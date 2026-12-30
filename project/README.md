# project

The base Kustomization of the Todo project and its Argo CD and cluster setup. See [../README.md](../README.md) for how this repository is used (exercise 4.10).

The comments in these files refer to sections of the project documentation, for example "Broadcaster (exercise 4.6)" or exercise 3.11. That documentation stays with the code, in [devops-with-kubernetes/project/README.md](https://github.com/inga-divra/devops-with-kubernetes/blob/main/project/README.md).

The Secret `todo-postgres-secret` is not in this repository; it is made by hand in each namespace (`project`, `staging`), see "Production and staging (exercise 4.9)" there.
