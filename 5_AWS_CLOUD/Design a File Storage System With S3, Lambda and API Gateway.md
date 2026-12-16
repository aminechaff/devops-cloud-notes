# Service de stockage de fichiers

L'objectif est de garder les fichiers privés dans S3 tout en fournissant une API pour les envoyer, les télécharger et les supprimer.

## Architecture

```text
Client -> API Gateway -> Lambda API -> S3
                              |
                          DynamoDB

S3 -> SQS -> Lambda de métadonnées -> DynamoDB
```

## Utiliser des URL présignées

La Lambda peut générer une URL présignée. Le client échange ensuite directement avec S3 sans faire transiter le fichier par Lambda.

Ce fonctionnement réduit la charge de l'API et évite la limite de taille d'une requête Lambda.

## Traitement asynchrone

Après l'envoi, S3 publie un événement. SQS le garde jusqu'à ce que la Lambda de métadonnées puisse le traiter.

DynamoDB peut enregistrer :

- un identifiant de fichier ;
- le propriétaire ;
- le nom et le type ;
- la taille ;
- la clé S3 ;
- la date de création.

## Sécurité

- Bloquer tout accès public au bucket.
- Limiter la durée des URL présignées.
- Vérifier que l'utilisateur possède le fichier demandé.
- Chiffrer les objets et les métadonnées.
- Utiliser l'authentification de l'API et limiter le débit.
- Ne jamais enregistrer une clé API dans Git.
