# Découvrir un cluster Kubernetes

Avant de créer des ressources, je commence par regarder l'état du cluster.

## Voir les nodes

```bash
kubectl get nodes
kubectl get nodes -o wide
```

La sortie détaillée donne notamment la version de Kubernetes, le système d'exploitation et l'adresse IP de chaque node.

Un **node** est une machine qui exécute les charges de travail. Le **control plane** décide où placer les Pods et garde l'état du cluster.

## Voir les ressources

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

Par défaut, `kubectl` utilise le namespace courant. Pour voir tous les namespaces :

```bash
kubectl get pods --all-namespaces
```

## Obtenir plus de détails

```bash
kubectl describe node NOM_DU_NODE
kubectl cluster-info
kubectl config current-context
```

`get` donne une vue rapide, alors que `describe` est plus utile pour comprendre la configuration ou une erreur.
