# Déploiement blue-green

Le blue-green utilise deux environnements identiques :

- **Blue** est la version actuellement utilisée.
- **Green** contient la nouvelle version.

Le trafic passe d'un environnement à l'autre avec un load balancer. Si Green pose un problème, le retour vers Blue est rapide.

## Architecture possible sur AWS

```text
Utilisateurs
     |
Application Load Balancer
     |------------------|
 Target Group Blue   Target Group Green
     |                  |
 Instances v1        Instances v2
```

L'ALB utilise au moins deux subnets dans des zones de disponibilité différentes. Chaque environnement possède son propre target group.

## Étapes que je retiens

1. Déployer la version Green sans modifier Blue.
2. Vérifier ses health checks et lancer les tests.
3. Envoyer une petite partie du trafic vers Green si un canary est prévu.
4. Basculer le trafic complet quand les métriques sont bonnes.
5. Garder Blue disponible pendant un certain temps pour le rollback.

## Points de vigilance

- Les deux versions doivent pouvoir utiliser la même base de données sans conflit.
- Les migrations de schéma doivent rester compatibles pendant la transition.
- Les health checks doivent vérifier l'application, pas seulement le port.
- La bascule et le retour arrière doivent être automatisés et observables.

Le principal avantage est un rollback rapide. Le coût est plus élevé pendant la période où les deux environnements tournent en parallèle.
