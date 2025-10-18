# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Specify the base box to use
  config.vm.box = "ubuntu/jammy64"
  config.vm.box_version = "20241002.0.0"

  # Disable automatic insertion of SSH keys
  config.ssh.insert_key = false

  # Disable synced folder for WSL compatibility
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # Define the VMs
  config.vm.define "ansible-tests-01" do |it|
    it.vm.hostname = "ansible-tests-01"
    it.vm.network "private_network", ip: "192.168.33.10"
  end

  config.vm.define "ansible-tests-02" do |it|
    it.vm.hostname = "ansible-tests-02"
    it.vm.network "private_network", ip: "192.168.33.11"
  end

  config.vm.define "ansible-proxmox-01" do |it|
    it.vm.box = "xoan/proxmox-ve_8.0"
    it.vm.box_version = "1.0"
    it.vm.hostname = "ansible-proxmox-01"
    it.vm.network "private_network", ip: "192.168.33.12"
  end
end
