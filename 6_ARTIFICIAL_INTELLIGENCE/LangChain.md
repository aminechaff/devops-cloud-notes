# LangChain

LangChain fournit des composants pour relier un modèle à des prompts, des outils, un historique ou une base documentaire.

## Préparer un environnement

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install langchain langchain-openai python-dotenv
```

Sous PowerShell, l'activation se fait avec :

```powershell
.venv\Scripts\Activate.ps1
```

## Les briques principales

- `PromptTemplate` construit un prompt avec des variables.
- `ChatPromptTemplate` sépare les messages système et utilisateur.
- Un modèle traite le prompt.
- Un parser transforme la réponse dans le format attendu.
- Un retriever fournit du contexte documentaire.

## LCEL

LCEL permet d'enchaîner les composants avec `|` :

```python
chain = prompt | model | parser
result = chain.invoke({"topic": "Docker"})
```

Une chaîne peut aussi être lancée en batch ou en streaming selon les composants utilisés.

## Mémoire et historique

Une application de chat doit associer l'historique à un identifiant de session. Je limite la taille de cet historique ou je le résume pour éviter un contexte trop grand.

## À retenir

Je commence par une chaîne simple avant d'ajouter mémoire, outils ou RAG. Chaque couche supplémentaire rend le comportement plus difficile à tester et à observer.
