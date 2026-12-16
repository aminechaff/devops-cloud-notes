# Construire un pipeline CI/CD

Un pipeline automatise le chemin entre un commit et le déploiement d'une application.

## Flux général

```text
Push Git
   |
Webhook
   |
Pipeline CI : build -> tests -> analyse -> image
   |
Registre de conteneurs
   |
Pipeline CD : déploiement -> vérification
```

La CI vérifie chaque changement. La livraison continue prépare une version déployable avec une validation possible, alors que le déploiement continu peut aller automatiquement jusqu'en production.

## Principes que je retiens

- Construire l'artefact une seule fois puis utiliser le même partout.
- Lancer les tests et contrôles de sécurité le plus tôt possible.
- Versionner le pipeline avec le code.
- Rendre les scripts idempotents.
- Garder les identifiants dans un coffre de secrets, jamais dans le dépôt.
- Prévoir un rollback et une vérification après déploiement.

## Exemple de grandes étapes Jenkins

```groovy
pipeline {
    agent any
    stages {
        stage('Test') {
            steps { sh 'make test' }
        }
        stage('Build') {
            steps { sh 'docker build -t my-app:${BUILD_NUMBER} .' }
        }
    }
    post {
        always { cleanWs() }
    }
}
```

Dans un vrai environnement, je préfère un registre chiffré, des clés SSH protégées, des règles réseau limitées et des permissions minimales.
