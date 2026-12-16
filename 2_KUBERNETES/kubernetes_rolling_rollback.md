# Mises à jour et retours arrière

Kubernetes peut remplacer progressivement les Pods d'un Deployment sans couper complètement l'application.

## RollingUpdate

`RollingUpdate` est la stratégie par défaut. Les anciens Pods sont remplacés petit à petit.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
```

- `maxUnavailable` limite le nombre de Pods indisponibles.
- `maxSurge` limite le nombre de Pods supplémentaires pendant la mise à jour.

```bash
kubectl set image deployment/web nginx=nginx:stable-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
```

## Recreate

Avec `Recreate`, tous les anciens Pods sont arrêtés avant la création des nouveaux. Cette stratégie peut provoquer une interruption.

```yaml
spec:
  strategy:
    type: Recreate
```

## Revenir en arrière

```bash
kubectl rollout undo deployment/web
```

Pour revenir à une révision précise :

```bash
kubectl rollout undo deployment/web --to-revision=2
```

Je vérifie toujours l'état et les logs après une mise à jour.
