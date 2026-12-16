# Les providers Terraform

Un provider est un plugin qui permet à Terraform de communiquer avec une API ou un service.

## Déclarer un provider

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

Après une modification des providers :

```bash
terraform init
terraform providers
```

Le fichier `.terraform.lock.hcl` enregistre les versions choisies. Je le garde dans Git pour obtenir les mêmes versions sur les autres machines.

## Catégories

- **Official** : maintenu par HashiCorp.
- **Partner** : maintenu par un partenaire vérifié.
- **Community** : maintenu par la communauté.

Avant d'utiliser un provider, je regarde sa documentation, sa source et sa fréquence de mise à jour dans le Registry Terraform.
