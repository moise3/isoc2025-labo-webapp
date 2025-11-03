# ISOC 2025 - Labo WebApp

Laboratoire VirtualBox/Vagrant avec Nginx et une application web.

## 📋 Prérequis

- [VirtualBox](https://www.virtualbox.org/) (version 6.0 ou supérieure)
- [Vagrant](https://www.vagrantup.com/) (version 2.0 ou supérieure)

## 🚀 Installation et Démarrage

1. **Cloner ou télécharger ce dépôt**

2. **Démarrer la machine virtuelle**
   ```bash
   vagrant up
   ```

3. **Accéder à l'application web**
   - Via port forwarding: http://localhost:8080
   - Via IP privée: http://192.168.56.10

## 📝 Commandes Utiles

### Gestion de la VM

```bash
# Démarrer la VM
vagrant up

# Arrêter la VM
vagrant halt

# Redémarrer la VM
vagrant reload

# Supprimer la VM
vagrant destroy

# Se connecter à la VM via SSH
vagrant ssh
```

### Accès à Nginx

Une fois connecté à la VM :
```bash
# Vérifier le statut de nginx
sudo systemctl status nginx

# Redémarrer nginx
sudo systemctl restart nginx

# Consulter les logs
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

## 📁 Structure du Projet

```
.
├── Vagrantfile          # Configuration Vagrant
├── nginx-config/        # Configuration Nginx
│   └── default         # Fichier de configuration Nginx
├── webapp/             # Application web
│   └── index.html      # Page principale
└── README.md           # Ce fichier
```

## 🔧 Configuration

### Modifier le port d'accès

Éditez le `Vagrantfile` et modifiez la ligne :
```ruby
config.vm.network "forwarded_port", guest: 80, host: 8080
```
Changez `8080` vers le port souhaité.

### Modifier l'IP privée

Éditez le `Vagrantfile` et modifiez la ligne :
```ruby
config.vm.network "private_network", ip: "192.168.56.10"
```

### Modifier les ressources de la VM

Éditez le `Vagrantfile` dans la section `virtualbox` :
```ruby
vb.memory = "512"  # Mémoire en Mo
vb.cpus = 1        # Nombre de CPUs
```

## 🐛 Dépannage

### La VM ne démarre pas
- Vérifiez que VirtualBox est installé et fonctionnel
- Vérifiez que la virtualisation est activée dans le BIOS

### Nginx ne fonctionne pas
- Connectez-vous à la VM : `vagrant ssh`
- Vérifiez les logs : `sudo journalctl -u nginx`
- Vérifiez la configuration : `sudo nginx -t`

### Le port est déjà utilisé
- Changez le port dans le `Vagrantfile` ou
- Arrêtez le service qui utilise le port 8080

## 📄 Licence

Ce projet est destiné à des fins éducatives pour le cours ISOC 2025.

