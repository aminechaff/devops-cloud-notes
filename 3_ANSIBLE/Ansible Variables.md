# Les variables Ansible

Les variables évitent de répéter des valeurs en dur dans les playbooks.

## Définir des variables dans un play

```yaml
- name: Configurer une application
  hosts: web
  vars:
    app_port: 8080
    app_packages:
      - nginx
      - curl
    app_user:
      name: appuser
      shell: /bin/bash

  tasks:
    - name: Afficher le port
      ansible.builtin.debug:
        msg: "L'application écoute sur le port {{ app_port }}"
```

## Utiliser une liste

```yaml
- name: Installer les paquets
  ansible.builtin.package:
    name: "{{ app_packages }}"
    state: present
```

## Utiliser un dictionnaire

```yaml
- name: Créer l'utilisateur de l'application
  ansible.builtin.user:
    name: "{{ app_user.name }}"
    shell: "{{ app_user.shell }}"
    state: present
```

Les variables peuvent aussi venir de l'inventaire, de `group_vars`, de `host_vars`, d'un fichier externe ou de `--extra-vars`.

Je garde les secrets chiffrés avec Ansible Vault :

```bash
ansible-vault create secrets.yml
```
