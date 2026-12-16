# Les modules Ansible

Une tâche appelle généralement un module. J'utilise les noms complets, par exemple `ansible.builtin.service`.

## Trouver la documentation

```bash
ansible-doc ansible.builtin.user
ansible-doc ansible.builtin.lineinfile
```

## Quelques modules utiles

```yaml
- name: Créer un utilisateur
  ansible.builtin.user:
    name: appuser
    state: present

- name: Installer un paquet
  ansible.builtin.package:
    name: nginx
    state: present

- name: Démarrer un service
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true

- name: Ajouter une ligne dans un fichier
  ansible.builtin.lineinfile:
    path: /etc/example.conf
    line: "enabled=true"
    create: true
```

`lineinfile` évite d'ajouter la même ligne plusieurs fois. C'est un exemple d'idempotence.

## `command` et `shell`

```yaml
- name: Afficher la date
  ansible.builtin.command: date
```

J'utilise `command` par défaut. Je réserve `shell` aux commandes qui ont vraiment besoin d'un pipe, d'une redirection ou d'une fonctionnalité du shell.

Les collections ajoutent d'autres modules, par exemple `amazon.aws` ou `cisco.ios`.
