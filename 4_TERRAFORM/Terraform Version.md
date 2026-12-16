# Contraintes de version

Je fixe des contraintes pour éviter qu'une mise à jour imprévue casse la configuration.

```hcl
terraform {
  required_version = ">= 1.8, < 2.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

## Opérateurs utiles

- `= 5.10.0` : seulement cette version.
- `>= 5.0` : cette version ou une plus récente.
- `!= 5.10.0` : exclut une version.
- `~> 5.10` : autorise les mises à jour compatibles dans la branche choisie.

## Vérifier la version retenue

```bash
terraform version
terraform providers
```

Le fichier `.terraform.lock.hcl` contient la sélection exacte du provider. Je le versionne avec le reste du projet.
