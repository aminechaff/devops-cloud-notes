# Docker Compose

Docker Compose permet de décrire plusieurs services dans un fichier YAML et de les lancer ensemble.

## Exemple avec Redis

Voici un petit `compose.yaml` avec un serveur Redis et un conteneur qui vérifie la connexion :

```yaml
services:
  redis:
    image: redis:alpine

  test-redis:
    image: redis:alpine
    depends_on:
      - redis
    command: redis-cli -h redis ping
```

Compose crée automatiquement un réseau pour le projet. Le service `test-redis` peut donc joindre Redis avec le nom `redis`.

## Lancer les services

Dans le dossier du fichier `compose.yaml` :

```bash
docker compose up
```

Pour lancer en arrière-plan :

```bash
docker compose up -d
```

## Voir l'état et les logs

```bash
docker compose ps
docker compose logs
```

Pour suivre les logs en direct :

```bash
docker compose logs -f
```

## Arrêter le projet

```bash
docker compose down
```

Cette commande supprime les conteneurs et le réseau créés par Compose. Les volumes nommés sont conservés par défaut.

Pour supprimer aussi les volumes :

```bash
docker compose down -v
```

> J'utilise `-v` seulement si je veux vraiment effacer les données du projet.
