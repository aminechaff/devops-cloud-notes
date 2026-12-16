# L'inventaire Ansible

L'inventaire indique à Ansible quelles machines il doit gérer. Il peut être écrit en INI ou en YAML.

## Exemple INI

```ini
[web]
web01 ansible_host=192.0.2.10
web02 ansible_host=192.0.2.11

[database]
db01 ansible_host=192.0.2.20

[production:children]
web
database

[production:vars]
ansible_user=deploy
```

Le nom `web01` est un alias. `ansible_host` contient l'adresse réellement utilisée.

## Vérifier l'inventaire

```bash
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --list
```

## Tester la connexion

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

Ansible utilise généralement SSH pour Linux. Pour la machine locale, je peux utiliser `ansible_connection=local`. Windows utilise généralement `ansible_connection=winrm`.

Je ne mets pas de mot de passe en clair dans l'inventaire. Pour les secrets, j'utilise plutôt Ansible Vault ou un gestionnaire de secrets.
