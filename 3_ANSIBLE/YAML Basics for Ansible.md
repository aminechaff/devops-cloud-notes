# Bases du YAML pour Ansible

YAML repose sur l'indentation. Je n'utilise pas de tabulations, seulement des espaces.

## Clés et valeurs

```yaml
application: nginx
version: latest
enabled: true
```

## Liste

```yaml
packages:
  - nginx
  - git
  - curl
```

## Dictionnaire

```yaml
user:
  name: alex
  shell: /bin/bash
  groups:
    - developers
    - docker
```

## Liste de dictionnaires

```yaml
users:
  - name: alex
    role: developer
  - name: sam
    role: admin
```

Les deux-points séparent une clé de sa valeur et le tiret représente un élément de liste.

Pour vérifier rapidement un fichier de données YAML avec Python et PyYAML :

```bash
python3 -c 'import yaml; yaml.safe_load(open("data.yaml"))'
```
