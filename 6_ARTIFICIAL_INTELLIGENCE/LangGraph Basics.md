# Bases de LangGraph

LangGraph sert à construire des workflows avec un état, des décisions, des boucles et plusieurs étapes.

Une chaîne classique suit un chemin fixe. Un graphe peut choisir la prochaine étape selon le résultat courant.

## État partagé

```python
from typing import TypedDict

class State(TypedDict):
    text: str
    word_count: int

def count_words(state: State):
    return {"word_count": len(state["text"].split())}
```

Un nœud reçoit l'état et renvoie seulement les champs qu'il met à jour.

## Routage conditionnel

```python
def route_message(state):
    if state["score"] > 0.8:
        return "priority"
    return "normal"
```

Le résultat du routeur correspond ensuite à un nœud du graphe.

## Boucles

Une boucle peut relancer une recherche tant que la qualité est insuffisante. Je garde toujours une limite d'itérations pour éviter une boucle infinie.

```python
def should_continue(state):
    if state["quality"] >= 0.8 or state["attempts"] >= 3:
        return "finish"
    return "search"
```

## Cas d'usage

- assistant de recherche ;
- validation humaine avant une action ;
- appel d'outils avec plusieurs étapes ;
- traitement parallèle suivi d'une synthèse.

Je journalise chaque transition pour comprendre le chemin réellement suivi par le graphe.
