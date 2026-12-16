# Plateforme de traitement vidéo sur AWS

Le traitement vidéo peut être long. Je le sépare donc de l'envoi du fichier avec une file de messages.

## Architecture

```text
Application web -> S3 entrée -> SQS -> Workers FFmpeg
                                      |          |
                                  DynamoDB    S3 sortie
```

## Déroulement

1. L'utilisateur envoie une vidéo dans le bucket d'entrée.
2. S3 publie un événement dans SQS.
3. Un worker récupère le message et marque la vidéo `Processing`.
4. FFmpeg crée les segments HLS et les place dans le bucket de sortie.
5. Le catalogue passe la vidéo à l'état `Ready`.

DynamoDB peut garder les états `Queued`, `Processing`, `Ready` et `Failed`.

## Ce que SQS apporte

- Le site reste réactif même si le traitement est lent.
- Plusieurs workers peuvent consommer la file.
- Un message peut être retenté en cas d'erreur.
- Une dead-letter queue peut isoler les traitements qui échouent plusieurs fois.

## Points à prévoir en production

- Utiliser des URL présignées pour l'envoi et la lecture privée.
- Valider le type et la taille des fichiers.
- Chiffrer les buckets et bloquer l'accès public.
- Rendre le worker idempotent, car SQS peut livrer un message plusieurs fois.
- Utiliser l'auto-scaling ou un service managé selon la charge.
