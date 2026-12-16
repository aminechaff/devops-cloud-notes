# Gemini CLI

Gemini CLI permet d'utiliser un assistant depuis le terminal pour explorer un projet, expliquer du code ou automatiser certaines tâches.

## Vérifier l'installation

```bash
gemini --version
gemini --help
```

## Démarrer dans un projet

```bash
cd mon-projet
gemini
```

Je peux demander une explication de la structure, rechercher où une fonction est utilisée ou préparer une modification.

## Prompt non interactif

```bash
gemini -p "Résume les fichiers Markdown de ce dossier"
```

Je peux rediriger la réponse vers un fichier si je veux la relire :

```bash
gemini -p "Liste les points importants du projet" > notes.txt
```

## Bonnes pratiques

- Vérifier les fichiers et commandes proposés avant de les accepter.
- Ne pas envoyer de secrets, données personnelles ou fichiers confidentiels.
- Garder les changements dans Git pour pouvoir relire le diff.
- Éviter les modes qui acceptent automatiquement toutes les actions sur une machine importante.
- Relire une sortie générée avant de l'utiliser dans un rapport ou un commit.

L'outil m'aide à travailler plus vite, mais il peut se tromper ou mal comprendre le contexte du projet.
