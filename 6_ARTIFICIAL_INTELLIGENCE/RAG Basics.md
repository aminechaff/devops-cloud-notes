# Les bases du RAG

RAG signifie **Retrieval-Augmented Generation**. Le modèle reçoit des passages retrouvés dans mes documents avant de générer sa réponse.

## Pipeline

```text
Documents
   |
Découpage en chunks
   |
Embeddings
   |
Base vectorielle
   |
Recherche -> contexte -> modèle -> réponse
```

## Étapes principales

1. Charger les documents et conserver leurs métadonnées.
2. Les découper en morceaux avec un léger chevauchement.
3. Calculer un embedding pour chaque morceau.
4. Enregistrer les vecteurs dans une base vectorielle.
5. Transformer la question en vecteur et chercher les passages proches.
6. Donner ces passages au modèle avec une consigne précise.

## Paramètres à tester

- taille et chevauchement des chunks ;
- modèle d'embedding ;
- nombre de résultats récupérés ;
- filtres sur les métadonnées ;
- seuil de similarité ;
- formulation du prompt.

Il n'existe pas une taille de chunk parfaite pour tous les documents. Je teste avec de vraies questions et je mesure si les bons passages sont retrouvés.

## Limites

Le RAG réduit certaines hallucinations mais ne les supprime pas. Je demande au modèle de citer ses sources et d'indiquer quand le contexte ne suffit pas.

Je vérifie aussi les droits d'accès : un utilisateur ne doit jamais récupérer un document qu'il n'a pas le droit de consulter.
