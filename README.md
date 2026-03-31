# Mini lab Vagrant + Ansible

## Commandes utiles

### 1) Démarrer les VMs
```bash
vagrant up
```

### 2) Exécuter le playbook Ansible
```bash
ansible-playbook -i ansible/inventory.ini ansible/playbooks/site.yml
```

## Utilité de chaque fichier

- `Vagrantfile`
Définit les machines virtuelles Vagrant (provider QEMU, ressources, ports SSH et redirections).

- `ansible/ansible.cfg`
Configure Ansible (ex: inventaire par défaut, options globales).

- `ansible/inventory.ini`
Liste les machines cibles et les paramètres de connexion SSH Ansible.

- `ansible/playbooks/site.yml`
Playbook principal: installe Apache, déploie la page HTML depuis un template, et démarre/active le service.

- `ansible/playbooks/templates/index.html.j2`
Template Jinja2 de la page web, qui affiche des informations issues des Ansible facts (hostname, mémoire disponible).
