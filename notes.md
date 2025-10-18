To run with Vagrant and VirtualBox on WSL, I did:

1. install VirtualBox & Vagrant on Windows host
2. Add the following to my .zshrc
    alias vagrant="/mnt/c/Program\ Files/Vagrant/bin/vagrant.exe"
3. Copy the default vagrant key and chmod 600
4. SSH into the VM - ssh vagrant@192.168.33.10 -i ./.vagrant/vagrant.key.rsa
5. Install ansible using pipx - pipx install --include-deps ansible

---

Common Vagrant commands:

vagrant init ubuntu/jammy64 --box-version 20241002.0.0
vagrant up
vagrant halt
vagrant destroy
vagrant destroy -f
vagrant ssh-config
vagrant global-status
vagrant ssh

---

Look up Vagrant boxes in
https://portal.cloud.hashicorp.com/vagrant/discover

---

ansible-inventory -i inventory.yaml --list

ansible vms -m ping -i inventory.yaml

ansible -i inventory.yaml vms -a "free -h" -f 1

ansible-playbook -i inventory.yaml playbooks/example.yaml

ssh-keygen -f '/home/or/.ssh/known_hosts' -R '192.168.33.10'
ssh-keygen -f '/home/or/.ssh/known_hosts' -R '192.168.33.11'




# Setup new VM with Java and Docker
ansible-playbook -i inventory.yaml playbooks/setup_vm.yaml

# Modular approaches:
# 1. Using import_playbook (run playbook from playbook)
ansible-playbook -i inventory.yaml playbooks/setup_vm_modular.yaml

# 2. Using include_tasks (include task files)
ansible-playbook -i inventory.yaml playbooks/setup_vm_with_tasks.yaml

# 3. Using roles (most idiomatic)
ansible-playbook -i inventory.yaml playbooks/setup_vm_with_roles.yaml
# With custom role variables:
ansible-playbook -i inventory.yaml playbooks/setup_vm_with_role_vars.yaml

# Run just the Docker installation playbook on any hosts
ansible-playbook -i inventory.yaml playbooks/install_docker.yaml

# See ROLES_EXPLAINED.md for detailed explanation of how roles work