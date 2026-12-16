# Architecture d'une application de partage de photos

Cette architecture sépare la partie web, la base de données et le traitement des images.

## Vue générale

```text
Internet
   |
Application Load Balancer
   |
Serveurs web en subnets privés
   |--------------------------|
RDS privé                   S3 privé
                               |
                            Lambda
```

## Composants

- Une VPC avec des subnets publics pour l'ALB et privés pour l'application et RDS.
- Un ALB répartit le trafic entre les serveurs web.
- RDS stocke les comptes, publications et commentaires.
- S3 stocke les photos.
- Lambda peut extraire les métadonnées ou créer des miniatures.
- Secrets Manager garde les identifiants de base de données.
- CloudWatch collecte les logs, métriques et alarmes.

## Sécurité

- RDS ne doit pas être accessible directement depuis Internet.
- Le groupe de sécurité de RDS accepte seulement le groupe de l'application.
- Le bucket bloque l'accès public et utilise le chiffrement.
- Les rôles IAM suivent le principe du moindre privilège.
- L'application obtient les secrets à l'exécution au lieu de les stocker dans le code.
- HTTPS doit être terminé sur l'ALB avec un certificat ACM.

Pour une forte charge, je peux placer les images derrière CloudFront et rendre les serveurs web stateless afin de les mettre à l'échelle.
