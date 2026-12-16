# Les réseaux Docker

Les réseaux permettent aux conteneurs de communiquer entre eux. Docker crée déjà plusieurs réseaux par défaut.

## Voir les réseaux

```bash
docker network ls
```

Pour afficher les détails du réseau `bridge` :

```bash
docker network inspect bridge
```

## Créer mon réseau

```bash
docker network create mon-reseau
```

Je lance ensuite deux conteneurs sur ce réseau :

```bash
docker run -d --name redis --network mon-reseau redis:alpine
docker run --rm --network mon-reseau redis:alpine redis-cli -h redis ping
```

Le deuxième conteneur peut joindre le premier avec le nom `redis`. Je n'ai pas besoin de connaître son adresse IP.

Si tout fonctionne, Redis répond :

```text
PONG
```

## Ajouter un conteneur à un réseau

```bash
docker network connect mon-reseau NOM_DU_CONTENEUR
```

Pour le retirer :

```bash
docker network disconnect mon-reseau NOM_DU_CONTENEUR
```

## Le réseau `none`

Si je ne veux aucune connexion réseau dans le conteneur :

```bash
docker run --rm --network none alpine ip addr
```

## Nettoyer mon test

```bash
docker rm -f redis
docker network rm mon-reseau
```

> Je préfère créer un réseau dédié pour une application plutôt que de mettre tous mes conteneurs sur le réseau par défaut.
