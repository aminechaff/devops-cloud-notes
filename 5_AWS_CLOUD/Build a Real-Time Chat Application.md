# Architecture d'un chat en temps réel

Pour un chat serverless, API Gateway peut maintenir les connexions WebSocket et Lambda traiter les événements.

## Flux principal

```text
Client WebSocket
      |
API Gateway WebSocket
      |
Lambda de connexion et de messages
      |--------------------|
DynamoDB connexions      SQS
                          |
                    Lambda d'archivage
                          |
                    DynamoDB historique
```

## Rôle des services

- **API Gateway WebSocket** conserve la connexion avec les clients.
- **DynamoDB** enregistre les identifiants de connexion et les messages.
- **Lambda** gère `$connect`, `$disconnect` et l'envoi des messages.
- **SQS** sépare l'envoi en temps réel de l'archivage.

L'archivage asynchrone évite de ralentir les messages. Si le traitement prend du retard, SQS garde les événements jusqu'à leur consommation.

## Points de sécurité

- Authentifier la connexion avant de l'enregistrer.
- Vérifier que l'utilisateur peut accéder au salon demandé.
- Limiter le débit et la taille des messages.
- Donner aux Lambda seulement les permissions nécessaires.
- Prévoir une dead-letter queue pour les messages non traités.

Je dois aussi supprimer les connexions devenues invalides lorsque l'API retourne un statut `Gone`.
