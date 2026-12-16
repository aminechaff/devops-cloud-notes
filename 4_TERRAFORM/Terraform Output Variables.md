# Les outputs

Un output permet d'afficher une information utile après un `terraform apply`.

```hcl
resource "random_pet" "server_name" {
  length = 2
}

output "server_name" {
  description = "Nom généré pour le serveur"
  value       = random_pet.server_name.id
}
```

## Lire les outputs

```bash
terraform output
terraform output server_name
terraform output -raw server_name
```

`-raw` est pratique dans un script lorsque la valeur est une chaîne simple.

## Valeur sensible

```hcl
output "token" {
  value     = var.token
  sensitive = true
}
```

L'affichage est masqué, mais la valeur reste enregistrée dans l'état. Le fichier d'état doit donc être protégé.
