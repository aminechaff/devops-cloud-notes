# Commandes Terraform utiles

## Mon cycle habituel

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

En enregistrant le plan, j'applique exactement ce que j'ai vérifié.

## Examiner l'infrastructure

```bash
terraform show
terraform state list
terraform providers
terraform output
```

## Graphe des dépendances

```bash
terraform graph
```

La sortie est au format DOT et peut être transformée en image avec Graphviz.

## Mettre à jour les providers

```bash
terraform init -upgrade
```

Je consulte le plan après une mise à jour, car une nouvelle version peut changer le comportement.

## Nettoyer

```bash
terraform destroy
```

`validate` vérifie la configuration, mais ne garantit pas que l'API distante acceptera les valeurs au moment de l'application.
