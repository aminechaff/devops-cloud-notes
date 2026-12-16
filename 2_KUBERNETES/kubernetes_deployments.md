# Les Deployments

Un Deployment décrit l'état attendu d'une application et gère ses ReplicaSets et ses Pods.

## Exemple

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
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
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

## Vérifier l'état

```bash
kubectl describe deployment web
kubectl rollout status deployment/web
```

Si les Pods ne sont pas prêts, je vérifie ensuite un Pod précis :

```bash
kubectl describe pod NOM_DU_POD
kubectl logs NOM_DU_POD
```

## Modifier l'image

```bash
kubectl set image deployment/web nginx=nginx:stable-alpine
kubectl rollout status deployment/web
```

Je préfère modifier le fichier YAML puis refaire `kubectl apply` afin de garder la configuration dans Git.
