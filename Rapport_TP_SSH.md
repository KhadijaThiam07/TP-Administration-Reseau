**Université Cheikh Anta Diop de Dakar École Supérieure Polytechnique Département Génie Informatique Année universitaire : 2026 – 2027 Services Réseaux Avances Rapport TP Mise en place du protocole SSH Étudiantes : Khadidiatou Samba Khadidjatou Thiam Professeur: Dr Keba Gueye** 

## **Environnement utilisé** 

- Serveur : machine virtuelle Ubuntu 22.04. @IP 192.168.1.13. 

- Client : ordinateur sous Windows. @IP 192.168.1.6 

- Les deux machines sont sur le même réseau et se voient entre elles. 

## **Étape 1 : Installation du serveur SSH** 

### **Installer et démarrer le serveur SSH sur la machine Linux.** 

Sur le serveur Ubuntu, nous avons installé le paquet _openssh-server_ avec les commandes _sudo apt update && sudo apt install openssh-server_ . Ensuite, nous l’avons activé au démarrage avec _sudo systemctl enable ssh_ et lancé avec _sudo systemctl start ssh_ . Nous avons vérifié qu’il fonctionne avec _systemctl status ssh_ : le service est bien actif (running). 



<!-- Start of picture text -->
vboxuser@Kaysha:-$ sudo systemctl status ssh<br>ssh.service - OpenBsD Secure Shell server<br>Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enal<br>Active: active(running) since Sun 2026-11-15 19:58:07 UTC; 16min ago<br>TriggeredBy: ssh.socket<br>Docs:man:sshd(8)<br>man:sshd_config(5)<br>Main PID: 1164 (sshd)<br>Tasks:1 (limit: 4598)<br>Memory:2.1M (peak: 2.5M)<br>CPU:595<br>CGroup: /system.slice/ssh.service<br>-1164 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"<br>Nov 15 19:58:07 Kaysha systemd[1]: Starting ssh.service - OpenBSD Secure Shell<br>Nov 15 19:58:07 Kaysha sshd[1164]: Server listening on 0.0.0.0 port 22.<br>Nov 15 19:58:07 Kaysha sshd[1164]: Server listening on :: port 22.<br>Nov 15 19:58:07 Kaysha systemd[1]: Started ssh.service OpenBSD Secure Shell s<br>Lines 1-17/17 (END)...skipping...<br><!-- End of picture text -->

### **Vérifier que le port 22 est ouvert.** 

SSH écoute sur le port 22. Nous avons vérifié avec _netstat -anp | grep -w 22_ apres avoir installe le paquet : on voit la ligne LISTEN, ce qui veut dire que le serveur attend les connexions. 



<!-- Start of picture text -->
buissa -4buitd2)<br>vboxuser@Kaysha:-$ netstat -anp I grep -w 22<br>(Not all processes could be identified, non-owned process info<br>will not be shown, you would have to be root to see it all.)<br>tcp 0 0 0.0.0.0:22 0.0.0.0:* LISTEN<br>tcp6 0 0_:::22 LISTEN<br>vboxuser@Kaysha:-$<br><!-- End of picture text -->

**Étape 2 : Connexion SSH depuis le client** 

### **Se connecter au serveur depuis Windows.** 

Avant de nous connecter, nous avons fait un ping du client vers le serveur avec la commande _ping_ et du serveur vers le client. Les deux répondent, donc le réseau fonctionne entre les deux machines. 



<!-- Start of picture text -->
C:\Users\lenovo>ping 192.168.1.13<br>Pinging 192.168.1.13 with 32 bytes of data: 192.168.1.6 ping statistics § ….<br>Reply from 192.168.1.13: bytes=32 time=10ms TTL=64<br>Reply from 192.168.1.13: bytes=32 time=3ms TTL=64<br>Replyfrom 192.168.1.13: bytes=32 time=3ms TTL=64<br>Reply from 192.168.1.13: bytes=32 time=4ms TTL=64<br>Ping statistics for 192.168.1.13:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 3ms, Maximum = 10ms, Average = 5ms nicababe@lilounica:-$<br><!-- End of picture text -->

Nous nous sommes ensuite connectées avec la commande _ssh_ _<u>nicababe@192.168.1.13</u>_ . La première fois, SSH demande de confirmer le 

serveur : nous avons répondu yes. Puis nous avons tapé le mot de passe. Quand le message de bienvenue d’Ubuntu s’affiche, nous sommes connectées au serveur. 

C:\Users\lenovo>ssh nicababe@192.168.1.13 The authenticity of host '192.168.1.13 (192.168.1.13)' can't be established EDD    0 This host key is known by, the following other names/addresses: C:\Users\lenovo/.ssh/known_hosts:1: 192.168.1.10 Are you sure you want to continue connecting (yes/no/[fingerprint])? yes Warning: Permanently added'192.168.1.13' (ED25519) to the list of known<sup>hosts.</sup> nicababe@192.168.1.13's password: Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-138-generic x86_64) Documentation: https://help.ubuntu.com * Management: https://landscape.canonical.com *Support: https://ubuntu.com/pro Expanded Security Maintenance for Applications is not enabled. 21 updates can be applied immediately. os. :t d   s sle Enable ESM Apps to receive additional future security updates. Sse o  :o o u: us Last login: Wed Nov 11 17:31:01 2026 from 127.0.0.1 nicababe@lilounica:~$ 

## **Étape 3 : Configuration des clés SSH** 

Une paire de clés est composée de deux fichiers. La clé privée reste secrète sur la machine du client. La clé publique est donnée au serveur. Au moment de la connexion, le serveur vérifie que le client possède la clé privée qui correspond, ce qui remplace le mot de passe. 

### **Vérifier la présence des clés sur le serveur.** 

Sur le serveur, dans le dossier _~/.ssh_ , la commande _ls_ affiche les fichiers _id_rsa_ (clé privée) et _id_rsa.pub_ (clé publique), ainsi que _authorized_keys_ et _known_hosts_ . Avec _cat id_rsa._ pub, nous avons affiché le contenu de la clé publique. 

hicababe@lilounica:~$; cd ~/.ssh nicababe@lilounica:~/.ssh$ls authorized_keys rsa id._rsa.pub known_hosts known_hosts.old hicababe@lilounica nicababe@lilounica:~/.ssh$ cat id_rsa.pub ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAĀABgQCr5MEkGpZ6a5S6TNmMetGbUDSlZLDCeby8R6DTMXzU bWcKzhsfwiPEjaKK1FfmEvgFNwCE56aP3eE8ĪFP1n+VGI16cJ6ks7VG6rUZPlEYEbEnuvAnp0WdJttIg ctT0uTC+2nkmtzSpUkD0WkP5Akz4XhacBk4gbUi/JjQAFT+dlLeo2HYD3XvFnciIVUngEUfrMCKESzwX z8djuBYKy/GI7tNM9Mo7RRxxgl53yQACZ+VāHLsL2PMKp6pe3AwWL1x5Gjn0PYoNTboyAI4vbREJNYbp BfcoDeiUbZB5SmNjNarHHA823fqPy/sLS72ChISM5B2L9YiAQBfBlx7LFrlq5oFQumi8/KpD6W1kpqK lf3Ewk0m6MKpwBXe5nYC+1eJVmFNANzQsnhV3j3ysNTT/ZUwhpZ1W1AgJWPsgDHtàrYn0PfdhFGgZUsu 0Ltk+W3yWmcgWS+Nphf+G0jkBLawrVGY3uAmRYK9kpUxdfPehGlafZbu7z6H4mLwI007VwE= nicabab e@lilounica nicababe@lilounica:~/.ssh$ 

### **Générer la paire de clés du client.** 

Sur Windows, nous avons créé notre paire de clés avec _ssh-keygen -t rsa_ . Nous avons ensuite affiché la clé publique avec _type C:\Users\lenovo\.ssh\id_rsa.pub._ 



<!-- Start of picture text -->
empty<br>assphrase ain<br>has saved in<br>key has been saved in<br>is<br>UqmENciLUDO7Rx2hahbShumaIdtpAUNFS9p1RNsc7o nicababe@lilo<br>omart imageis :<br>B<br>o<br><!-- End of picture text -->

C:\Users\lenovo>type C:\Users\lenovo\.ssh\id_rsa.pub ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDD6+BYFRo+a46CVtwK9Z/i7H1P C/+///A PY6gSwMBr7pKMhHfYy3ZpISeyg7NZUWtqHs9Wcan3miNWRjRpT9hcFbytKIswajZ Ghyo63c1/MZm6vYNDD/DEk7Syb5pJruYRJHbDIgDAqA8Gd09C2S7wT/D+BmlglW7 f51sJwngMtTKDfrJGxH8J00qNEmRl+GBcs1cYJerrMiYxyJShAwVkW31BktzNJHX ey8 yN14ELs2n7be/VsmVK5q9/HW8urPC7l7J+kZ2isr9P93cbnWfmJHzpV4DeePX7tg rSrc4RD6Cz6pySuzLpJc95RBx4cHWo4gu/p8ym1Vc89BQQnB2EJe/eqvShDabVuo 0/C/nHAg2hn8w4v//rJS6gAqNdFwRiinPLpBGaU= lenovo@KhadijaSamba C:\Users\lenovo>| 

### **Envoyer la clé publique au serveur.** 

Nous avons utilisé la commande _type C:\Users\lenovo\.ssh\id_rsa.pub | ssh nicababe@192.168.1.13 "cat >> ~/.ssh/authorized_keys"_ . Elle lit la clé publique et l’ajoute à la fin du fichier authorized_keys du serveur, qui est la liste des clés autorisées à se connecter. Le mot de passe est demandé une dernière fois pour cette opération. 

C:\Users\lenovo>type C:\Users\lenovo\.ssh\id_rsa.pub | ssh nicab abe@192.168.1.13"cat >>~/.ssh/authorized_keys" nicababe@192.168.1.13's password: 

**Tester la connexion sans mot de passe.** 

Nous avons relancé ssh nicababe@192.168.1.13. Cette fois, aucun mot de passe n’est demandé et nous arrivons directement sur le serveur. La configuration des clés fonctionne. 

C:\Users\lenovo>ssh nicababe@192.168.1.13 Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-138-generic x86_6 Ct7 

* Documentation: https://help.ubuntu.com * Management: https://landscape.canonical.com * Support: https://ubuntu.com/pro Expanded Security Maintenance for Applications is not enabled. 21 updates can be applied immediately. 18 of these updates are standard security updates. To see these additional updates run: apt list --upgradable Enable ESM Apps to receive additional future security updates. See https://ubuntu.com/esm or run: sudo pro status 

New release '24.04.5 LTS'available. Run'do-release-upgrade'to upgrade to it. Last login: Sun Nov 15 15:20:44 2026 from 192.168.1.6 nicababe@lilounica:~$ 

## **Étape 4 : Tunnel SSH en ligne de commande** 

Un tunnel SSH permet de faire passer un autre service (web, base de données…) à l’intérieur d’une connexion SSH. Les données sont ainsi chiffrées, et seul le port 22 de SSH est utilisé. Dans la commande -L port_local:adresse:port_distant, un port de Windows est relié au port du service sur le serveur. 

### **Tunnel vers le serveur web.** 

Sur Ubuntu, nous avons installé Apache avec sudo apt install apache2. Il démarre sur le port 80. Sur Windows, nous avons ouvert le tunnel avec ssh -L 1024:127.0.0.1:80 nicababe@192.168.1.13 et laissé cette fenêtre ouverte. Dans le navigateur de Windows, nous avons ouvert http://127.0.0.1:1024 : la page « Apache2 Default Page – It works! » s’affiche. Elle vient bien du serveur Ubuntu : le port 1024 de Windows est relié au port 80 du serveur à travers SSH. 

C:\Users\lenovo>ssh -L 1024:127.0.0.1:80 nicababe@192.168.1.13 Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-138-generic x86_6 4) 

* Documentation: https://help.ubuntu.com ★ Management: https://landscape.canonical.com ★ Support: https://ubuntu.com/pro Expanded Security Maintenance for Applications is not enabled. 21 updates can be applied immediately. 18 of these updates are standard security_updates. To see these additional updates run: apt list --upgradable Enable ESM Apps to receive additional future security updates. See https://ubuntu.com/esmor run: sudo pro status New release'24.04.5 LTS'available. Ru n dt. Last login: Sun Nov 15 15:45:46 2026 from 192.168.1.6 nicababe@lilounica:~$ 

# Apache2 Default Page 

Ubuntu It works! 

This is the default welcome page used to test the correct operation of the Apache2 server after Imns t       t    n  n  snteu Apache packaging is derived. If you can read this page, it means that the Apache HTTP server installed at this site is working properly. You should replace this file (located at /var/www/html/index.html) before continuing to operate your HTTP server. If you are a normal user of this web site and don't know what this page is about, this probably means that the site is currently unavailable due to maintenance. If the problem persists, please contact the site's administrator. 

Configuration Overview 

**Tunnel vers la base de données.** 

Sur Ubuntu, nous avons installé MariaDB avec sudo apt install mariadb-server. Nous l’avons ouvert avec sudo mysql, puis nous avons créé une base et un utilisateur : 

- CREATE DATABASE tp_ssh; 

- CREATE USER 'Khadija'@'localhost' IDENTIFIED BY '********'; 

- GRANT ALL PRIVILEGES ON tp_ssh.* TO 'Khadija'@'localhost'; 

- FLUSH PRIVILEGES; 

MariaDB [(none)]> CREATE DATABASE tP_ssh; Query oK, 1 row" affected (0.002 sec) 

MariaDB [(none)]> CREATE USER'Khadija'@'localhost' IDENTIFIED BY Query oK,0 rows affected (0.032 sec) MariaDB [(none)]> GRANT ALL PRIVILEGESONtp_ssh.* TO'Khadija'@'localhost'; Query oK, 0 rows affected (0.013 sec) MariaDB [(none)]> FLUSH PRIVILEGES; Query oK, 0 rows affected (0.006 sec) MariaDB [(none)]> exit; Bye nicababe@lilounica:~/.ssh$ 

Sur Windows, nous avons ouvert un deuxième tunnel avec ssh -L 3307:127.0.0.1:3306 nicababe@192.168.1.13. Le port local 3307 a été choisi pour ne pas utiliser le 3306, où le MySQL de Windows peut déjà tourner. Dans une nouvelle fenêtre, nous nous sommes connectées avec "C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -h 127.0.0.1 -P 3307 -u Khadija -p. La ligne Server version indique MariaDB sur Ubuntu 22.04 : nous parlons bien à la base du serveur, à travers le tunnel. 

C:\Users\lenovo>"C:\Program Files\MySQL\MySQL Server 8.0\bin\mys Enter password: ******* Welcome to the MySQL monitor. Commands end with ; or\g. Yom n oon n n Server version: 5.5.5-10.6.23-MariaDB-0ubuntu0.22.04.1 Ubuntu 22 70 Copyright (c) 2000, 2026, Oracle and/or its affiliates. Oracle is a registered trademark of Oracle Corporation and/or it affiliates. Other names may be trademarks of their respectiveS owners. Ty    r,, r  ,, , n put statement. mysql> | 

Nous avons ensuite tapé SHOW DATABASES; : la base tp_ssh apparaît dans la liste. 

mysql> SHOW DATABASES;+ Database information_schema tp_ssh + 2 rows in set (0.05 sec) mysql> 

Pour finir, nous avons créé une petite table et vérifié son contenu : USE tp_ssh;, CREATE TABLE etudiants (id INT, nom VARCHAR(50));, INSERT INTO etudiants VALUES (1, 'Khadija'); puis SELECT * FROM etudiants;. La ligne ajoutée est bien enregistrée dans la base du serveur. 

mysql> USE tp_ssh; Database changed mysql> CREATETABLE etudiants (id INT, nom VARCHAR(50)); Query OK, 0 rows affected (0.11 sec) mysql> INSERT INTO etudiants VALUES (1, 'Khadija'); Query OK, 1 row affected (0.03 sec) mysql> SELECT * FROM etudiants; id nom 1 | Khadija I + 1 row in set (0.01 sec) mysql> 

## **Conclusion** 

Ce TP nous a permis de mettre en place SSH de bout en bout : installation du serveur, connexion depuis un client, authentification par clés sans mot de passe, et utilisation de tunnels pour faire passer un site web et une base de données dans une connexion chiffrée. 

