# Mes notes Kubernetes

Kubernetes sert à déployer et gérer des applications conteneurisées sur un cluster.

## Contenu

- [Découvrir un cluster](familiarize_with_kubernetes.md)
- [Pods](kubernetes_pods.md)
- [ReplicaSets](kubernetes_replicasets.md)
- [Deployments](kubernetes_deployments.md)
- [Mises à jour et retours arrière](kubernetes_rolling_rollback.md)
- [Services](kubernetes_services.md)

## Organisation générale

Un Deployment gère un ReplicaSet, le ReplicaSet maintient les Pods et un Service permet de les joindre avec une adresse stable.
