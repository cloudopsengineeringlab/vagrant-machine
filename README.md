# 🖥️ Projet Vagrant — Environnement Linux

Ce projet permet de créer et gérer automatiquement des machines virtuelles Linux avec **Vagrant** et **VirtualBox**.

L'objectif est de disposer rapidement d'un environnement Linux reproductible pour les travaux pratiques.

---

## 📋 Prérequis

Avant de commencer, installez :

* **VirtualBox**
* **Vagrant**
* **Git** (recommandé)

Vérifiez les installations :

```bash
vagrant --version
```

```bash
VBoxManage --version
```

---

## 📁 Structure du projet

Exemple de structure :

```text
vagrant_project/
├── Vagrantfile
├── README.md
└── scripts/
    └── setup-hosts.sh
```

Le fichier `Vagrantfile` contient la configuration des machines virtuelles.

Les scripts permettent d'automatiser leur configuration.

---

# 🚀 1. Récupérer le projet

Clonez le dépôt :

```bash
git clone <URL_DU_DEPOT>
```

Puis entrez dans le dossier :

```bash
cd vagrant_project
```

---

# 🏗️ 2. Créer et démarrer les machines

Pour créer les machines virtuelles et les démarrer :

```bash
vagrant up
```

Vagrant va automatiquement :

1. Télécharger la box Linux si nécessaire
2. Créer les machines virtuelles
3. Configurer le réseau
4. Monter le dossier `/vagrant`
5. Exécuter les scripts de provisioning
6. Démarrer les services configurés

Par exemple :

```text
machine1
machine2
```

---

# 🔎 3. Vérifier l'état des machines

Pour connaître l'état des machines :

```bash
vagrant status
```

Exemple :

```text
machine1    running
machine2    running
```

---

# 🔐 4. Se connecter à une machine

Pour se connecter à `machine1` :

```bash
vagrant ssh machine1
```

Pour `machine2` :

```bash
vagrant ssh machine2
```

Une fois connecté, vous êtes directement dans la machine virtuelle.

Pour quitter la machine :

```bash
exit
```

---

# 📂 5. Le dossier `/vagrant`

Vagrant monte automatiquement le dossier du projet dans la machine virtuelle.

Sur la machine :

```bash
ls /vagrant
```

Vous retrouverez les fichiers du projet.

Cela permet notamment de partager facilement des fichiers entre votre ordinateur et la machine virtuelle.

---

# 🔄 6. Relancer la configuration

Si vous modifiez le script de provisioning, vous pouvez relancer la configuration avec :

```bash
vagrant provision
```

Pour une machine spécifique :

```bash
vagrant provision machine1
```

---

# 🛑 7. Éteindre les machines

Pour arrêter proprement toutes les machines :

```bash
vagrant halt
```

Pour arrêter une seule machine :

```bash
vagrant halt machine1
```

Les machines ne sont pas supprimées. Elles pourront être redémarrées plus tard.

---

# ▶️ 8. Redémarrer les machines

Après un `vagrant halt`, utilisez simplement :

```bash
vagrant up
```

Pour démarrer uniquement `machine1` :

```bash
vagrant up machine1
```

---

# 🔄 9. Redémarrer une machine

Pour redémarrer une machine :

```bash
vagrant reload machine1
```

Pour toutes les machines :

```bash
vagrant reload
```

Cette commande est notamment utile après une modification du `Vagrantfile`.

---

# 🗑️ 10. Supprimer les machines virtuelles

Pour supprimer les machines virtuelles :

```bash
vagrant destroy
```

Vagrant demande généralement une confirmation.

Pour supprimer sans confirmation :

```bash
vagrant destroy -f
```

⚠️ **Attention :** cette commande supprime les machines virtuelles créées par Vagrant.

Elle ne supprime pas votre `Vagrantfile` ni les fichiers du projet.

---

# 📊 11. Commandes Vagrant essentielles

| Commande               | Description                    |
| ---------------------- | ------------------------------ |
| `vagrant up`           | Créer et démarrer les machines |
| `vagrant status`       | Afficher l'état des machines   |
| `vagrant ssh machine1` | Se connecter à machine1        |
| `vagrant halt`         | Éteindre les machines          |
| `vagrant reload`       | Redémarrer les machines        |
| `vagrant provision`    | Relancer le provisioning       |
| `vagrant destroy`      | Supprimer les machines         |
| `vagrant destroy -f`   | Supprimer sans confirmation    |

---

# 🧪 12. Vérifier Apache

Si Apache est installé automatiquement sur `machine1`, connectez-vous :

```bash
vagrant ssh machine1
```

Puis vérifiez le service :

```bash
systemctl status apache2
```

Vous pouvez également vérifier :

```bash
curl http://localhost
```

Vous devriez obtenir la page HTML servie par Apache.

---

# 🛠️ 13. En cas de problème

Si le provisioning échoue, consultez les messages affichés par Vagrant.

Vous pouvez également relancer le provisioning :

```bash
vagrant provision machine1
```

Si nécessaire, détruisez puis recréez les machines :

```bash
vagrant destroy -f
```

Puis :

```bash
vagrant up
```

---

# 🎯 Objectif du TP

À la fin de ce TP, vous devez être capables de :

* Comprendre le rôle de Vagrant
* Créer des machines virtuelles avec un `Vagrantfile`
* Démarrer et arrêter des machines
* Vous connecter en SSH
* Utiliser le provisioning
* Installer automatiquement des logiciels
* Vérifier l'état des services Linux
* Détruire et recréer un environnement complet

---

## 💡 Commandes à retenir

```bash
# Démarrer
vagrant up

# Vérifier
vagrant status

# Se connecter
vagrant ssh machine1

# Quitter SSH
exit

# Éteindre
vagrant halt

# Redémarrer
vagrant reload

# Reconfigurer
vagrant provision

# Détruire
vagrant destroy -f
```

---

## 📚 Vagrant

Vagrant permet de définir et de reproduire des environnements de machines virtuelles à partir d'un fichier de configuration.

Dans ce TP, le fichier principal est :

```text
Vagrantfile
```

Il constitue le point d'entrée de l'environnement.

L'objectif est de pouvoir reconstruire le même environnement sur une autre machine avec simplement :

```bash
vagrant up
```

**Infrastructure as Code commence aussi par ce type d'automatisation.** 🚀
