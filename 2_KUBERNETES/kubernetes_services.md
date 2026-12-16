# Les Services

Les Pods peuvent être recréés et changer d'adresse IP. Un Service fournit un point d'accès stable vers un groupe de Pods.

## Exemple ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f service.yaml
kubectl get services
kubectl describe service web-service
```

Le selector doit correspondre aux labels des Pods. Sinon le Service n'aura aucun endpoint.

```bash
kubectl get endpoints web-service
```

## Les ports

- `port` : port exposé par le Service.
- `targetPort` : port de l'application dans le Pod.
- `nodePort` : port ouvert sur les nodes pour un Service de type `NodePort`.

## Types courants

- `ClusterIP` : accessible seulement dans le cluster.
- `NodePort` : accessible via un port sur chaque node.
- `LoadBalancer` : demande généralement un load balancer au fournisseur cloud.

Pour tester localement sans changer le type du Service :

```bash
kubectl port-forward service/web-service 8080:80
```
