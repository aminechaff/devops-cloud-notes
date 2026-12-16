# Mes notes Ansible

Ansible permet d'automatiser la configuration de plusieurs machines à partir d'un poste de contrôle.

## Contenu

- [Bases du YAML](YAML%20Basics%20for%20Ansible.md)
- [Inventaire](Ansible%20Inventory.md)
- [Playbooks](Ansible%20Playbooks.md)
- [Modules](Ansible%20Modules.md)
- [Variables](Ansible%20Variables.md)
- [Conditions](Ansible%20Conditionals.md)
- [Boucles](Ansible%20Loops.md)

Ansible fonctionne surtout en SSH et cherche à garder les tâches idempotentes : relancer un playbook ne doit pas produire de changements inutiles.
