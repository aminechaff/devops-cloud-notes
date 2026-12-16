# Les conditions Ansible

L'instruction `when` permet d'exécuter une tâche seulement si une condition est vraie.

## Condition selon le système

```yaml
- name: Installer un paquet sur une famille Debian
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
  when: ansible_facts.os_family == "Debian"
```

Les facts sont récupérés automatiquement au début du play. Je peux les voir avec :

```bash
ansible all -i inventory.ini -m ansible.builtin.setup
```

## Condition sur une variable

```yaml
- name: Afficher le mode production
  ansible.builtin.debug:
    msg: "Mode production activé"
  when: environment == "production"
```

## Utiliser le résultat d'une tâche

```yaml
- name: Vérifier si un fichier existe
  ansible.builtin.stat:
    path: /etc/example.conf
  register: example_file

- name: Créer le fichier s'il manque
  ansible.builtin.file:
    path: /etc/example.conf
    state: touch
    mode: "0644"
  when: not example_file.stat.exists
```

Je préfère un module spécialisé comme `stat`, `file` ou `lineinfile` plutôt qu'une commande shell difficile à rendre idempotente.
