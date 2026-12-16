# Introduction à MCP

MCP signifie **Model Context Protocol**. Il fournit une manière standard pour une application d'exposer des outils et des ressources à un assistant.

## Principe

```text
Assistant MCP
     |
Client MCP
     |
Serveur MCP
     |
API, fichiers ou service externe
```

Le serveur décrit les outils disponibles, leurs paramètres et les résultats retournés. Le modèle peut alors proposer un appel d'outil au lieu d'inventer une réponse.

## Exemple de configuration locale

```json
{
  "mcpServers": {
    "mon-serveur": {
      "command": "python",
      "args": ["server.py"]
    }
  }
}
```

La forme exacte dépend du client MCP utilisé.

## Ce que je vérifie

- Le serveur démarre sans erreur.
- Les outils apparaissent dans le client.
- Le schéma des paramètres est clair.
- Une entrée invalide est refusée proprement.
- Les erreurs ne révèlent pas de secret.
- Les actions sensibles demandent une confirmation.

## Sécurité

Un outil MCP peut lire des fichiers ou appeler une API avec les droits du processus. Je limite donc ses permissions, je valide toutes les entrées et je garde les clés dans des variables d'environnement ou un coffre de secrets.
