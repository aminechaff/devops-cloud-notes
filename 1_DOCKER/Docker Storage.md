# Stockage et volumes Docker

Les fichiers écrits uniquement dans un conteneur peuvent disparaître avec lui. Pour une base de données ou des fichiers importants, j'utilise un volume ou un bind mount.

## Voir les volumes

```bash
docker volume ls
```

## Utiliser un volume Docker

Je crée un volume :

```bash
docker volume create mes-donnees
```

Puis je le monte dans un conteneur :

```bash
docker run --rm -v mes-donnees:/data alpine sh -c 'echo "bonjour" > /data/test.txt'
```

Je peux lancer un autre conteneur pour vérifier que le fichier existe toujours :

```bash
docker run --rm -v mes-donnees:/data alpine cat /data/test.txt
```

Le premier conteneur a été supprimé, mais les données sont restées dans le volume.

## Utiliser un bind mount

Un bind mount relie directement un dossier de ma machine à un dossier du conteneur.

```bash
mkdir -p ./data
docker run --rm --mount type=bind,src="$(pwd)/data",dst=/data alpine sh -c 'date > /data/date.txt'
```

Je retrouve ensuite `date.txt` dans le dossier `data` de ma machine.

## Volume ou bind mount ?

- J'utilise plutôt un **volume** pour les données gérées par Docker.
- J'utilise plutôt un **bind mount** quand je veux accéder directement aux fichiers depuis ma machine, par exemple pendant le développement.

## Supprimer un volume

```bash
docker volume rm mes-donnees
```

> Attention : supprimer un volume supprime aussi les données qu'il contient. Je vérifie toujours son contenu avant de le faire.
