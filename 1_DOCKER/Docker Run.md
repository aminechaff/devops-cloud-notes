# Lancer un conteneur

La commande `docker run` crée puis démarre un conteneur à partir d'une image.

## Exemple simple

```bash
docker run --name mon-nginx nginx:alpine
```

Sans option supplémentaire, le terminal reste attaché au conteneur. J'utilise `-d` pour le lancer en arrière-plan :

```bash
docker run -d --name mon-nginx nginx:alpine
```

## Publier un port

Un port du conteneur n'est pas forcément accessible depuis ma machine. L'option `-p` fait la liaison entre le port de l'hôte et celui du conteneur.

```bash
docker run -d --name mon-nginx -p 8080:80 nginx:alpine
```

Dans cet exemple :

- `8080` est le port de ma machine ;
- `80` est le port utilisé par Nginx dans le conteneur.

Je peux ensuite ouvrir `http://localhost:8080`.

## Vérifier les ports

```bash
docker port mon-nginx
```

Pour avoir plus de détails :

```bash
docker inspect mon-nginx --format '{{json .NetworkSettings.Ports}}'
```

## Variables d'environnement

Je peux transmettre une variable avec `-e` :

```bash
docker run --rm -e MESSAGE="Bonjour Docker" alpine printenv MESSAGE
```

Pour une vraie application, je ne dois pas mettre de mot de passe directement dans la commande ou dans l'historique du terminal. Je peux utiliser un fichier `.env`, des secrets ou le gestionnaire de secrets de la plateforme.

## Conteneur temporaire

L'option `--rm` supprime automatiquement le conteneur quand il s'arrête :

```bash
docker run --rm alpine echo "test terminé"
```
