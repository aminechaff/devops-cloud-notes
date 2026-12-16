# Commandes Docker de base

Voici les commandes Docker que j'utilise le plus souvent.

## Vérifier Docker

Afficher les versions du client et du serveur :

```bash
docker version
```

Afficher seulement la version du moteur :

```bash
docker version --format '{{.Server.Version}}'
```

## Voir les conteneurs

Conteneurs en cours d'exécution :

```bash
docker ps
```

Tous les conteneurs, même ceux qui sont arrêtés :

```bash
docker ps -a
```

Si je veux seulement les identifiants :

```bash
docker ps -q
```

## Voir les images

```bash
docker images
```

Télécharger une image précise :

```bash
docker pull nginx:alpine
```

## Lancer et arrêter un conteneur

Je peux lancer Redis en arrière-plan avec un nom facile à retrouver :

```bash
docker run -d --name mon-redis redis:alpine
```

Puis l'arrêter et le relancer :

```bash
docker stop mon-redis
docker start mon-redis
```

## Inspecter un conteneur

`docker inspect` affiche beaucoup d'informations. Avec `--format`, je peux récupérer seulement ce qui m'intéresse :

```bash
docker inspect mon-redis --format '{{.State.Status}}'
docker inspect mon-redis --format '{{.Config.Image}}'
```

## Supprimer un conteneur ou une image

```bash
docker rm mon-redis
docker rmi redis:alpine
```

Si le conteneur tourne encore, il faut d'abord l'arrêter ou utiliser `-f`.

```bash
docker rm -f mon-redis
```

> Attention : les commandes de suppression avec `-f` sont à utiliser seulement quand je suis sûr de ne plus avoir besoin du conteneur.
