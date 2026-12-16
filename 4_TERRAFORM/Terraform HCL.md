# Les bases du HCL

Terraform utilise le langage HCL dans des fichiers `.tf`.

## Déclarer une ressource

```hcl
resource "local_file" "message" {
  filename = "${path.module}/message.txt"
  content  = "Bonjour Terraform"
}
```

`local_file` est le type de ressource et `message` est son nom dans la configuration.

## Lancer Terraform

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

- `init` télécharge les providers nécessaires.
- `fmt` met les fichiers en forme.
- `validate` vérifie la configuration.
- `plan` montre les changements prévus.
- `apply` applique ces changements.

## Ressource sensible

```hcl
resource "local_sensitive_file" "secret" {
  filename = "${path.module}/secret.txt"
  content  = var.secret_value
}
```

Terraform masque la valeur dans son affichage, mais elle peut toujours être présente dans le fichier d'état. Je ne publie donc jamais un fichier `terraform.tfstate`.

## Supprimer les ressources

```bash
terraform destroy
```

Je lis toujours le plan avant de confirmer.
