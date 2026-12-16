# Les boucles Ansible

Une boucle permet d'appliquer la même tâche à plusieurs valeurs.

## Boucler sur une liste

```yaml
- name: Créer plusieurs utilisateurs
  ansible.builtin.user:
    name: "{{ item }}"
    state: present
  loop:
    - alex
    - sam
    - robin
```

## Boucler sur des dictionnaires

```yaml
- name: Créer les comptes avec leur shell
  ansible.builtin.user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
    state: present
  loop:
    - name: alex
      shell: /bin/bash
    - name: sam
      shell: /bin/sh
```

## Afficher un label plus lisible

```yaml
loop_control:
  label: "{{ item.name }}"
```

Pour certains modules, je peux passer la liste directement. Par exemple, `package` accepte plusieurs paquets dans `name`, ce qui est souvent plus efficace qu'une boucle.
