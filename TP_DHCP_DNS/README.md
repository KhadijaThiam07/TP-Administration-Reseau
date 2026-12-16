**Université Cheikh Anta Diop de Dakar**

École Supérieure Polytechnique (ESP)

Département Génie Informatique

![Logo UCAD](images/logo_ucad.png)

# Rapport de travaux pratiques : DHCP (Kea) et DNS (BIND9)

*Réalisé par Khadidjatou THIAM*

Professeur : Dr GUEYE

Année universitaire : 2026-2027

## Sommaire

- [TP 1 : DHCP avec Kea](#tp-1--dhcp-avec-kea)
- [TP 2 : DNS avec BIND9](#tp-2--dns-avec-bind9)

---

# TP 1 : DHCP avec Kea

## Introduction

Le protocole DHCP (Dynamic Host Configuration Protocol) permet à une machine d’obtenir automatiquement sa configuration réseau : adresse IP, masque, passerelle, serveurs DNS et durée du bail. Dans ce TP de Services Réseaux Avancés, j’ai déployé Kea, le serveur DHCP développé par l’ISC pour remplacer isc-dhcp-server, sur une machine Kali Linux. J’ai ensuite testé le service depuis un poste client, observé les échanges avec Wireshark, vérifié la réservation d’adresse par adresse MAC, puis basculé le stockage des baux vers une base de données et interrogé les baux par l’API de contrôle.

## Objectifs du TP

- Installer Kea et configurer un sous-réseau avec un pool d’adresses et une réservation par adresse MAC.

- Valider la syntaxe de la configuration, puis redémarrer le service.

- Provoquer une demande d’adresse depuis un client et observer le cycle DORA avec Wireshark.

- Vérifier que le poste dont la MAC est réservée reçoit toujours la même adresse.

- Basculer le backend des baux vers une base de données et interroger les baux actifs par l’API.

## Environnement de travail

- Serveur : Kali Linux exécuté dans VirtualBox (nom de machine khadija, compte Kaysha).

- Serveur DHCP : Kea 3.0.4 (kea-dhcp4), avec kea-admin pour l’initialisation de la base.

- Interfaces du serveur : eth0 (192.168.1.35/24, réseau habituel) et eth1 (192.168.10.1/24, réseau interne VirtualBox intnet).

- Machine cliente : clone de la VM Kali nommé Kali-client, branché sur le réseau interne intnet (MAC 08:00:27:C6:ED:23).

- Base de données : MariaDB 11.8.9, qui remplace MySQL sur Kali.

- Outil d’analyse : Wireshark sur l’interface eth1 du serveur.

- Support : Services Réseaux Avancés, Partie II, chapitre 1 (Dr GUEYE).

## 1. Installation de Kea et préparation du serveur

La première partie consiste à installer Kea, à vérifier sa version et à identifier l’interface réseau sur laquelle le serveur DHCP va répondre.

### 1.1 Installation et vérification

J’ai installé le paquet kea-dhcp4-server avec APT, puis j’ai vérifié la version installée avec kea-dhcp4 -V. Ma version est la 3.0.4, plus récente que la version 2.4.1 utilisée dans le support.

![01_installation_et_version_kea](images/dhcp/01_installation_et_version_kea.png)

J’ai ensuite contrôlé l’état du service avec systemctl status. Le service tourne, mais il n’écoute encore sur aucune interface puisque je n’ai pas encore écrit ma configuration (l’avertissement NO_SOCKETS_OPEN apparaît dans les journaux).

![02_statut_service_kea_initial](images/dhcp/02_statut_service_kea_initial.png)

### 1.2 Identification de l’interface réseau

Avec ip -br address, j’ai relevé les deux interfaces de ma machine : eth0 (192.168.1.35/24), connectée à mon réseau habituel, et eth1, qui n’avait pas d’adresse IPv4. Je n’active pas le DHCP sur eth0, pour ne pas entrer en conflit avec le DHCP de ma box. J’utilise donc eth1 pour le TP.

![03_interfaces_reseau_serveur](images/dhcp/03_interfaces_reseau_serveur.png)

J’ai attribué l’adresse 192.168.10.1/24 à eth1 avec la commande ip addr add, afin qu’elle appartienne au sous-réseau 192.168.10.0/24 du support, puis j’ai vérifié l’adresse avec ip -br address show eth1.

![04_ip_eth1_serveur](images/dhcp/04_ip_eth1_serveur.png)

## 2. Architecture réseau du TP

Le serveur et le client doivent se trouver sur le même réseau pour échanger des messages DHCP en diffusion. J’ai donc placé les deux machines sur un réseau interne VirtualBox nommé intnet, isolé de mon réseau habituel.

Sur le serveur, la carte 2 (eth1) est en mode Réseau interne, nom intnet, avec le mode promiscuité Allow All.

![05_virtualbox_serveur_carte2_intnet](images/dhcp/05_virtualbox_serveur_carte2_intnet.png)

Pour le client, je n’ai pas pu utiliser ma machine Windows. J’ai donc cloné ma VM Kali (Kali-client), avec de nouvelles adresses MAC pour toutes les cartes, et j’ai placé sa carte 1 sur le même réseau intnet. Son adresse MAC est 08:00:27:C6:ED:23 ; c’est elle que j’utiliserai pour la réservation.

![06_virtualbox_client_carte1_intnet](images/dhcp/06_virtualbox_client_carte1_intnet.png)

## 3. Configuration du serveur Kea

### 3.1 Sauvegarde de la configuration initiale

Avant toute modification, j’ai sauvegardé le fichier d’origine sous le nom kea-dhcp4.conf.bak.

![07_sauvegarde_config](images/dhcp/07_sauvegarde_config.png)

### 3.2 Écriture de la configuration JSON

J’ai remplacé le contenu de /etc/kea/kea-dhcp4.conf par la configuration du support, adaptée à ma machine : l’interface d’écoute est eth1, le sous-réseau est 192.168.10.0/24, le pool va de 192.168.10.100 à 192.168.10.200, les options fournissent la passerelle 192.168.10.1, les DNS 1.1.1.1 et 8.8.8.8 et le domaine lab.local. J’y ai ajouté la réservation par adresse MAC de la section 1.4.1. Les baux sont d’abord stockés dans un fichier (backend memfile).

![08_config_json_initiale_nano](images/dhcp/08_config_json_initiale_nano.png)

### 3.3 Validation de la syntaxe

J’ai vérifié la configuration avec kea-dhcp4 -t. Aucune erreur n’est signalée : le sous-réseau 192.168.10.0/24 est chargé et Kea écoute sur eth1. Les deux avertissements (WARN) concernent le multi-threading et sont normaux, comme sur la capture du support.

![09_validation_config_initiale](images/dhcp/09_validation_config_initiale.png)

### 3.4 Redémarrage et consultation des journaux

J’ai redémarré le service, puis j’ai contrôlé son état : il est actif (running).

![10_redemarrage_et_statut_service](images/dhcp/10_redemarrage_et_statut_service.png)

Les journaux obtenus avec journalctl montrent le message DHCP4_STARTED, le chargement du sous-réseau, l’écoute sur eth1 et l’ouverture de la base de baux memfile, sans aucune erreur.

![11_journaux_kea](images/dhcp/11_journaux_kea.png)

## 4. Réservation d’adresse par adresse MAC

La réservation du support utilisait une adresse MAC d’exemple (08:00:27:aa:bb:cc). J’ai remplacé cette valeur par l’adresse MAC réelle de mon client afin de tester la réservation.

Dans le bloc reservations, l’adresse 192.168.10.50 est réservée au client dont la MAC est 08:00:27:c6:ed:23, avec le nom d’hôte serveur-impression.

![12_reservation_mac_client](images/dhcp/12_reservation_mac_client.png)

J’ai de nouveau validé la configuration avec kea-dhcp4 -t, puis redémarré le service pour que Kea prenne en compte la réservation.

![13_validation_config_reservation](images/dhcp/13_validation_config_reservation.png)

## 5. Observation du cycle DORA avec Wireshark

J’ai lancé Wireshark sur l’interface eth1 du serveur avec le filtre dhcp. Dans ma version, le filtre bootp du support est remplacé par dhcp (la barre de filtre devient jaune avec bootp et verte avec dhcp). J’ai ensuite démarré la VM Kali-client.

Les quatre paquets du cycle DORA apparaissent : Discover, Offer, Request et ACK. Le Discover est envoyé en diffusion (0.0.0.0 vers 255.255.255.255, ports UDP 68 vers 67) depuis la MAC 08:00:27:c6:ed:23. L’Offer et l’ACK sont envoyés par le serveur 192.168.10.1 vers 192.168.10.50.

![14_wireshark_dora](images/dhcp/14_wireshark_dora.png)

Dans le détail du paquet Offer, le champ Your (client) IP address vaut 192.168.10.50. Le client reçoit donc bien l’adresse réservée, et non une adresse du pool (192.168.10.100 à 192.168.10.200).

![15_wireshark_offer_detail](images/dhcp/15_wireshark_offer_detail.png)

Côté client, la commande ip -br address confirme que eth0 porte l’adresse 192.168.10.50/24.

![16_client_ip_reservee](images/dhcp/16_client_ip_reservee.png)

## 6. Vérification du renouvellement de l’adresse

Le point de vérification du TP demande que le client réservé reçoive la même adresse à chaque renouvellement. Pour le tester, j’ai coupé puis rétabli la connexion du client.

J’ai déconnecté l’interface eth0 du client avec nmcli.

![17_client_deconnexion](images/dhcp/17_client_deconnexion.png)

Puis je l’ai reconnectée : le client refait alors une demande DHCP.

![18_client_reconnexion](images/dhcp/18_client_reconnexion.png)

Après la reconnexion, le client a retrouvé exactement la même adresse : 192.168.10.50/24.

![19_client_ip_apres_renouvellement](images/dhcp/19_client_ip_apres_renouvellement.png)

Dans Wireshark, ce renouvellement ne comporte que deux paquets, un Request puis un ACK. Le client se souvient de son ancienne adresse et saute les étapes Discover et Offer.

![20_wireshark_request_ack_renouvellement](images/dhcp/20_wireshark_request_ack_renouvellement.png)

Dans le Request, le client demande à conserver l’adresse 192.168.10.50 (champ Client IP address), avec sa MAC 08:00:27:c6:ed:23.

![21_wireshark_request_detail](images/dhcp/21_wireshark_request_detail.png)

Dans l’ACK, avec le même identifiant de transaction, le serveur confirme l’adresse 192.168.10.50 (champ Your (client) IP address).

![22_wireshark_ack_detail](images/dhcp/22_wireshark_ack_detail.png)

## 7. Basculement du backend vers une base de données

Kea peut stocker ses baux dans MySQL ou PostgreSQL à la place du fichier memfile, ce qui permet notamment la haute disponibilité. Sur Kali, j’ai utilisé MariaDB, compatible avec MySQL.

### 7.1 Vérification des paquets disponibles

J’ai recherché les paquets Kea disponibles. Il n’existe pas de paquet séparé pour MySQL : le support de la base se trouve dans une bibliothèque de Kea (libdhcp_mysql.so) qu’il faut charger dans la configuration.

![23_apt_cache_search_kea](images/dhcp/23_apt_cache_search_kea.png)

Le contrôle des paquets montre que mariadb-server 11.8.9 est déjà installé, que mysql-server n’est pas disponible sur Kali et que kea-admin (version 3.0.4-2) reste à installer.

![24_paquets_mariadb_kea_admin](images/dhcp/24_paquets_mariadb_kea_admin.png)

J’ai donc installé kea-admin, l’outil qui initialise les tables de Kea dans la base.

![25_installation_kea_admin](images/dhcp/25_installation_kea_admin.png)

### 7.2 Création de la base et de l’utilisateur

Dans la session d’administration (MariaDB à la place de MySQL, avec les mêmes commandes SQL), j’ai créé la base kea, l’utilisateur kea@localhost et je lui ai donné tous les droits sur cette base.

![26_creation_base_et_utilisateur_kea](images/dhcp/26_creation_base_et_utilisateur_kea.png)

J’ai activé le réglage log_bin_trust_function_creators, qui évite une erreur pendant la création des tables. Sa valeur est maintenant ON.

![27_reglage_log_bin_trust](images/dhcp/27_reglage_log_bin_trust.png)

### 7.3 Initialisation des tables

La commande kea-admin db-init mysql a créé les tables. La version du schéma affichée est 30.0 (19.0 dans le support), ce qui s’explique par ma version de Kea plus récente.

![28_kea_admin_db_init](images/dhcp/28_kea_admin_db_init.png)

### 7.4 Modification de la configuration

J’ai remplacé le bloc lease-database de type memfile par un bloc de type mysql (base kea, utilisateur kea, serveur localhost, port 3306). Une différence avec le support : Kea 3.0 demande de charger explicitement la bibliothèque MySQL, ce que j’ai fait avec le bloc hooks-libraries au début du fichier.

![29_config_lease_database_mysql](images/dhcp/29_config_lease_database_mysql.png)

La validation de la configuration se termine sans erreur.

![30_validation_config_mysql](images/dhcp/30_validation_config_mysql.png)

### 7.5 Redémarrage et vérification

Après le redémarrage, les journaux montrent que la bibliothèque MySQL est chargée (MYSQL_INIT_OK) et que Kea ouvre la base de baux (MYSQL_LB_DB), avec le message DHCP4_STARTED.

![31_logs_mysql_lease_database](images/dhcp/31_logs_mysql_lease_database.png)

Le journal complet montre aussi le dernier bail du client enregistré avant la bascule (adresse 192.168.10.50 attribuée pour 3600 secondes), puis l’arrêt de l’ancienne instance et le démarrage de la nouvelle avec le backend mysql.

![32_journal_complet_apres_bascule_mysql](images/dhcp/32_journal_complet_apres_bascule_mysql.png)

Comme l’ancien bail était dans le fichier memfile, j’ai fait renouveler l’adresse du client, puis j’ai compté les baux dans la table lease4 de la base : le résultat est 1. Le bail du client est bien enregistré dans MariaDB.

![33_renouvellement_et_comptage_baux_mysql](images/dhcp/33_renouvellement_et_comptage_baux_mysql.png)

## 8. Interrogation des baux par l’API de contrôle

### 8.1 Agent de contrôle

Le support utilise l’agent kea-ctrl-agent sur le port 8000. Pendant son installation, un écran de configuration du paquet (authentification de l’agent) est apparu et a verrouillé ma session graphique.

![34_ecran_config_kea_ctrl_agent](images/dhcp/34_ecran_config_kea_ctrl_agent.png)

J’ai alors relancé l’installation en mode non interactif. Le paquet est installé, mais le service reste désactivé par défaut.

![35_installation_kea_ctrl_agent](images/dhcp/35_installation_kea_ctrl_agent.png)

### 8.2 Bibliothèque lease_cmds et socket de contrôle

Pour que la commande lease4-get-all fonctionne, Kea doit charger la bibliothèque lease_cmds et déclarer une socket de contrôle. J’ai ajouté la bibliothèque libdhcp_lease_cmds.so dans hooks-libraries.

Ma première déclaration de la socket de contrôle a été refusée par la validation : la valeur « Unix » avait une majuscule et le bloc se terminait par un point-virgule au lieu d’une virgule. Kea attend la valeur unix en minuscules et une syntaxe JSON stricte.

![36_erreur_control_socket_nano](images/dhcp/36_erreur_control_socket_nano.png)

Dans Kea 3.0, la documentation indique que control-socket est devenu control-sockets (au pluriel, une liste d’objets) et que l’accès direct par un écouteur HTTP remplace l’agent de contrôle, déprécié depuis cette version. J’ai donc déclaré un écouteur HTTP sur 127.0.0.1, port 8004, dans control-sockets. La validation (kea-dhcp4 -t) a retourné le code 0 et le service a redémarré correctement.

### 8.3 Interrogation des baux

J’ai envoyé la commande lease4-get-all avec curl. Comme je parle directement à Kea, il n’y a plus de champ service dans la requête, et le port est 8004 au lieu de 8000. La réponse indique « 1 IPv4 lease(s) found » : le bail du client réservé (MAC 08:00:27:c6:ed:23, adresse 192.168.10.50, nom d’hôte serveur-impression, durée 3600 secondes) est renvoyé depuis la base MariaDB, ce qui prouve que le backend a bien basculé.

![37_api_lease4_get_all](images/dhcp/37_api_lease4_get_all.png)

## 9. Résultats et point de vérification

- Le client réservé reçoit systématiquement l’adresse 192.168.10.50, aussi bien lors du premier DORA que lors du renouvellement (Request puis ACK).

- Le cycle DORA complet (Discover, Offer, Request, ACK) a été observé dans Wireshark.

- Le bail du client est stocké dans la base MariaDB (une ligne dans lease4) et la commande lease4-get-all le renvoie par l’API.

## 10. Difficultés rencontrées

### 10.1 Adresse IP de eth1 perdue

Après le redémarrage de la machine, l’adresse 192.168.10.1 donnée à la main à eth1 avait disparu. Kea a alors démarré sans écouter sur l’interface (message « interface eth1 has no usable IPv4 addresses »).

![38_erreur_interface_sans_ip](images/dhcp/38_erreur_interface_sans_ip.png)

Wireshark montrait aussi des paquets Discover venant du serveur lui-même (MAC 08:00:27:2b:13:d7) : le gestionnaire réseau de Kali cherchait une adresse en DHCP sur eth1.

![39_wireshark_discover_du_serveur](images/dhcp/39_wireshark_discover_du_serveur.png)

J’ai résolu le problème en fixant l’adresse dans NetworkManager (méthode manuelle, adresse 192.168.10.1/24), puis en réactivant la connexion et en redémarrant Kea. L’adresse est maintenant conservée, même après un redémarrage de la VM.

![40_correction_ip_eth1_nmcli](images/dhcp/40_correction_ip_eth1_nmcli.png)

### 10.2 Autres différences avec le support

- Kali et Kea 3.0.4 à la place d’Ubuntu et de Kea 2.4.1 : l’interface s’appelle eth1 et non enp0s3, et le schéma de la base est en version 30.0.

- MariaDB à la place de MySQL, avec les mêmes commandes SQL.

- Filtre Wireshark dhcp à la place de bootp.

- Bibliothèques MySQL et lease_cmds à charger explicitement dans hooks-libraries.

- API par écouteur HTTP direct (port 8004) à la place de l’agent kea-ctrl-agent (port 8000).

## Conclusion

Ce TP m’a permis de déployer un serveur DHCP avec Kea et d’en comprendre le fonctionnement. J’ai configuré un sous-réseau, un pool et une réservation par adresse MAC, observé le cycle DORA et le renouvellement dans Wireshark, puis vérifié que le client réservé reçoit toujours la même adresse. J’ai aussi basculé le stockage des baux vers une base MariaDB et récupéré le bail du client par l’API REST. Les principales difficultés venaient des différences entre ma version de Kea (3.0.4) et celle du support (2.4.1), et de la configuration réseau de la machine virtuelle ; je les ai documentées dans le rapport. Kea conserve les principes du DHCP (DORA, UDP 67 et 68) tout en apportant une configuration JSON, un backend de base de données optionnel et une API qui permet de piloter le service à chaud.

---

# TP 2 : DNS avec BIND9

## Introduction

Le DNS (Domain Name System) fait correspondre des noms de domaine lisibles à des adresses IP, dans un service réparti et hiérarchique normalisé par les RFC 1034 et 1035. Dans ce TP de Services Réseaux Avancés, j’ai installé BIND9 sur ma machine Kali Linux et configuré un serveur DNS qui fait autorité sur la zone locale polytech.local. J’ai déclaré une zone directe et une zone inverse, vérifié leur syntaxe, configuré mon poste comme client de ce serveur, puis testé la résolution avec dig : enregistrements A, CNAME et MX, noms externes avec effet du cache, et résolution inverse. J’ai terminé par une erreur volontaire (un point final manquant) pour lire le message de BIND.

## Objectifs du TP

- Installer BIND9 et configurer ses options : interfaces d’écoute, récursion limitée au réseau local, forwarders et validation DNSSEC.

- Déclarer une zone directe (polytech.local) et une zone inverse (1.168.192.in-addr.arpa).

- Écrire les fichiers de zone (SOA, NS, A, CNAME, MX, PTR) et les valider avec named-checkconf et named-checkzone.

- Redémarrer le service named et configurer le client pour qu’il interroge mon serveur.

- Tester la résolution avec dig et repérer le statut, le drapeau aa et le temps de réponse.

- Provoquer volontairement une erreur de point final et lire le message.

## Environnement de travail

- Machine : Kali Linux exécuté dans VirtualBox (nom de machine khadija, compte Kaysha). Cette machine joue à la fois le rôle de serveur DNS et de client.

- Serveur DNS : BIND9 version 9.20.31 (paquet Debian 1:9.20.31-1), service named, avec les paquets bind9-utils et bind9-doc.

- Adresse du serveur : 192.168.1.35/24 (interface eth0), à la place de 192.168.1.9 dans le support. Le réseau reste 192.168.1.0/24.

- Zones : polytech.local (zone directe) et 1.168.192.in-addr.arpa (zone inverse).

- Outils : dig 9.20.31, nano 9.3, named-checkconf et named-checkzone.

- Support : Services Réseaux Avancés, chapitre Service DNS (Dr GUEYE).

## 1. Installation de BIND9 et état initial du service

La première partie consiste à installer BIND9 et à regarder dans quel état se trouve le service avant toute configuration.

### 1.1 Installation

J’ai lancé la commande d’installation du support : sudo apt install bind9 bind9utils bind9-doc -y. Les paquets étaient déjà installés dans leur dernière version (1:9.20.31-1) : apt n’installe rien de nouveau et remplace simplement bind9utils par bind9-utils.

![01_installation_bind9](images/dns/01_installation_bind9.png)

### 1.2 État initial du service

J’ai contrôlé l’état du service avec systemctl status named. Le service est inactif et désactivé (disabled). Un systemctl start named échoue (« control process exited with error code »), puis une deuxième tentative faite trop vite est refusée avec le résultat start-limit-hit. Contrairement au support, où named tournait déjà après l’installation, le service n’est donc pas actif sur ma machine. Je poursuis la configuration et je le redémarrerai quand les fichiers seront en place.

![02_statut_initial_named](images/dns/02_statut_initial_named.png)

## 2. Configuration générale de BIND

### 2.1 Le fichier named.conf.options

J’ai édité /etc/bind/named.conf.options avec nano et j’y ai mis le contenu du support. La seule adaptation est l’adresse d’écoute : 192.168.1.35 à la place de 192.168.1.9. Les options ont les rôles suivants :

- listen-on : le serveur écoute sur la boucle locale (127.0.0.1) et sur 192.168.1.35.

- allow-query : seuls localhost et le réseau 192.168.1.0/24 peuvent interroger le serveur.

- recursion yes et allow-recursion : la récursivité est limitée à localhost et au réseau local. Sans cette limite, le serveur deviendrait un résolveur ouvert, ce que le support présente comme dangereux.

- forwarders : les requêtes externes sont envoyées aux résolveurs 8.8.8.8 et 1.1.1.1.

- dnssec-validation auto : la validation DNSSEC est activée.

![03_named_conf_options](images/dns/03_named_conf_options.png)

## 3. Déclaration des zones et fichiers de zone

### 3.1 Le dossier des zones

J’ai voulu créer le dossier /etc/bind/zones avec sudo mkdir /etc/bind/zones. La commande répond « File exists » : le dossier existe déjà sur ma machine. Je l’ai donc utilisé tel quel pour ranger les deux fichiers de zone.

![04_dossier_zones](images/dns/04_dossier_zones.png)

### 3.2 Déclaration des zones dans named.conf.local

J’ai ajouté à la fin de /etc/bind/named.conf.local, sans toucher aux lignes de commentaires, deux déclarations de type master. La première associe la zone polytech.local au fichier /etc/bind/zones/db.polytech.local. La seconde associe la zone 1.168.192.in-addr.arpa au fichier /etc/bind/zones/db.192.168.1. Le nom de la zone inverse s’écrit avec les octets du réseau à l’envers : 192.168.1 devient 1.168.192. Comme elle concerne tout le réseau 192.168.1.0/24, mon adresse en .35 ne la modifie pas.

### 3.3 Le fichier de zone directe

Dans /etc/bind/zones/db.polytech.local, j’ai repris le fichier du support. L’enregistrement SOA désigne ns1.polytech.local. comme serveur primaire et admin.polytech.local. comme contact (admin@polytech.local). Il porte le numéro de série 2026101501 (format AAAAMMJJNN), un refresh de 604800 s, un retry de 86400 s, un expire de 2419200 s et un TTL négatif de 604800 s. Le fichier contient ensuite :

- un enregistrement NS : ns1.polytech.local. ;

- quatre enregistrements A : ns1 vers 192.168.1.35 (mon adresse), www vers 192.168.1.8, mail vers 192.168.1.7 et client1 vers 192.168.1.7 ;

- un alias CNAME : web vers www ;

- un enregistrement MX de priorité 10 vers mail.polytech.local.

Les noms complets se terminent par un point final : sans lui, BIND ajouterait le nom de la zone à la fin du nom. Les adresses de www, mail et client1 sont celles du support ; elles ne servent qu’aux tests.

![05_zone_directe_polytech_local](images/dns/05_zone_directe_polytech_local.png)

### 3.4 Le fichier de zone inverse

Dans /etc/bind/zones/db.192.168.1, j’ai repris le même en-tête SOA, puis l’enregistrement NS et quatre enregistrements PTR. Dans une zone inverse, on n’écrit que le dernier octet de l’adresse : 35 pour ns1, 8 pour www, 7 pour mail et 7 pour client1. Le PTR de ns1 porte donc 35 là où le support utilise 9. Les noms se terminent aussi par un point final.

![06_zone_inverse_192_168_1](images/dns/06_zone_inverse_192_168_1.png)

## 4. Vérification de la configuration

### 4.1 Une faute de frappe dans named.conf.options

Le premier named-checkconf a affiché l’erreur unknown option 'forwaders' : j’avais écrit forwaders au lieu de forwarders dans named.conf.options. J’ai rouvert le fichier et corrigé la ligne, qui est maintenant forwarders { 8.8.8.8; 1.1.1.1; };.

![07_named_conf_options_corrige](images/dns/07_named_conf_options_corrige.png)

### 4.2 Validation des fichiers

Après la correction, named-checkconf ne renvoie rien : c’est le résultat attendu, car il n’affiche un message qu’en cas d’erreur. J’ai ensuite vérifié les deux zones avec named-checkzone. Pour chacune, la commande affiche loaded serial 2026101501, puis OK.

![08_named_checkconf_et_checkzone](images/dns/08_named_checkconf_et_checkzone.png)

## 5. Démarrage du service et configuration du client

### 5.1 Vérification de l’adresse du serveur

Avant de redémarrer named, j’ai vérifié avec ip -4 a que eth0 porte bien l’adresse 192.168.1.35/24, celle que j’ai déclarée dans listen-on.

![09_ip_serveur_eth0](images/dns/09_ip_serveur_eth0.png)

### 5.2 Redémarrage de named

Comme named avait échoué plusieurs fois de suite (start-limit-hit), j’ai d’abord remis son état d’échec à zéro avec sudo systemctl reset-failed named, puis je l’ai redémarré avec sudo systemctl restart named. Le statut obtenu avec systemctl status named --no-pager est active (running). L’option --no-pager évite de rester bloqué dans l’affichage (END) comme à la première capture.

Les journaux affichent plusieurs messages « network unreachable resolving './NS/IN' » vers des adresses IPv6 de serveurs racine, probablement parce que ma machine virtuelle n’a pas de connectivité IPv6. Ils n’empêchent pas le service de fonctionner, et les résolutions externes réussissent plus loin avec IPv4. Les deux dernières lignes indiquent que les clés de la zone racine sont maintenant de confiance (managed-keys-zone). Le statut affiche encore disabled : j’ai activé le démarrage automatique en fin de TP (voir la section 8).

![10_redemarrage_et_statut_named](images/dns/10_redemarrage_et_statut_named.png)

### 5.3 Configuration du client

Le serveur et le client sont la même machine. J’ai donc modifié /etc/resolv.conf pour que ma machine interroge mon propre serveur DNS. Le fichier, généré par NetworkManager, contient maintenant les lignes nameserver 192.168.1.35, options edns0 trust-ad et search polytech.local. La ligne search home qui était déjà présente est restée. NetworkManager pouvant réécrire ce fichier, j’utiliserais dig @192.168.1.35 si mes modifications disparaissaient, comme le fait aussi le support.

![11_resolv_conf_client](images/dns/11_resolv_conf_client.png)

## 6. Tests de résolution avec dig

Pour chaque test, je repère dans la sortie de dig le statut (NOERROR ou NXDOMAIN), le drapeau aa (réponse faisant autorité) et le temps de réponse (Query time).

### 6.1 Zone directe : enregistrement A

La commande dig www.polytech.local renvoie status: NOERROR et les drapeaux qr aa rd ra. Le drapeau aa est présent : la réponse vient directement de mon serveur BIND, qui fait autorité sur polytech.local. La section ANSWER contient www.polytech.local. avec un TTL de 604800 et l’adresse 192.168.1.8, et la ligne SERVER confirme que c’est 192.168.1.35#53 qui a répondu. Le temps de réponse est de 135 msec. L’avertissement « .local is reserved for Multicast DNS » est normal : le support l’affiche aussi.

![12_dig_www_polytech_local](images/dns/12_dig_www_polytech_local.png)

### 6.2 Alias : enregistrement CNAME

Avec dig @192.168.1.35 web.polytech.local, la section ANSWER contient deux lignes : web.polytech.local. est un CNAME vers www.polytech.local., puis www.polytech.local. a l’adresse 192.168.1.8. La réponse porte le drapeau aa (3 msec).

![13_dig_alias_web_cname](images/dns/13_dig_alias_web_cname.png)

### 6.3 Serveur de messagerie : enregistrement MX

La commande dig MX polytech.local renvoie, dans la section ANSWER, polytech.local. MX 10 mail.polytech.local. La section ADDITIONAL donne déjà l’adresse de mail.polytech.local. (192.168.1.7), ce qui évite une requête de plus. Le drapeau aa est présent (8 msec).

![14_dig_mx_polytech_local](images/dns/14_dig_mx_polytech_local.png)

### 6.4 Nom externe et effet du cache

Pour google.com, mon serveur ne fait pas autorité : le drapeau aa est absent (flags: qr rd ra). Il transmet la requête aux forwarders. La première requête prend 28 msec, car elle doit sortir sur Internet. Elle renvoie six adresses A (de 142.250.117.100 à 142.250.117.139) avec un TTL de 194 secondes. Le support en montre une seule : le nombre d’adresses varie selon le moment et le lieu.

![15_dig_google_premiere_requete](images/dns/15_dig_google_premiere_requete.png)

J’ai relancé la même commande. Le temps de réponse tombe à 3 msec, parce que la réponse est maintenant dans le cache de mon serveur, et le TTL a diminué (88 au lieu de 194). Les mêmes six adresses sont renvoyées, dans un ordre différent.

![16_dig_google_deuxieme_requete](images/dns/16_dig_google_deuxieme_requete.png)

### 6.5 Résolution inverse

La commande dig -x 192.168.1.8 interroge 8.1.168.192.in-addr.arpa. en type PTR : les octets sont écrits à l’envers. La réponse est PTR www.polytech.local., avec le drapeau aa.

![17_dig_x_192_168_1_8](images/dns/17_dig_x_192_168_1_8.png)

J’ai fait le même test pour l’adresse de mon serveur, propre à mon réseau : dig -x 192.168.1.35 renvoie 35.1.168.192.in-addr.arpa. PTR ns1.polytech.local., avec le drapeau aa.

![18_dig_x_192_168_1_35](images/dns/18_dig_x_192_168_1_35.png)

## 7. Erreur volontaire : le point final manquant

Le support demande de provoquer une erreur en retirant un point final, pour lire le message de BIND. J’ai retiré le point final de la ligne MX de /etc/bind/zones/db.polytech.local, qui devient @ IN MX 10 mail.polytech.local (sans point).

![19_zone_directe_point_final_retire](images/dns/19_zone_directe_point_final_retire.png)

Au named-checkzone suivant, BIND affiche : polytech.local/MX 'mail.polytech.local.polytech.local' has no address records (A or AAAA). Comme le nom ne se termine pas par un point, BIND le considère comme relatif et lui ajoute le nom de la zone : il cherche donc mail.polytech.local.polytech.local, qui n’existe pas et n’a pas d’adresse. Dans mon cas, c’est un avertissement : la zone est quand même chargée (loaded serial 2026101501, puis OK). L’exercice reste utile, car il montre l’effet du point final et l’intérêt de lire les messages de named-checkzone.

![20_checkzone_message_erreur](images/dns/20_checkzone_message_erreur.png)

J’ai ensuite remis le point final sur la ligne MX (@ IN MX 10 mail.polytech.local.), relancé named-checkzone, puis redémarré named. Un dig MX polytech.local donne de nouveau polytech.local. MX 10 mail.polytech.local., avec le drapeau aa et l’adresse 192.168.1.7 dans la section ADDITIONAL.

![21_redemarrage_et_dig_mx_apres_correction](images/dns/21_redemarrage_et_dig_mx_apres_correction.png)

## 8. Résultats et point de vérification

- Zone directe : les enregistrements A (www), CNAME (web) et MX sont renvoyés avec le drapeau aa, par mon serveur 192.168.1.35.

- Zone inverse : les PTR de 192.168.1.8 (www.polytech.local.) et de 192.168.1.35 (ns1.polytech.local.) sont renvoyés avec le drapeau aa.

- Nom externe : google.com est résolu sans le drapeau aa, via les forwarders. Le temps de réponse passe de 28 msec à 3 msec grâce au cache.

- Erreur volontaire : sans point final, BIND lit mail.polytech.local.polytech.local ; après la correction, la zone est servie normalement.

- Service : named est actif (running) à la fin du TP.

Sur ma machine Kali, named était désactivé au démarrage (disabled). En fin de TP, je l’ai activé avec sudo systemctl enable named, ce qui crée les liens systemd correspondants : il se lancera désormais tout seul à chaque démarrage de la machine virtuelle. Le statut disabled visible sur les captures 10 et 22 date d’avant cette commande.

![22_statut_final_named](images/dns/22_statut_final_named.png)

## 9. Difficultés rencontrées

### 9.1 Échec du démarrage initial de named

Au début du TP, named ne démarrait pas : l’échec a été suivi d’un refus systemd (start-limit-hit) lors de la deuxième tentative. Je n’ai pas relevé la cause exacte dans les journaux à ce moment-là. Une fois la configuration écrite et validée, j’ai remis l’état d’échec à zéro avec reset-failed, puis le redémarrage a fonctionné.

### 9.2 Faute de frappe sur forwarders

named-checkconf a signalé unknown option 'forwaders'. Ce message désigne directement le mot mal orthographié ; j’ai corrigé la ligne et la vérification s’est ensuite terminée sans message.

### 9.3 Autres différences avec le support

- Kali avec BIND 9.20.31 et nano 9.3 à la place d’Ubuntu avec BIND 9.18.39 et nano 7.2.

- Adresse du serveur 192.168.1.35 à la place de 192.168.1.9 : listen-on, l’enregistrement A de ns1 et le PTR de ns1 (35 au lieu de 9) sont adaptés.

- Les paquets BIND étaient déjà installés et le dossier /etc/bind/zones existait déjà.

- named désactivé par défaut, à démarrer puis à activer manuellement.

- /etc/resolv.conf généré par NetworkManager, avec une ligne search home déjà présente.

- google.com renvoie six adresses A au lieu d’une seule.

- Messages « network unreachable » vers des adresses IPv6 dans les journaux de named.

## Conclusion

Ce TP m’a permis de mettre en place un serveur DNS avec BIND9 et d’en comprendre le fonctionnement. J’ai configuré les options du serveur, déclaré une zone directe et une zone inverse, écrit les fichiers de zone et validé leur syntaxe avant de redémarrer le service. J’ai ensuite configuré mon poste comme client et vérifié avec dig que mon serveur fait autorité sur polytech.local (drapeau aa), qu’il relaie les noms externes à ses forwarders et qu’il les garde en cache, et qu’il résout les adresses en noms avec les enregistrements PTR. L’erreur volontaire m’a montré qu’un point final oublié transforme un nom complet en nom relatif, ce qui fausse la résolution. Les principales différences avec le support venaient de ma machine (Kali, BIND 9.20, adresse 192.168.1.35) ; je les ai documentées dans le rapport.
