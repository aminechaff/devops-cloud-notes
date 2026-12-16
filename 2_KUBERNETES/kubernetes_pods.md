# Les Pods

Le Pod est la plus petite unité déployable dans Kubernetes. Il contient un ou plusieurs conteneurs qui partagent le même réseau.

## Créer rapidement un Pod

```bash
kubectl run nginx --image=nginx:alpine
kubectl get pods
```

## Créer un Pod avec un manifeste

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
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
kubectl apply -f pod.yaml
```

## Examiner un Pod

```bash
kubectl get pod nginx -o wide
kubectl describe pod nginx
kubectl logs nginx
```

La colonne `READY` indique le nombre de conteneurs prêts sur le nombre total. `1/2` veut donc dire qu'un seul conteneur sur deux est prêt.

En cas de `ErrImagePull` ou `ImagePullBackOff`, je regarde la section `Events` de `kubectl describe`. L'image peut être inexistante, mal écrite ou privée.

## Exécuter une commande dans le conteneur

```bash
kubectl exec -it nginx -- sh
```

## Supprimer le Pod

```bash
kubectl delete pod nginx
```

Un Pod créé seul n'est pas recréé automatiquement. Pour une application, j'utilise plutôt un Deployment.
