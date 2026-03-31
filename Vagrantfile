# Force Vagrant à utiliser QEMU par défaut.
# Config Mac à adapter à votre hyperviseur
ENV["VAGRANT_DEFAULT_PROVIDER"] = "qemu"

# Début de la configuration Vagrant (version 2 du DSL).
Vagrant.configure("2") do |config|
  # Box Debian 13 utilisée pour toutes les VMs.
  config.vm.box = "cloud-image/debian-13"

  # Déclaration de la première machine gérée.
  config.vm.define "managed-node-1" do |node|
    # Nom d'hôte visible depuis la VM.
    node.vm.hostname = "managed-node-1"
    # Paramètres spécifiques au provider QEMU.
    node.vm.provider "qemu" do |q|
      # Port SSH local redirigé vers le port 22 de la VM.
      q.ssh_port = 60011
      # Mémoire allouée à la VM (en Mo).
      q.memory = "512"
      # Nombre de vCPU alloués.
      q.cpus = 1
      # Redirection HTTP : localhost:9001 -> VM:80.
      q.extra_netdev_args = "hostfwd=tcp::9001-:80"
    end
  end

  # Déclaration de la deuxième machine gérée.
  config.vm.define "managed-node-2" do |node|
    # Nom d'hôte visible depuis la VM.
    node.vm.hostname = "managed-node-2"
    # Paramètres spécifiques au provider QEMU.
    node.vm.provider "qemu" do |q|
      # Port SSH local redirigé vers le port 22 de la VM.
      q.ssh_port = 60012
      # Mémoire allouée à la VM (en Mo).
      q.memory = "512"
      # Nombre de vCPU alloués.
      q.cpus = 1
      # Redirection HTTP : localhost:9002 -> VM:80.
      q.extra_netdev_args = "hostfwd=tcp::9002-:80"
    end
  end
end
