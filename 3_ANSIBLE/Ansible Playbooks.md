# Les playbooks Ansible

Un playbook est un fichier YAML composé d'un ou plusieurs plays. Chaque play cible des hôtes et contient des tâches.

```yaml
---
- name: Configurer les serveurs web
  hosts: web
  become: true

  tasks:
    - name: Installer Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Démarrer Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

## Exécuter le playbook

```bash
ansible-playbook -i inventory.ini site.yml
```

## Vérifications utiles

```bash
ansible-playbook --syntax-check site.yml
ansible-playbook -i inventory.ini site.yml --check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-lint site.yml
```

- `--syntax-check` vérifie la structure.
- `--check` simule autant que possible les changements.
- `--diff` montre les différences de fichiers.
- `ansible-lint` aide à garder un style cohérent.

Le mode `--check` n'est pas parfait pour tous les modules. Je lis toujours le résultat avant une exécution réelle.
