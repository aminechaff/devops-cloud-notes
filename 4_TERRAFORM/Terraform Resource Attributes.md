# Attributs et références

Une ressource peut exporter des attributs utilisables ailleurs dans la configuration.

```hcl
resource "time_static" "creation" {}

resource "local_file" "timestamp" {
  filename = "${path.module}/time.txt"
  content  = "Créé le ${time_static.creation.rfc3339}"
}
```

La référence suit cette forme :

```text
TYPE_DE_RESSOURCE.NOM.ATTRIBUT
```

Terraform comprend ainsi que le fichier dépend de `time_static.creation` et crée les ressources dans le bon ordre.

## Examiner les valeurs

```bash
terraform show
terraform state list
terraform state show time_static.creation
```

Je consulte la documentation du provider pour connaître les arguments acceptés et les attributs exportés.
