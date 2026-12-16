# TP RDP : prise de contrôle à distance d'un poste Windows

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés |
| **Année** | 2026-2027 |
| **Professeur** | Dr. Kéba GUEYE |
| **Étudiante** | Khady Diaw |

> Les captures d'écran se trouvent dans ce dépôt, numérotées dans l'ordre des étapes du TP.

## Sommaire

1. [Présentation](#présentation)
2. [Définitions](#définitions)
3. [Matériel et réseau utilisés](#matériel-et-réseau-utilisés)
4. [Partie 1 : préparer Windows comme serveur RDP](#partie-1--préparer-windows-comme-serveur-rdp)
5. [Partie 2 : se connecter avec un client Microsoft](#partie-2--se-connecter-avec-un-client-microsoft)
6. [Partie 3 : se connecter depuis Linux avec Remmina](#partie-3--se-connecter-depuis-linux-avec-remmina)
7. [Partie 4 : le serveur RDP intégré à VirtualBox](#partie-4--le-serveur-rdp-intégré-à-virtualbox)
8. [Pour aller plus loin : xrdp à travers un tunnel SSH](#pour-aller-plus-loin--xrdp-à-travers-un-tunnel-ssh)
9. [Points importants](#points-importants)
10. [Bilan](#bilan)

---

## Présentation

Le **Remote Desktop Protocol** (RDP) a été créé par Microsoft pour travailler sur un ordinateur sans être assis devant. Là où SSH se limite à une ligne de commande, RDP transmet **l'interface graphique entière** : l'écran distant s'affiche chez le client, et la souris et le clavier du client pilotent la machine distante. Le serveur écoute sur le **port TCP/UDP 3389**.

Dans ce TP, mon ordinateur Windows joue le rôle de **serveur**. Je l'ai préparé, puis j'y ai accédé avec plusieurs clients : l'application Microsoft sur téléphone, Remmina sous Linux et l'outil `mstsc` de Windows. J'ai terminé avec le serveur RDP de VirtualBox, qui donne accès à l'écran d'une machine virtuelle.

## Définitions

| Terme | Définition |
|---|---|
| **Serveur / client** | Le serveur est la machine contrôlée, qui partage son bureau. Le client est l'appareil depuis lequel on la contrôle |
| **Session** | L'ouverture de compte d'un utilisateur sur Windows : son bureau, ses fenêtres et ses programmes en cours |
| **Port** | Numéro qui identifie un service sur une machine. RDP utilise le 3389, SSH le 22 |
| **Pare-feu** | Programme qui filtre les connexions réseau. Une **règle de trafic entrant** autorise un type de connexion venant de l'extérieur |
| **Profil réseau** | Niveau de confiance que Windows accorde au réseau : **privé** (maison, réseau de confiance) ou **public** (réseau plus exposé, règles plus strictes) |
| **mstsc** | *Microsoft Terminal Services Client*, le client RDP intégré à Windows (« Connexion Bureau à distance ») |
| **Remmina / FreeRDP** | Remmina est un client de bureau à distance pour Linux ; FreeRDP est l'implémentation libre du protocole RDP qu'il utilise |
| **VRDE** | *VirtualBox Remote Desktop Extension*, le serveur RDP intégré à VirtualBox |
| **Certificat auto-signé** | Certificat créé par le serveur lui-même au lieu d'une autorité reconnue : la connexion est chiffrée, mais le client ne peut pas vérifier l'identité du serveur, d'où l'avertissement |
| **xrdp** | Serveur RDP pour Linux |
| **Tunnel SSH** | Redirection d'un port à travers une connexion SSH : le trafic d'un autre service voyage à l'intérieur de SSH, donc chiffré |

## Matériel et réseau utilisés

| Élément | Description | Compte | IP |
|---|---|---|---|
| Serveur RDP | PC LENOVO L14, Windows 11 Professionnel, nom `DESKTOP-UPNI11M` | compte Microsoft et `tprdp` | 192.168.1.9 |
| Client Linux | VM Ubuntu 24.04 dans VirtualBox | `khadyja` | 192.168.1.19 |
| VM affichée en partie 4 | VM Debian 13 dans VirtualBox | `khady` | — |
| Client mobile | Téléphone avec l'application **Windows App** | — | même Wi-Fi |

Le réseau est celui de la box Wi-Fi (192.168.1.0/24). Les VM utilisent le mode **Accès par pont** : chacune obtient sa propre adresse sur le réseau de la box, et les autres appareils peuvent donc les joindre directement.

---

## Partie 1 : préparer Windows comme serveur RDP

### Édition de Windows

Toutes les éditions de Windows ne peuvent pas **accepter** une connexion RDP : il faut Professionnel, Entreprise ou Éducation. L'édition Famille sait seulement se connecter à un autre poste. Dans **Paramètres → Système → Informations système**, mon PC indique **Windows 11 Professionnel**. Il peut donc servir de serveur.

### Activation du Bureau à distance

J'ai ouvert **Paramètres → Système → Bureau à distance** et j'ai basculé l'interrupteur sur **Activé**. Windows lance alors le service qui attend les clients sur le port 3389. La page rappelle aussi le nom du PC : **DESKTOP-UPNI11M**.

Pour connaître l'adresse à donner aux clients, j'ai lancé `ipconfig` dans l'invite de commandes. L'adresse utile est celle de la carte **Wi-Fi** : **192.168.1.9**. L'adresse 192.168.56.1 appartient à la carte réseau virtuelle de VirtualBox (réseau Host-Only), qui n'intervient pas ici.

### Comptes autorisés

Sans réglage particulier, Windows réserve RDP aux **administrateurs**. La fenêtre **Utilisateurs du Bureau à distance** le confirme : mon compte Microsoft, qui est administrateur, « a déjà un accès ». Le bouton **Ajouter** ouvre la recherche de comptes à autoriser.

Pour tester avec un compte **standard**, j'ai créé l'utilisateur `tprdp` et je l'ai autorisé, dans une invite de commandes lancée **en tant qu'administrateur** :

```cmd
net user tprdp <mot_de_passe> /add
net localgroup "Utilisateurs du Bureau à distance" tprdp /add
net localgroup "Utilisateurs du Bureau à distance"
```

- `net user ... /add` crée le compte local `tprdp` avec son mot de passe.
- `net localgroup ... /add` place ce compte dans le groupe **Utilisateurs du Bureau à distance**. C'est ce groupe qui donne le droit d'ouvrir une session à distance quand on n'est pas administrateur.
- La dernière commande liste les membres du groupe : `tprdp` y apparaît bien.

### Pare-feu

Le pare-feu de Windows rejette toute connexion **entrante** qui n'est pas explicitement autorisée. J'ai donc contrôlé trois choses :

1. La console **Pare-feu Windows Defender avec fonctions avancées de sécurité** (`wf.msc`) montre que le pare-feu est actif, et que c'est le **profil public** qui s'applique à mon Wi-Fi.

2. Dans **Règles de trafic entrant**, les règles **Bureau à distance - Mode utilisateur (TCP entrant)** et **(UDP entrant)** portent la coche verte : elles sont actives. TCP transporte la session ; UDP sert à rendre l'affichage plus fluide.

3. Comme le profil actif est **public**, j'ai vérifié dans **Autoriser une application via le pare-feu** que **Bureau à distance** est coché pour les colonnes **Privé** et **Public**.

---

## Partie 2 : se connecter avec un client Microsoft

### Les réglages du client mstsc

Le client RDP intégré à Windows se lance avec **Windows + R**, puis `mstsc`. Le bouton **Afficher les options** fait apparaître cinq onglets :

| Onglet | Ce qu'on y règle |
|---|---|
| **Général** | L'adresse du serveur (ici 192.168.1.9), le nom d'utilisateur, l'enregistrement de la connexion dans un fichier `.rdp` |
| **Affichage** | La taille de la fenêtre distante (jusqu'au plein écran) et le nombre de couleurs (jusqu'à 32 bits) |
| **Ressources locales** | Ce que le client partage avec le serveur : son, raccourcis clavier, imprimantes, **presse-papiers**, lecteurs (pratique pour échanger des fichiers) |
| **Expérience** | La qualité de connexion : en mode automatique, les effets visuels (fond d'écran, animations) sont coupés si le débit baisse |
| **Avancé** | L'authentification du serveur : le client prévient s'il ne peut pas vérifier l'identité de la machine |

### Connexion depuis un appareil séparé

Un PC Windows ne peut pas ouvrir une session RDP **vers lui-même**. N'ayant pas de second ordinateur Windows, j'ai utilisé le client officiel de Microsoft sur téléphone, **Windows App**, connecté au même Wi-Fi. J'y ai ajouté le PC `192.168.1.9` avec le compte `tprdp`.

Au moment de la connexion, Windows a prévenu qu'**une autre personne utilisait déjà l'ordinateur**. Windows 11 Professionnel ne gère qu'**une session interactive à la fois** : ouvrir la session de `tprdp` met la session locale en pause (elle est déconnectée mais pas fermée, et ses programmes continuent de tourner). J'ai accepté, et le bureau de `tprdp` est apparu sur le téléphone.

Pour prouver que je pilotais bien le PC, j'ai ouvert une invite de commandes à distance : elle affiche `C:\Users\tprdp>`, et `ipconfig` donne l'adresse 192.168.1.9.

---

## Partie 3 : se connecter depuis Linux avec Remmina

### Installation

Sur la VM Ubuntu :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

**Remmina** est un client de bureau à distance multi-protocole (RDP, VNC, SSH…). Le paquet `remmina-plugin-rdp` lui apporte RDP, en s'appuyant sur la bibliothèque libre **FreeRDP**.

### Profil de connexion

J'ai créé un profil nommé **Windows TP RDP** : protocole **RDP - Remote Desktop Protocol**, serveur **192.168.1.9**, utilisateur **tprdp** et son mot de passe. Une fois enregistré, il apparaît dans la liste principale de Remmina et se relance d'un double-clic.

### Test

Remmina a bien joint le serveur : la fenêtre affiche l'écran d'ouverture de session de `tprdp`, envoyé par Windows, avec le même message sur la session déjà ouverte.

Je me suis arrêtée à cet écran, pour une raison propre à mon installation : le client Remmina tourne dans une VM, **à l'intérieur** de ma session Windows. Ouvrir la session de `tprdp` aurait déconnecté la session qui fait tourner la VM, donc Remmina lui-même. La connexion complète a été validée en partie 2 depuis le téléphone, qui est un appareil indépendant.

---

## Partie 4 : le serveur RDP intégré à VirtualBox

VirtualBox possède son propre serveur RDP, appelé **VRDE** (*VirtualBox Remote Desktop Extension*). Il transmet l'écran d'une VM sans rien installer dans la VM : c'est le logiciel VirtualBox, sur la machine physique, qui envoie l'image.

### Paramétrage de la VM Debian

VM arrêtée, dans **Configuration → Affichage → Bureau à distance** :

| Paramètre | Valeur choisie | Explication |
|---|---|---|
| Activer le serveur | coché | VirtualBox diffuse l'écran de la VM en RDP |
| Port du serveur | **3380** | 3389 est déjà pris par le Bureau à distance de Windows |
| Méthode de sécurité | TLS | Le flux est chiffré |
| Méthode d'authentification | Aucune | Pas de mot de passe : acceptable en TP, à proscrire en production |
| Connexions multiples | décoché | Un seul client à la fois |

### Le serveur est-il à l'écoute ?

Le serveur VRDE vit dans le processus VirtualBox, sur **Windows**, et n'existe que lorsque la VM est **démarrée**. Avec la VM Debian allumée, j'ai vérifié dans l'invite de commandes Windows :

```cmd
netstat -an | findstr 3380
```

`netstat -an` liste les ports ouverts, et `findstr` (l'équivalent de `grep` sous Windows) garde les lignes contenant 3380. Le résultat `0.0.0.0:3380 LISTENING` montre que le port attend des clients.

### Connexion

Dans `mstsc`, j'ai saisi **192.168.1.9:3380** : l'adresse de la **machine physique**, suivie du port de la VM. Windows a affiché un avertissement de certificat, car le certificat est au nom de « Debian » et n'est signé par aucune autorité reconnue. C'est attendu : VirtualBox génère lui-même ce certificat. Après acceptation, la console de la VM Debian s'est affichée et je m'y suis connectée avec le compte `khady`.

---

## Pour aller plus loin : xrdp à travers un tunnel SSH

J'ai aussi essayé la situation inverse : un **serveur RDP sous Linux**. Ubuntu n'en fournit pas par défaut, j'ai donc installé **xrdp** :

```bash
sudo apt install xrdp
sudo systemctl status xrdp
```

Le service est **active (running)** et écoute sur le port 3389.

Plutôt que d'exposer ce port, j'ai fait passer RDP dans un **tunnel SSH**, comme dans le TP SSH. Depuis Windows :

```powershell
ssh -L 13389:127.0.0.1:3389 khadyja@192.168.1.19
```

Tout ce qui arrive sur le port **13389** de Windows traverse la connexion SSH chiffrée et ressort sur le port **3389** d'Ubuntu. J'ai choisi 13389 pour ne pas entrer en conflit avec le 3389 de Windows.

Il suffit ensuite de donner **127.0.0.1:13389** à `mstsc`. L'écran de connexion de xrdp apparaît et accepte le compte Ubuntu. Il faut seulement fermer la session graphique ouverte sur la VM au préalable, car un même utilisateur ne peut pas avoir deux sessions graphiques en parallèle.

---

## Points importants

- **Une seule session à la fois** sur Windows 11 Professionnel : une connexion RDP déconnecte l'utilisateur présent devant l'écran. C'est pour cela que le client doit être un appareil séparé du serveur.
- **Le serveur RDP de VirtualBox dépend de la VM** : il n'écoute que lorsque la VM est démarrée, et on s'y connecte avec l'adresse de la machine physique.
- **Les avertissements de certificat** de VirtualBox et de xrdp sont normaux : ces serveurs utilisent des certificats auto-signés.

## Bilan

Ce TP m'a appris à transformer un poste Windows en serveur RDP : vérifier l'édition, activer le service, gérer les comptes autorisés par le groupe **Utilisateurs du Bureau à distance**, et contrôler le pare-feu. J'ai ensuite manipulé trois clients différents (Windows App, Remmina, mstsc) et découvert les options qui jouent sur l'affichage, le partage de ressources et les performances.

La partie VirtualBox m'a montré qu'un serveur RDP peut aussi être fourni par un hyperviseur, indépendamment du système de la VM. Enfin, l'essai avec xrdp m'a permis de réutiliser le tunnel SSH : n'importe quel service, même graphique, peut être protégé de cette manière.
