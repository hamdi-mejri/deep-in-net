

# Projet Réseaux - TP Packet Tracer

Ce dossier contient une série d’exercices réalisés dans le cadre de notre apprentissage des fondamentaux réseaux avec Cisco Packet Tracer. Chaque exercice est documenté avec les connaissances acquises, les étapes de réalisation, et une description claire de l’architecture mise en place.

---

## 🧪 Exercice 1 — Comprendre le câblage réseau

### 📘 Connaissances acquises

#### 🔌 Qu'est-ce que le câble RJ-45 ?

Le câble RJ-45 (Registered Jack 45) est le connecteur standard utilisé pour les câbles réseau Ethernet (catégories 5e, 6, etc.). Il permet la transmission de données entre des équipements réseau tels que des ordinateurs, des routeurs, des switches, etc.  
- Il comporte **8 broches** (4 paires torsadées).  
- Il se branche généralement dans un port Ethernet (prise réseau).

#### 🧵 Différence entre un câble RJ-45 **droit** (straight-through) et un câble **croisé** (crossover)

| Type de câble        | Utilisation principale                            | Description technique                                 |
|----------------------|---------------------------------------------------|--------------------------------------------------------|
| **Droit (Straight)** | PC ↔ Switch / Routeur ↔ Switch                   | Les fils de chaque extrémité sont connectés de façon identique. |
| **Croisé (Crossover)** | PC ↔ PC / Switch ↔ Switch                        | Les paires d’émission et de réception sont inversées sur une des extrémités. |

🔎 Aujourd’hui, la plupart des équipements sont dotés de ports **auto-MDI/MDI-X**, ce qui permet d’utiliser un câble droit même pour des connexions autrefois réservées aux câbles croisés.

---

### 🛠️ Étapes réalisées

1. Création d’un petit réseau simple entre deux PC.
2. Utilisation d’un câble **RJ-45 croisé** pour relier directement deux PC.
3. Utilisation d’un câble **RJ-45 droit** pour relier un PC à un switch.
4. Observation du **signal de connexion** et des **LEDs d’activité**.
5. Vérification de la connectivité à l’aide de la commande `ping`.

---

### 📐 Architecture mise en place

- **Dispositifs utilisés** :
  - 2 ordinateurs (PC-PT)
  - 1 switch (optionnel pour tests complémentaires)
- **Câbles** :
  - RJ-45 droit : PC ↔ Switch
  - RJ-45 croisé : PC ↔ PC
- **Aucune configuration IP nécessaire** pour ce test matériel.

---

### ✅ Résultat attendu

- Le **câble droit** fonctionne entre un PC et un switch.
- Le **câble croisé** permet la communication directe entre deux PC.
- La connectivité réseau est visible via les **LEDs** et confirmée par un `ping` si IPs sont attribuées.

---



![image](./screenshots/Ex1.png)
---

## 🧪 Exercice 2 — Comprendre les équipements réseau : switch vs hub

### 📘 Connaissances acquises

#### 🧠 Fonction d’un **switch** et d’un **hub**

- **Switch** :
  - C’est un équipement réseau intelligent qui permet de connecter plusieurs appareils (PC, imprimantes, etc.) dans un réseau local.
  - Il **apprend** quelles adresses MAC sont connectées à quels ports.
  - Il **redirige les données uniquement vers le port concerné**, ce qui réduit le trafic inutile.

- **Hub** :
  - C’est un équipement plus ancien et plus simple.
  - Il **diffuse chaque paquet à tous les ports** (broadcast), peu importe le destinataire.
  - Cela génère **beaucoup de collisions** et du trafic inutile.

---

#### 🔍 Différences entre un switch et un hub

| Critère                | Switch                             | Hub                              |
|------------------------|-------------------------------------|-----------------------------------|
| Fonctionnement         | Intelligent (redirige selon l’adresse MAC) | Bête (diffuse partout)           |
| Performance            | Élevée                              | Faible (risque de collision)      |
| Sécurité               | Meilleure (données envoyées uniquement au destinataire) | Faible (tout le monde reçoit)   |
| Utilisation moderne    | Oui (standard actuel)               | Non (obsolète, usage éducatif)    |

---

#### 📚 Couche du modèle OSI utilisée

| Équipement | Couche OSI              |
|------------|-------------------------|
| **Switch** | Couche 2 – Liaison de données (Data Link) |
| **Hub**    | Couche 1 – Physique     |

- Le **hub** transmet simplement le signal électrique sans traitement.
- Le **switch** lit l’adresse MAC et agit au niveau des trames, d’où son fonctionnement à la couche 2.

---

### 🛠️ Étapes réalisées

1. Ajout d’un **hub** et d’un **switch** dans Cisco Packet Tracer.
2. Connexion de plusieurs PC aux deux dispositifs pour observer les différences.
3. Envoi de pings entre les machines :
   - Avec le **hub**, toutes les machines reçoivent les données → bruit réseau.
   - Avec le **switch**, seul le destinataire reçoit les données.
4. Observation du trafic réseau avec les **bulles animées** dans Packet Tracer (simulation mode).

---

### 📐 Architecture testée

- **Dispositifs utilisés** :
  - 1 hub  (exercice 2A)
  - 1 switch (exercice 2B)
  - 3 PC
- **Type de câblage** : câble RJ-45 droit
- **Aucune configuration IP complexe**, les IP sont fixées manuellement pour les tests (ex : 192.168.1.10, .11, .12)

---

### ✅ Résultat attendu

- Le **switch** dirige les données uniquement au bon destinataire.
- Le **hub** diffuse les données à toutes les machines.
- Visualisation claire de la **différence de comportement et de performance**.

---

![image](./screenshots/Ex2.png)---

## 🧪 Exercice 3 — Comprendre les services et protocoles réseau

### 📘 Connaissances acquises

#### 🖥️ Qu’est-ce qu’un **serveur** ?

Un **serveur** est un ordinateur ou dispositif spécialisé qui fournit des **services** à d’autres machines (les **clients**) sur un réseau.  
Exemples de services : attribution d’adresses IP (DHCP), résolution de noms (DNS), hébergement web (HTTP/HTTPS), transfert de fichiers (FTP), etc.

---

#### 📡 **DHCP** (Dynamic Host Configuration Protocol)

- Permet d’**attribuer automatiquement** une adresse IP à chaque appareil du réseau.
- Le **serveur DHCP** gère un **pool d’adresses** et fournit aussi le masque de sous-réseau, la passerelle, et le DNS.
- Gagne du temps et **évite les conflits d’adresses** manuelles.

---

#### 🌐 **DNS** (Domain Name System)

- Sert à **traduire un nom de domaine** (ex. `google.com`) en adresse IP (ex. `142.250.184.206`).
- Fonctionne comme un **annuaire du web**.
- Facilite la navigation humaine en remplaçant les IP par des noms.

---

#### 🌍 **HTTP** (HyperText Transfer Protocol)

- Protocole utilisé pour **transférer des pages web** non sécurisées.
- Fonctionne sur le **port 80**.
- Les échanges de données ne sont **pas chiffrés**.

---

#### 🔒 **HTTPS** (HTTP Secure)

- Version sécurisée de HTTP, avec **chiffrement SSL/TLS**.
- Utilisé pour protéger les données sensibles (mots de passe, paiements...).
- Fonctionne sur le **port 443**.
- 🔐 **Différence** avec HTTP : les données échangées sont **chiffrées**, donc illisibles pour un attaquant.

---

#### 📁 **FTP** (File Transfer Protocol)

- Utilisé pour **transférer des fichiers** entre un client et un serveur.
- Fonctionne en deux canaux :
  - **Port 21** : commande (contrôle)
  - **Port 20** : données (en mode actif)
- Nécessite une **authentification** (nom d’utilisateur et mot de passe)

---

#### 🧵 **TCP vs UDP**

| Protocole | Type de communication     | Fiable ? | Ordre garanti ? | Exemple d’usage              |
|-----------|----------------------------|----------|------------------|-------------------------------|
| **TCP**   | Orienté connexion           | ✅ Oui   | ✅ Oui           | Web (HTTPS), FTP, Email       |
| **UDP**   | Sans connexion (rapide)     | ❌ Non   | ❌ Non           | Vidéo en streaming, DNS       |

- **TCP** assure la **fiabilité** de la transmission (retransmission en cas de perte).
- **UDP** est plus **rapide**, mais moins fiable.

---

#### 🧱 Couches du modèle OSI pour TCP & UDP

- TCP et UDP fonctionnent à la **couche 4 (transport)** du modèle OSI.

---

#### 🎯 Qu’est-ce qu’un **port réseau** ?

- Un **port** est un **point logique** d’entrée/sortie pour les communications réseau sur un appareil.
- Il permet à plusieurs services de fonctionner en parallèle sur une même IP.

---

#### 📌 Ports et couches OSI associées

| Protocole | Port      | OSI Layer     |
|-----------|-----------|---------------|
| DHCP      | 67 (serveur), 68 (client) | Couche 7 (application) + 4 (transport UDP) |
| DNS       | 53        | Couche 7 + 4 (UDP/TCP)         |
| HTTP      | 80        | Couche 7 + 4 (TCP)             |
| HTTPS     | 443       | Couche 7 + 4 (TCP)             |
| FTP       | 21 (commande), 20 (données) | Couche 7 + 4 (TCP)     |

---

#### 🗂️ Types d’enregistrements DNS

| Type d’enregistrement | Fonction                                         |
|------------------------|--------------------------------------------------|
| **A**                  | Associe un nom de domaine à une adresse IPv4     |
| **AAAA**               | Associe un nom de domaine à une adresse IPv6     |
| **CNAME**              | Crée un **alias** pour un autre nom de domaine   |
| **MX**                 | Sert à rediriger le courrier électronique        |
| **NS**                 | Indique le serveur DNS faisant autorité          |

---

### 🛠️ Étapes réalisées

1. Ajout et configuration de plusieurs **serveurs** dans Packet Tracer :
   - DHCP : attribution automatique des IP aux PC
   - DNS : enregistrement A et CNAME pour des noms personnalisés
   - FTP : transfert de fichiers avec un utilisateur et droits (RWDNL)
   - HTTP/HTTPS : affichage d’une page web sécurisée (avec "Bonjour")
2. Configuration manuelle et automatique des IP (via DHCP)
3. Test des protocoles via navigateur, invite de commande (`ping`, `ftp`, `nslookup`)
4. Analyse des **couches OSI** impliquées dans chaque service

---

### 📐 Architecture mise en place

- **Dispositifs** :
  - 1 serveur DHCP
  - 1 serveur DNS
  - 1 serveur FTP
  - 1 serveur HTTP/HTTPS
  - Plusieurs PC clients
- **Adresses IP** :  
  - DHCP attribue de `192.168.1.10` à `192.168.1.60`
  - Serveurs configurés avec des IP **statiques** (ex : 192.168.1.99, .100, .101...)
- **Câblage** : RJ-45 droit entre les hôtes et le switch

---

### ✅ Résultat attendu

- Les clients obtiennent automatiquement leur IP (DHCP fonctionne)
- Les noms personnalisés sont résolus (DNS fonctionne)
- Le serveur HTTPS affiche la page sécurisée "Bonjour"
- Les transferts FTP sont fonctionnels avec droits utilisateur
- Tous les services fonctionnent sur leurs ports standards
- Les communications sont bien réparties sur les bonnes **couches OSI**

---


![image](./screenshots/Ex3.png)
# 🧪  Exercice 4  :Configuration d'un Routeur avec Packet Tracer



## 🎯 Objectif de l'exercice
Connecter deux PC situés sur des sous-réseaux différents via un routeur et configurer la communication entre eux.

## 📊 Topologie réseau

```
PC0 (192.168.1.2/30) ────── Fa0/0 [ROUTEUR] Fa0/1 ────── PC1 (192.168.2.2/30)
       │                                                        │
   Sous-réseau                                             Sous-réseau
  192.168.1.0/30                                          192.168.2.0/30
```

### 🔧 Équipements
- **PC0** : 192.168.1.2/30 (sous-réseau 192.168.1.0/30)
- **PC1** : 192.168.2.2/30 (sous-réseau 192.168.2.0/30)
- **Routeur** : Interfaces Fa0/0 et Fa0/1

## ⚙️ Configuration étape par étape

### 1️⃣ Création de la topologie
1. Ouvrir **Packet Tracer**
2. Ajouter **2 PC** et **1 routeur** (série 2811 ou similaire)
3. Connecter **PC0** à l'interface **Fa0/0** du routeur avec un câble droit
4. Connecter **PC1** à l'interface **Fa0/1** du routeur avec un câble droit

### 2️⃣ Configuration des PC

#### 🖥️ PC0 :
| Paramètre | Valeur |
|-----------|--------|
| **Adresse IP** | `192.168.1.2` |
| **Masque de sous-réseau** | `255.255.255.252` (/30) |
| **Passerelle par défaut** | `192.168.1.1` |

#### 🖥️ PC1 :
| Paramètre | Valeur |
|-----------|--------|
| **Adresse IP** | `192.168.2.2` |
| **Masque de sous-réseau** | `255.255.255.252` (/30) |
| **Passerelle par défaut** | `192.168.2.1` |

### 3️⃣ Configuration du routeur

#### 🔐 Accès au routeur :
```cisco
Router> enable
Router# configure terminal
```

#### 🔌 Configuration de l'interface Fa0/0 :
```cisco
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

#### 🔌 Configuration de l'interface Fa0/1 :
```cisco
Router(config)# interface FastEthernet0/1
Router(config-if)# ip address 192.168.2.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

#### 💾 Sauvegarde de la configuration :
```cisco
Router(config)# exit
Router# copy running-config startup-config
```

### 4️⃣ Vérification de la configuration

#### ✅ Vérifier les interfaces :
```cisco
Router# show ip interface brief
```

#### 🗺️ Vérifier la table de routage :
```cisco
Router# show ip route
```

#### 🔍 Tester la connectivité :
- Depuis **PC0** : `ping 192.168.2.2`
- Depuis **PC1** : `ping 192.168.1.2`

---

## 📚 Concepts théoriques

### 🤖 Qu'est-ce qu'un routeur et quel est son rôle ?

Un **routeur** est un équipement réseau qui fonctionne au niveau 3 (couche réseau) du modèle OSI. Son rôle principal est de :

- 🗺️ **Router les paquets** entre différents réseaux en analysant les adresses IP de destination
- 🔗 **Interconnecter des réseaux** ayant des adresses IP différentes
- 🧠 **Prendre des décisions de routage** basées sur sa table de routage
- 📦 **Fragmenter et reassembler** les paquets si nécessaire
- 🛡️ **Filtrer le trafic** selon les règles de sécurité configurées

### ⚡ Différences entre commutateur (switch) et routeur

| 📊 Caractéristique | 🔄 Commutateur (Switch) | 🌐 Routeur (Router) |
|---------------------|-------------------------|-------------------|
| **🏗️ Couche OSI** | Couche 2 (Liaison de données) | Couche 3 (Réseau) |
| **🏷️ Adressage** | Adresses MAC | Adresses IP |
| **🌍 Domaine** | Domaine de diffusion unique | Sépare les domaines de diffusion |
| **⚙️ Fonction** | Commutation de trames | Routage de paquets |
| **📍 Portée** | Réseau local (LAN) | Interconnexion de réseaux |
| **📋 Table** | Table d'adresses MAC | Table de routage |

### 🏗️ Couche OSI du routeur

Le routeur opère principalement à la **couche 3 (Réseau)** du modèle OSI car :

- 🔍 Il analyse les **adresses IP** des paquets
- 🎯 Il prend des **décisions de routage** basées sur les adresses réseau
- 📊 Il maintient une **table de routage** avec les informations sur les réseaux accessibles
- ✏️ Il peut modifier l'**en-tête IP** (TTL, fragmentation, etc.)

> **💡 Note :** Le routeur interagit aussi avec :
> - **Couche 1 (Physique)** : Transmission des signaux électriques
> - **Couche 2 (Liaison)** : Gestion des trames Ethernet sur chaque interface

---

## 🔍 Analyse des sous-réseaux

### 🌐 Sous-réseau 192.168.1.0/30 :
| Élément | Valeur |
|---------|--------|
| **🏠 Adresse réseau** | `192.168.1.0` |
| **🎭 Masque** | `255.255.255.252` |
| **✅ Adresses utilisables** | `192.168.1.1` et `192.168.1.2` |
| **📢 Adresse de diffusion** | `192.168.1.3` |

### 🌐 Sous-réseau 192.168.2.0/30 :
| Élément | Valeur |
|---------|--------|
| **🏠 Adresse réseau** | `192.168.2.0` |
| **🎭 Masque** | `255.255.255.252` |
| **✅ Adresses utilisables** | `192.168.2.1` et `192.168.2.2` |
| **📢 Adresse de diffusion** | `192.168.2.3` |

---

## 🛠️ Dépannage courant

### ⚠️ Problèmes possibles :

1. **🔴 Interfaces down** : Vérifier `no shutdown`
2. **🔧 Mauvaise configuration IP** : Vérifier les adresses et masques
3. **🚪 Pas de passerelle** : Configurer la passerelle par défaut sur les PC
4. **🔌 Câblage incorrect** : Utiliser des câbles droits pour PC-Routeur

### 🔧 Commandes de diagnostic :
```cisco
show ip interface brief
show ip route
ping [destination]
traceroute [destination]
```

---

## 🎯 Résultat attendu

✅ Après configuration, **PC0** et **PC1** doivent pouvoir communiquer entre eux malgré qu'ils soient sur des sous-réseaux différents, le routeur faisant office de passerelle entre les deux réseaux.

### 🧪 Test de validation :
- **PC0** peut ping **PC1** : `ping 192.168.2.2` ✅
- **PC1** peut ping **PC0** : `ping 192.168.1.2` ✅

---

![image](./screenshots/Ex4.png)
## Exo05
## Exo06
## Exo07
## Exo08