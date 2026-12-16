# Concevoir un raccourcisseur d'URL

Un raccourcisseur associe un identifiant court à une URL complète.

## Architecture serverless

```text
POST /links -> API Gateway -> Lambda -> DynamoDB
GET /{id}   -> API Gateway -> Lambda -> redirection
```

La table DynamoDB peut utiliser `short_id` comme clé de partition et enregistrer l'URL cible, la date de création et une date d'expiration facultative.

## Création d'un lien

1. Valider l'URL reçue.
2. Générer un identifiant aléatoire ou accepter un alias disponible.
3. Écrire la correspondance dans DynamoDB avec une condition pour éviter d'écraser une valeur existante.
4. Retourner l'URL courte.

## Redirection

La Lambda lit l'identifiant et répond avec un statut de redirection et un en-tête `Location`.

- `301` convient à une redirection permanente et peut être mise en cache.
- `302` ou `307` garde plus de souplesse si la destination peut changer.

## Points à protéger

- Limiter le débit et le nombre de créations.
- Bloquer les URL dangereuses ou les schémas non autorisés.
- Éviter les identifiants trop faciles à deviner si les liens sont privés.
- Ajouter une expiration et un mécanisme de suppression.
- Mesurer les accès sans ralentir la redirection, par exemple avec un événement asynchrone.
