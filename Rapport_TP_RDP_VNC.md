# Rapport de travaux pratiques : Services Réseaux Avancés

<p align="center"><img src="images/logo-ucad.png" width="130" alt="Logo de l’Université Cheikh Anta Diop de Dakar"></p>

**Université Cheikh Anta Diop de Dakar**, École Supérieure Polytechnique (ESP), Département Génie Informatique

Réalisé par Khadidjatou THIAM · Professeur : Dr GUEYE · Année universitaire : 2026-2027

Ce document regroupe mes deux comptes rendus de travaux pratiques, dans l’ordre : le TP sur le protocole RDP, puis le TP sur VNC et noVNC.

## Sommaire

- [TP RDP](#tp-rdp)
- [TP VNC et noVNC](#tp-vnc-et-novnc)

---

## TP RDP

*Configuration et utilisation de Remote Desktop Protocol (RDP)*

### Introduction

Le protocole RDP (Remote Desktop Protocol) permet de prendre le contrôle du bureau d’un ordinateur à distance, à travers un réseau local ou un VPN. Il utilise le port TCP 3389 et assure l’authentification ainsi que le chiffrement de la session. Dans ce TP de Services Réseaux Avancés, j’ai activé le Bureau à distance sur Windows 11 Pro, j’ai établi une connexion depuis un client Linux (Remmina), puis j’ai activé le serveur de Bureau à distance de VirtualBox pour contrôler une machine virtuelle. Dans ce rapport, je décris les manipulations que j’ai réalisées, les résultats obtenus et les problèmes que j’ai rencontrés, avec leurs solutions.

### Objectifs du TP

- Activer le Bureau à distance sur un serveur Windows 11 Pro.
- Relever l’adresse IP du serveur, vérifier les utilisateurs autorisés et le pare-feu.
- Établir une connexion RDP depuis un client Linux avec Remmina.
- Activer le serveur de Bureau à distance de VirtualBox et contrôler une machine virtuelle à distance.
- Diagnostiquer et corriger les problèmes rencontrés (pare-feu, profil réseau, ports).

### Environnement de travail

- Serveur RDP (machine physique) : Windows 11 Pro, nom du PC : kaysha.
- Adresse IPv4 du serveur (Wi-Fi) : 192.168.1.10 pendant mes tests, masque 255.255.255.0, passerelle 192.168.1.1. Le routeur attribue cette adresse automatiquement (voir la section 1.3).
- Compte utilisé sur le serveur : HP (membre du groupe Administrateurs).
- Client Linux : machine virtuelle Kali Linux sous VirtualBox, IP 192.168.1.35.
- Mode réseau de la VM : accès par pont (Bridged Adapter) sur la carte Wi-Fi.
- Client RDP Linux : Remmina 1.4.43 avec le plugin remmina-plugin-rdp.
- Virtualisation : VirtualBox 7.1.4 avec Oracle VirtualBox Extension Pack 7.1.4.

### 1. Activation du Bureau à distance sur le serveur Windows

La première partie consiste à activer le Bureau à distance sur la machine Windows qui joue le rôle de serveur RDP, puis à relever les informations nécessaires aux connexions suivantes.

#### 1.1 Vérification de la version de Windows

J’ai ouvert Paramètres > Système > À propos de. L’édition affichée est Windows 11 Pro, qui supporte le rôle de serveur RDP (la version Home ne le supporte pas).

![Capture : 1.1 Vérification de la version de Windows](images/rdp/01.png)

#### 1.2 Activation du Bureau à distance

Dans Paramètres > Système > Bureau à distance, j’ai activé l’option « Bureau à distance » et confirmé la boîte de dialogue. J’ai relevé le nom du PC (kaysha).

![Capture : 1.2 Activation du Bureau à distance](images/rdp/02.png)

#### 1.3 Relevé de l’adresse IP

Pour me connecter plus tard, j’ai relevé l’adresse IP du serveur avec la commande suivante dans PowerShell :

```
ipconfig
```

L’adresse IPv4 de la carte Wi-Fi était 192.168.1.10 pendant mes tests. La capture ci-dessous a été prise plus tard : mon routeur attribue les adresses automatiquement (DHCP) et mon PC avait alors l’adresse 192.168.1.4. La carte vEthernet (Default Switch, 172.30.224.1) appartient à Hyper-V et n’est pas utilisée pour ce TP.

![Capture : 1.3 Relevé de l’adresse IP](images/rdp/03.png)

#### 1.4 Autorisation des utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter en RDP. J’ai vérifié que mon compte est administrateur avec la commande :

```
net localgroup administrateurs
```

Le compte HP figure dans la liste : il a donc déjà accès au Bureau à distance et je n’ai pas eu besoin d’ajouter d’utilisateur dans « Utilisateurs du Bureau à distance ».

![Capture : 1.4 Autorisation des utilisateurs](images/rdp/04.png)

#### 1.5 Vérification du pare-feu

Dans le Panneau de configuration, j’ai ouvert « Autoriser une application via le Pare-feu Windows Defender ». Les entrées Remote Desktop et Remote Desktop (WebSocket) sont cochées pour les réseaux Privé et Public.

![Capture : 1.5 Vérification du pare-feu](images/rdp/05.png)

### 2. Connexion depuis un client Windows

Cette partie demande une seconde machine Windows sur le même réseau pour jouer le rôle de client. Je ne disposais pas de deuxième machine, et un PC ne pouvant pas se connecter à lui-même en RDP, je n’ai pas pu réaliser cette partie telle qu’elle est décrite.

J’ai cependant utilisé l’outil Connexion Bureau à distance de Windows (commande mstsc) comme client dans la partie 4, ce qui m’a permis d’en voir le fonctionnement : saisie de l’adresse du serveur, avertissement sur le certificat, puis ouverture de la session distante.

### 3. Connexion depuis un client Linux (Remmina)

J’ai utilisé ma machine virtuelle Kali Linux comme client RDP, avec Remmina.

#### 3.1 Configuration réseau de la VM

Pour que Kali soit sur le même réseau que le serveur, j’ai mis l’adaptateur réseau de la VM en « Accès par pont » sur ma carte Wi-Fi. La commande ip -4 addr show, tapée dans Kali, a confirmé l’adresse 192.168.1.35 sur l’interface eth0.

![Capture : 3.1 Configuration réseau de la VM](images/rdp/06.png)

#### 3.2 Installation de Remmina

J’ai mis à jour la liste des paquets puis installé Remmina et son plugin RDP :

```
sudo apt update
```

```
sudo apt install remmina remmina-plugin-rdp
```

![Capture : 3.2 Installation de Remmina](images/rdp/07.png)

#### 3.3 Test du port 3389

Avant de configurer Remmina, j’ai testé l’accessibilité du port RDP du serveur depuis Kali :

```
nc -zv 192.168.1.10 3389
```

Le premier essai a donné « connection timed out ». La section 5.1 explique la cause et la solution. Après correction, la commande affiche « 3389 (ms-wbt-server) open ». La capture ci-dessous a été prise plus tard, lorsque mon routeur avait attribué l’adresse 192.168.1.4 à mon PC : la commande utilisée est alors nc -zv 192.168.1.4 3389.

![Capture : 3.3 Test du port 3389](images/rdp/08.png)

#### 3.4 Configuration de la connexion dans Remmina

J’ai lancé Remmina avec la commande remmina.

![Capture : 3.4 Configuration de la connexion dans Remmina](images/rdp/09.png)

J’ai ensuite créé une nouvelle connexion avec les paramètres suivants :

- Protocole : RDP – Remote Desktop Protocol.
- Serveur : 192.168.1.10.
- Nom d’utilisateur : HP.
- Mot de passe : le mot de passe du compte Windows (et non le code PIN).

![Capture : 3.4 Configuration de la connexion dans Remmina](images/rdp/10.png)

#### 3.5 Connexion et résultat

En cliquant sur « Save and Connect », Remmina affiche les détails du certificat du serveur, que j’ai acceptés.

![Capture : 3.5 Connexion et résultat](images/rdp/11.png)

La connexion s’est établie : l’écran de verrouillage de Windows est apparu sur mon PC. Ce comportement est normal : Windows 11 Pro n’autorise qu’une seule session à la fois pour un même compte. Lorsque le client se connecte avec le compte HP, Windows verrouille la session locale. Ici, le client (la VM Kali) et le serveur (Windows) se trouvent sur la même machine physique, et la VM s’affiche sur l’écran verrouillé : je ne pouvais donc pas voir la session distante. Ce TP est prévu pour un client placé sur une machine séparée du serveur.

### 4. Activation du service RDP sous VirtualBox

VirtualBox peut offrir un accès RDP à une machine virtuelle grâce à son serveur de Bureau à distance (VRDE). Dans cette partie, mon PC Windows est le client et la VM Kali est le serveur.

#### 4.1 Installation de l’Extension Pack

Le Gestionnaire d’extensions de VirtualBox étant vide, j’ai téléchargé l’Oracle VirtualBox Extension Pack dans la même version que mon VirtualBox (7.1.4), puis je l’ai installé en double-cliquant sur le fichier .vbox-extpack et en acceptant la licence.

![Capture : 4.1 Installation de l’Extension Pack](images/rdp/12.png)

#### 4.2 Activation du serveur de Bureau à distance

La VM étant éteinte, j’ai ouvert Configuration > Affichage > Bureau à distance, coché « Activer le serveur » et réglé les paramètres suivants :

- Port du serveur : 3390. Le port 3389 est déjà utilisé par le Bureau à distance de Windows sur ma machine, VirtualBox ne peut donc pas l’utiliser en même temps.
- Méthode d’authentification : Null (affichée « Aucune » dans l’interface), comme dans l’énoncé du TP.

![Capture : 4.2 Activation du serveur de Bureau à distance](images/rdp/13.png)

#### 4.3 Test de connexion

J’ai démarré la VM, puis lancé sur Windows l’outil Connexion Bureau à distance avec la commande :

```
mstsc
```

J’ai saisi l’adresse 127.0.0.1:3390 (mon propre PC, sur le port choisi pour VirtualBox) dans le champ Ordinateur.

![Capture : 4.3 Test de connexion](images/rdp/14.png)

Windows a affiché un avertissement : le nom du certificat (kali-linux-2026.3-virtualbox-amd64) ne correspond pas à l’adresse demandée, et le certificat n’est pas signé par une autorité reconnue. C’est normal pour une machine virtuelle de test, j’ai donc cliqué sur « Yes ».

![Capture : 4.3 Test de connexion](images/rdp/15.png)

Le bureau de la VM Kali s’est alors affiché dans la fenêtre de connexion. J’ai ouvert un terminal et tapé la commande ip a, qui affiche l’adresse 192.168.1.35 : je contrôle bien la VM à distance.

![Capture : 4.3 Test de connexion](images/rdp/16.png)

![Capture : 4.3 Test de connexion](images/rdp/17.png)

### 5. Problèmes rencontrés et solutions

#### 5.1 « Connection timed out » sur le port 3389

Le test nc -zv depuis Kali échouait alors que Kali et Windows étaient sur le même réseau (192.168.1.x) et que Windows écoutait bien sur le port 3389. Voici la démarche de diagnostic que j’ai suivie :

- ip a sur Kali : Kali est bien en 192.168.1.35, donc sur le bon réseau.
- netstat -an | findstr 3389 sur Windows : le port 3389 est en état LISTENING (TCP et UDP), donc le Bureau à distance est actif.
- ping 192.168.1.35 depuis Windows : 4 paquets envoyés, 4 reçus, donc le réseau fonctionne.
- Get-NetConnectionProfile dans PowerShell : le profil de mon Wi-Fi était « Public ».

Cause : Windows ouvre le port 3389 dans le pare-feu pour les réseaux Privé et Domaine, mais pas pour les réseaux Public.

Solution : j’ai passé mon réseau Wi-Fi (un réseau de confiance) en profil « Réseau privé » dans Paramètres > Réseau et Internet > Wi-Fi. Le test nc -zv a ensuite affiché « open ».

![Capture : 5.1 « Connection timed out » sur le port 3389](images/rdp/18.png)

![Capture : 5.1 « Connection timed out » sur le port 3389](images/rdp/19.png)

#### 5.2 Fenêtre « Unlock Login Keyring » dans Kali

Lors de la première connexion, Kali a affiché une fenêtre demandant le mot de passe du trousseau de clés (keyring). Elle n’a aucun lien avec Windows : Remmina cherche à y enregistrer le mot de passe. Je l’ai fermée avec « Cancel » et j’ai saisi le mot de passe Windows dans Remmina.

![Capture : 5.2 Fenêtre « Unlock Login Keyring » dans Kali](images/rdp/20.png)

#### 5.3 Écran verrouillé après la connexion Remmina

Windows n’autorise qu’une session à la fois pour un compte, et le client et le serveur sont ici sur la même machine (voir la section 3.5).

#### 5.4 Port 3389 déjà utilisé avec VirtualBox

Le Bureau à distance de Windows occupe déjà le port 3389. J’ai donc réglé le serveur RDP de VirtualBox sur le port 3390 et utilisé 127.0.0.1:3390 comme adresse de connexion.

#### 5.5 Extension Pack manquant

Le serveur de Bureau à distance de VirtualBox nécessite l’Extension Pack. Je l’ai installé dans la même version que VirtualBox (7.1.4).

### Conclusion

Ce TP m’a permis de configurer un serveur RDP sous Windows 11 Pro et de m’y connecter depuis un client Linux (Remmina). J’ai aussi activé le serveur de Bureau à distance de VirtualBox pour contrôler une machine virtuelle depuis Windows.

J’ai retenu plusieurs points importants : le port TCP 3389 doit être autorisé par le pare-feu, et il ne l’est pas par défaut sur un réseau classé « Public » ; l’authentification se fait avec un compte autorisé sur le serveur ; les certificats auto-signés provoquent des avertissements qu’il faut comprendre avant de les accepter ; enfin, un seul utilisateur peut utiliser une session Windows à la fois. Sur le plan de la sécurité, le profil « Privé » ne doit être utilisé que sur un réseau de confiance, et une authentification « Null » (VirtualBox) ne convient qu’à un test en laboratoire.

La partie 2 (client Windows distinct) n’a pas pu être réalisée faute de seconde machine Windows. Les parties 1, 3 et 4 ont été réalisées et validées.

---

## TP VNC et noVNC

*Configuration et utilisation de VNC et noVNC*

### Introduction

La prise de contrôle à distance permet d’administrer une machine sans être physiquement devant elle. Dans ce TP de Services Réseaux Avancés, j’ai mis en place un serveur VNC sur une machine Kali Linux, puis j’ai testé l’accès depuis une machine cliente Windows. J’ai également configuré noVNC afin d’accéder au bureau distant depuis un navigateur web et j’ai étudié la sécurisation de la connexion à l’aide d’un tunnel SSH.

### Objectifs du TP

- Installer et configurer TigerVNC sur une machine Linux.
- Mettre en place un environnement graphique XFCE accessible à distance.
- Établir une connexion depuis Windows avec un client VNC.
- Accéder au bureau distant à l’aide de noVNC et d’un navigateur web.
- Sécuriser l’accès VNC au moyen d’un tunnel SSH.
- Vérifier le fonctionnement des services et relever les difficultés rencontrées.

### Environnement de travail

- Serveur : Kali Linux exécuté dans VirtualBox.
- Environnement graphique : XFCE.
- Serveur d’accès distant : TigerVNC.
- Accès navigateur : noVNC et Websockify.
- Machine cliente : Windows avec TigerVNC Viewer et outils de connexion à distance.
- Compte Linux utilisé : Kaysha.

### 1. Installation et configuration du serveur VNC

La première partie consiste à préparer le serveur Linux, installer TigerVNC et disposer d’un environnement graphique. Le serveur VNC utilise un numéro d’affichage. Dans ma configuration, l’affichage :1 correspond au port TCP 5901.

#### 1.1 Préparation et installation

J’ai préparé le système à l’aide du gestionnaire de paquets APT, puis j’ai installé TigerVNC. J’ai vérifié que l’environnement de bureau XFCE était déjà présent sur Kali afin de disposer d’une session graphique accessible à distance.

![Capture : 1.1 Préparation et installation](images/vnc/01.png)

![Capture : 1.1 Préparation et installation](images/vnc/02.png)

#### 1.2 Initialisation de la session VNC

La commande vncserver :1 m’a permis de créer une première session et de définir le mot de passe VNC. J’ai ensuite arrêté la session avec la commande vncserver -kill :1 avant de modifier le script de démarrage.

![Capture : 1.2 Initialisation de la session VNC](images/vnc/03.png)

![Capture : 1.2 Initialisation de la session VNC](images/vnc/04.png)

#### 1.3 Configuration du bureau XFCE

Le script xstartup indique quel environnement graphique doit être lancé à l’ouverture d’une session VNC. Il contient les instructions de chargement des ressources X et de démarrage de XFCE. J’ai ensuite rendu le script exécutable avec chmod +x.

![Capture : 1.3 Configuration du bureau XFCE](images/vnc/05.png)

![Capture : 1.3 Configuration du bureau XFCE](images/vnc/06.png)

Après cette configuration, j’ai relancé le serveur VNC afin d’appliquer les paramètres du bureau distant.

### 2. Connexion depuis une machine cliente Windows

La deuxième partie consiste à accéder au serveur Linux depuis Windows. J’ai renseigné l’adresse IP de la machine Kali et le port 5901 dans TigerVNC Viewer. Après la saisie du mot de passe VNC, le bureau XFCE est apparu dans la fenêtre du client.

![Capture : 2. Connexion depuis une machine cliente Windows](images/vnc/07.png)

![Capture : 2. Connexion depuis une machine cliente Windows](images/vnc/08.png)

Ce test m’a confirmé que la connexion VNC native depuis Windows fonctionne et que l’environnement graphique du serveur est accessible.

### 3. Accès au bureau distant avec noVNC

noVNC permet d’utiliser une session VNC directement depuis un navigateur web. Websockify joue le rôle d’intermédiaire : il relaie les communications WebSocket du navigateur vers le serveur VNC TCP.

#### 3.1 Installation de noVNC et Websockify

J’ai cloné le dépôt officiel noVNC dans /opt/noVNC à l’aide de Git. J’ai installé Websockify à partir des paquets du système : j’ai utilisé APT afin d’éviter le blocage de l’environnement Python géré par la distribution.

![Capture : 3.1 Installation de noVNC et Websockify](images/vnc/09.png)

![Capture : 3.1 Installation de noVNC et Websockify](images/vnc/10.png)

![Capture : 3.1 Installation de noVNC et Websockify](images/vnc/11.png)

#### 3.2 Accès depuis le navigateur

J’ai lancé le proxy noVNC en le reliant au serveur VNC local sur le port 5901. J’ai ensuite dirigé mon navigateur vers l’adresse du serveur sur le port 6080, à la page vnc.html.

![Capture : 3.2 Accès depuis le navigateur](images/vnc/12.png)

![Capture : 3.2 Accès depuis le navigateur](images/vnc/13.png)

Ce test m’a confirmé que l’accès au bureau distant est possible sans installer de client VNC natif sur le poste qui utilise le navigateur.

### 4. Sécurisation de la connexion par tunnel SSH

Le tunnel SSH permet de transporter le trafic VNC dans une connexion SSH chiffrée. Dans le scénario que j’ai testé, le serveur VNC écoute uniquement sur l’interface locale du serveur (127.0.0.1:5901). Depuis Windows, j’ai établi la redirection de port avec la commande suivante :

```
ssh -L 5901:localhost:5901 Kaysha@192.168.1.35
```

Une fois le tunnel établi et la session SSH maintenue ouverte, j’ai connecté TigerVNC Viewer à localhost:5901. La connexion VNC est alors transportée à travers le tunnel SSH.

![Capture : 4. Sécurisation de la connexion par tunnel SSH](images/vnc/14.png)

![Capture : 4. Sécurisation de la connexion par tunnel SSH](images/vnc/15.png)

Mes essais m’ont permis d’établir le tunnel SSH et d’accéder au bureau VNC via localhost.

### 5. Tests, vérification et difficultés rencontrées

Mes tests ont permis de valider le lancement manuel de TigerVNC, la connexion native depuis Windows, l’accès par navigateur avec noVNC ainsi que l’utilisation d’un tunnel SSH. En revanche, je n’ai pas pu valider entièrement le test de redémarrage automatique.

Après un redémarrage de la machine, les services VNC et SSH ne se sont pas tous relancés automatiquement. J’ai ensuite activé le service SSH. Ma première tentative de configuration de TigerVNC avec systemd a provoqué plusieurs erreurs de fichier PID et d’association utilisateur/display. J’ai ensuite identifié le service officiel tigervncserver@.service et corrigé l’association :1=Kaysha, mais je n’ai pas pu confirmer le démarrage automatique du service.

Je signale cette limite afin de distinguer les fonctionnalités testées avec succès de celle qui reste à finaliser. Elle ne remet pas en cause les tests de connexion manuelle décrits dans les sections précédentes.

### 6. Questions de réflexion

#### 6.1 Quelle est l’utilité de Websockify dans l’architecture de noVNC ?

Websockify assure la passerelle entre le navigateur et le serveur VNC. Le navigateur communique avec noVNC en WebSocket, tandis que le serveur VNC utilise une connexion TCP classique. Websockify relaie les données entre ces deux protocoles.

#### 6.2 Quelles sont les différences entre noVNC et les clients VNC standards ?

Un client VNC standard, comme TigerVNC Viewer, est une application à installer sur la machine cliente. noVNC fonctionne dans un navigateur web et ne nécessite donc pas l’installation d’un logiciel VNC natif sur le poste client. noVNC s’appuie sur WebSocket et Websockify pour communiquer avec le serveur VNC.

#### 6.3 Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?

Les avantages de noVNC sont l’accessibilité depuis un navigateur, la compatibilité avec plusieurs systèmes et l’absence d’installation d’un client dédié. Ses limites possibles sont la dépendance au navigateur et au proxy Websockify, ainsi que la nécessité de bien sécuriser l’accès web. Une application VNC native peut offrir une intégration plus directe avec le système et des fonctions propres au client utilisé.

#### 6.4 Pourquoi utiliser un tunnel SSH avec VNC ?

Le protocole VNC ne chiffre pas nécessairement les échanges de bout en bout. Le tunnel SSH encapsule le trafic VNC dans une connexion SSH chiffrée, ce qui protège les données échangées entre le client et le serveur pendant leur transport.

### Conclusion

Ce TP m’a permis de mettre en place un accès distant à une machine Kali Linux à l’aide de TigerVNC et de noVNC. J’ai testé avec succès la connexion depuis Windows avec TigerVNC Viewer ainsi que l’accès au bureau depuis un navigateur. La mise en place du tunnel SSH m’a également permis d’utiliser une connexion VNC via localhost de manière sécurisée. La configuration du démarrage automatique est restée incomplète et je l’ai documentée comme difficulté. Ce travail m’a permis de comprendre le fonctionnement d’un serveur VNC, le rôle de noVNC et de Websockify, ainsi que l’intérêt du tunnel SSH pour sécuriser l’administration à distance.
