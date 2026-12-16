# Les images Docker

Une image contient les fichiers et les instructions nécessaires pour lancer une application.

## Lister les images

```bash
docker images
```

Pour connaître la taille d'une image :

```bash
docker images nginx --format '{{.Repository}}:{{.Tag}} - {{.Size}}'
```

## Créer mon image

Une image se construit généralement à partir d'un `Dockerfile`.

Exemple pour une petite application Python :

```dockerfile
FROM python:3.14-alpine

WORKDIR /app
COPY . .

CMD ["python", "app.py"]
```

Dans le dossier qui contient le `Dockerfile` :

```bash
docker build -t mon-app:1.0 .
```

Puis je peux lancer l'image :

```bash
docker run --rm mon-app:1.0
```

## Comprendre les instructions principales

- `FROM` choisit l'image de départ.
- `WORKDIR` définit le dossier de travail.
- `COPY` ajoute mes fichiers dans l'image.
- `RUN` exécute une commande pendant la construction.
- `CMD` indique la commande lancée par défaut.
- `EXPOSE` documente le port utilisé par l'application.

## Réduire la taille

Les variantes `alpine` sont souvent plus petites, mais elles ne sont pas toujours compatibles avec toutes les dépendances.

Je compare les tailles avant de choisir :

```bash
docker images mon-app
```

J'ajoute aussi un fichier `.dockerignore` pour éviter d'envoyer des fichiers inutiles pendant le build :

```text
.git
.env
__pycache__/
venv/
```

Il est particulièrement important de ne pas copier un fichier `.env` ou une clé dans une image.
