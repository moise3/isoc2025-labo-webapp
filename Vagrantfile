# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Configuration de la box Ubuntu
  config.vm.box = "ubuntu/jammy64"
  config.vm.box_check_update = false

  # Configuration du réseau
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.network "private_network", ip: "192.168.56.10"

  # Configuration VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.name = "isoc2025-labo-webapp"
    vb.gui = false
    vb.memory = "512"
    vb.cpus = 1
  end

  # Script de provisionnement
  config.vm.provision "shell", inline: <<-SHELL
    # Mise à jour du système
    apt-get update
    apt-get upgrade -y

    # Installation de nginx
    apt-get install -y nginx

    # Copie de la configuration nginx
    cp /vagrant/nginx-config/default /etc/nginx/sites-available/default
    
    # Copie de l'application web
    mkdir -p /var/www/html
    cp -r /vagrant/webapp/* /var/www/html/

    # Démarrage et activation de nginx
    systemctl enable nginx
    systemctl restart nginx

    # Installation d'outils utiles
    apt-get install -y curl net-tools
  SHELL

  # Synchronisation des dossiers
  config.vm.synced_folder "nginx-config", "/vagrant/nginx-config"
  config.vm.synced_folder "webapp", "/vagrant/webapp"
end

