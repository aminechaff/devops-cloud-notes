# Les ReplicaSets

Un ReplicaSet maintient en permanence le nombre de Pods demandé. Si un Pod disparaît, il en crée un nouveau.

## Exemple

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
```

Le selector et les labels du modèle doivent correspondre.

```bash
kubectl apply -f replicaset.yaml
kubectl get replicasets
kubectl get pods -l app=web
```

## Changer le nombre de Pods

```bash
kubectl scale replicaset web-rs --replicas=5
kubectl get rs web-rs
```

## Tester le remplacement automatique

Je peux supprimer un Pod puis observer le ReplicaSet en créer un autre :

```bash
kubectl delete pod NOM_DU_POD
kubectl get pods -w
```

En pratique, je crée rarement un ReplicaSet directement. Un Deployment le gère à ma place et ajoute la gestion des mises à jour.
